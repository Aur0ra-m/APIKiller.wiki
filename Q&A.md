# Q&A

## 项目运行bug
1. 数据库连接出现 `Access denied for user 'root'@localhost` 错误信息
   docker容器不允许远程登录root用户。可以更换一个普通权限用户，或修改root用户支持允许远程访问（[参考链接](https://blog.csdn.net/weixin_39851261/article/details/113981416)）。


## 二次开发