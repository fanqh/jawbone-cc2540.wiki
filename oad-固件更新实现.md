# OAD 固件更新理念


## 1.target设备中有三块Imange， BIM和Bootload相当，但又不是，只是用来判断，和存储，  ImageA，ImageB
##   target可以运行targetA，也可以运行TargetB，，但是每次切换必须通过BIM
## 2. 设备启动过程，当设备上电时，BIM首先检查ImageB是否有效，如果有效就会执行Image,否则执行ImageA,如果无效则会进入PM3，低功耗模式。（当然ImageA和ImageB的检测优先级是可以设置的，具体的设置方法还没验证）
## 3.  当target正在运行ImageA时，可以接受OAD发送过来的数据包来跟新ImageB，当数据更新完成，大概15S之后（大概是在做Image效验），如果效验通过，设备会自动进入ImageB运行。反之，当ImageB正在运行时，可以更新ImageA，但是自己不能更新自己。
## 4. 如果设备flash不够用，可已只让ImageA运行OAD的profile，ImageB运行OAD的profile和APP，如果设备需要更新，A.如果设备在imageA运行，直接更新imageB就可以了，B.如果设备运行在imageB， 就要先更新ImageA,等ImageA运行起来，在更新ImageB即可。
## 5. 当然也许我们会感觉这样反复更新设备太繁琐，也可已每次升级，都是通过ImageA来更新ImageB，而不需要跟新ImageA，因为ImageA中没有应用程序，只是用来upgrade用，这时我们可以这么做:
## 当设备运行在imageB时，我们需要更新固件，我们可以通过centre设备，发送一条指令，让imageB CRC失效，然后重启设备，设备就会进入ImageA运行，就可以更新imageB了。

## 最后一条还没验证




