首先，你必须知道的事情。
ASF要开启IPC功能，就需要满足下面的条件
- ASF.json里面的"SteamOwnerID"的值不为0，如果为0。则会在发送命令的时候返回400错误
- 在启动ASF的时候需要带上参数   --server

---

因此我脚本里面出现了两种不同的启动方式，**带** server参数的和**不带**这个参数的
在管理里面，选择项最后面是带**IPC字眼**的就是带server参数启动的。没有的就是不带

![jpg](http://p6x4bu3ct.bkt.clouddn.com/20180421152431774178600.jpg?imageView2/0/format/jpg)

其实也就两个IPC启动项
```
3.添加ArchiSteamFarm到PM2进行 管理 && 启动 && 查看ArchiSteamFarm日志(IPC)


7.screen方式启动ArchiSteamFarm(强烈推荐使用PM2)(IPC)
```
---

另外为了节省撸码的时间，我直接就拷贝了之前检测ASF无server状态的代码，改成了检测ASF开启server状态时候的代码

![JPG](http://p6x4bu3ct.bkt.clouddn.com/20180421152431691633266.jpg?imageView2/0/format/jpg)  
实际上，我这个脚本只是允许你运行一种状态的ASF。
一就是带IPC开启的挂卡，要就是不带IPC开启的挂卡

---

但是注意了，请**不要**选了不带IPC的screen方式启动ASF后，后台了。又去启动一个带IPC的screen方式去启动ASF。  
**这样子玩，ASF应该会报错的！！**

---

在开始版面进入IPC设置

![jpg](http://p6x4bu3ct.bkt.clouddn.com/20180421152431903445017.jpg?imageView2/0/format/jpg)

## IPC地址
安装完ASF之后，IPC地址默认是127.0.0.1  也就是说，本机的外网是连不上的。  
如果你是本地机子就是不用改了，直接开带IPC启动项就行了

如果你是魔法主机，或者是在局域网中的树莓派就需要更改了
这里的IP地址，如果你是比较固定的公网IP地址或者局域网的静态IP参照下面的两种情况改就行了
```
拥有比较固定的公网ip地址
假设我的公网IP地址是110.110.110.110

那么就应该这样子修改

127.0.0.1  ----->  110.110.110.110

这样子就只有110.110.110.110的数据包可以通过IPC，其他的地址都不行
```
```
局域网中的树莓派启用了ASF中的IPC功能
假设局域网中的电脑的静态IP是192.168.1.50

那么就应该这样子修改

127.0.0.1  ------>    192.168.1.50


这样子就只有192.168.1.50的数据包可以通过IPC，其他的地址都不行
```

如果你的公网地址是经常变化的，那么就应该填*
```
假如今天21号的公网IP地址是123.123.123.123，22号的公网IP地址是100.100.100.100

那么就应该这样子改

127.0.0.1    -------->  *

```
这里主要是写给不懂的人看的，懂的人自然懂了。

>还是要提醒一句，不要填0.0.0.0 去代替*
这样子话会报错的

## IPC端口

你爱填那个就填那个啦

只要端口间别冲突就行

**当你改了端口之后会自动杀死占用端口的程序**

在这里值得一提的是腾讯云和阿里云的安全组的端口，虽然非常不建议开全部的端口。。。
但是仅仅出入站开放80，443和IPC访问端口是不够的。因为ASF还会另外开几个动态端口去连接steam那边，导致你不能够正常挂卡，连不上steam。

## IPC密码

不要填写以下类型的密码，会出错的，，，

```
"iiiii"

"eeee"

这一种，最前面是双引号的，最后面也是双引号的这种密码。
```

--- 

通过上面的描述，相信你已经设置好IPC了
接下来就开启IPC功能，进去IPC去设置各种参数或者下达命令了

**下面的操作，请确保你已经在常规启动下，已经把账号的密码给填写了，令牌给输入了再进行。**

![jpg](http://p6x4bu3ct.bkt.clouddn.com/20180421152431774178600.jpg?imageView2/0/format/jpg)

这两个选那个呢？

3 和 7 都是可以的。但是PM2里面的日志模式是输不了令牌的，需要注意这一点，而且要输入的时候还会报错。

我在这里就选择7  screen的方式启动

![jpg](http://p6x4bu3ct.bkt.clouddn.com/20180421152432484445250.jpg?imageView2/0/format/jpg)

这是我现在的设置

接受任何IP的访问

开放的端口是1242

登入密码是 666

打开你的浏览器

输入   装ASF的机子(魔法主机)的ip地址:端口号

譬如我现在

树莓派的IP地址是 192.168.1.162

端口是1242

那么浏览器就应该输入 
```
192.168.1.162:1242
```

![](http://p6x4bu3ct.bkt.clouddn.com/20180421152432597192829.jpg?imageView2/0/format/jpg)

然后输入登陆密码进去就行了

![](http://p6x4bu3ct.bkt.clouddn.com/20180422152432713421509.jpg?imageView2/0/format/jpg)

![](http://p6x4bu3ct.bkt.clouddn.com/20180422152432697512022.jpg?imageView2/0/format/jpg)

![](http://p6x4bu3ct.bkt.clouddn.com/20180422152432699911089.jpg?imageView2/0/format/jpg)

![](http://p6x4bu3ct.bkt.clouddn.com/20180422152432704626724.jpg?imageView2/0/format/jpg)


开发完了IPC的便捷设置，我觉得我就不用去做脚本上面的用户信息修改了。

跟网页相比，体验没得比。而且还算是造轮子。

有什么需要改的数据直接在上面改，改了之后保存就行了。

而且，这个保存会使得ASF自己重启的。

IPC的相关参数使用看这些帖子和官方wiki

https://github.com/JustArchi/ArchiSteamFarm/wiki/IPC

https://github.com/JustArchi/ArchiSteamFarm/wiki/Commands

https://steamcn.com/t187703-1-1

https://steamcn.com/t301016-1-1

[这里还有个IPC的客户端](https://steamcn.com/forum.php?mod=viewthread&tid=330260)

主要看指令和相关参数即可

# 注意

### 使用浏览器打开IPC时报错：Event code: 1006

参考这个帖子 https://steamcn.com/t380682-1-1

主要是广告拦截器的原因，**ublock** 这一类

而Firefox 无论有没有，好像都报错。。。。。


如果是在screen方式启动带IPC功能的ASF ，会使得screen的会话断开，让重启变成自己关闭。

如果是PM2方式启动带IPC功能的ASF，重启之后**可能**会需要你又输入一次令牌，然后因为碰到无法输入的BUG，又变成自己关闭。

如果有必要，请大家自行重启ASF。

而且你还可能会碰到以下的这些问题，都是PM2里面的问题

![](http://p6x4bu3ct.bkt.clouddn.com/2018042233461address%20already%20in%20use-bug.png)

> **already in use**

这个问题只需要关掉ASF，再启动一次就可行了。
![](http://p6x4bu3ct.bkt.clouddn.com/2018042214709asf%20cannot%20read%20keys%20when%20xxxx.png)

> cannot read keys when xxxx

这种问题就是无法输入的bug了。换个方式启动吧。。。。转去用screen吧
