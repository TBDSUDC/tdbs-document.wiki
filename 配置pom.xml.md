### 配置项目的pom.xml文件

开发的过程中经常会发现版本冲突或者不兼容的情况出现，虽然TBDS兼容开源的组件，但是一线的实践经验告诉我们用TBDS对应的版本进行导入，会让你的开发更加顺畅。

tbds的包是放在公网：https://tbdsrepo.cloud.tencent.com/repository/tbds/   所以pom文件需要引入此库。（注：当前有部分jar包可能在maven公网库中不存在，如有发现，请发邮件到danielmou@tencent.com，到时候我们会进行jar包补全。）

![1563347227594](https://github.com/TBDSUDC/tdbs-document/blob/master/typora-user-images/1563347227594.png)

```xml
<repositories>
    <!--Tencent online maven repository-->
    <repository>
        <id>tencent-tsdb</id>
        <url>https://tbdsrepo.cloud.tencent.com/repository/tbds/</url>
    </repository>

    <repository>
        <id>central</id>
        <url>http://repo1.maven.org/maven2</url>
    </repository>

</repositories>
```
完成以后就可以引入对应版本，比如：

```
        <!-- dependencies for HADOOP APP -->
        <dependency>
            <groupId>org.apache.hadoop</groupId>
            <artifactId>hadoop-common</artifactId>
            <version>2.7.2-TBDS-4.0.3.3</version>
        </dependency>
        <dependency>
            <groupId>org.apache.hadoop</groupId>
            <artifactId>hadoop-hdfs</artifactId>
            <version>2.7.2-TBDS-4.0.3.3</version>
        </dependency>
```