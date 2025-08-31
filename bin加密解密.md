### 解密

如果你下载的bin是加密格式的(大部分bin都是如此)，可以用这个工具解密：[NC加解密2.0](https://github.com/user-attachments/files/21984442/NC.2.0.exe.zip)(MacOS和Linux可以用wine）

在UI上选择：
```
解密-->解密*.bin文件
```
然后选择需要解密的bin文件，即可生成解密后的`.tmp`的文件。

但是注意这个文件还不能直接传到wqx上，

要手动去掉前48个字节，后缀名改回bin，再传到wqx。


### 加密

此工具也可以加密，按UI自己摸索一下。

### 其他方法

还有两个工具可以实现加密解密：

https://github.com/banxian/GGVPacker

https://github.com/fwindpeak/wqx_bin_encrypt

但是据我测试都不太稳，容易遇到解密不了的情况；其中wqx_bin_encrypt貌似还有解密结果不对的情况
