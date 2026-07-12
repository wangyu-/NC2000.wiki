## 习惯说法与准确说法

在模拟器语境下，一般习惯性得把真机dump得到的所有东西都称作rom，但是实际上上根据机型不同，文曲星存储分为：
1. nor  (nor flash, 比如`nc1020.nor` `nc2000.nor`)
2. nand (nand flash, 比如`nc2000.nand0` `nc2000.nand`)
3. rom  (掩膜rom， 比如`nc1020.rom`)

nc1020的存储是nor+rom, nc2000的存储是nor+nand.

## 上述文件的格式
所有文件的格式都不是我发明的，他们的内容严格对应存储上的物理顺序。

### nor格式
比如nc2000的nor容量是512kb，那`nc2000.nor`文件中第12345个字节，严格对应nor的地址为12345时的内容。
文曲星soc spcd1016/1024通常会以0x4000=16kb为单位把nor映射进6502的地址空间，但是这跟nor的格式完全没有关系。 nor自己本身有严格的顺序定义，而`nc2000.nor`和`nc1020.nor`就是严格遵循这个顺序

### rom格式
跟nor的情况完全一样。

### nand的格式
nand的格式本质上也是一样。唯一区别是模拟器把nand的dump拆成了`.nand0`和`.nand`。 

wqx的nand为每页512+16=528个字节，其中16个字节为校验区。其中0~32kb(如果算上校验区为33792byte)为本项目的`.nand0`,其余为`.nand`

这是因为不论是ggv官方模拟器、还是lee的nc3000模拟器、还是Nc2kUtil dump出的rom格式，都是不带nand从0~32kb这一段的。所以为了保持一定兼容性，本项目把nand0单独拿了出来。
实际上模拟器读取的时候，就是把nand0和nand连接起来，然后作为一个整体来处理。

nand0+nand中的第12345个字节，严格对应nand地址为12345时的内容。

## 为什么有些其他项目的rom跟本项目的不一样

不是我想搞成不一样，因为其他不同项目之间的格式也是不通用的。（所以统一用前面说到的物理格式）

### nor格式
ggv官方模拟器的nor的每32kb的前16kb和后16kb是颠倒过来。 因为spcd1016/1024的0x1~0xf页在映射时候是颠倒过来的，ggv为了写程序方便，索性直接把`.nor`的内容给颠倒过来了。这种方式本质上是不尊重物理顺序的。

wqxdoctor的nor格式跟本项目基本一样，但是第一个32kb的前16kb和后16kb是反过来的。 因为文曲星真机的nor 0页映射比较特殊，当年没有datasheet泄漏出来(告诉你物理顺序是什么)，所以第一个32kb被搞反了。

wqx2kutil的dump把nor和nand+软件自己规定的一个header存在同一个文件。（其中的nor部分好像是跟本项目的格式一样的，记不清了）

SAILOR-HB的nc1020修复工具的格式。这个格式并没有dump完整的512kb nor，而是丢弃了其中的用户数据部分。而且作者给nor按每512字节增加了校验码(这个校验码纯粹是修复工具自己用的，而不是硬件上dump出来的)。 跟其他格式差异非常大。

### nand格式

ggv官方模拟器/lee nc3000模拟器/wqxdoctor跟本项目的nand格式是一样的。 不过不带`.nand0`,`.nand0`对应的内容是写死在模拟器里的。

wqx2kutil dump的nand带nand0。 顺序也跟本项目的nand0+nand一样。但是wqx2kutil dump的nand不带每页的16byte校验码，所以跟本项目不通用。 (16个字节虽然是校验码，但是文曲星的固件也会对他们进行读写。 缺了这些16byte，就无法正常模拟) 

### rom格式

本项目的nc1020 rom是12mb的。 因为真机，物理上一共3片存储，每片4mb。一共12mb。

网上能找到的所有nc1020 rom格式都是24MB，这是从ggv官方nc1020模拟器里提取的。 而NC1020的rom在物理上只有12MB。 之所以GGV的是24MB的格式，是因为写模拟器人偷懒，没有搞清楚rom间的映射关系，索性把所有spdc1016 rom地址空间的内容都保存到了文件。这24mb中有大量重复内容，还有没用的垃圾内容。




## 格式转换

其中来自真机rom的dump有转换价值。 ggv模拟器的rom没有转换价值，因为官方模拟器rom有hack，跟真机不一样，在真机(包括模拟真机的模拟器)上反而运行不了。

### nor格式
前面说的大部分格式，只要按我前面说的，调整一下顺序，就可以转为本项目的格式了。

SAILOR-HB的nc1020修复工具的格式，转换起来比较麻烦，下面是我写的程序:

```
#include <stdio.h>
#include <stdlib.h>
#include <string>
#include <cassert>
using namespace std;
char temp_buff[1024*1024];
char nor_buff[1024*1024];
char output_buff[1024*1024];
string target="36.core";
string output="36.nor";
int output_size=512*1024;
int main(){
	FILE* file = fopen(target.c_str(), "rb");
	if(file==0){
		printf("nor file [%s] not exist!\n",target.c_str());
		exit(-1);
	}
    fseek(file, 0, SEEK_END);
    int fsize = ftell(file);
    fseek(file, 0, SEEK_SET);
    int sz=fread(temp_buff, 1, fsize, file);
    assert(sz%264==0);
    int cnt=0;
    fprintf(stderr,"<<sz=%d>>\n",sz);
    for(int i=0;i<sz;i++){
        if(i%264>=7 && i%264<263){
            nor_buff[cnt++]=temp_buff[i];
        }
        //if(cnt>=32768)break;
    }
    assert(cnt%256==0);
    fprintf(stderr,"<<cnt=%d>>\n",cnt);
    memset(output_buff,0xff,output_size);
    memcpy(output_buff,nor_buff,32*1024);
    for(int i=1;i<=3;i++){
        int off_in=32*1024*i;
        int off_out=32*1024*i;
        memcpy(output_buff+off_out, nor_buff+off_in+16*1024,16*1024);
        memcpy(output_buff+off_out+16*1024, nor_buff+off_in,16*1024);
    }
    memcpy(output_buff+0xf*32*1024, nor_buff+4*32*1024,16*1024);
	FILE* file2 = fopen(output.c_str(), "wb");
    fwrite(output_buff,1,output_size,file2);
    fclose(file2);
    return 0;
}
```
(本质上是把36.core和36.nor一点点拼接到对应位置。 此外在模拟器櫖一需要格式化一次，来重做缺失的用户区数据)

### nand格式

大部分不用转换，直接用。区别只是有没有`.nand0`。

wqx2kutil的nand难以转换，因为每512byte缺了16byte的校验区。我不知道怎么从512字节的数据恢复出缺失的16byte，也不知道是否可行。

### rom格式

你能找到的唯一的格式不一样的rom是nc1020的24mb rom。 是模拟器专用rom，没有转换价值。