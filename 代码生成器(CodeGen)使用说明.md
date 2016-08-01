如果您还未安装CodeGen，请先参考 [代码生成器(CodeGen)安装说明](https://github.com/ctripcorp/dal/wiki/%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90%E5%99%A8(CodeGen)%E5%AE%89%E8%A3%85%E8%AF%B4%E6%98%8E)

如果您是第一次使用CodeGen，登录前需要先创建一个帐号。

# **创建登录帐号**
![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_login.png)
* 请依次输入工号、姓名、Email、密码，点击“创建”以创建帐号。
* 账号创建成功后，输入工号、密码登录。

# **申请创建DAL Team**
![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_apply_dalteam.png)
* 使用之前，您必须先申请创建一个DAL Team(一般以业务线来划分这个DAL Team)。
* 选择“组管理”菜单，点击“申请添加 DAL Team”，这会向DAL Admin Team发送一封申请邮件，邮件中请注明需要创建的DAL Team名称。

# **创建DAL Team**
![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_dalteam.png)
![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_dalteam_dialog.png)
* 如果您是DAL Admin Team的成员，当用户提交了创建DAL Team的申请，您可以选择“组管理”菜单，点击“添加 DAL Team”，为用户创建一个DAL Team。

# **为DAL Team添加成员**
![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_member.png)
* 添加DAL Team完成后，可以为该Team添加成员。

![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_member_dialog.png)
* 选择“组员管理”菜单，在左侧菜单选择要添加成员的Team，点击“添加组员”，依次添加成员。

# **物理数据库管理**
![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_db.png)
* 生成代码之前，您必须先添加要使用的物理数据库。
* 每个物理数据库只能属于一个DAL Team，为该DAL Team的资产。
* 选择“数据库管理”-“数据库一览”，点击“添加DB”，依次加入需要使用的物理数据库。

![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_db_dialog.png)
* 选择“数据库管理”-“数据库管理”，左侧菜单选择你们的DAL Team，点击“添加DB”，选择上一步中添加的物理数据库。

# **逻辑数据库管理**
![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_databaseset.png)
* 在DAL中，物理数据库并不直接向用户暴露，一个或多个物理数据库(用于读写分离，Sharding)都是封装在一个叫做DatabaseSet的对象中，一个DatabaseSet可以看作是一个逻辑数据库，其中的每一个物理数据库被称为这个DatabaseSet的一条DatabaseSet Entry。
* 选择“数据库管理”-“逻辑数据库管理”，左侧菜单选择你们的DAL Team，点击“添加 dbSet”来添加逻辑数据库的信息，一个DatabaseSet创建完成。

![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_databaseset_entry.png)
* 选择上一步创建完成的DatabaseSet，点击下方菜单“添加 dbSet entry”来添加一个或多个物理数据库，当没有读写分离，Sharding的需求时，仅添加一条DatabaseSet Entry就够了，这时，该DatabaseSet仅包含一条DatabaseSet Entry，可以看作这个逻辑数据库仅包含一个物理数据库。

# **创建 Project**
![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_project.png)
* 在创建DAO之前，必须先创建一个Project，一个Project可以看作是对一个实际开发项目的对应。
* 在左侧菜单中选择一个DAL Team，点击上方的“添加”来添加一个Project。

![](https://github.com/ctripcorp/dal/blob/master/doc/codegen_add_project_dialog.png)
* 项目名称：显示在左侧DAL Team下的项目。
* 命名空间：在.Net中为Namespace，在Java中为Package。
* Dal.config Name:默认可以填写Dal.config，也可指定为其他名称。

# **创建标准DAO**

# **创建构建DAO**

# **创建自定义DAO**

# **生成代码**