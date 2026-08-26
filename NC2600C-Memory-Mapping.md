```
the 4000~7FFF and 8000~BFFF:
[00:8000]----->nor:0000   (data:60ea 369d)   (the address of 8000~BFFF with bank=0, maps to nc2600.nor's offset 0000)
[01:4000]----->nor:c000
[01:8000]----->nor:8000
[02:4000]----->nor:14000
[02:8000]----->nor:10000
[03:4000]----->nor:1c000
[03:8000]----->nor:18000
...
[08:4000]----->nor:44000
...
[09:4000]----->nor:4c000
...
[0a:4000]----->nor:54000  (data: 1f29 0000)

[80:4000]---->ext_ram:4000
[80:8000]---->ext_ram:0000

the 2000~3FFF:
*:2000 ----> ram02  (data: 20e3 2420) if RAMB=0
             ramb   (data: 0000 0200) if RAMB=1


the C000~DFFF:
[*:c000]  if bbs=0 ---->nor:4000
             bbs=1 ---->ram04     double mapping as [00:4000]                
             bbs=2 ---->nor:0000                    [00:8000]
             bbs=3 ---->nor:2000                    [00:a000]
             bbs=4 ---->nor:c000                    [01:4000]       
             bbs=5 ---->nor:e000                    [01:6000]  
             bbs=6 ---->nor:8000                    [01:8000] 
             bbs=7 ---->nor:a000                    [01:a000]      
             bbs=8 ---->nor:14000                   [02:4000]  (data: 60ea 9ac6)      
             bbs=9 ---->nor:16000                   [02:6000] 
             bbs=a ---->nor:10000                   [02:8000]
             bbs=b ---->nor:12000                   [02:a000]     
             bbs=c ---->nor:1c0000                  [03:4000] 
             bbs=d ---->nor:1e0000                  [03:6000]


the E000~FFFF:
[*:e000] -----> nor:6000  (data: 0000 0000 0000 4ce3)  


the 0000~1FFF:
[*:0000]----->I/O Ports
[*:0040]----->ram00:0040    (by default, but can be changed by the ZB register)
[*:0080]----->ram00:0080  


the 4000~5FFF and 6000~7FFF with bank=0:
[00:4000]----->ram04                         
[00:6000]----->ram04   (it's a double mapping as above)


```