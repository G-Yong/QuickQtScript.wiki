Welcome to the QuickQtScript wiki!

# 1.针对QuickJS源码的修改
由于QuickJS目前开放出来的接口不能满足实现QtScript的所有功能，我们必须对其进行一定程度的修改（增加代码）。

我们将 [quickjs-ng/quickjs](https://github.com/quickjs-ng/quickjs) fork下来，然后形成我们的仓库[G-Yong/quickjs](https://github.com/G-Yong/quickjs)。

目前主要是对其进行了增加函数接口以及部分字节码与源码关系的绑定。具体的修改可以查看我们仓库的commit