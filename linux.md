firewalld  
https://www.cnblogs.com/moxiaoan/p/5683743.html  

postfix启动报错  
no local interface found for ::1  
vi  /etc/postfix/main.cf  
将配置：  
inet_interfaces = localhost  
改成：  
inet_interfaces = all  

