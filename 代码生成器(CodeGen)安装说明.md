欢迎大家使用CodeGen，以下步骤帮助您一步步搭建起CodeGen。

在开始之前，您最少需要一台安装有Tomcat，一台安装有MySql的Windows或Linux服务器。

# **1. 如何获取CodeGen的源码？**
* git clone https://github.com/ctripcorp/dal.git
* CodeGen是一个Web项目，名称是dal-dao-gen，依赖于dao-gen-core这个jar包。

# **2. 如何生成CodeGen的War包并部署到服务器？**
* 进入dao-gen-core目录，执行mvn clean install命令生成jar包。
* 切换到dal-dao-gen目录，执行mvn clean install命令生成war包，进入target子目录，得到ROOT.war。
* 将ROOT.war拷贝至Tomcat的webapps目录下，切换至bin目录，启动Tomcat(Windows下执行startup.bat，Linux下执行startup.sh)。

# **3. 如何建立CodeGen的数据库？**
* CodeGen后台使用MySql作为数据库，如果是第一次运行CodeGen，会弹出向导窗口提示您进行数据库相关的配置。
* 如果想重新配置数据库信息，请清空项目classpath下jdbc.properties文件的内容，保持空白。

(此处应有图片)