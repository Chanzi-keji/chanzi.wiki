### 前置知识
* 首先您需要具备一定的java基础知识及漏洞知识
* 最好对java生态的框架组件具备一定的了解，比如spring mybatis等等，可以通过它们的官方文档学习
* 了解一些主流的设计模式，能帮助您更加高校的理解代码


### 快速入门代码审计
#### 阅读用于代码审计快速入门的java靶机代码
* 这里提供了一些存在各类安全漏洞的java代码，初学代码审计的用户可以尝试阅读这些代码了解漏洞的形成原理

* 您也可以利用铲子对存在漏洞的靶机代码进行扫描，然后对扫描结果进行阅读，配合铲子提供的对应漏洞的原理及修复方案介绍，可更加高效的学习java代码审计

* 基于spring web框架
> * https://github.com/javaweb-rasp/javaweb-vuln 
> * https://github.com/JoyChou93/java-sec-code
> * https://github.com/j3ers3/Hello-Java-Sec
> * https://github.com/whgojp/JavaSecLab

* 基于WebServlet
> * https://github.com/OWASP-Benchmark/BenchmarkJava/tree/1.2beta

* 一些 jsp case
> * https://github.com/nav7neeet/Vulnerable-Web-App

* 蚂蚁金服提供的sast测评代码
> * https://github.com/alipay/ant-application-security-testing-benchmark (侧重于检测能力的评估、而不是漏洞类型的完整)

### 进阶学习
* 靶机代码通常与实际业务代码相去甚远，靶机代码逻辑简单，适合入门学习
* 如果想更深入的学习代码审计，就需要在真实的业务代码中不断审计并学习软件的设计开发知识，进而学习真实业务中的安全漏洞
* 如果当前的工作中接触不到实际的业务代码，可以参考gitee的企业应用的一些开源的企业应用代码，通过阅读这些代码可以更好的理解业务系统的真实情况
> * [企业应用Gitee.com](https://gitee.com/explore/enterprise-app)