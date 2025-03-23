# 开发环境设置

## Scoop 包管理器（可选）
到 https://scoop.sh/ 安装包管理器

## Clang 工具链

### 通过Scoop安装

打开powershell，然后执行以下代码

```
scoop bucket add main
scoop install main/llvm
```

### 手动安装

- 参考 [LLVM入门教学——简介、安装clang（Win10）](https://blog.csdn.net/weixin_45100742/article/details/139024078)
- LLVM下载地址：https://github.com/llvm/llvm-project/releases
- 安装后记得在系统环境那设置PATH

## Xmake

这是一个C++的系统构建工具，还是国人作者开发的, 也比cmake好用。官网地址：https://xmake.io/#/zh-cn/

### 通过Scoop安装

```
scoop bucket add main
scoop install main/xmake
```

### 手动安装（Windows解压包）

- https://github.com/xmake-io/xmake/releases

- 进入这个链接，找到xmake-v2.9.8.win64.zip，然后下载，解压到你想要的位置
- 记得在系统环境设置PATH

### 手动安装（powershell）

```
Invoke-Expression (Invoke-Webrequest 'https://xmake.io/psget.text' -UseBasicParsing).Content
```

### 更多

参考：https://xmake.io/#/zh-cn/guide/installation


## VCPKG 包管理器

这是一个C++用得比较多的包管理器，能用于引入第三方库

### 通过Scoop安装

```
scoop bucket add main
scoop install main/vcpkg
```

### 手动安装 (PowerShell)

```
git clone https://github.com/microsoft/vcpkg
cd vcpkg
./bootstrap-vcpkg.bat
```

### 换镜像源

- 因防火墙的问题导致下载源码存在问题
- 参考 [vcpkg国内镜像源替换](https://blog.csdn.net/weixin_41364246/article/details/140123907)

### 其他

- 如果遇到问题，可以来这里进行参考：https://www.cnblogs.com/linuxAndMcu/p/14696542.html

## MSVC STL

还需要安装Windows 上原生的C++标准库

### VS2022 IDE 社区版

- 请来这下载 https://visualstudio.microsoft.com/vs/community/
- 在安装完以后记得安装C++相关的环境

### MSVC Build Tools

比起直接安装IDE，其实可以考虑直接用MSVC Build Tools，这样就可以少装点东西节省电脑空间

- 来到这个页面 https://visualstudio.microsoft.com/downloads/?q=build+tools
- 滑到最下面，找到Build Tools for Visual Studio 2022
- 点击Download

## 第三方库

### SFML

这是一个比较底层的图形库，集成了很多功能

#### 手动安装

- 来到这个地址：https://www.sfml-dev.org/download/sfml/3.0.0/
- 找到64-bit的Visual C++ 17 (2022)，然后选择Download
- 解压到你喜欢的位置

## 运行项目

- 在工作目录找到`xmake.lua`，修改`msvc_path`和`sfml_path`以确保路径正确
- 执行命令
```
xmake f -m debug    // 这行是切换为debug模式
xmake f -m release  // 这行是切换为release模式
xmake build
xmake run
```
- 正确情况应该会正常运行程序