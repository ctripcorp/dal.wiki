# **1. 如何获取CodeGen的源码？**
* git clone https://github.com/ctripcorp/dal.git
* CodeGen是一个Web项目，名称是dal-dao-gen，依赖于dao-gen-core这个jar包。

# **2. 如何生成CodeGen的War包并部署到服务器？**
* 进入dao-gen-core目录，执行mvn clean install命令生成jar包。
* 切换到dal-dao-gen目录，执行mvn clean install命令生成war包，进入target子目录，得到ROOT.war。
* 将ROOT.war拷贝至tomcat的webapps目录下，切换至bin目录，启动tomcat(Windows下执行startup.bat，Linux下执行startup.sh)。