1. linux下实现mysql免密登录  
cd ~  
vi .my.cnf
```  
[client]
host=localhost
user='root'
password='123456'
```  
之后，直接在命令行输入mysql就可以打开数据库了，输入mysql [dbname]可直接进入对应的database  

2. mariadb的安装与配置  
https://www.linuxidc.com/Linux/2016-03/128880.htm  

3. 查看数据库校对规则(字符排序规则)    
```sql
show collation;
```
4. 查看数据库字符编码  
```sql
show variables like '%char%';
```
５. 查看数据库字符排序规则    
```sql
show variables like '%coll%';
```  
6. 更改数据库的默认字符编码和排序规则(default_character_set default_collate)  
```sql
alter database <dbname> default character set utf8 default collate utf8_bin  
```