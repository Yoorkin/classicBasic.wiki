# 如何构建
### 项目依赖的工具
* Antlr4 = 4.9.1
* Antlr4CppRuntime = 4.9.1
* llvm = 11.1.0
* cmake >= 3.0.0
* jdk
* git

### 构建
1. clone本仓库
```
git clone git@github.com:Yoorkin/classicBasic.git
```
2. 定位到`classicBasic`，调用cmake脚本生成antlr代码：
```
cmake -P cmake/antlrCppGen.cmake 
```
3. 构建
```
cmake -D"build" .
cd build
make
```

### 单元测试
构建完项目后在`build`目录下执行`ctest`

详细见[如何进行单元测试与debug](runUnitTestAndDebug)
