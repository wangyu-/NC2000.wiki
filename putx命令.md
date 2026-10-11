文曲星上面有一些文件比较特殊，电脑上的格式跟文曲星不一样。 

putx命令是专门针对这类文件的命令。putx名字来取自"put eXtend"，作用是先做某些预处理再下载到文曲星。

### bin文件

在网上能找到的wqx bin文件通常是是加密的, 上传到文曲星前需要解密。 这里不多介绍，详情见[bin加密解密](https://github.com/wangyu-/NC2000/wiki/bin%E5%8A%A0%E5%AF%86%E8%A7%A3%E5%AF%86)

遇到加密的bin,就要用下面命令下载到文曲星。
```
putx aaa.bin bbb.bin
```

### txt文件

在电脑上用的txt文件是plain txt格式。然而文曲星上的txt通常带一个特殊的文件头。 如果你把plain txt下载到wqx，你会发现系统自带的文书浏览无法打开它(或者打开是乱码)，但是某些第三方软件（比如EWayEditor.lav Reader_2_27.lav）可以正常打开。

如果你想让txt文件能被系统自带的文书浏览打开，就用下面命令下载到文曲星。
```
putx 1.txt 2.txt
```

### 注意
putx命令不检查原始文件格式。 

不要对已经解密的bin用putx，也不要对已经带文件头的txt用putx。即使你这么用，命令也会成功，但是文件内容会是错的。