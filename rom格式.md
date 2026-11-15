# 习惯说法与准确说法

在模拟器语境下，一般习惯性得把真机dump得到的所有东西都称作rom。实际上根据机型不同，文曲星存储分为：
1. nor  (nor flash, 比如`nc1020.nor` `nc2000.nor`)
2. nand (nand flash, 比如`nc2000.nand0` `nc2000.nand`)
3. rom  (掩膜rom， 比如`nc1020.rom`)

nc1020的所有存储是`nc1020.nor`+`nc1020.rom`, nc2000的所有存储是`nc2000.nor`+`nc2000.nand0`+`nc2000.nand`.

# 本项目rom文件的格式

所有文件的格式对应存储的物理顺序。

## nor格式
nor自己本身有物理上的顺序（由地址线的输入决定），而`nc2000.nor`和`nc1020.nor`就是遵循这个顺序。

比如nc2000的nor容量是512kb，那`nc2000.nor`文件中第N个字节，严格对应nor的地址为N时的内容。

## rom格式
跟nor的情况类似。 `nc1020.rom`遵循物理顺序。

本项目的nc1020 rom是12MB的。因为真机一共3片物理ROM，每片4MB，一共12MB。

`nc1020.rom`中的第N个字节严格对应第⌊N/4MB⌋片ROM上的第(N mod 4MB)个字节。

## nand格式
nand的格式本质上也是一样。唯一区别是本项目把nand的dump分成了`.nand0`和`.nand`。 

wqx的nand为每页512+16=528个字节，其中16个字节为校验区；然后多个页构成整个nand。 整个nand的0～33792byte(如果只算每页的512byte数据则为0～32kb)为本项目的`.nand0`,其余部分为`.nand`。

这是因为不论是ggv官方模拟器、还是wqxfixer(立天wqx修复器)的nand格式，都是不带nand从0～32kb这一段的（因为里面除了几个字节的机型标志，没有数据）。所以为了保持一定兼容性，本项目把0～32kb单独拿了出来，作为`.nand0`。 实际上模拟器读取的时候，就是把nand0和nand连接起来，然后作为一个整体来处理。

nand0+nand中的第N个字节，严格对应nand地址为N(每页的16byte校验区计算在内)时的内容。

# 为什么有些其他项目的rom格式不一样

因为本来格式就缺乏一个统一标准。 (本项目一律使用物理顺序，这样最自然；同时本项目的所有nor和nand是和ggv官方模拟器格式一致的)

## nor格式
ggv官方nc2000/nc2600模拟器的nor格式的跟本项目是一样的，是物理顺序。

wqxfixer的nor格式的第一个32kb跟本项目一样，但是后面每个32kb的前16kb和后16kb相对于物理顺序是颠倒过来的。因为spcd1016/1024的0x1~0xf页在映射时候是颠倒过来的，作者把映射的顺序规定为dump顺序。（不足512kb的部分用ff补齐）

NC2kUtil的dump为单独一个文件,内容为`软件自定义header`+`nor`+`nand`连接在一起。其中的nor部分，如果单独提取出来，每32kb的前16kb和后16kb相对于物理顺序是颠倒过来的。本项目通过`--nor-read 2` `--nor-write 2`可以兼容这种顺序（需要把nor部分提取出来，成为单独的文件）。

SAILOR-HB的nc1020修复工具的格式。这个格式可能是单一的`.CORE`，也可能是`xx_bios.CORE`和`xx.CORE`（格式带自解释的header，所以可以合并）。dump的是nor的开头和结尾，跳过了中间的几页用户数据部分。另外，作者给nor按每512字节增加了校验码(这个校验码纯粹是修复工具自己用的，而不是硬件上dump出来的)。 跟其他格式差异非常大，难以用简单几句话解释清楚，具体格式可以参考后面我会说到的转换程序。

xuhonghai的wqxdoctor，跟wqxfixer不是同一个软件。格式我不确定。

ggv官方nc1020模拟器的nor是1024kb，然而真机只有512kb。是因为GGV nc1020模拟器是在GGV nc1020tw模拟器基础上开发而来，GGV写模拟器人偷懒，沿用了旧代码没有改过来。 

## nand格式

ggv官方模拟器跟本项目的nand格式是一样的，不过不带`.nand0`。`.nand0`对应的内容是写死在模拟器里的。

wqxfixer(立天wqx修复器)的nand格式，跟本项目的`.nand`格式是一样的，不带nand0部分。

wqx2kutil dump的nand带nand0。 顺序也跟本项目的nand0+nand一样。但是wqx2kutil dump的nand不带每页的16byte校验区，所以跟本项目不通用。 (16个字节虽然是校验区，但是文曲星的系统也会对他们进行读写。 缺了这些16byte，就无法正常模拟) 

## rom格式

网上能找到的几乎所有nc1020 rom格式都是24MB，这是从ggv官方nc1020模拟器里提取的模拟器rom。而NC1020的rom在物理上只有12MB。 之所以GGV的是24MB的格式，是因为GGV写模拟器人偷懒，没有搞清楚rom间的映射关系，索性把所有spdc1016 rom地址空间的内容都保存到了文件。这24MB中有重复的内容，还有没用的垃圾内容。

因为官方nc1020模拟器的rom格式非常不科学，所以本项目不与其兼容。而是跟nor和nand一样采用物理顺序/格式。

# 格式转换

其中来自真机dump的rom(nor/nand/rom)有转换价值。 ggv模拟器的rom没有转换价值，因为官方模拟器rom有hack，跟真机不一样，在真机(包括模拟真机的模拟器)上反而运行不正常。

## nor格式
大部分nor格式，只要按我前面说的区别，调整一下顺序，就可以转为本项目的格式了。比如wqxfixer格式，参考:[这里](https://github.com/wangyu-/NC2000/wiki/wqxfixer%E5%A4%87%E4%BB%BD%E8%BD%AC%E4%B8%BA%E6%A8%A1%E6%8B%9F%E5%99%A8rom)

SAILOR-HB的nc1020修复工具的格式，转换起来比较麻烦，可以参考我写的[转换程序](https://github.com/wangyu-/NC2000/wiki/nc1020%E4%BF%AE%E5%A4%8D%E5%B7%A5%E5%85%B7nor%E6%A0%BC%E5%BC%8F%E8%BD%AC%E6%8D%A2) 

## nand格式

大部分不用转换，区别只是有没有`.nand0`。 用本项目的`.nand0`+其它项目的`.nand`，只要型号正确，可以直接用。参考:[这里](https://github.com/wangyu-/NC2000/wiki/wqxfixer%E5%A4%87%E4%BB%BD%E8%BD%AC%E4%B8%BA%E6%A8%A1%E6%8B%9F%E5%99%A8rom)

wqx2kutil的nand难以转换，因为每512byte缺了16byte的校验区。我不知道怎么从512字节的数据恢复出缺失的16byte，也不知道是否可行。

## rom格式

网上能找到的唯一的格式不一样的rom是nc1020的24MB rom。 是模拟器专用rom，没有转换价值。