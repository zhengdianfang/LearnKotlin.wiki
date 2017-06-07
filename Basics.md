## 基本类型

Kotlin中所有事物都是对象，所以成员函数和属性都可以作为变量。Kotlin提供了一些内置的类型，使用它们如普通类一样简单。在这一章节，我们将介绍这些类型： Numbers 、characters、booleans 和 arrays。

## Numbers

Kotlin处理Number类型的方式近似于Java, 但也有一些不同之处。比如，没有隐式的类型转换(int to Interger); 类型命名也不一样。
Kotlin提供了以下内置类型

* **Type**   **Bit width**
* Double        64
* Float         32
* Long          64
* Int           32
* Short         16
* Byte          8

characters在Kotlin不属于Numbers。

## 数字常量
以下有几种数字常量

* 十进制数 `123`
   * Longs以大写L结尾： `123L`
* 十六进制数 `0x0F`
* 二进制数 `0b00001011`

说明： 八进制数暂不支持

Kotlin支持浮点数字

* Doubles: `123.5 , 123.5e10`
* Floats 以 `f` 或 `F` 结尾: `123.5f`

在Kotlin1.1中数字支持了下划线分隔， 这样可以提高可读性

    val oneMillion = 1_000_000
    val creditCardNumber = 1234_5678_9012_3456L
    val socialSecurityNumber = 999_99_9999L
    val hexBytes = 0xFF_EC_DE_5E
    val bytes = 0b11010010_01101001_10010100_10010010


