linux下实现mysql免密登录  
cd ~  
vi .my.cnf
```  
[client]
host=localhost
user='root'
password='123456'
```  
之后，直接在命令行输入mysql就可以打开数据库了，输入mysql [dbname]可直接进入对应的database  