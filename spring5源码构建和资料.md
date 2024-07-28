# 改配置
我的工程里面这些都已经配好了, 不需要动了

gradle.properties配置文件调整后如下：
```
# 避免影响其他项目
version=5.2.6.RELEASE.CUSTOM
## Gradle编译时，会下载很多东西，占用内存较大，建议适当调大点
org.gradle.jvmargs=-Xmx2048M
## 开启Gradle的缓存
org.gradle.caching=true
## 开启Gradle并行编译
org.gradle.parallel=true
## 开启Gradle守护进程模式
org.gradle.daemon=true
```
在settings.gradle配置文件中的repositories配置项，需要再添加阿里云的仓库地址：
```
maven { url "https://maven.aliyun.com/repository/public" }
```
![image](https://github.com/jdxia/spring/assets/23069626/e2335a9f-1d6c-4197-9ffe-7434f5a0651b)
而在build.gradle配置文件中的repositores配置项中，也需要添加阿里云仓库的配置：
```
repositories {
			mavenLocal()
            maven { url "https://maven.aliyun.com/repository/public/" }
            maven { url "https://maven.aliyun.com/repository/central/" }
            maven { url "https://maven.aliyun.com/repository/spring/" }
            maven { url 'https://maven.aliyun.com/repository/google/' }
            maven { url 'https://maven.aliyun.com/repository/jcenter/' }
    
            maven { url 'https://maven.aliyun.com/repository/gradle-plugin/' }
            maven { url "https://maven.aliyun.com/repository/spring-plugin/" }
            maven { url 'https://maven.aliyun.com/repository/grails-core/'}
            maven { url 'https://maven.aliyun.com/repository/apache-snapshots/'}
               
			mavenCentral()
			maven { url "https://repo.spring.io/libs-spring-framework-build" }
			maven { url "https://repo.spring.io/milestone" } // Reactor
			//新增 spring 插件库
			maven { url "https://repo.spring.io/plugins-release" }
		}
```
![image](https://github.com/jdxia/spring/assets/23069626/d877ae37-9ff6-45fe-810b-ee1d4e62a33c)
同时，我们需要注释以下的配置，因为在Gradle构建v5.2.6.RELEASE版本的Spring源码时，相应的jar包可能下载不到了，如果不注释掉的话可能会导致Gradle构建失败，这个坑大家需要注意下：
![image](https://github.com/jdxia/spring/assets/23069626/6ab176b1-1f87-4cd9-8fb9-3b6fc18d7642)

# checkstyle去除
<img width="1126" alt="image" src="https://github.com/user-attachments/assets/e0923024-9d3f-492f-a306-96b7bf9f7505">

<img width="1072" alt="image" src="https://github.com/user-attachments/assets/f8854c32-1e8a-4f9a-bf47-3ddc7598394c">

<img width="1242" alt="image" src="https://github.com/user-attachments/assets/923e7e19-3cc3-493b-b0c6-c2d82eaf7998">


# 编译
记得使用jdk8执行

在工程目录下运行 ./gradlew :spring-oxm:compileTestJava 等待差不多 3 分钟。如果无法科学网上，则会出现网络错误

然后编译, 编译有一定的顺序的
* spring-core
* spring-oxm
* spring-context
* spring-beans
* spring-aspects
* spring-aop
* spring-tx

```
./gradlew :spring-core:compileTestJava
./gradlew :spring-oxm:compileTestJava
./gradlew :spring-context:compileTestJava
./gradlew :spring-beans:compileTestJava
./gradlew :spring-aspects:compileTestJava
./gradlew :spring-aop:compileTestJava
./gradlew :spring-tx:compileTestJava

```

最后编译整个的
```
./gradlew build -x checkstyleMain -x checkstyleTest -x checkstyleNohttp -x test
```

安装到本地maven仓库
skipDocs 属性将跳过 "文档 "和 "发布 "任务（通常是文档的 javadoc、kdoc 和 zip 工件）
```
./gradlew publishToMavenLocal -PskipDocs 
```


编译用Tasks-other-compileTestJava
![image](https://github.com/jdxia/spring/assets/23069626/cd057fda-4742-4ab4-aa4b-d7ffa5054d93)

![image](https://github.com/jdxia/spring/assets/23069626/a88d4169-400a-4fdc-8283-9001653f7d11)

# 测试目录
有个spring-demo的模块是我搭建的, 可以调试spring.

spring-demo的test是我手写模拟mybatis和spring整合的

spring-webmvc里面的test目录, 里面的com.study里面是mvc的测试, 可以在那打断点调试

# 源码点击是jar包的话
<img width="1486" alt="image" src="https://github.com/user-attachments/assets/9aeceac1-74a8-4a49-9f32-e9de4337dc3a">

<img width="767" alt="image" src="https://github.com/user-attachments/assets/0c9c2e7f-24e4-44d9-94c4-ebdc13cc7ae4">

<img width="461" alt="image" src="https://github.com/user-attachments/assets/dbc606df-77ab-430a-a3e2-1fbb8c1750f6">

就可以了
# 一些资料

https://www.yuque.com/renyong-jmovm/spring

https://www.yuque.com/books/share/5f19528d-d89b-4b69-a7bd-9f436a2dd734
如果要密码才能访问的话, 密码是rxka

https://blog.csdn.net/qq_36882793/article/details/106440723

https://blog.csdn.net/wts563540/article/details/126685935

https://andyboke.blog.csdn.net/category_8574636_2.html

spring扩展点
https://blog.csdn.net/qq_19283249/article/details/127182358

