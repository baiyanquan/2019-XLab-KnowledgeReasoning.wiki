# SpringBoot学习

Table of Contents
=================

   * [SpringBoot学习](#springboot学习)
      * [创建SpringBoot工程](#创建springboot工程)
      * [项目结构](#项目结构)
      * [添加Controller](#添加controller)
      * [配置maven](#配置maven)
      * [运行SpringBoot](#运行springboot)

------

## 创建SpringBoot工程

- 创建Spring Initializer项目

  ![step1.png](https://upload-images.jianshu.io/upload_images/12014150-cdc32e3de3d9b2ae.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 填写group和artifact

  ![step2.png](https://upload-images.jianshu.io/upload_images/12014150-a3617f52e22d589b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 开启web功能

  ![step3.png](https://upload-images.jianshu.io/upload_images/12014150-07b39a50b30ba37d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

------

## 项目结构

```
- src
	-main
		-java
			-package
				-SpringbootApplication		//程序的入口
		-resouces
			- statics						//静态资源
			- templates					//模板资源
			- application.yml		//配置文件
	-test
- pom					//基本的依赖管理文件
```

![ProjectStructure.png](https://upload-images.jianshu.io/upload_images/12014150-bd09d344e546cac7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

------

## 添加Controller

- 在java文件夹中新建Controller

  ```java
  package doublez.study;
  
  import org.springframework.web.bind.annotation.RestController;
  import org.springframework.web.bind.annotation.RequestMapping;
  
  @RestController
  public class HelloController {
  
      @RequestMapping("/hello")
      public String index() {
          return "Greetings from Spring Boot!";
      }
  
  }
  ```

------

## 配置maven

- Edit Configuration -> Add New Configuration -> Maven -> Apply -> OK
- Work directory设置为该项目的目录
- Commend Line为Spring-boot:run

![maven.png](https://upload-images.jianshu.io/upload_images/12014150-73ebe80520e0cfa1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

------

## 运行SpringBoot

![running.png](https://upload-images.jianshu.io/upload_images/12014150-2221ac66756443ef.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![running-result.png](https://upload-images.jianshu.io/upload_images/12014150-3d7815b54998b8d8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)