```
the 4000~7FFF and 8000~BFFF:
[00:8000]----->nor:0000   (data:60ea 369d)   (the address of 8000~BFFF with BS=0, maps to nc2600.nor's offset 0000)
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


the 4000~5FFF and 6000~7FFF if BANK=0:
[00:4000]----->ram04                         
[00:6000]----->ram04   (it's a double mapping as above)


the 2000~3FFF:
*:2000 ----> ram02  (data: 20e3 2420) if RAMB=0
             ramb   (data: 0000 0200) if RAMB=1


the C000~DFFF:
[*:c000]  if BBS=0 ---->nor:4000
             BBS=1 ---->ram04     double mapping as [00:4000]                
             BBS=2 ---->nor:0000                    [00:8000]
             BBS=3 ---->nor:2000                    [00:a000]
             BBS=4 ---->nor:c000                    [01:4000]       
             BBS=5 ---->nor:e000                    [01:6000]  
             BBS=6 ---->nor:8000                    [01:8000] 
             BBS=7 ---->nor:a000                    [01:a000]      
             BBS=8 ---->nor:14000                   [02:4000]  (data: 60ea 9ac6)      
             BBS=9 ---->nor:16000                   [02:6000] 
             BBS=a ---->nor:10000                   [02:8000]
             BBS=b ---->nor:12000                   [02:a000]     
             BBS=c ---->nor:1c0000                  [03:4000] 
             BBS=d ---->nor:1e0000                  [03:6000]


the E000~FFFF:
[*:e000] -----> nor:6000  (data: 0000 0000 0000 4ce3)  


the 0000~1FFF:
[*:0000]----->I/O Ports:00
[*:0040] if ZB=0   ----->ram00:0040
            ZB=1~3 ----->ram00:0000
            ZB=4   ----->ram00:0200
            ZB=5   ----->ram00:0240
            ZB=6   ----->ram00:0280
            ZB=7   ----->ram00:02C0
[*:0080]----->ram00:0080  

```

```
BS   is bit0~7 of I/O Port 00
BBS  is bit0~3 of I/O Port 0a
RAMB is bit2   of I/O Port 0d
ZB   is bit0-2 of I/O Port 0f
```