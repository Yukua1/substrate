# Run evaluations

`evaluate` 根据中声明的 CEL 条件判断完成的基准运行
它的测试条目，并返回 `Report` 的判决。
取决于 [`cel-expr-python`](https://github.com/cel-expr/cel-python) 和
[pydantic](https://docs.pydantic.dev/)（`requirements.txt`，Python 3.11 或更高版本）。
## 模型
- **源**读取运行并返回几个命名的**值**，或者
 说它无法判断运行（`invalid`，有原因）。资料来源：
 `cel`、`run_results`。
- **变量**是一个源查询：`{name, source, source_cfg}`。它的价值观
 暴露于 CEL 作为 `<variable>`（`<variable>.<value>`，或
 `<variable>["<value>"]`（当 `<value>` 包含点或 CEL 关键字时）。
- **条件**是 `{name, cel}`：[CEL](https://cel.dev/) 布尔值
 变量的表达式。
- **评估**是一组命名的变量和条件，AND-ed：它
 如果任何条件失败则为 `fail`，否则如果任何条件或则为 `invalid`
 变量无效，否则 `pass`es。评估是独立判断的，之间没有等级之分
 他们。
- 运行的**摘要**以相同的方式组合其评估。
- `passed` 仅对于 `pass` 为 true，对于 `fail` 和 `invalid` 均为 false，
 因此，`passed` 上应发出警报。
## 配置
评估位于测试条目中，位于他们判断的测试旁边。这个
检查两个信封健康门：
```yaml
- name: sweperf_150u_c3hc192metal_microvm
  # ...
  evaluations:
  - name: envelope_health
    description: "Failure ratio and worker memory within the scalability envelope"
    variables:
    - name: trial
      source: run_results
      source_cfg: {metric: trial_summary, measurements: [aggregate_failure_ratio, allocatable_ram_gb]}
    - name: server
      source: run_results
      source_cfg: {metric: server_summary, measurements: [working_set_node_max_gb]}
    conditions:
    - {name: failure_rate, cel: "trial.aggregate_failure_ratio <= 0.001"}
    - {name: worker_memory, cel: "server.working_set_node_max_gb < 0.85 * trial.allocatable_ram_gb"}
```

- 求值、变量和条件名称最多匹配 `^[a-z][a-z0-9_]*$`
 64 个角色，在他们居住的地方都是独一无二的。 CEL 本身拒绝
 以 CEL 类型（`int`、`map`）或关键字（`in`、`true`）命名的变量
 当条件编译时。值名称来自源
 并且可以是任何非空字符串
 （`locust_ResumeActor`、`metric_nighthawk.builtin_attempted_rps`、`p99.9`）。 
未知或非字符串映射键是错误，`source_cfg` 保存 JSON
 仅值，因此其中的 YAML 日期也是一个错误。没有版本字段
 而该模式是实验性的。
- 条件是标准 CEL，在评估加载时编译，带有
 添加了`round(x, digits)`。每个都必须评估为 `bool`：一个裸值，例如
 `trial.ok` 编译，非布尔值的结果构成条件 `invalid`。
- 值以双精度形式输入 CEL，无论源返回什么数字类型，
 因为它们来自 JSON，它具有一种数字类型，并且为整数 `a / b`
 将是整数除法。结果保留源自己的值类型。 
CEL没有int和double之间的算术运算，所以写`2.0 * t.x`，而不是
 `2 * t.x`；比较双精度表达式也是如此
 （`round(t.x, 1) >= 90.0`）。直接比较的值可以使用 int
 文字 (`t.x <= 1500`)。当评估时混合 int 和 double 会失败
 如果 CEL 可以看到这两种类型，则加载；否则（`t.x * 100 >= 99`，其中
 `t.x` 仅在运行时已知）每次运行时的条件都是 `invalid`，
 所以它永远不会过去。
- `<variable>` 的地图中省略了缺失值或空值：读取一个
 直接查找失败并使条件为`invalid`，而
 `has(<variable>.<key>)` 返回 `false`，没有错误。 CEL 无法提供的值
 保持使条件 `invalid`。 `invalid` 变量被排除在外
 CEL 数据，因此读取它的条件是带有 CEL 错误的 `invalid`，
 即使没有条件读取，评估结果也是 `invalid`：来源
 失败永远不会让评估通过。
- CEL `==` 和 `!=` 跨越不同的动态类型（`1.1 == "1.10"`、
 `true == 1.0`) 评估 `false` 和 `true` 而不会引发错误。浮动
 条件内的除法遵循 IEEE-754（`1.0 / 0.0` 生成 `+Inf`
 `0.0 / 0.0` 生产 `NaN`）。
## 来源
源是一个具有三个钩子的类 (`sources/base.py`)：
|钩子|运行|确实 |
|---|---|---|
| `validate(cfg)`，一个类方法 |当评估加载时 |由于 `source_cfg` 不好而加注 `ValueError` |
| `init(run)` |一次，当运行开始时（其文件可能尚不存在） |获取 `BenchmarkRunContext`，正在评估的运行：它是哪个运行（`identity`：`uri` 和 `test_name`、`tag`、`run_date`、`run_ts`，如果已知）、存储位置及其存储的工件（`artifact(name)`、本地路径或无）；来源选择它所读取的内容。 |
| `query(cfg)` |运行后，每个不同的 `source_cfg` | 一次返回命名值（数字、布尔值、字符串或 null），或者在无法判断运行时引发 `SourceInvalid(reason, values)` |
值名称来自 `source_cfg` 或由源固定，而不是来自
运行的数据。评估者为评估的每个来源创建一个实例
名字。 `SourceInvalid` 的值保留在结果中，而
变量和读取它的条件变为 `invalid`。任何其他异常
from a hook 使源变量 `invalid` 出现错误，也是如此
另一种类型的值，例如列表或映射，或者值名称
不是非空字符串。源从不写入文件。新的来源是一个类
`sources/` 中的一条线和 `SOURCES` 中的一条线。
### `cel`

将从运行中读取的数据绑定到 CEL，并将命名表达式计算为
价值观。消息来源不知道数据的含义：什么算作
很好，可以进行比较，并且每个公式都存在于配置中。
```yaml
source: cel
source_cfg:
  inputs:                    # the data, each a CEL variable
  - name: stats
    reader: json_lines
    reader_cfg: {file: stats.jsonl}
  locals:                    # optional: ordered list of named in-between results
  - name: trials
    cel: "stats.lines.filter(l, l.metric == 'trial_summary')"
  checks:                    # optional: what must hold for the values to mean anything
  - name: has_trial
    cel: "size(trials) > 0"
  values:                    # the outputs
  - name: cores
    cel: "size(trials) > 0 ? dyn(trials[size(trials) - 1].measurements.allocatable_cores) : null"
```

- `inputs: [{name: <name>, reader: <reader>, reader_cfg: {...}}, ...]`：
 每个输入命名一个阅读器及其 `reader_cfg` 以及阅读器的数据
 从这次运行变成 CEL 变量 `<name>`。
- `locals: [{name: <name>, cel: <cel>}, ...]`：中间命名的有序列表
 结果，例如过滤列表或中值。他们的评价最高为
 底部，因此每个本地人都可以通过裸名读取输入和更早的本地人。 
条目可以通过 YAML 锚点共享本地变量。当地人持有任何 CEL
 生产，包括 `timestamp` 和 `duration`。
- `checks: [{name: <name>, cel: <cel bool>}, ...]`：数据在执行之前必须满足的条件
 值意味着任何内容（例如，两次运行都使用相同的模式）。一张支票
 错误或无法计算的结果使变量 `invalid`，并且
 原因命名支票。与评估的条件不同，检查判断
 数据，而不是运行。
- `values: [{name: <name>, cel: <cel>}, ...]`：输出。每个必须给出一个 double、bool、
 字符串或 `null`；整数（例如 `size(x)`）必须转换为
 `double()`。使用 CEL 的本机 `null` 和 `dyn()` 来处理丢失或空的情况
 （`size(xs) > 0 ? dyn(...) : null`）。非有限浮点 (`0.0 / 0.0`) 也
 变为`null`。
- 名称与 `^[a-z][a-z0-9_]*$` 匹配，并且在每个列表中都是唯一的。一个输入
 当地人不能分享名字。 
整数在这里保持整数（`size(x) - 1` 索引一个列表），所以写
 兼作 `1500.0`。
- 超出标准 CEL 的功能：CEL 数学扩展（`ext_math`：
 `math.least`、`math.greatest`、`math.round`，...)，加上两个明确的
 定义的数字助手：`round(x, digits)`（Python 风格的舍入、共享
 与评估条件）和 `percentile(xs, p)` 优于 `list(double)`
 （最接近的等级之间的线性插值，`p` 从 0 到 100，提高
 空列表（如 `math.least`/`math.greatest`）上的错误）。
检查什么、何时检查以及不匹配时会发生什么：
|什么|当 |不匹配 |
|---|---|---|
|未知的 `source_cfg` 密钥或读卡器、`reader_cfg` 错误、名称错误或重复 |配置加载|评估无法加载 |
| `json_lines` 上的 `select` / `until` 表达式 |配置加载|加载错误|
|每个表达式都使用推断的本地类型进行编译，并且值返回类型可以是 double、bool、string 或 null |配置加载|加载错误|
|读取器输出具有其声明的 `fields` 类型 |运行时间| `TypeError` 使变量 `invalid` |
| `lines` 或 `data` 中缺少 JSON 键 |运行时间|读取丢失的密钥会生成变量 `invalid`，除非用 `has()` | 进行保护
|读取器无法读取其运行（缺少文件、无法散列的 `unique_by`、`select` 评估错误）|运行时间| `invalid`，原因命名输入|
|本地、检查或值无法计算，或者值给出另一种类型 |运行时间| `invalid`，其命名的原因|
A reader is a class in `sources/cel/` and a line in `READERS`
(`sources/cel/reader.py`): its `Config` (a pydantic model of its
`reader_cfg`), its `fields` (the top-level fields of its data and their
types, checked at run time; inputs are `map(string, dyn)` in CEL, so a field
name is not checked at config load) and `read(run, cfg)`, which raises
`ReadError` when the run can't be read. A reader exposes data and
passes no judgment on it. All numbers are doubles, and a field a record lacks
is absent rather than null.

#### `json`
运行中的一个 JSON 对象文件：`{name: summary, reader: json, reader_cfg: {file: server_summary.json}}`。
- `data`：解析的 JSON 对象，具有与 `run_results` 中一样的叶强制。
- `uri`：存储运行的位置。
#### `json_lines`
Filtered lines of one of the run's JSON-lines or prefixed-JSON files:

```yaml
- name: records
  reader: json_lines
  reader_cfg:
    file: logs.txt
    prefix: "[boomer] "
    until: "has(line.msg) && line.msg == 'sweperf shutdown started'"
    select: "has(line.msg) && line.msg == 'sweperf task record' && has(line.v) && line.v == 1.0"
```

- `lines`：选定的 JSON 对象，按文件顺序。值被强制，如下所示
 `run_results`：没有 `_` 的数字和数字字符串变成双精度数，
 `"true"`/`"false"` 变为布尔值，并且省略空数或非有限数。
- `unparsed_lines`：`[{line_no, text, error}]` 对于每个前缀（或者，当
 `prefix` 是未设置的、非空的）行，它不是 JSON 对象。
- `uri`：存储运行的位置。
- 可选 `reader_cfg` 键：
 - `prefix`：跳过不以 `prefix` 开头的行并在之前剥离它
 解析 JSON（没有它，空行将被跳过）。 
- `until`：`line` 上的 CEL 布尔表达式；解析时停止读取
 对象匹配（该行未发出）。 
- `select`：`line` 上的 CEL 布尔表达式；仅保留匹配的对象。 
- `unique_by`：字段名称；仅保留每个不同的第一个选定对象
 该字段的值（用于在 CEL 评估之前限制列表大小）。
### `run_results`
`stats.jsonl` 一行的测量值：
```yaml
source_cfg:
  metric: trial_summary                    # if repeated, the last row wins
  measurements: [aggregate_failure_ratio]  # returned under the same names
```

没有 `_` 的数字字符串变为浮点数，而 `"true"`/`"false"` 变为布尔值。弦乐
与 `_` (`"2026_11"`) 保持字符串。该行缺少的测量值或数字
不是有限的（NaN，无穷大，`1e999`），为空。空白行被跳过；
任何其他不是带有 `metric` 的 JSON 对象的行都会生成变量
`invalid`，命名该行，因为跑步者每行写入一个这样的对象。
## Results

`Evaluator.evaluate` 返回 `Report` (`evaluator.py`)：运行时，
`summary`（`status`、`passed`、`failed`、`invalid`），并根据评估其
状态和原因，每个条件及其 CEL 表达式和结论，每个
变量及其值（以及为什么它无效），以及加载的评估
（`config`）。评估的原因命名失败的条件，否则
无效的条件和变量。
## 布局
| file | |
|---|---|
| `config.py` | loads and validates an `evaluations` block (pydantic models) |
| `cel_env.py` | shared CEL environment, helpers (`round`, `percentile`), and evaluation |
| `evaluator.py` | runs the source hooks and judges a run into a `Report` |
| `sources/` | the hooks (`base.py`) and the sources |

## 测试
```sh
hack/verify/benchmarking-python.sh   # as CI runs them; or, with requirements.txt installed:
cd benchmarking/evaluate && python3 -m unittest discover -s unit_tests
```
