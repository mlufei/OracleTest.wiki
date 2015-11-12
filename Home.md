Welcome to the OracleTest wiki!

首先可以通过 oracle 提供的 Net Manager 工具来查看 sid 以及相应的端口号。

如果sys密码忘记，先删除C:\app\oracle\product\12.1.0\dbhome_1\database目录下 pwdorcl.ora 文件，然后执行如下命令：

    orapwd file=<目录>\pwdorcl.ora password=sys entries=10;

比如：

    orapwd file=C:\app\oracle\product\12.1.0\dbhome_1\database\pwdorcl.ora password=sys entries=10;

sqlplus 操作oracle数据库

    conn <用户名>/<密码> [as sysdba]

比如：

    conn sys/sys as sysdba

先查看数据库文件一般放哪里 

    select name from v$datafile;
    NAME
    --------------------------------------------------------------------------------
    C:\APP\MLUFEI\ORADATA\ORCL2\SYSTEM01.DBF
    C:\APP\MLUFEI\ORADATA\ORCL2\SYSAUX01.DBF
    C:\APP\MLUFEI\ORADATA\ORCL2\UNDOTBS01.DBF
    C:\APP\MLUFEI\ORADATA\ORCL2\USERS01.DBF
    C:\APP\MLUFEI\ORADATA\ORCL2\EXAMPLE01.DBF

这样表示 C:\APP\MLUFEI\ORADATA\ORCL2\ 目录下

创建 表空间：create tablespace <表空间> datafile '<文件目录>.dbf' size <大小>;

    create tablespace tempSpace datafile 'c:\app\mlufei\oradata\orcl2\tempSpace.dbf' size 20480m;

开始创建用户：create user <用户> identified by <密码> default tablespace <表空间>;

    create user tempSpace identified by tempSpace default tablespace tempSpace;

添加权限：grant <权限>, connect to <用户>

    grant dba, connect to tempSpace;

导入dmp 文件：imp <用户>/<密码>@<主机名/IP>:<端口>/<实际sid名> file='<导入dmp文件目录>' full=y

    imp tempSpace/tempSpace@localhost:1522/orcl2 file="D:\tools\pics\ddddd.dmp" full=y

修改 oracle 用户密码：
    
    alter user user01 identified by usr01;

oracle 里面默认密码如下：

    system =====> 密码manager
    sys    =====> 密码 change_on_install