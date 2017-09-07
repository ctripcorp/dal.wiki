欢迎大家使用CodeGen，以下步骤帮助您一步步搭建起CodeGen。

在开始之前，您最少需要一台安装有Tomcat，一台安装有MySql的Windows或Linux服务器。

# **1. 如何获取CodeGen的源码？**
* git clone https://github.com/ctripcorp/dal.git
* CodeGen是一个Web项目，名称是dal-dao-gen，依赖于dao-gen-core这个jar包。

# **2. 如何生成CodeGen的War包并部署到服务器？**
* 切换到dal-client目录，执行mvn clean install命令生成jar包。
* 切换到dao-gen-core目录，执行mvn clean install命令生成jar包。
* 切换到dal-dao-gen目录，执行mvn clean install命令生成war包，进入target子目录，得到ROOT.war。
* 将ROOT.war拷贝至Tomcat的webapps目录下，切换至bin目录，启动Tomcat(Windows下执行startup.bat，Linux下执行startup.sh)。

### 注意
* **Tomcat请不要放在文件夹名有空格的路径下，可能会导致找不到路径的问题！！！**
* 如果希望直接安装使用，可以在这里下载，需要是CSDN注册的用户：

[Dal Code Gen CSDN下载链接](http://download.csdn.net/detail/hejiehui/9650838)

### 关于MS Sql Server jdbc驱动的说明
Dal Code Gen依赖微软的JDBC驱动来访问Sql Server。但这个驱动很多公司的Nexus仓库里面没有，可以参考这里来安装：

[Microsoft JDBC Drivers依赖安装](https://github.com/ctripcorp/dal/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF-%E9%9B%86%E6%88%90%E8%AF%B4%E6%98%8E#microsoft-jdbc-drivers%E4%BE%9D%E8%B5%96%E5%AE%89%E8%A3%85)

# **3. 如何建立CodeGen的数据库？**
* CodeGen后台使用MySql作为数据库，如果是第一次运行CodeGen，会弹出向导窗口提示您进行数据库相关的配置。
* 如果想重新配置数据库信息，请清空项目Classpath下jdbc.properties文件的内容，保持空白。

![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_setup_db.png)
* DB Address：请填入数据库地址，可以是IP或者域名
* DB Port：数据库端口
* DB User：用户名
* DB Password：密码

点击“连接测试”以测试当前数据库地址是否工作，连接成功后点击“下一步”以继续

![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_setup_db_step2.png)
* DB Catalog：选择要保存CodeGen数据的数据库
* Team Name：请输入DAL Admin Team的名称(DAL Admin Team是CodeGen系统的管理员组，拥有最高的权限)
* Comment：对Team Name的注释
* Admin No：管理员工号(该帐号为DAL Admin Team的初始管理员)
* Name：管理员姓名
* Email：管理员电子邮箱地址
* Password：管理员密码，用于登录CodeGen系统(后台以MD5加密方式存储)

点击“保存”完成设置。至此，CodeGen的初始化工作已全部完成，您可以开始使用CodeGen了，请继续访问 [代码生成器(CodeGen)使用说明](https://github.com/ctripcorp/dal/wiki/%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90%E5%99%A8(CodeGen)%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)