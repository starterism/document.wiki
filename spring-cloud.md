### config server     
1 . refreshScope    
2 . `management.security.enabled=false`    
3 .    
          spring.cloud.config.profile=dev    
          spring.cloud.config.label=master   
          spring.cloud.config.discovery.enabled=true    
          spring.cloud.config.discovery.serviceId=      
4 .   
          spring.cloud.config.server.git.uri=https://gitlab.com/{username}/{reposity}.git     
          spring.cloud.config.server.git.username=un     
          spring.cloud.config.server.git.password=pw     
          spring.cloud.config.server.git.search-paths=/{dir}     
          #配置文件`{serviceId}-{profile}.properties`     
          #如果eureka server与config server放一起     
          spring.cloud.config.server.prefix=/config    
5 .     
          @EnableEurekaServer     
          @EnableConfigServer      
6 . spring cloud版本大于`Dalston.SR1`不然refresh后服务消失     
7 . 在注册中心利用Bean`DiscoveryClient`进行refresh操作（如果用官方提供的`/bus/refresh`会添加对消息中间件的依赖）    
此时只能拿到服务端口，需要在服务内部提供转到管理端口的接口     
8 . 