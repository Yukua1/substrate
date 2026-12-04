---
docsite: false
---
# API 验证
所有 API 的所有字段都必须经过验证。 这对于
主要的“面向资源”API，因为一旦坏数据被写入
数据库，我们无法轻易修复它。 追溯修复验证以使其
更严格会破坏用户。
## 工具
我们使用 Kubernetes
[验证生成](https://github.com/kubernetes/code-generator/tree/master/cmd/validation-gen)
为我们的 API 生成验证代码的工具。 它是脱离“标签”的
在 Go 代码中写为注释。 Protobuf注释直接复制到
生成的 Go 代码，因此我们可以使用它们来驱动验证生成。
我们将此称为“声明性验证”或简称为“DV”。 几乎全部验证
应该用DV来完成。 任何不存在的情况都应被视为罕见且
特殊的。
## DV 标签
所有验证标签都遵循相同的基本格式：
```
// +k8s:<tag-name>             # no payload
// +k8s:<tag-name>=<tag-value> # with payload
```

有些标签有有效负载，有些则没有。有时有效负载是
可选的。 运行 `./hack/run-tool.sh validation-gen --docs` 查看一些
validation-gen 支持的标签的文档。
所有标签都支持可选的 EOL 注释，使用 `#` 字符。
有些标签带有参数。 单参数可以是命名的也可以是未命名的，并且
多参数总是被命名的。 语法如下：
```
// +k8s:<tag-name>(<value>)                        # unnamed single argument
// +k8s:<tag-name>(<arg>: <val>)                   # single named argument
// +k8s:<tag-name>(<arg1>: <val1>, <arg2>: <val2>) # multiple arguments
```

参数可以是字符串、数字或布尔值。 字符串可以用双引号引起来，
反引号或不带引号，但如果不带引号，则它们必须与
正则表达式 `[A-Za-z_][A-Za-z0-9_-.]*`。
### 嵌套标签
有些标签将其他标签作为有效负载。 语法如下：
```
// +k8s:<tag-name>=+k8s:<other-tag-name>
```

这种嵌套可能会持续几个层次。 并非所有标签都支持
嵌套的。
### 附着点
标签可以附加到字段、结构或任何其他类型
定义（protobuf 不支持，所以我们不使用它）。 现场附加
验证标签定义该特定字段的规则，但适用于每个
使用封闭结构。 附加结构的验证标签定义规则
对于结构本身，并适用于结构的每次使用。
### 标签排序
一般来说，标签不依赖于顺序，但有些标签是互斥的。
有些标签是“短路”的，会阻止其他标签被
评价。 例如，如果一个字段被标记为`required`，那么它不会
如果未指定，则针对大多数其他标签进行验证。
## 严格一点！
放松验证比加强验证更容易。 如果您不确定
验证规则，使其严格。 如果您不确定标签，请询问
帮助。
## 使用标签的基本规则
每个正在审查 API 的人，最好是每个正在编写 API 的人都应该
学习这些规则。
### 阿尔法/贝塔标签
一些标签在validation-gen中被指定为“alpha”或“beta”； `--docs`
输出显示每个标签的级别。 alpha 标签的语义可能会改变
在未来的版本中，因此在合适时更喜欢稳定的标签。
### 所有字段的规则
每个字段必须是 `+k8s:required` 或 `+k8s:optional`。 任何领域，其
value 是该类型的零值，被视为“未指定”。 必填
必须指定字段，并且可以未指定可选字段。 这是关于
字段的值，而不是关于该值是否存在于“
线”。 Protobuf 通常会从线路中省略零值，但这不是一个
要求。
例如，如果（由于某种原因）我们收到一条带有以下内容的 protobuf 消息
可选的 int32 字段设置为 0，则该字段将被考虑
“未指定”，即使它存在于电线上。 如果该字段被标记
为 `+k8s:required`，则该消息将被拒绝。
### int 字段的规则
大多数 int 字段应使用 `+k8s:minimum` 中的一个或两个进行验证
和 `+k8s:maximum` 标签。 如果一个字段被标记为 `+k8s:required`，那么
字段可能不会保存该类型的零值，除非该字段还具有
标签`+default=0`（注意不同的语法）。
在某些情况下，字段只有一个一边界（通常是最小值）。 安
这个例子是一个可以保存任何正整数的字段，在这种情况下
你可能会看到：
```
// +k8s:optional
// +k8s:minimum=1
```

### 布尔字段的规则
对布尔字段三思而后行 - 它们通常会得到第三种状态，
需要尴尬的进化。 考虑使用枚举而不是布尔值。
### 字符串字段的规则
所有字符串字段必须具有 `+k8s:format=<format>` 标记或
`+k8s:maxLength=<length>` 标签。 如果可能的话，格式标签是首选。
validation-gen 支持多种格式，我们可以定义自己的格式（请参阅
“自定义格式”如下）。
如果没有适合的格式并且正则表达式无法描述该值，您可以
使用 `+k8s:maxLength` 和 `+k8s:customValidation` 的组合（见下文）
标签。 如果字符串字段没有先验已知的格式，那么它必须
至少有一个 `+k8s:maxLength` 标签。
### 结构（消息）字段的规则
结构字段通常只是标记为必填或可选（取决于
要标记的类型中的字段）。有时特定的使用站点想要
对结构施加进一步的限制，这可以通过一个或
更多 `+k8s:subfield` 标签或 `+k8s:customValidation` 标签（见下文）。
### 重复字段（列表）的规则
重复字段还必须标记为可选或必填。 如果重复
字段是必需的，那么它必须至少有一个元素。 如果有重复字段
是可选的，那么它可能有零个元素（我们不区分
`nil` 切片和具有 0 个元素的切片）。
所有重复字段必须具有 `+k8s:maxItems` 标记，有些可能需要
`+k8s:minItems` 标签。
对于消息列表，列表中的每个项目将根据其内容进行验证
类型附加规则。
#### 列表类型
所有重复字段必须指定 `+k8s:listType=` 标记。
##### 类似集合的列表
一些重复字段，通常但不总是原语（例如 `string`），必须
持有独特的价值观。 这可以用 `+k8s:listType=set` 标签来指定。
如果此类列表字段包含重复值，则验证将失败。
值的唯一性可以在将来使用，以允许类似补丁
操作。
##### 类似地图的列表
一些重复的消息字段保存的值必须是唯一的（在该范围内）
列表）基于消息的某些关键字段。 这可以指定为
`+k8s:listType=map` 和 `+k8s:listMapKey=<field-name>` 标签。 这样的领域
可能有多个关键字段。 如果这样的列表字段将验证失败
包含具有相同键字段值的多个元素。 关键字段必须是
需要。 例子：
```
message Foo {
    // +k8s:optional
    // +k8s:listType=map
    // +k8s:listMapKey=key1
    // +k8s:listMapKey=key2
    repeated Bar myList = 1;
}

message Bar {
    // +k8s:required
    string key1 = 1;

    // +k8s:required
    string key2 = 2;

    // +k8s:required
    string data = 3;
}
```

值的唯一性可以在将来使用，以允许类似补丁
操作。
##### 原子列表
不像集合或地图的列表被认为是“原子的”并且是
用 `+k8s:listType=atomic` 标签指定。 原子列表没有任何
唯一性约束。
#### 每个项目的验证
许多列表字段需要对列表中的每个项目进行进一步验证。
这可以通过一个或多个 `+k8s:eachVal` 标签或一个
`+k8s:customValidation` 标签（见下文）。 例子：
```
// +k8s:optional
// +k8s:eachVal=+k8s:maxLength=32
repeated string options = 1;
```

本文档中为标量场建立的所有规则也适用于
重复字段中的项目。 例如，所有字符串列表都必须有一个
格式或 maxLength 标签。
### 地图字段规则
地图字段还必须标记为可选或必填。 如果地图字段是
如果需要，那么它必须至少有一个键值对。 如果地图字段是
可选，那么它可能有零个键值对（我们不区分
`nil` 映射和具有 0 个键值对的映射）。
所有地图字段都必须有 `+k8s:maxProperties` 标签，有些可能需要
`+k8s:minProperties` 标签。
对于消息映射，映射中的每个值都将根据其值进行验证
类型附加规则。
#### 每个项目的验证
许多映射字段需要对每个键和/或值进行进一步验证
地图。 这可以通过一个或多个 `+k8s:eachKey` 和/或
`+k8s:eachVal` 标签或 `+k8s:customValidation` 标签（见下文）。 例子：
```
// +k8s:optional
// +k8s:eachKey=+k8s:maxLength=32
// +k8s:eachVal=+k8s:maxLength=256
map<string, string> options = 1;
```

本文档中为标量场建立的所有规则也适用于
地图字段中的键和值。 例如，所有带有字符串键的映射
必须有格式或 maxLength 标签。
## 更新
声明性验证适用于创建和更新操作。 一些
字段确实是可变的，在这种情况下，它们不需要指定任何内容
更新，但某些字段受到更多限制。 例如，有些字段是
不可变，并且某些字段可能是可变的，但仅在某些条件下。
### 不可变字段
不可变字段可以在创建时设置一次，并且必须保持不变
此后。 这是用 `+k8s:immutable` 标签指定的。 例子：
```
// +k8s:optional
// +k8s:immutable
string name = 1;
```

name字段可以在创建对象时指定，但也可以不指定
在任何更新中更改。 由于该字段是可选的，因此可以保留
在创建时未指定，并且不允许在任何
更新。
### 细粒度的更新规则
有些字段更复杂，并且在某些方面可能是可变的。 对于
例如，只有当字段从未指定更改为可变时，该字段才可能是可变的
指定，但不是相反。 这就是 `+k8s:update` 标签的用途。
更新标签支持以下有效负载值，并且可以指定更多
比一次：
* NoSet：该字段不能由未指定变为指定，但可以
 进行其他修改。 
* NoUnset：该字段不能从指定变为未指定，但可以
 进行其他修改。 
* NoModify：该字段不能从一个值更改为另一值，但可以
 设置或清除。 
* NoAddItem：列表字段可能没有添加项目，但可能有
 删除或修改的项目。 
* NoRemoveItem：列表字段可能没有从中删除项目，但可能
 添加或修改了项目。
## 高级规则
### Oneof（又名工会）
我们经常需要表示一组字段，其中必须恰好有一个字段是
指定。 虽然 protobuf 有一个 `oneof` 关键字，但它不能很好地与
声明性验证，因此我们不使用它。 相反，我们指定多个
可选字段，每个字段都标记为 `+k8s:unionMember`。 生成的
验证代码将确保准确指定其中一个字段。
这与 protobuf oneofs 线兼容。
因为 protobuf 从线路中删除了零值基元，所以联合不得
包括零值有效的原始字段，除非这些字段使用
protobuf 中可选的 `optional` 关键字，将它们转换为指针
类型。 例如，当
允许值为 0：
```
message Foo {
    // +k8s:optional
    // +k8s:minimum=0
    // +k8s:unionMember
    string opt1 = 1;

    // +k8s:optional
    // +k8s:minimum=0
    // +k8s:unionMember
    string opt2 = 2;
}
```

但这是明确的：
```
message Bar {
    // +k8s:optional
    // +k8s:minimum=0
    // +k8s:unionMember
    optional string opt1 = 1;

    // +k8s:optional
    // +k8s:minimum=0
    // +k8s:unionMember
    optional string opt2 = 2;
}
```

### 子字段
有时结构类型的内部验证规则比我们想要的更宽松
给定的使用站点。 这通常与许多中使用的类型有关
地方。 在这些情况下，我们可以使用 `+k8s:subfield` 标签来强加
对结构体字段的额外验证。 例子：
```
message ObjectRef {
  // +k8s:optional
  string atespace = 1;

  // +k8s:required
  string name = 2;
}
```

在这种情况下，ObjectRef 可能保存对某个对象的引用，该对象是
atespaced 或没有。 如果我们想在上下文中使用 ObjectRef
atespace 必须指定，我们可以这样做：
```
// +k8s:required
// +k8s:subfield(atespace)=+k8s:required
ObjectRef actor = 1;
```

类似地，如果我们想在 atespace 不能使用的上下文中使用 ObjectRef
被指定，我们可以这样做：
```
// +k8s:required
// +k8s:subfield(atespace)=+k8s:forbidden
ObjectRef worker = 1;
```

子字段标签可以嵌套以到达更深的字段：
```
// +k8s:required
// +k8s:subfield(metadata)=+k8s:required
// +k8s:subfield(metadata)=+k8s:subfield(atespace)=+k8s:required
Tag tag = 1;
```

A subfield validation is skipped when the message which holds the subfield is
unset, so tag the intermediate field as required if it must be present.

### 自定义格式
When validation-gen has no format for a value which a regular expression can
describe, we can define one in `.validation-extensions.yaml`.  Example:

```
formats:
  - name: ate-singleton-name
    docs: This field must be "default"
    pattern: (^$|^default$)
    message: must be "default"
```

The new format is used like a built-in one:

```
// +k8s:required
// +k8s:format=ate-singleton-name
string name = 1;
```

仅当 `^` 和 `$` 如此表示时，该形态才会被锚定。 一种格式是
即使子字段为空，通过 `+k8s:subfield` 应用的值也会被评估，
所以模式应该接受空字符串并留空
`+k8s:optional` 和 `+k8s:required`。 每种格式都需要进行详尽的测试
`internal/apivalidationtest`。
### 自定义验证
Whenever the declarative validation tags are insufficient, you can write a
custom validation function.  This is done with the `+k8s:customValidation` tag.
The generated code will call a particularly named function, which you must
implement.  The function will be passed the field value and must return a
`field.ErrorList` if the value is invalid.  For example, given:

```
message Foo {
  // +k8s:optional
  // +k8s:customValidation
  string bar = 1;
}
```

validation-gen 将寻找具有签名的函数：
```
func ValidateCustom_Foo_Bar(context.Context, operation.Operation,
    fldPath *field.Path, val, oldVal <type>) field.ErrorList {
```

如果 `+k8s:customValidation` 标记附加到结构体字段，则
函数将接收一个指向结构类型的指针。 如果标签附加到
一个标量字段，那么该函数将接收一个指向标量类型的指针。
如果标签附加到重复或映射字段，则该函数将
接收元素类型或定义的映射类型的切片。
`+k8s:customValidation` 的所有使用都应该在 proto 文件中注释
指示正在执行什么验证。
### 不透明类型
有时我们想取消或替换附加的验证规则
到一个类型。这是通过 `+k8s:opaqueType` 标签完成的。 例子：
```
message Foo {
  // +k8s:required
  string name = 1;
}

message Bar {
  // +k8s:required
  // +k8s:opaqueType
  Foo foo = 1;
}
```

在这种情况下，`Bar.foo.name` 字段将不会按要求进行验证，
因为`opaqueType`标签取消了`Foo`类型的验证规则。
这是一把大锤子，小心使用。