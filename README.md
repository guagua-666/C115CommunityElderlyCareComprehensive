<p><h1 align="center">115.社区养老医疗综合服务平台</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于springboot的社区养老医疗综合服务平台：前端 html、jquery，后端 maven、springmvc、spring、mybatis、shiro，角色分为管理员、医生、患者；集成居民就诊，预约，居民医保，居民健康信息等功能于一体的系统。

### 访问与账号

- 访问地址：http://localhost:8080/
- 管理员：admin 111111

### 技术实现

- 前端：HTML / JavaScript
- 后端：Spring Boot
- 数据访问：MyBatis
- 项目类型：Spring Boot Web 应用

### 核心代码模块

- 核心类：ApiController、BlackboardController、DeptController、DictController、DoctorPointController、GlobalController、GunsServletInitializer、InfoController、KaptchaController、LogController、LoginController、LoginLogController
- 页面文件：404.html、blackboard.html、index.html、login.html、code.html、_container.html、_right.html、_tab.html、_theme.html、doctorPoint.html

### 主要功能

#### 管理员

- 用户管理：用户信息的增删改查
- 角色管理：角色信息的增删改查，权限配置
- 菜单管理：菜单信息的增删改查，树形结构展示
- 居民医保信息：管理员可以查询所有用户的医保信息
- 药物信息管理：药物信息的增删改查
- 居民健康信息：管理员可以查询所有居民的健康信息，心跳、血压、血氧等
- 居民就诊历史：就诊信息的增删改查

#### 医生

- 居民医保信息：医生可以查询所有用户的医保信息
- 药物信息管理：药物信息的增删改查
- 居民健康信息：医生可以查询所有居民的健康信息，心跳、血压、血氧等
- 居民就诊历史：就诊信息的增删改查

#### 患者

- 我的预约信息：预约信息的增删改查，预约时需要指定医生、时间、地点
- 居民医保信息：医保信息列表查询
- 居民健康信息：健康信息，心跳、血压、血氧等
- 居民就诊历史：就诊信息的增删改查

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)