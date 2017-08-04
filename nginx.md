# nginx 限制ip访问与限流
## 限制ip访问
allow(deny) 192.168.0.0/24(all)     
/24 指ip段为192.168.0.0-192.168.0.255的所有ip     
/16 196.168.0.0-192.168.255.255     
/8  196.0.0.0-192.255.255.255    
ipv6还有/32?     
all 所有ip       

一般以`deny all`结尾表示除了之前`allow`的ip全部都禁止    
判断顺序从前往后       

可以写在`server location`模块    
## 限流
    http{    
      ...    
      #定义一个名为a的limit_req_zone用来存储session，大小是10M内存，   
      #以$binary_remote_addr 为key(比$remote_addr节省内存空间),即对请求的ip进行限制，限制平均每   
      #秒的请求为20个，zone=b为30个。以$server_name为key，对服务总    
      #访问限流。1M能存储16000个状态，rate的值必须为整数，   
      #如果限制两秒钟一个请求，可以设置成30r/m，即0.5r/s   
      limit_req_zone $binary_remote_addr zone=a:10m rate=20r/s;  
      limit_req_zone $binary_remote_addr zone=b:10m rate=30r/s;    
      limit_req_zone $server_name zone=c:10m rate=100r/s;   
      limit_req zone=b burst=10; 
      ...   
      server{   
        ...
        limit_req zone=c burst=10;     
        location {   
          ...   
          #在需要限速的url下写此配置以限速。没有此条即继承上级限制，     
          #限制每ip每秒不超过20个请求，漏桶数burst为5(默认为0)   
          #brust的意思就是备胎，如果第1秒、2,3,4秒请求小于等于20个，   
          #第5秒的请求为25个是被允许的。从任意时间开始算，都应满足  
          #totalReq <= totalTim * rate + burst(totalTim最   
          #小单位为ms，所以处理ms内多个请求只能用burst缓解)     
          #如果你第1秒就25个请求，第2秒超过20的请求返回503错误。   
          #nodelay，如果不设置该选项，严格使用平均速率限制请求数，   
          #第1秒25个请求时，5个请求放到第2秒执行，   
          #设置nodelay，25个请求将在第1秒执行，漏桶变为令牌桶。   
          limit_req zone=a burst=5 nodelay;   
          ...   
        }   
        ...   
      }   
      ...   
    }
参考：[[http://www.jb51.net/article/71148.htm]]，[[http://www.jb51.net/article/62878.htm]]  
     [[https://github.com/alibaba/tengine/issues/855]]     
##  match   
Also, note that:    
    If a location is defined by a prefix string that ends with the slash character, and requests are processed by    
    one of proxy_pass, fastcgi_pass, uwsgi_pass, scgi_pass, or memcached_pass, then in response to a request with   
    URI equal to this string, but without the trailing slash, a permanent redirect with the code 301 will be   
    returned to the requested URI with the slash appended.  
参考：[[https://serverfault.com/questions/607615/using-trailing-slashes-in-nginx-configuration]]