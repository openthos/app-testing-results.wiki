    从2016年8月22日来到这里，工作了不到两个周的时间。具体学习了如下几个方面的工作：
一、在docker下进行系统编译。
    ssh lh@192.168.0.180
    docker start -ai ***
    进入多分支目录下
    repo sync
    source build/envsetup.sh
    lunch
    make -j** iso_img
    主要参考的学习资料：
    https://github.com/openthos/openthos/wiki/Building-the-System%28lollipop-x86%29
    https://github.com/openthos/openthos/blob/master/%E5%A6%82%E4%BD%95%E5%9C%A8%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%B8%8A%E8%8E%B7%E5%8F%96%E4%BB%A3%E7%A0%81%E5%92%8C%E7%BC%96%E8%AF%91%E4%BB%A3%E7%A0%81.md                  
二、制作U盘启动盘
    先将映像文件拷到本地:sudo scp lh@192.168.0.180://home/lh/......(源路径) .(直接拷到当前目录下)
    查看U盘的设备节点：ls /dev/sd(Tab键)
    sudo dd if=android_x86.iso of=/dev/sd*
    系统安装到硬盘，或者U盘启动。
    主要参考的学习资料：
    https://github.com/openthos/app-testing-results
三、安装第三方应用
    git clone git://192.168.0.185/openthos-apps 至本地
    adb connect 测试机IP
    执行脚本文件
四、搭建自动化测试环境
    https://github.com/openthos/testing-analysis/tree/master/Auto-test
   
    个人对于openthos了解的暂时不够全面，由于本人刚刚毕业，缺乏一定的测试经验，在
没有比较完善的需求规格说明和测试用例的情况下，测试工作仍然存在一些问题，比如说测试
覆盖不够完整等问题。所以在今后的工作中，希望能够更多地向同事学习，不断提高自己。