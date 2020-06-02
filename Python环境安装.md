## 检查系统 Python 版本是否为 3.7.3

终端输入:
> python3

**如果返回类似以下信息，即为已经安装了python 3.7.3，不需重复安装**
```
Python 3.7.3
[Clang 10.0.1 (clang-1001.0.46.3)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
```
---

## 安装Python 3.7.3

[官方Python3.7.3下载地址](https://www.python.org/ftp/python/3.7.3/python-3.7.3-macosx10.9.pkg)

[微云Python3.7.3下载地址](https://share.weiyun.com/5uONAKi)

**下载安装即可**

## 检查xcode-select安装

终端输入:
> xcode-select -p

**如果返回类似以下信息，即为已经完成xcode-select设置**
```
/Applications/Xcode.app/Contents/Developer
```

否则：

终端执行:
> sudo xcode-select -s /Applications/Xcode.app/Contents/Developer

