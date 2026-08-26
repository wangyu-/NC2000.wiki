```
[00:4000]----->ram04       (`[00:4000]` means the memory with bank=0, addr=0x4000
[00:8000]----->file:0000   (data:60ea 369d)  (`file:0000` means the offset in nor's dump file is 0x0000)

[01:4000]----->file:c000
[01:8000]----->file:8000
[02:4000]----->file:14000
[02:8000]----->file:10000
[03:4000]----->file:1c000
[03:8000]----->file:18000
...
[08:4000]----->file:44000
[09:4000]----->file:4c000

0a:4000----->file 54000  (data: 1f29 0000)

*:2000 ----> ram02  (data: 20e3 2420) if ramb=0
             ramb   (data: 0000 0200) if ramb=1

[*:c000]   if  bbs=1 ---->ram04         
             bbs=0 ---->file:4000
             bbs=2 ---->file:0000  same as [00:8000]
             bbs=3 ---->file:2000          [00:a000]
             bbs=4 ---->file:c000          [01:4000]       
             bbs=5 ---->file:e000          [01:6000]  
             bbs=6 ---->file:8000          [01:8000] 
             bbs=7 ---->file:a000          [01:a000]      
             bbs=8 ---->file:14000         [02:4000]  (data: 60ea 9ac6)      
             bbs=9 ---->file:16000         [02:6000] 
             bbs=a ---->file:10000         [02:8000]
             bbs=b ---->file:12000         [02:a000]     
             bbs=c ---->file:1c0000        [03:4000] 
             bbs=d ---->file:1e0000        [03:6000]
[*:e000] -----> file:6000  (data: 0000 0000 0000 4ce3)
```