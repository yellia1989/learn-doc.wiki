flag实现了命令行参数解析

# 定义参数
```
var p = flag.Int("flagname", 1234, "help message for flagname")
返回一个flag变量的指针 通过 *p读取里面的值
```
```
var i int
flag.IntVar(&i, "flagname", 1234, "help message for flagname")
定义一个变量i,绑定到flag
```

```
flag.Parse()
所有变量定义完成后执行
```
# 读取参数

[源代码](https://github.com/yellia1989/learn-doc/tree/master/go/flag)