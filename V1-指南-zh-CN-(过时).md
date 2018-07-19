# 本脚本支持(全部都为64位，不支持32位）

| Debian | Debian 8 x64 | Debian 9 x64 |||
|---|---|---|---|-
| Centos | Centos 7 x64 |  | |
| Ubuntu | Ubuntu 17.10 x64 | Ubuntu 17.04 x64 | Ubuntu 16 x64 | Ubuntu 14 x64 |

上面的系统均在**Vultr**和**腾讯云**通过测试，OJ8K

如果有其他的商家的系统也OK，请留言

把下面的这个命令进行**复制**，**粘贴**到shell就行，然后**回车**
```shell
wget -O ASF-install.sh https://github.com/zsnmwy/ArchiSteamFarm-Install-Script/releases/download/V1.0/ASF-install.sh && bash ASF-install.sh
```
![2018040972851wget.png](http://p6x4bu3ct.bkt.clouddn.com/2018040972851wget.png)

如果你发现出现下面这样子的报错的话
```shell
-bash: wget: command not found
```
那么就说明你的系统太过于干净了
需要手动安装**wget**
Debian/Ubuntu 出现这问题的解决方法
```shell
apt-get update
apt-get install wget -y
```
Centos 出现这问题的解决方法
```shell
yum update -y
yum install wget -y
```
![2018040969669七牛云.png](http://p6x4bu3ct.bkt.clouddn.com/2018040969669七牛云.png)  
然后**输入1**  回车
接着问你是不是要用七牛云源  
国外的机子，直接**回车**  
国内的机子，按**Y**

---

## 输入账号和密码
然后就到了下一步  
![2018040961810输入账号密码.png](http://p6x4bu3ct.bkt.clouddn.com/2018040961810输入账号密码.png)  
输入你的账号密码，输入的账号和密码都会进行二次确认

然后就进行傻瓜式的安装了

你就等就行了

如果日志中出现了**红色**字，就得注意了

不过我自己的测试来看，多半是**网络原因的锅**，**各种超时**  

然后等等等，就到了选择语言的地方
![](http://p6x4bu3ct.bkt.clouddn.com/2018040916430%E9%80%89%E6%8B%A9%E8%AF%AD%E8%A8%80.png)
看着输入数字就可以了
这个只是**ArchiSteamFarm里面的语言改变**，脚本自身的语言并没有改变的


## 确认安装完整性  

装完之后会出现这个安装完整性确认  

![2018040962861安装完整性.png](http://p6x4bu3ct.bkt.clouddn.com/2018040962861安装完整性.png)  

这个要自己手工确认下，这个并没有做太多的**判别**

主要留意，上面的版本，是不是正常，不正常的话，**多半是中途安装扑街了**，**网络原因居多**  

还有下面的**文件夹**或者**文件**是不是找得到，如果你找不到，就在管理面板**移除**，再**重新**装过。  

如果实在解决不了，去GitHub提issue  

到这里就算是安装完成了

## 管理

在管理方面，提供了两种方案

- screen(次选)
- pm2(首选)

![201804105276界面2.png](http://p6x4bu3ct.bkt.clouddn.com/201804105276界面2.png)

#### 那我应该选什么方式呢？  

- **每次**都要输入验证登陆的就选**screen**

- 只是输入**一次**验证登陆的就选**pm2**

#### 通过screen方式启动挂卡(次选)
- 管理面板中选择**screen方式启动**
- 进去之后输令牌/邮箱验证码
- 确认已经开始挂卡了
- 按住Ctrl 先a 再按 d 把screen的这个会话分离
- 然后就可以关掉shell了，去睡觉了
- 如果你想中途在screen的时候就停止挂卡，按Ctrl+C

#### 如何再次连接在screen的挂卡会话？
- 列出screen的所有会话 
```shell
screen -ls
```
- 使用**-r**参数连接screen的会话
```shell
screen -r #若只有单个会话，-r 后面不用加任何东西
screen -r <pid> #多个会话，-r 后面指定pid
########################################
There is a screen on:
        1067.bash       (04/10/2018 01:55:22 AM)        (Detached)
1 Socket in /run/screen/S-root.
#######################################
screen -r 1067  #这样子加 就能够进入指定的会话了

如果你不想挂卡了，进去之后按Ctrl+C 就可以结束了
```
#### 通过pm2方式启动挂卡(首选)
- 在管理面板里面选常规方式启动
- 进去之后，检测更新，输入验证
- 验证完之后，开始挂卡之后，按Ctrl +C 终结这个进程
- 回到管理面板，按2，添加ASF到PM2运行
- 然后看看出来的日志，要不要你再输入验证，如果要的话，那就导入令牌或者用screen吧
- 如果你成功挂卡了，那就可以按Ctrl+C 关掉日志刷新显示。然后就去睡觉了
- 下次登录的时候，你在脚本里面的查看日志，按一下4。就能够看到日志的输出了。
- 不要挂了，就选择移除
- 如果你确实是用不了的话，就按Ctrl + C 终结这个看日志的，再去管理面板按3，从PM2中移除ASF吧。然后去用screen吧
- 听说这个输多次令牌的原因是，IP变动频繁？
![jpg](http://p6x4bu3ct.bkt.clouddn.com/20180410152332556522907.jpg?imageView2/0/format/jpg)

- 我这个是最后把这帖子的内容按照上面的步骤操作了一次的，我是有令牌验证的，验证一次就OK了，不再让我再输入了，所以就用了PM2。这样子怎么挂都不会死程序啦。screen的话，掉不掉线就看人品。**反正我用screen，一久，肯定扑街。PM2就没事。**

# 下面列出对应的主要命令，由于环境变量的问题，并不代表你直接复制粘贴就能用了

1的启动命令就是在当前的shell直接启动
主要命令如下
```
dotnet ArchiSteamFarm.dll
```
2的主要命令如下
```
pm2 start ArchiSteamFarm.sh #启动ASF
pm2 logs ArchiSteamFarm  #查看ASF日志
```
3的主要命令如下
```
pm2 delete ArchiSteamFarm # 从PM2中移除ASF
```
4的主要命令如下
```
pm2 logs ArchiSteamFarm  # 查看ASF的日志
```
5的主要命令如下
```
screen -U -S bash ArchiSteamFarm.sh  #screen utf-8 的方式新建会话，并在会话里面启动ASF
```
6的主要命令如下
```
systemctl stop firewalld    #停止
systemctl disable firewalld #关闭
yum update -y  
yum install -y iptables-services #安装iptables
systemctl start iptables  #启动iptables
systemctl enable iptables.service  #开启iptables的系统服务，用于自启
iptables -L #列出iptables链
```