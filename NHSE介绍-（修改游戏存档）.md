NHSE的功能太强大了，一句话两句话说不清楚，主要是还是靠自己研究。

另外NHSE的官方的github的[wiki](https://github.com/kwsch/NHSE/wiki/Features)也有很多说明，应该是写的很清楚了。

JKSV的存档直接拖到NHSE就可以打开了，打开以后可以在包包里调东西，也可以打开field editor编辑地皮，编辑地皮的时候就在搜索框里直接输入物品名称，东西就出来了，有些东西会有count，count是从0开始计数的，比如你想调一组星星碎片，count就得调成9才行，如果你调成了10，属于invalid value就会被默认重置成0，也就是一个不是一组了。

另外有个重要的参数叫`flag0`，flag=0的话东西是展示状态，调成20才是扔在地上的样子。

## 修改小动物搬家
**最新版的NHSE有了直接修改小动物的功能，只需要把小动物名称复制在剪贴板里，点一下新加的那个“Replace Villager”按钮，即可一键切换，不需要再导入。**


[这里](https://gbatemp.net/threads/tutorial-on-how-to-use-the-nhse-house-editor-for-perfect-villager-injection.563202/)有关于小动物搬家的方法，同时也有全部小动物的dump文件

当然操作起来也很简单：
1. 打开NHSE，点击villager tab，点load villager

![导入小动物](https://github.com/decilem/acnhkuma/raw/main/pic/load.png)

2. 从打开的窗口选择想导入的小动物名字文件，例:judy.nhv,弹窗点确定

3. 点edit house，然后点load，一样选择小动物名字文件，例如：judy.nhvh, 保存即可

![导入小动物房子](https://github.com/decilem/acnhkuma/raw/main/pic/loadhouse.png)

4. 然后记得点一下moving out那个box，这样小动物就进入搬家状态了

