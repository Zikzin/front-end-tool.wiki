### 一、git服务器

- git可以有服务器，不一定需要服务器。需要共享代码时候才用。
- git服务提供商：github。
- git是一个工具，github是一个网站，github网站提供的就是git服务。
- github提出社交化编程。（dev3:node.js断点工具）

### 二、将代码同步到远端

- **git remote add origin(远端别名，统一用origin) 仓库地址（如：github的https地址）**
- **git remote -v**：可以查看详细fetch地址、push地址
- **git push -u origin master**：将本地的内容同步到远端(-u表示以流的方式推送，上传速度会快一些。origin刚添加的远端名称。master指的是添加到master分支上。)

### 三、将远端代码同步到本地
- **git pull origin master**

### 四、github托管页面
- **Gist**可以保管小的代码片段。

### 五、git 分支
- **git branch**：查看当前分支
- **git branch v2**：新建v2分支
- **git checkout v2**：切换v2分支
- **git push -u origin v2**：提交到远端v2分支
- **git clone（地址）**：可以将版本库拷贝下来
- **特殊分支：git branch gh-pages**：该分支支持在线预览（pages.github.com可以看详细教程），查看地址：如：micua.github.io/wjs   github的id.github.io/项目名

### 六、绑定域名
- 在项目根目录下新建文件 CNAME（固定命名）
- CNAME:如 test.wedn.net——进行DNS解析：dnspod.cn——域名解析（gitHub是用cname的类型解析的）——然后提交到github——可以直接用域名访问

### 七、hexo.io 用来搭建自己的blog
- 可以将.md（hexo generate）生成静态页面在public文件夹里。也可以将public文件夹托管到github(deployment)，就可看到静态页面。
