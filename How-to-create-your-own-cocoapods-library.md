## 简介

cocoapods提供了大量的第三方库供我们使用，它大大方便了我们对于第三方库的管理。对于我们自己的库，cocoapods也是能进行管理的，下面就让我们来介绍一下如何创建自己的可供cocoapods管理的库。

## 方法

第一步：准备好你要用来创建库的源文件，这些源文件可以是某个工程里，也可以是一个单独的静态库里，这些都不重要，重要的是要有这些源文件。另外，这些元件需要使用git来进行版本管理。

第二步：在git仓库的根目录下创建一个[NAME].podspec的文件，使用如下命令创建

```pod spec create [NAME]```

第三步：编辑[NAME].podspec文件。可以使用系统的文本编辑来编辑，也可以使用命令行来编辑。可以参考[这个链接](http://docs.cocoapods.org/specification.html)里的说明来修改podspec文件。修改完之后将podspec文件添加到git

第四步：将podspec文件添加到git的版本管理，并且commit到git服务器。

第五步：提交podspec文件之后，就可以使用[这里](https://github.com/yongche/yc-ios-voice/wiki/Tutorial)介绍的方法导入这个库了。