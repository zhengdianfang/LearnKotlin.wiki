# 基本语法

## 定义包

包一般定义在文件的头部
    `package my.demo `
    `import java.util.* `
    // ...
目录和包名并不需要完全一样（文件可以在任意的工程目录中）

## 定义函数

这里我们定义一个两个Int类型参数并返回类型为Int的函数

    `fun sum(a: Int, b: Int): Int { `
       `return a + b`
    `}`

对上面的函数进行简化，可以直接写成如下格式

    `fun sum(a: Int, b: Int) = a + b`

定义无返回值的函数，如下

    `fun printSum(a: Int, b: Int): Unit { `
        `println("sum of $a and $b is ${a + b}")`
    `}`
Unit 可以忽略显示

    `fun printSum(a: Int, b: Int) {`
       `println("sum of $a and $b is ${a + b}")`
    `}`

## 定义局部变量

只能赋值一次（只读）的常量定义

    `val a: Int = 1 // Int类型变量`
    `val b = 2 // 自动推断为Int类型`
    `val c: Int //未初始化的Int类型变量`
    `c = 3 // deferred assignment`

可改变的变量

    `var x = 5 // `Int` type is inferred `
    `x += 1`

## 注释

你Java与Javascript一样 ，Kotlin提供了单行与多行注释

   `// This is an end-of-line comment`
   `/* This is a block comment on multiple lines. */`

使用String 格式化模板

    `var a = 1`
    `// 简单变量: `
    `val s1 = "a is $a"`

    `a=2`
    `// 表达式:`
    `val s2 = "${s1.replace("is", "was")}, but now is $a"`

## 条件表达式

    `fun maxOf(a: Int, b: Int): Int {`
      `if (a > b) {`
         `return a `
     `}else {`
         `return b `
     `}`
    `}`
简化

    `fun maxOf(a: Int, b: Int) = if (a > b) a else b`
允许为null的变量

当变量有可能为null时，必须给变量加上明确的标志

返回值可以为null

    `fun parseInt(str: String): Int? { `
       `// ...`
    `}`

## 类型检查与自动强制转换

*is* 操作符可以对变量进行类型检查，如果变量不可改变并且类型检查正确，则会自动转换类型。

    `fun getStringLength(obj: Any): Int? {`
      `if (obj is String) {`
    `//`obj` 将自动转换成String类型`
         `return obj.length `
       `}`
       `// `obj` 类型依然为Any`
       `return null`
    `}`
or

    `fun getStringLength(obj: Any): Int? { `
       `if (obj !is String) return null`
       `// `obj` is automatically cast to `String` in this branch`
       `return obj.length `
    `}`

## For循环

`val items = listOf("apple", "banana", "kiwi") `
`for (item in items) {`
   `println(item) `
`}`
or

`val items = listOf("apple", "banana", "kiwi") `
`for (index in items.indices) {`
   `println("item at $index is ${items[index]}") `
`}`

## While循环

`val items = listOf("apple", "banana", "kiwi") `
`var index = 0`
`while (index < items.size) {`
   `println("item at $index is ${items[index]}")`
   `index++ `
`}`

## When表达式

`fun describe(obj: Any): String = when (obj) {`
  `1 -> "one"`
  `"Hello" -> "Greeting"`
  `is Long -> "Long"`
  `!is String -> "Not a string"`
  `else -> "Unknown"`
`}`

## 范围关键字

检查数字是否在范围内 使用关键字 in

`val x = 10`
`val y = 9`
`if (x in 1..y+1) {`
   `println("fits in range") `
`}`

检查数字不在范围内

`val list = listOf("a", "b", "c")`
`if (-1 !in 0..list.lastIndex) {`
    `println("-1 is out of range")`
`}`
`if (list.size !in list.indices) {`
    `println("list size is out of valid list indices range too") `
`}`

## 遍历范围

`for (x in 1..5) { `
  `print(x)`
`}`

## 跳越遍历

`for (x in 1..10 step 2) {`
  `print(x)`
`}`
`for (x in 9 downTo 0 step 3) {`
 `print(x) `
`}`

## 集合

## 遍历集合

`for (item in items) {`
   `println(item)`
`}`

检查某元素存在于集合中，使用关键字 in

`when {`
    `"orange" in items -> println("juicy")`
    `"apple" in items -> println("apple is fine too")`
`}`

使用lambda 表达式 进行过滤和转换集合

`fruits`
   `.filter { it.startsWith("a") } `
   `.sortedBy { it }`
`.map { it.toUpperCase() }`
   `.forEach { println(it) }`

创建DTOs(可传输对象) 

data class Customer(val name: String, val email: String)
默认提供了下列函数：

getters: (如果是var变量则也有setters) 所有属性
equals()
hashCode()
toString()
copy()
所有属性的 component1() , component2() ,....,
函数的参数默认值

`fun foo(a: Int = 0, b: String = "") { ... }`

List过滤 filter

`val positives = list.filter { x -> x > 0 }`
或者简化写法

`val positives = list.filter { it > 0 }`

字符串插入变量

`println("Name $name")`

实例类型检查

`when (x) {`
  `is Foo -> ...`
  `is Bar -> ...`
  `else -> ... `
`}`

遍历 map/list 的键-值

`for ((k, v) in map) { `
  `println("$k -> $v")`
`}`
k , v可以是任何属性

## 使用范围

`for (i in 1..100) { ... } // 包括100`
`for (i in 1 until 100) { ... } // 不包括 100 for (x in 2..10 step 2) { ... }`
`for (x in 10 downTo 1) { ... }`
`if (x in 1..10) { ... }`

## 只读的list

`val list = listOf("a", "b", "c")`

## 只读的Map

`val map = mapOf("a" to 1, "b" to 2, "c" to 3)`

## 可变的Map

`println(map["key"]) `
`map["key"] = value`

## 懒加载属性

`val p: String by lazy {`
   `// compute the string`
`}`

## 函数扩展

`fun String.spaceToCamelCase() { ... } `
`"Convert this to camelcase".spaceToCamelCase()`

## 创建一个单例

`object Resource { `
  `val name = "Name"`
`}`

## 检查非空

`val files = File("Test").listFiles() `
`println(files?.size)`

## 简化三目表达式

`val files = File("Test").listFiles() `
`println(files?.size ?: "empty")   ` 

## 如果为空，执行语句

`val data = ...`
`val email = data["email"] ?: throw IllegalStateException("Email is missing!")`

## 如果不为空，执行代码块

`val data = ...`
`data?.let {`
  `... // execute this block if not null`
`}`

## Return when 声明

`fun transform(color: String): Int { `
   `return when (color) {`
              `"Red" -> 0`
              `"Green" -> 1`
              `"Blue" -> 2`
               `else -> throw IllegalArgumentException("Invalid color      param value")`
    `} `
`}`

# 'try/catch' 表达式

`fun test() {`
   `val result = try {`
          `count()`
   `} catch (e: ArithmeticException) {`
        `throw IllegalStateException(e) `
   `}`
`}`


## 'if' 表达式

`fun foo(param: Int) {`
    `val result = if (param == 1) {`
         `"one"`
    `} else if (param == 2) {`
         `"two"`
    `} else { `
       `"three"`
    `} `
`}`

## 返回单位为构建式方法

`fun arrayOfMinusOnes(size: Int): IntArray {`
 `return IntArray(size).apply { fill(-1) }`
`}`

## 单一表达式

`fun theAnswer() = 42`
`等同于`

`fun theAnswer(): Int { `
   `return 42`
`}`

## 方法与其他表达式结合使用，能让代码更简洁， 例如与when 表达式

`fun transform(color: String): Int = when (color) { `
     `"Red" -> 0`
     `"Green" -> 1`
     `"Blue" -> 2`
     `else -> throw IllegalArgumentException("Invalid color param value")`
`}`

## 用（'with'）代码块中直接使用对象的方法

`class Turtle { `
   `fun penDown()`
   `fun penUp()`
   `fun turn(degrees: Double) `
   `fun forward(pixels: Double)`
`}`
`val myTurtle = Turtle()`
`with(myTurtle) {`
 `//draw a 100 pix `
 `square`
`penDown()`
 `for(i in 1..4) {`
   `forward(100.0)`
   `turn(90.0) `
 `}`
 `penUp() `
`}`


## Java7中读取资源

`val stream = Files.newInputStream(Paths.get("/some/file.txt")) stream.buffered().reader().use { reader ->`
   `println(reader.readText()) `
`}`
