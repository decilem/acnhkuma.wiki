NHSE的功能太强大了，一句话两句话说不清楚，主要是还是靠自己研究。

另外NHSE的官方的github的[wiki](https://github.com/kwsch/NHSE/wiki/Features)也有很多说明，应该是写的很清楚了。

JKSV的存档直接拖到NHSE就可以打开了，打开以后可以在包包里调东西，也可以打开field editor编辑地皮，编辑地皮的时候就在搜索框里直接输入物品名称，东西就出来了，有些东西会有count，count是从0开始计数的，比如你想调一组星星碎片，count就得调成9才行，如果你调成了10，属于invalid value就会被默认重置成0，也就是一个不是一组了。

另外有个重要的参数叫`flag0`，flag=0的话东西是展示状态，调成20才是扔在地上的样子。