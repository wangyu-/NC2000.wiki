### 本文简介

用本文的方法你可以把任何wqxfixer的nc2000/nc2600 dump转为模拟器rom.

本文以nc2000a的wqxfixer dump为例，
假设你下载了NC2000A_NOR+NAND.rar，解压得到了2个文件：
* NC2000A_v33.nor
* NC2000A_v32.nand

假设你要把模拟器rom命名为nc2000a，那你需要准备的是`nc2000a.nor` `nc2000a.nand0`、`nc2000a.nand0`

### 准备nand0

你只要从相近的机型拷贝一份就行了。 nc2000a和nc2000c/nc2000tw是通用的。找一个`nc2000.nand0`或`nc2000tw.nand0`拷贝成`nc2000a.nand0`就可以了。

### 准备nand

wqxfixer的`.nand`跟模拟器完全兼容。只要把文件重命名成`nc2000a.nand`就可以了

### 准备nor

wqxfixer的`.nor`文件需要转换一下才能用。 转换方法是：把文件的第一个16kb的前8k和后8k调换一下就可以了。然后把这个文件命名为`nc2000a.nand0`

### 加载新rom

把`nc2000a.nor` `nc2000a.nand0` `nc2000a.nand` 拷贝到一个文件夹比如`newroms`。

第一次运行:
```
nc2000.exe --nc2000 --nor-read 2 newroms/nc2000a
```

注意这个时候你的nc2000a.nor还不是标准格式，所以要加`--nor-read 2`。只需要在模拟器里运行`save_flash`命令保存一下，你的nc2000a.nor就是标准格式了。

只要保存了一次，后面每次运行：
```
nc2000.exe --nc2000 newroms/nc2000a
```

另外，rom需要格式化一次文件系统才能正常。 可以在第一次运行save_flash之前格式化，也可以后面再格式化，没有严格顺序要求。

### 备选方法

#### 自己创建一个.nand0

除了前面说的拷贝相同机型的`.nand0`，`.nand0`也可以自己创建。

这个文件其实只有offset=528(0x210)开始的10个字节是有用的，其他全为FF。nc2000的是`ggv nc2000`, nc2600/nc2010要求的是`ggv nc2010`。找一个16进制编辑器打开任意一个已有的`.nand0`看一下就知道如何自己创建了，一看就懂。

#### 直接生成标准的.nor文件，省去--nor-read 2的步骤

生成nor文件时，你也可以选择直接生成标准格式，这样可以省去`--nor-read 2`的步骤。

方法是：保持wqxfixer的.nor的第一个16kb不变，然后把后面的每一个16kb的前8kb和后8kb颠倒。

#### 用wqxfixer给模拟器刷机

你也可以使用 [红外/串口通信](https://github.com/wangyu-/NC2000/wiki/%E7%BA%A2%E5%A4%96-%E4%B8%B2%E5%8F%A3%E9%80%9A%E4%BF%A1)中的方法给模拟器刷机, 来达到转换rom的效果

步骤：

1. 配置好串口
2. 模拟器打开任意一个已有的nc2000/nc2600 rom
3. 给模拟器刷机
4. 刷机完成后，用`save_flash`命令保存

这样保存后的新rom就完整包含了wqxfixer备份的内容。