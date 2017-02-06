Welcome to the haker wiki!

# 暴力攻击
## ddos，SYN（通过简单服务器配置就可以防范，云空间自带）
## 邮件炸弹

# 脚本攻击
## sql注入
由拼sql引起,用PreparedStatement可以防范， 在springJDBC中使用NamedParameterJdbcTemplate
String sql = “select * from table where id = ”；
execute(sql + param);
param = "1 or 1=1" //拖库 “1 or 1=1； select * from whatever”
param = "1 or 1=1；delete from users"//非法修改

## Xss
在输入框里输入可运行脚本，例如‘<script'>alert('whatever js can do!');'</script'>
防范方法是输入校验，转译尖括号<>

## csrf（请求伪造）
一般与中间人攻击配合。例如：免费WIFI，Netty做代理拆包，粘包
开发工具eclipse 有tcp/ip monitor
https ssl tls 可防范此问题

## 重定向（钓鱼网站）

# 高级攻击
## sniffer端口扫描



