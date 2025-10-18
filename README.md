# -Ww
接着上次编译内核后的使用
1.可以选择放在 主机windows，虚拟机ubuntu，然后虚拟机开kvm，kvm放内核，但由于我在这上面发现问题多，所以转向第二个方法

2.直接在ubuntu下面安装

这个是结果（原来ubunt后面带有genic
cjz@cjz-VMware-Virtual-Platform:~/桌面$ uname -r
6.14.0


这下面是遇到的问题
[    2.349659] Kernel Offset: 0x1600000 from 0xffffffff81000000 (relocation ran)
[    2.353165] ---[ end Kernel panic - not syncing: No working init found.  Try-

[    2.013808] Kernel Offset: 0x32200000 from 0xffffffff81000000 (relocation ra)
[    2.018256] ---[ end Kernel panic - not syncing: VFS: Unable to mount root f-

