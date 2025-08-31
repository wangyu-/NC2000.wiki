## 方法1 wqx_bin_encrypt (需要python)

### 解密
clone(或下载)这个repo：
```
git clone https://github.com/fwindpeak/wqx_bin_encrypt
cd wqx_bin_encrypt
```

比如你要解密`example.bin`运行：
```
python tbin.py example.bin
mv example.bin.out example_d.bin
```

生成`example_d.bin`可以直接用模拟器的put功能传到文曲星


## 方法2 nc加密解密.exe （需要windows系统或wine)

### 解密

如果你下载的bin是加密格式的(大部分bin都是如此)，可以用这个工具解密：[NC加解密2.0](https://github.com/user-attachments/files/21984442/NC.2.0.exe.zip)(MacOS和Linux可以用wine）

```
解密-->解密*.bin文件
```

解密后会生成.tmp文件，但是注意这个文件还不能直接传到wqx上，

要手动去掉前48个字节，后缀名改为bin，再传到wqx。


### 加密

此工具也可以加密，按UI自己摸索一下。


