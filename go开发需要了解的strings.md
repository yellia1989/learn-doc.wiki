# go中的字符串相关类型
## strings
字符串是一系列8位字节的集合，通常但不一定代表UTF-8编码的文本。字符串可以为空，但不能为nil。而且字符串的值是不能改变的。如需修改，需要将 string 对象转化为 rune 类型（如果字符串含有非 ASIC 码字符）或者 byte 类型（如果字符串由 ASIC 码字符组成）的 slice 对象。修改后的字符数组会重新分配内存保存在一个新的字符串对象中。字节数组尾部不包含 \0
> string is the set of all strings of 8-bit bytes, conventionally but not necessarily representing UTF-8-encoded text. A string may be empty, but not nil. Values of string type are immutable.  

字符串常量采用utf8编码，下面这个程序可以打印字符串中的内容
```
package main

import "fmt"

func main() {
    const sample = "\xbd\xb2\x3d\xbc\x20\xe2\x8c\x98"

    fmt.Println("Println:")
    fmt.Println(sample)

    fmt.Println("Byte loop:")
    for i := 0; i < len(sample); i++ {
        fmt.Printf("%x ", sample[i])
    }
    fmt.Printf("\n")

    fmt.Println("Printf with %x:") //
    fmt.Printf("%x\n", sample) //

    fmt.Println("Printf with % x:")
    fmt.Printf("% x\n", sample)

    fmt.Println("Printf with %q:")
    fmt.Printf("%q\n", sample)

    fmt.Println("Printf with %+q:")
    fmt.Printf("%+q\n", sample)
}
```
[sample](https://github.com/yellia1989/learn-doc/tree/master/go/strings/print)
> https://golang.org/ref/spec#String_literals
## []byte
字节切片
> https://blog.csdn.net/li_101357/article/details/80240453  
## rune
code point(unicode中的码位),表示一个字符
```
range比较对string的遍历比较特殊，它是按字符rune来遍历的。
const nihongo = "日本語"
for index, runeValue := range nihongo {
    fmt.Printf("%#U starts at byte position %d\n", runeValue, index)
}
```
## characters
字符（一个字符可能由多个字节表示）同rune

## 相关的标准库
package strings 操作字节流  
package bytes 操作字节流  
package strconv 字符串格式化和转换函数  
package unicode  
package unicode/utf8  
package unicode/utf16  