# 如何进行单元测试

## 启动单元测试

1. 构建
2. 定位到build目录
3. 运行`ctest --verbose`

测试通过示例：
```
...
Test project /home/yorkin/prj/visualBasic/build
    Start 1: test
1/1 Test #1: test .............................   Passed    0.07 sec

100% tests passed, 0 tests failed out of 1

Total Test time (real) =   0.07 sec
```

## 编写单元测试

### 添加测试单元

 在`test`目录下选择合适的测试模块添加测试单元，一个简单的测试单元示例：
```
TestCase(YourTestUnit){
    return true;
}
```

`YourTestUnit`是你的测试名称，请使用简短的描述作为测试名。当`return`返回`true`时该测试单元通过，反之不通过。
测试单元不会主动运行，因此需要在`main`函数中的`Begin`和`Report`之间添加`Test(YourTestUnit);`。

### 测试ClassicBasic的功能
创建要测试的classicBasic代码：
```
string code = R"code(
    function returnX(x as integer)as integer
        return x
    end function
)code";
```
使用`ConfigureModule`宏调用`CodeGen.h`和`JIT.h`创建JIT对像
```
ConfigureModule("YourTestName",code);
```
通过函数名称获取函数地址，大小写不敏感
```
auto f=jit.getFunctionAddress<int(int)>("returnX");
```
编写测试条件并返回
```
return f(10)==10;
```



