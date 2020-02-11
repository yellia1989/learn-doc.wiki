Go自带了测试框架和工具，在testing包中，以便完成单元测试（T类型）和性能测试（B类型）。  
一般测试代码放在*_test.go文件中，与被测代码放于同一个包中。

# 单元测试  
测试函数名称格式是：Test[^a-z]，即以Test开头，跟上非小写字母开头的字符串。每个测试函数都接受一个*testing.T类型参数，用于输出信息或中断测试。
1. func (c *T) Error(args ...interface{})
2. func (c *T) Errorf(format string, args ...interface{})  
```
```
3. func (c *T) Fail()  
4. func (c *T) FailNow()
5. func (c *T) Failed() bool
6. func (c *T) Fatal(args ...interface{})
7. func (c *T) Fatalf(format string, args ...interface{})
8. func (c *T) Helper()
9. func (c *T) Log(args ...interface{})
10. func (c *T) Logf(format string, args ...interface{})
11. func (c *T) Name() string
12. func (t *T) Parallel()
13. func (t *T) Run(name string, f func(t *T)) bool
14. func (c *T) Skip(args ...interface{})
15. func (c *T) SkipNow()
16. func (c *T) Skipf(format string, args ...interface{})
17. func (c *T) Skipped() bool

# 性能测试