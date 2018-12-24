## Git

### 一、什么是git

- 是一个源代码管理工具。
- 在一个项目中，凡是由开发人员编写的都算是源代码。
- 源代码有必要管理起来的原因：代码有迭代，有版本线,代码需要被追溯，主要记录每次变更了什么，谁主导这次变更，人为的维护比较麻烦。
- git是linux之父当年为了维护管理Linux的源代码写的一个工具。
- git之前，很多人使用svn vss tfs hs ...(前端应该会使用git)。
- git的使用不需要服务器，使用后会在项目根目录下新建一个 .git 文件夹：记录源代码的所有变更情况。不需联网，本地可用。


**备注**：
- subime安装GitGutter插件，可以做本地git变化提示（+）

### 二、安装

- 安装包直接安装
- 配置环境变量： 计算机——属性——高级系统设置——环境变量——用户变量（1、新建变量：GIT_HOME  值：git的安装位置  2、PATH：由于git的真正有用的是在bin里面的 git.exe，所以应将bin路径配置到path：%GIT_HOME%\bin; 3、命令行输入 git --version查看是否安装成功）
- git命令行工具：基于git命令行的一个客户端软件（提供一个界面去管理源代码，如SourceTree）

### 三、git命令操作

- 1、**git init**：初始化一个git本地仓储（实际在本地文件夹test中添加了一个.git文件夹，只要生成.git文件夹，将test移动到别的目录，只要test里有 .git ，都不用重新初始化了。）
- 2、**git status**：查看本地仓储的变更状态（查看文件是否被track跟踪，是否新增、删除文件等变更状态）
- 3、**git add** 文件名：添加某个文件（可以将一个没有被跟踪的文件添加到跟踪列表）。 git add --all（git add . ） 
- 4、**.gitignore**：添加本地git忽略清单文件（在代码库文件夹的根目录添加一个 .gitignore 文件，此文件用于说明忽略的文件有哪些。直接在sublime新建。命令行新建文件夹：mkdir .aa 。  新建文件：echo '' >> .aa）

如：在.gitignore里写：node_modules,就可以忽略这个文件夹。/dist 表示根目录下的dist文件夹被忽略。忽略清单一行一个。
- 5、**git status -s** ：输出简要的变更日志。
- 6、**git commit -m '初始化提交'**：将本地的变化提交到本地的仓库文件夹归档。（m：表示message。另外每一次提交需要添加提交日志）
- 7、**git diff**：用于对比当前状态和版本库中的对比
- 8、**git log**：查看提交日志
- 9、**git reset --hard （需要回归的版本的哈希值的前六位）**：回退到某个版本。
- 10、**git help**：可以打印出所有命令。

### 四、sourceTree使用
- 1、打开sourceTree --> 工具菜单 --> 创建或者导入SSH密钥 --> Generate(生成公钥和私钥) --> 保存公钥私钥到文件夹ssh(自定义Save Public key --> Save private key（保存后缀为.ppk）)
- 2、打开登录git服务器地址 --> 用户设置 --> SSH密钥 --> 增加密钥（将公钥添加到此处）
- 3、右键Pageant(安装sourceTree的时候自动带有的)views keys --> 添加私钥
- 4、sourceTree --> 设置菜单 --> 编辑url地址（将git服务器上项目的ssh的url复制到此处，如：`ssh://git@47.107.153.204:MediGrab/MediGrab_H5.git` ）
- 5、可以愉快得获取和推送代码啦




