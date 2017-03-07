Welcome to the https wiki!

#什么是https
https = http + ssl/tls

#https作用
1,内容加密
2,身份认证（chrome left of url address input ==> 安全 ==> 安全连接 详细信息 ==> view certificate ==> 详细信息）
3,数据完整性

#https缺点
第一次打开站点需下载相关秘钥与证书

#https与http的区别
https需要到CA申请证书；
https是加密传输；
https默认端口443；

https握手依赖字证书（数字签名（数字摘要） 非对称加密 ）
ssl使用对称加密
tls使用非对称加密




http链接无状态， https；


#生成长度为1024的RSA秘钥
openssl genrsa -des3 -out a_com.key 1024
（需要输入密码）

#生成证书请求
openssl req -new -key a_com.key -out a_com.csr
（需要输入国家CN，省LiaoNing，市ShenYang，公司 Bill ltd， 公司 Bill，域名 bill.com， 邮箱 wxb820901@126.com。。。 等信息）

#拷贝一个不需要的密码的秘钥文件
openssl rsa -in a_com.key -out a_com_nopass.key

#自己签发证书
openssl X509 -req -days 365 -in a_com.csr -signkey a_com.key -out a_com.crt

#配置Nginx 

server{

    listen              443;

    server_name         www.a.com;

    ssl                 on;

    ssl_certificate     /opt/a_com/a_com.crt;

    ssl_certificate_key /opt/a_com/a_com_nopass.key;

//如果用a_com.key，每次启动Nginx 都要输入key密码

}


#RSA算法

互质关系：两个正整数，除了1没有其他公因子。
欧拉函数：n=1 fin(1)=1， 1与任何数互质。




