## 问题解决：
### 1、WampServer启动后打开localhost是一张IIS7的图片的解决
- 1、$ net stop iisadmin
- 2、$ net stop w3svc
- 3、计算机 —— 管理 —— 服务 —— 关闭World Wide Web Publishing Service —— 重新运行WampServer

### 2、关于wampserver服务器离线，所有服务正在运行，但是访问项目显示无法访问此网站，找不到项目的服务器DNS地址。
- 原因：80端口无法正常提供服务。
- 方法：打开apache的http.conf文件，找到
  - ##Listen 12.34.56.78:80
  - Listen 0.0.0.0:80
  - Listen [::0]:80
- 将80端口修改一个未被占用的端口，例如8000.  在地址栏中输入localhost:8000. 正常访问。
