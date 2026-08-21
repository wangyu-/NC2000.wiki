文曲星常见的bin是加密的，需要先解密才能传到文曲星上用。

用16进制编辑器打开bin，如果开头是`AE EE EA 00 20 00 20 4C`一样的格式，那一定是**未**加密的，否则大概率是加密的。

# 用模拟器内置的解密功能

`20260817`及以后的版本支持此功能。

## 解密并下载到wqx
在模拟器内置命令行使用
```
putx gmud.bin aaa.bin
```
这样就会把本地的gmud.bin先解密, 再下载为文曲星当前目录的aaa.bin。

（`put`命令是原封不动下载，`putx`是专门针对加密的bin的“先解密再下载”。`putx`只能对bin使用。）

## 仅解密不下载
如果你只想解密，不想下载到wqx，那就用：
```
nc2000.exe --bindec gmud.bin gmud_dec.bin
```
`gmud_dec.bin`即是解密好的文件。

## 注意事项
这个解密功能是从ftplink移植过来的。理论上应该可以解密所有bin，但是我没有拿所有bin逐一测试过。万一遇到解密不正确的，请用'NC加解密2.0'。

代码不检查输入的正确性。 如果你把已经解密的bin传进来，再解密，仍然会显示成功，但是内容是错的。 所以必须确定文件是加密格式的bin再用。

模拟器不自带加密功能，加密请用'NC加解密2.0'。

# 用'NC加解密2.0'

### 解密

如果你下载的bin是加密格式的(大部分bin都是如此)，可以用这个工具解密：[NC加解密2.0](https://github.com/user-attachments/files/21984442/NC.2.0.exe.zip)(MacOS和Linux可以用wine）

在UI上选择：
```
解密-->解密*.bin文件
```
然后选择需要解密的bin文件，即可生成解密后的`.tmp`的文件。

但是注意这个文件还不能直接传到wqx上，

要手动去掉前48个字节，后缀名改回bin，再传到wqx。

##### 去掉前48字节的命令

Linux/Macos或者Windows WSL/Cygwin/Msys上可以用:
```
dd if=input.tmp of=output.bin bs=1 skip=48
```


### 加密

此工具也可以加密，按UI自己摸索一下。

# 其他工具

另外还有一些其他的加密解密工具，不过经我尝试都有一些问题。 

我尝试过的其他加密解密工具：

https://github.com/banxian/GGVPacker  （有一部分bin解密不了）

https://github.com/fwindpeak/wqx_bin_encrypt (具体问题记不清了，好像是解密大的bin内容不正确）

