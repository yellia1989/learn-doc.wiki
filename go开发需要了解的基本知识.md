# 开发环境搭建
安装完go程序后，设置GOROOT和GOPATH（通过go env）。这样就可以开始开发了。**注意，以后的开发就在GOPATH目录下进行。**
# go的包管理
module代表一个go功能(exe),它由许多个package组成。package中的所有文件中定义的变量，函数相互可见。一个项目中一般包含一个module，也可以包含多个。
# 开发命令
## go mod init
初始化一个module,生成一个go.mod文件，里面定义了module的module path(导入路径)和go版本号，module path标识了这个module的import path，package的import路径为module path+package name(文件夹名称)
### 使用package
```
mkdir morestrings
cd morestrings
vim reverse.go
_// Package morestrings implements additional functions to manipulate UTF-8_
_// encoded strings, beyond what is provided in the standard "strings" package._
_package morestrings_

_// ReverseRunes returns its argument string reversed rune-wise left to right._
_func ReverseRunes(s string) string {_
	_r := []rune(s)_
	_for i, j := 0, len(r)-1; i < len(r)/2; i, j = i+1, j-1 {_
		_r[i], r[j] = r[j], r[i]_
	_}_
	_return string(r)_
_}_
```
参见[hello module](https://github.com/yellia1989/learn-doc.git)
## go get
## go build
## go install