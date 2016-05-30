Welcome to the SEIMS wiki!
------------------------
SEIMS（Spatially Explicit Integrated Modeling System）模型是由刘军志博士、于志强博士、吴辉博士等人开发的以栅格为基本模拟单元、能体现水流空间运动的全分布式水文模型。SEIMS在借鉴Wetspa、LISEM、CASC2D、DHSVM和流溪河模型等多个模型基础上开发的模块化水文模型，采用C++编写，实现了子流域-基本单元的双层并行，采用的并行策略为共享内存（OpenMP）和消息传递（MPI），并利用NoSql数据库MongoDB进行数据组织管理。模型可在Windows及Linux平台下运行。

目前，模型仍在持续开发中。。。

## 对于开发者

流域过程模型设计多个过程，各过程之间通常有发生的先后顺序，也有同时发生的现象。如何在程序中对这些地理过程进行模块化划分及组合，需要我们对模型的整体结构、地理过程有一个宏观的把握。

因此，希望参与模型开发的同学能够整体了解SEIMS的基本架构，在分析解决问题过程中，能够从
>数据准备——预处理——输入——运算——输出

整体流程的角度去思考。


### 1. 知识储备

+ 1. [Git简明操作](Git-guidance)
+ 2. [Python环境搭建](https://zhulj.net/python/2016/03/18/Python-Env-For-GISer.html)及语法学习
+ 3. C++语法规范，可学习[Google Code Style](https://github.com/google/styleguide)

### 2. 建议步骤

+ 1. 详细学习[Git简明操作教程](Git-guidance)
+ 2. [配置预处理程序](Develop-environment)，并成功实现数据预处理（即顺利构建mongoDB数据库）
+ 3. [编译SEIMS程序（OMP版本）](Executation-and-calibration)，并按照[示例数据](Dianbu)运行，得到结果
+ 4. [配置Visual Studio开发环境](Develep-environment)
+ 5. 配合现有模块，学习[模块开发规范](Coding-protocol)
+ 6. 根据[模块开发Demo](Module-demo)，完整敲一遍代码，并编译、运行、调试
+ 7. 根据[现有模块开发状态](Module-in-development)，结合需要，进行现有模块测试、增加新模块等。
