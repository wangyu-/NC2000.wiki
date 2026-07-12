SAILOR-HB的nc1020修复工具的nor格式，转换到本项目格式比较麻烦，下面是我写的程序。



```
原始文件：
e34b87bb7e997e1122309e4ba2af4b3d  NC1020_BIOS.CORE        (33792字节)
af65501d11fdce51815d5fcfdf97dc54  4.3内核.CORE            (118272字节)
```

43.core是把`NC1020_BIOS.CORE`+`4.3内核.CORE`合并到一起的文件：
```
合并后：
bef8baa92c1853c3658e78a8ce903ba4  43.core          (大小为152064)
```

程序确定可以用在这个43.core上, 但是不一定可以运行在其他输入上。 (比如网上有一个`NC1020_官方V3.6内核BIOS+系统.core`大小同样为152064，但是第一个32kb的前16kb和后16kb跟`43.core`是反过来的。 需要调整程序）

```
#include <stdio.h>
#include <stdlib.h>
#include <string>
#include <cassert>
using namespace std;
char temp_buff[1024*1024];
char nor_buff[1024*1024];
char output_buff[1024*1024];
string target="43.core";
string output="43.nor";
int output_size=512*1024;
int main(int argc, char * argv[]){
    assert(argc==3);
    target=argv[1];
    output=argv[2];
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
    memcpy(output_buff+16*1024,nor_buff,16*1024);
    memcpy(output_buff,nor_buff+16*1024,16*1024);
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

```
生成的文件：
1bbc6ca48c2ea160028e7939667e5f6a  43.nor    (524288字节)
```
(本质上是把`NC1020_BIOS.CORE`和`4.3内核.CORE`一点点拼接到对应位置。 此外在模拟器需要格式化一次，来重做缺失的用户区数据)