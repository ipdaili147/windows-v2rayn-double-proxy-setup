# 如何配置VPN，在Windows操作系统上，通过v2rayN实现双层代理？

部分朋友需要为电脑配置全局代理，且使用场景较为多样，这时可以使用 v2rayN。由于市面上购买的许多 Socks5 代理 IP  无法在中国大陆直接访问，您需要先准备好自己的梯子节点，再通过 v2rayN 配置双层代理，将 Socks5 代理流量经梯子节点转发出去。

这边为小伙伴们推荐一下v2的下载链接以及梯子节点

v2下载地址：[https://github.com/2dust/v2rayN/releases](https://github.com/2dust/v2rayN/releases)

云梯：[https://my.ytjscloud.com/auth/login](https://my.ytjscloud.com/auth/login)

## 2. 打开v2rayN，并导入自己的梯子节点

### 2.1 找到梯子网站购买完成后使用他们的链接进行复制

<p align="center">
  <img src="/assets-2/图片6.png" alt="购买梯子" width="80%">
</p>

### 2.2 点击配置项选择从剪切板导入分享链接导入完如下

<p align="center">
  <img src="/assets-2/图片7.png" alt="从剪切板导入分享链接" width="80%">
</p>

这时候咱们的订阅链接已经导入成功了但是这个分组里面还是空的，是不是没导入成功啊，实际上是已经导入好了，不过还没有更新这些数据

### 2.3 更新分组里的订阅数据

按照自己实际需求选择，不使用代理更新也可以哦，例如：【点击订阅分组>更新全部订阅（不通过代理）】

<p align="center">
  <img src="/assets-2/图片8.png" alt="导入订阅链接" width="80%">
</p>

<p align="center">
  <img src="/assets-2/图片9.png" alt="更新分组里的订阅数据" width="80%">
</p>

### 2.4 导入自己购买的ip

#### 2.4.1 点击配置项，按照自己购买的IP支持的协议进行添加

很多ip商直接给出的格式是XXX.XXX.XX.XXX:XXXX:XXXXXXXX:XXXXXXXXXXX很多小伙伴就不知道那部分信息是该填写哪里了最简单的就是按照冒拆分，第一个冒号前为主机，第二个冒号前为端口第三个冒号前为主机，剩下的就是密码了。备注可以按照自己习惯的方式命名就可以。最后在点击确认添加

<p align="center">
  <img src="/assets-2/图片10.png" alt="点击配置项" width="80%">
</p>

<p align="center">
  <img src="/assets-2/图片11.png" alt="输入相关信息" width="80%">
</p>

#### 2.4.2 下拉栏拉到最下面就可以看到自己添加的信息了

<p align="center">
  <img src="/assets-2/图片12.png" alt="查看输入的相关信息" width="80%">
</p>

### 2.5 添加链式分组

#### 2.5.1 点击订阅分组选择里面的订阅分组设置

<p align="center">
  <img src="/assets-2/图片13.png" alt="点击订阅分组选择里面的订阅分组设置" width="80%">
</p>

#### 2.5.2 添加新的订阅分组选择链式代理的前置和落地节点（别名也可以自己取哦）确认即可

<p align="center">
  <img src="/assets-2/图片14.png" alt="选择链式代理的前置和落地节点" width="80%">
</p>

这时候分组就创建好了可以看到分组里面多了一个

<p align="center">
  <img src="/assets-2/图片15.png" alt="链式代理" width="80%">
</p>

### 2.6 把自己的落地节点复制粘贴到链式分组中并启用

#### 2.6.1 选中落地节点并ctrl+c复制，显示复制成功即完成

<p align="center">
  <img src="/assets-2/图片16.png" alt="选中落地节点并ctrl+c复制，显示复制成功即完成" width="80%">
</p>

#### 2.6.2 选择自己创建的订阅分组ctrl+v粘贴到分组内

<p align="center">
  <img src="/assets-2/图片17.png" alt="选择自己创建的订阅分组ctrl+v粘贴到分组内" width="80%">
</p>

#### 2.6.3 选中自己的落地节点按enter键启用

<p align="center">
  <img src="/assets-2/图片18.png" alt="选中自己的落地节点按enter键启用" width="80%">
</p>

### 2.7. 验证自己的ip是否是购买的ip

建议ip查询网站：[www.todetect.cn/ip/](www.todetect.cn)

<p align="center">
  <img src="/assets-2/图片19.png" alt="验证自己的ip是否是购买的ip" width="80%">
</p>

至此v2rayN的教程就结束了

## 相关推荐

了解更多关于 vpn配置/代理IP设置等，如 安卓手机、苹果手机、v2rayN 等操作，可以看下面这篇文档：

[https://ipdaili147.github.io/proxy-docs/#/】](https://ipdaili147.github.io/proxy-docs/#/】)
