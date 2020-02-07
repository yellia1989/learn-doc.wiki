# 开发环境搭建
安装完go程序后，设置GOROOT和GOPATH（通过go env）。这样就可以开始开发了。**注意，以后的开发就在GOPATH目录下进行。**
# go的包管理
module代表一个go功能(exe),它由许多个package组成。package中的所有文件中定义的变量，函数相互可见。一个项目中一般包含一个module，也可以包含多个。
## go mod init
初始化一个module,生成一个go.mod文件，里面定义了module的module path(导入路径)和go版本号，module path标识了这个module的import path，package的import路径为module path+package name(文件夹名称)
### 使用package
mkdir morestrings  
vim morestrings/reverse.go  
```
// Package morestrings implements additional functions to manipulate UTF-8
// encoded strings, beyond what is provided in the standard "strings" package.
package morestrings

// ReverseRunes returns its argument string reversed rune-wise left to right.
func ReverseRunes(s string) string {
	r := []rune(s)
	for i, j := 0, len(r)-1; i < len(r)/2; i, j = i+1, j-1 {
		r[i], r[j] = r[j], r[i]
	}
	return string(r)
}
```
vim main.go  
```package main
import (
	"fmt"

	"github.com/user/hello/morestrings"
)

func main() {
	fmt.Println(morestrings.ReverseRunes("!oG ,olleH"))
}
```
go build / go install  

## go build会在当前目录生成hello    
## go install则会在GOPATH/bin目录下生成hello  
## go get会下载module中用到的远程package  
参见[hello module](https://github.com/yellia1989/learn-doc.git)