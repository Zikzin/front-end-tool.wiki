## 解决Sublime包管理Package Control 报错 There Are No Packages Available For Installation
### 方法一：
- 原因：IPV6的问题，导致无法访问sublime的官网,于是在host中添加如下对应ip
- 首先需要获取sublime.wbond.net网站的IPv4地址，然后修改hosts文件就行了。
- 可以到这里（在线Ping工具）查寻其[在线ping工具官网](http://serve.netsh.org/pub/ping.php)：输入sublime.wbond.net得到：50.116.33.29    sublime.wbond.net
- 添加到host文件里（Win+R后输入c:\windows\system32\drivers\etc）

### 方法二：
- 方法一无法解决时进行。
- 原因：连接不上https://packagecontrol.io/channel_v3.json，所以造成了打开失败
- Preferences > Package Settings > Package Control > Settings - User

输入`{`
`"channels":`
    `[`
        `"https://packagecontrol.io/channel_v3.json",`
        `"https://web.archive.org/web/20150905194312/https://packagecontrol.io/channel_v3.json"`
    `]`
`}`

### 方法三：
- 以上还是不行的话，重新下载安装吧。

## sublime vue 语法高亮插件安装
- [下载地址](https://github.com/vuejs/vue-syntax-highlight)。
- 进入sublime，选择菜单项“Preferences->Browse Packages...”，将文件夹放进去。
- 在sublime，按下快捷键“ctrl+shift+p”，在打开的packages输入框中输入vue，选择“Set Syntax:Vue Component”进行加载。