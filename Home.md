Welcome to the SEIMS wiki!
------------------------
SEIMS（Spatially Explicit Integrated Modeling System）模型是由刘军志博士、于志强博士、吴辉博士等人开发的以栅格为基本模拟单元、能体现水流空间运动的全分布式水文模型。SEIMS在借鉴Wetspa、LISEM、CASC2D、DHSVM和流溪河模型等多个模型基础上开发的模块化水文模型，采用C++编写，实现了子流域-基本单元的双层并行，采用的并行策略为共享内存（OpenMP）和消息传递（MPI），并利用NoSql数据库MongoDB进行数据组织管理。模型可在Windows及Linux平台下运行。

目前，模型仍在持续开发中。。。

## 对于开发者

### 1. 知识储备

+ 1. [Git简明操作](Others/Git-guidance)
+ 2. [Python环境搭建](https://zhulj.net/python/2016/03/18/Python-Env-For-GISer.html)及语法学习
+ 3. C++语法规范，可学习Google C++ Code Style（[EN](http://google-styleguide.googlecode.com/svn/trunk/cppguide.html)，[CN](http://www.cnblogs.com/ggjucheng/archive/2012/01/02/2310278.html)）

### 2. 建议步骤

