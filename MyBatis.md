## 错误总结
* mybatis-generator 生成的getter|setter与ideal可能有出入（如`is_deleted`）  
  而mybatis只识别自己生成的 
* mapper传入参数为String时，用`_parameter`代表参数
* 慎用`${param}`尽量用`#{param}`，前者会被sql注入，直接进行参数替换；后者默认  
  将参数String化（参数以`'param'`呈现）