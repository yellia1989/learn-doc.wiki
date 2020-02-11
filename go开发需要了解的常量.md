> https://studygolang.com/articles/16055
> https://blog.golang.org/constants

tag := 0
tag的类型是什么？tag是常量吗？

# GO中常量的不同之处
1. 常量没有类型信息，只有值
2. 数字常量有很高的精度

# 常量的隐式类型转换
1. 赋值给变量时会隐式转换，发生在编译期，转换不成功(数值类型overflow)会直接报错
2. 常量有自己的默认类型，用于在没有指定类型但是需要用类型的时候
例如:
* i := 0
* fmt.Printf("%v", 0)
```
fmt.Printf("%T %v\n", 0, 0) // int 0
fmt.Printf("%T %v\n", 0.0, 0.0) // float64 0
fmt.Printf("%T %v\n", 'x', 'x') // int32 120
fmt.Printf("%T %v\n", 0i, 0i) // complex128 (0+0i)
```

## 数字类型
## 浮点数精度