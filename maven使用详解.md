### maven 基础概念扫盲

1.[百度百科]([git与github使用](https://github.com/Zonawzq11/document/wiki/git%E4%B8%8Egithub%E7%9A%84%E4%BD%BF%E7%94%A8))

### maven pom 文件的基本标签解释：

1.pom 头文件的三个标签
---
        <!--组ID,定位该工程的分类-->
        <groupId>com.companyname.yourprojectname</groupId> 

        <!--artifactId  标记是的工程名称-->
        <artifactId>your project name</artifactId>
        
        <!--定义该this project version-->
        <version>1.0.0</version>

       
---
  三个属性一起定位-> 定位工程jar 的位置

2.<parent></parent> 标签
    
标记父工程的  (组ID,版本，名称)

使用：

---
      <parent>
              <groupId>com.companyname.yourprojectname</groupId>
              <artifactId>parent-project-name</artifactId>
              <version>1.0.0-SNAPSHOT</version>
      </parent>
             
---

3.一个重要的标签组
---
<dependencyManagement>
      <dependencies>
        <dependency>
             <groupId>com.companyname.yourprojectname</groupId>
              <artifactId>you-need-jar-name</artifactId>
              <version>1.0.0-SNAPSHOT</version> 
        </dependency>
         <dependency>
             <groupId>com.companyname.yourprojectname</groupId>
              <artifactId>you-need-jar-name</artifactId>
              <version>1.0.0-SNAPSHOT</version> 
        </dependency>
        .....
      </dependencies>
  </dependencyManagement>
---

解释： 这是一个标签组需要配套使用 <dependency></dependency>  标记你引用的第三方jar,当然也可是你公司的jar 版本库中的jar  
注意： <dependency></denpendency> 中除了以上基础标签 还可以有 ：
1）
---
 <exclusions>
    <exclusion
              <groupId>com.companyname.yourprojectname</groupId>
              <artifactId>you-need-jar-name</artifactId>
              <version>1.0.0-SNAPSHOT</version> 
    <exclusion>
 </exclusions> 
---
作用：假如你项目需要 log4j.jar  引入的jar 中也使用了 log4j.jar  但是二者的log4j.jar 的版本是冲突的这样你maven 就会报版本冲突
这样这个标签就是让你引入的jar 中忽略 你工程中jar 的版本。

2） 其他标签后续补充中

4.<build></build> 标签组
有三种用法：
1）基本元素

2）resources 配置

3） plugins配置

详解后续补充

### maven 高级应用解释（之后详细补充）

1.继承

顶级父工程：集中管理 jar 版本 ，当然 也可以在自己的工程中定义需要jar 版本


2.聚合

聚合工程：用于完成 微服务的定义，一块任务的开发。


3.依赖

原则：不能形成闭环


















    


