###  针对网上的idea 给出快捷键太多一时间找不到自己想要的问题，特此列出工作中的常用快捷键

#### 1）快速查找类   ctrl + shirt + N  

---

#### 2）全局查找 ctrl + shirt + f  (快捷键不起作用的话，看一下是否与输入法的快捷键冲突，删除输入法的快捷键即可恢复)


sougou 输入法冲突的解决方案：

选中如下图文件->鼠标右键单击——>选中属性设置->高级->系统功能快捷键-> 把ctrl + shirt + f 快捷键取消 =》 恭喜 idea 的全局搜索能能用了

![sougou](https://github.com/Zonawzq11/picture/blob/master/sougou.png)

属性文件如下：

![sougoushuxing ](https://github.com/Zonawzq11/picture/blob/master/sougou%E5%B1%AC%E6%80%A7.png)

---


####  3） 代码大小写转换   ctrl + shirt + u

####  4）格式化代码： Ctrl + Alt + L （整理代码格式）

####   5）返回上一次操作位置 ctrl + alt  + 左右建

###   6） 选中方法或变量  ctrl + alt + b   跳转实现方法处或者变量处

###   7）选中方法  查看当前方法在哪使用了  ctrl + alt + f7
  
         选中方法  查看当前方法树，当前方法调用的下级方法  Ctrl+Alt+H

###   8) 查看当前类的继承树  Ctrl + h  

###   9) 查看当前类中方法列表  alt + 7 或点击 左侧边栏的 structure  

####  10) 生成构造方法，get,set 方法，equals() and hashCode() ,toString() 等等方法的快捷键 alt + insert 键

####  11） 查看依赖树->  pom （右键）->diagram
   或者  maven 管理->(点击工程右键)  show  Dependencies