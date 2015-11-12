看了两天的文档（英文比较差，还在努力学习中），终于对OAD的工作原理有所了解，但是里面的链接文件还是有点疑惑。

# OAD 的理解
1. 所谓的OAD就是over air download 的缩写。完成整个工作需要两个设备，OAD target device（需要被升级的设备），
OAD mange Device (用于发送升级文件的设备)。 [参考文档](http://processors.wiki.ti.com/images/8/82/OAD_for_CC254x.pdf)
2. OAD target中的镜像，，ImageA，ImangeB，BIM（boot image manager）,当设备上电执行BIM，，然后判断ImageB是否有效，如果有效执行，否则判断ImageA,如果无效则进入PM3低功耗模式。
3. BIM用于接受中断向量，判断ImageA和ImangeB是否有效，BIM有单独的工程产生。
4. ImageA ImageB,两个镜像的内存地址，有链接决定，cc254x_f256_imgA.xcl， ImageA和ImageB可以相互更新。

## # 整个系统构成。
1. OAD manage Device，，，将OADManager烧录，然后用串口工具，把需要升级的Bin文件烧录进设备中。应用文件的BIN由IAR生成，设置参考上面的链接。
2. OAD target，先把BIM烧入，然后把ImgeA和ImageB烧入，具体的设置需要参考TI的文档。