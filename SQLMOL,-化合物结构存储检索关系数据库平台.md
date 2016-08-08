SQLMOL是我的第一个开源软件项目，发布在Google code上。是2009年春节假期的空闲时间的成果。2016年转移到GitHub上 https://github.com/CharlieZhu/sqlmol 。

作为一个基于关系数据库的化合物结构存储检索关系数据库平台，不同于之前介绍的各类方案，这个方案不需要Cartridge/CLR/UDF等数据库插件，只需要标准的关系数据库环境，用SQL程序即可实现功能。

目前的测试是在SQL Server 2008 express这个免费版本上进行的，以后的计划是在MySQL, PostgreSQL等主流数据库，尤其是免费的关系数据库平台上进行实现。

这个方案主要的原理是在“Chemical Substructure Search in SQL (Adel Golovin and Kim Henrick)”这篇paper中介绍的。将化合物分子中的原子、键的结构，以生成树(spanning tree)的形式存储在关系数据库中，用普通的SQL进行结构检索。为了实现这个方案，在SQLMOL中实现了以下的关键部件

* 用SQL实现的SMILES parser；
* 利用SMILES parser的结果，实现的Data builder和Query builder。 这样，用SMILES表达的化合物结构式信息，就可以用上面的方案导入到关系数据库中；
* 用SMILES表达的结构检索条件，也可以以相同的规则生成，并执行检索；

到现在为止，这个项目的核心程序，SMILES解析器，还没有实现对SMILES协议100%的支持，对某些情况存在错误。

# 主要模块 及 安装测试步骤

## 运行环境

Windows环境，运行于SQL Server 2005及以上版本。作者当前的开发和测试在MS SQL Server express 2008上，目前该软件是免费的，推荐使用。

## SMILE解析器

Under the Management Studio, create or select a database; open the following scripts run it (press F5) one by one. Then Done. 
* sqlmol_consts.sql，常数表。元素和键。 
* sqlmol_helper.sql 
* sqlmol.sql，SMILES解析函数

测试代码 select * from dbo.fn_sqlmol_smi2tbl('CC1=CC(Br)CCC1') 生成的连接表的内容 
``` 
nodeid code pnodeid bond
1 C 0 - 
2 C 1 - 
5 C 2 = 
6 C 5 - 
8 Br 6 - 
11 C 6 - 
12 C 11 - 
13 C 2 - 
13 C 12 - 
```

## 结构查询解析及执行

首先导入nci表，作为测试用的化合物来源表。实际使用中可以替换成工作用的表。如果不修改代码的话，这个表一定要有CID（化合物编号，整数型）和smiles（化合物结构，用SMILES编码表示）。

运行sqlmol_ci8003013.sql。这个脚本分别生成 
* 基于nci表的化学结构连接表的表结构及索引等。 
* 生成存储过程compound2db用于解析化合物来源表的CID和SMILES，生成连接表数据。 
* 针对nci表，运行compound2db，生成数据。 
* 生成存储过程search_by_smi，用于化合物结构检索。

## ASP.NET演示程序

在sqlmol_web下的所有文件。在免费的VWD上设计并运行测试。 运行结果如图 

![](https://raw.githubusercontent.com/CharlieZhu/sqlmol/master/trunk/files/web%20interface.PNG)

# 关于性能
化学分子结构的数据量相对较大，按照sqlmol的设计将分子结构拆分成化学键+原子来存储会较分子的数量增大若干倍。但通过sqlmol的处理方式并不会造成很大性能问题，
1. 以目前研究中应用或商业化的分子结构不超过1000万个，即便拆分成化学键和原子增大几十上百倍，在现代的计算机系统观点去看存储量并不大；
2. 利用现代关系型数据库的索引和查询优化技术，查询时在窄表上利用索引可以大大优化检索速度（如下图）；

![](https://raw.githubusercontent.com/CharlieZhu/sqlmol/master/trunk/files/sqlmol_query_plan.PNG)
