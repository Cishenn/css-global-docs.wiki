### 下载忒慢, 项目构件不成功, 一般解决方案:
File->Settings>Maven
![Maven](https://images.gitee.com/uploads/images/2020/0623/103716_7607ce26_6578566.png "屏幕截图.png")

- 注意两个override 要点上
- 注意settings.xml 的路径找到后, 用记事本打开, 添加以下镜像配置代码:

```
<settings>

  <mirrors>
    <mirror>
      <id>aliyunmaven</id>
      <url>https://maven.aliyun.com/repository/public</url>
      <name>阿里云公共仓库</name>
      <mirrorOf>*</mirrorOf>
    </mirror>
  </mirrors>

  <profiles>
    <!-- profiles for this project, such as corp internal repositories -->
  </profiles>

</settings>
```