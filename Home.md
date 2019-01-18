# 产品介绍

远程访问是阿里云物联网平台对外提供的子功能(即**Link IoT Edge Lite**跨公网**设备上运行的服务**，而不需要设备具备公网独立IP。比如设备部署在杭州，使用4G SIM卡上网，我们借助本软件可以在上海远程SSH登录到设备上。
> 几个典型场景:
> 1. 如果网络正常，MQTT数据链路出现异常(比如设备离线/消息上报丢失等)，开发者可以基于本功能远程SSH登陆到设备上，便于分析故障原因。
1. 假如项目在A城市完成交付，开发者在B城市可以远程SSH/Telnet登陆到设备上进行后期运维，降低出差成本。
1. 为实现内网穿透，传统手段是部署VPN或者使用类似花生壳类似路由器功能，现在只需要设备侧集成本软件就能免费且稳定的远程访问到设备上的系统服务。

# [](https://github.com/alibaba/iot_remote_access/wiki#%E4%BA%A7%E5%93%81%E6%9E%B6%E6%9E%84)产品架构
本产品是阿里云物联网平台**数据上云通道**独立通道**(WebSocket)与阿里云打通提供设备远程运维能力。<br />![image.png](https://cdn.nlark.com/yuque/0/2019/png/209889/1547780489349-920ecb2a-9dc8-4284-9c95-30b12939017d.png#align=left&display=inline&height=451&linkTarget=_blank&name=image.png&originHeight=902&originWidth=1478&size=153971&width=739)
> 需要注意以下几点:
> 1. 建议将本功能作为一个**独立进程**部署在设备上，这样才能保证真正的通道独立。
1. 阿里云物联网平台数据通道不限于MQTT协议，也可以使用CoAP/HTTP等多种协议。详细介绍请参考: [设备多协议链接](https://help.aliyun.com/document_detail/30540.html) 。
1. LInk IoT Edge 开源版本并未整合数据通道，开发者可以根据实际情况，选择适合自己的多语言SDK(C/Android/NodeJS/Java/Python/IOS)完成数据上云，详细介绍请参考: [设备端SDK](https://help.aliyun.com/document_detail/42648.html) 。
1. 为便于嵌入式设备集成，我们也clone了一份[物联网套件c版本SDK](https://github.com/aliyun/iotkit-embedded)并集成了本软件，开发者也可以选择基于[此版本](https://github.com/xiaowenhuyuehu/iotkit-embedded)进行一键编译。

# [](https://github.com/alibaba/iot_remote_access/wiki#%E4%B8%9A%E5%8A%A1%E6%9E%B6%E6%9E%84)业务架构

当前我们提供 2 种方式远程访问设备服务，两种方式各有优劣，对比如下:

| 对比项 | 浏览器方式 | 客户端方式 |
| --- | --- | --- |
| 支持的设备服务类型 | SSH, SFTP, HTTP | SSH, SFTP, HTTP, FTP, ADB, 远程桌面等 |
| 支持的用户操作系统 | Windows/Mac/Linux/Android/IOS 等安装浏览器即可 | Windows/Mac/Ubuntu  |
| 阿里云账户体系 | 用户名+密码 | AccessKey+AccessSecret |
| 创建的设备类型 | 边缘计算网关并创建边缘实例 | 网关或设备，具备三元组即可 |

> 一些概念: 
> 1. AccessKey/AccessSecret的详细介绍: [阿里云访问控制](https://help.aliyun.com/document_detail/28637.html) 。
1. 三元组的详细介绍:  [阿里云物联网平台设备证书](https://help.aliyun.com/document_detail/73729.html) 。


业务架构图:<br />![image.png](https://cdn.nlark.com/yuque/0/2019/png/209889/1547781811841-968fd52b-1037-4463-870c-86b2d64d8d06.png#align=left&display=inline&height=685&linkTarget=_blank&name=image.png&originHeight=1370&originWidth=1918&size=568008&width=959)


# [](https://github.com/alibaba/iot_remote_access/wiki#%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)快速入门
只需要3分钟，即可快速体验本功能。详见: [阿里云IoT远程访问3分钟快速入门](https://github.com/alibaba/iot_remote_access/wiki/%E9%98%BF%E9%87%8C%E4%BA%91IoT%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE3%E5%88%86%E9%92%9F%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)
# [](https://github.com/alibaba/iot_remote_access/wiki#%E8%BD%AF%E4%BB%B6%E4%B8%8B%E8%BD%BD)软件下载
我们提供的软件根据运行环境的不同分为两类，一类是运行在**待提供远程服务**开发者的PC**机上。
## [](https://github.com/alibaba/iot_remote_access/wiki#%E8%AE%BE%E5%A4%87%E4%BE%A7)设备侧
为降低开发者的集成成本，我们提供了常用平台的二进制版本，用户下载后，直接拷贝到板子上，即可运行。对于当前尚未支持的平台，需要开发者基于[源码](https://github.com/alibaba/iot_remote_access)，自行移植。

| Linux(包括Android) | Windows | MacOS |
| --- | --- | --- |
| [ARM V7 软浮点](http://iotedge-packet-daily-build.oss-cn-hangzhou.aliyuncs.com/arm-linux-gnueabi/iot-edge-lite-armv7.tar.gz) | [Win7以上 32位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/Windows%E7%89%88%E6%9C%AC/RemoteAccessDaemon_Win32.zip) | [OSX 10.10以上](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%84%9A%E6%9C%AC/iot_gateway_start_lite.sh) |
| [ARM V7 硬浮点](http://iotedge-packet-daily-build.oss-cn-hangzhou.aliyuncs.com/arm-linux-gnueabihf/iot-edge-lite-armv7-hf.tar.gz) | [Win7以上 64位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/Windows%E7%89%88%E6%9C%AC/RemoteAccessDaemon_Win64.zip) |  |
| [ARM V8](http://iotedge-packet-daily-build.oss-cn-hangzhou.aliyuncs.com/aarch64-linux-gnu/iot-edge-lite-aarch64.tar.gz) |  |  |
| [X64 64位](http://iotedge-packet-daily-build.oss-cn-hangzhou.aliyuncs.com/x86-64-linux-gnu/iot-edge-lite-x86-64.tar.gz) |  |  |

> 一些说明
> 1. 上表会持续更新，默认是最新版本。
1. 如果需要支持新平台，请在github上提issue。
1. 二进制版本不支持用户自定义裁剪，如果需要个性化配置，请参考移植指南。
1. 二进制软件包使用指南，请参考: [二进制软件包使用指南](https:)
1. [阿里云远程连接和远程文件管理功能](https://help.aliyun.com/document_detail/99135.html)依赖设备上的SSH服务，请确保设备的loop 127.0.0.1端口可访问，且开启了SSH服务，如果监听端口不是22，需要手动修改remote_terminal.json的listen_port端口。

## [](https://github.com/alibaba/iot_remote_access/wiki#%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B)远程访问助手
远程访问助手是为了让开发者在个人PC上访问诸如远程桌面，远程ADB，远程Telnet，远程FTP等当前浏览器上尚不支持的设备服务。详细用户请参考: [远程访问助手使用手册](https://github.com/alibaba/iot_remote_access/wiki/%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)

| Linux | Windows | MacOS |
| --- | --- | --- |
| [Ubuntu 64位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux64) | [~~Win7以上 32位~~](http:) | [OSX 10.10以上](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Mac%E7%89%88%E6%9C%AC/%E7%B2%BE%E7%AE%80%E7%89%88/RemoteDebugAssistent_Simple.dmg) |
| [Ubuntu 32位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux32) | [Win7以上 64位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Windows%E7%89%88%E6%9C%AC/%E7%B2%BE%E7%AE%80%E7%89%88/RemoteAccessAssistant_Win64.zip) |  |
| [CentOS 64位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux64) |  |  |
| [CentOS 32位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux32) |  |  |

> 注意:
> 1. Linux版本的远程访问助手，暂时不支持图形化界面操作，命令行启动方式如下:`./iotx_ssh_agent_linux64 -productKey a10nb2Uwq9b -deviceName ecd8508 -domain iot.cn-shanghai.aliyuncs.com -accessKey aaaa -accessSecret bbb -servicePort 22` 开发者需要根据实际情况，修改productKey/deviceName/accessKey/accessSecret/servicePort的值。
1. 远程访问助手版本预计每月迭代一次，可能存在向下兼容性问题，建议关注本页面，保持版本更新。

# [](https://github.com/alibaba/iot_remote_access/wiki#%E7%A7%BB%E6%A4%8D%E6%8C%87%E5%8D%97)移植指南
请参考: [howto-cross-compile.md](https://github.com/alibaba/iot_remote_access/blob/master/docs/howto-cross-compile.md)
# [](https://github.com/alibaba/iot_remote_access/wiki#faq)FAQ
## [](https://github.com/alibaba/iot_remote_access/wiki#%E7%BC%96%E8%AF%91%E7%9B%B8%E5%85%B3)编译相关
* 如何裁剪内存空间?
> 内存分配主要在这个文件: `https://github.com/alibaba/iot_remote_access/blob/master/src/core/remote_terminal.c#L356`

* 能否将libopenssl替换成libmbedtls?
> 不行。因系统依赖的nopoll暂时不支持libmbedtls。

* 依赖哪些第三方库?
> nopoll/openssl

* 依赖哪些系统服务?
> 根据设备需要提供的远程访问服务的不同，比如设备提供SSH远程访问能力，那就需要开启SSH服务。

* 编译碰到问题怎么办?
> 其实主要是第三方库的编译，建议参考[ARM 交叉编译](https://github.com/alibaba/iot_remote_access/blob/master/docs/howto-cross-compile.md)

## [](https://github.com/alibaba/iot_remote_access/wiki#%E4%BA%A7%E5%93%81%E7%9B%B8%E5%85%B3)产品相关
* 是否只能在阿里云ECS上运行远程服务?
> 不是。无平台要求，用户可以直接下载二进制版本，或者源码编译适配更多平台。

* 是否支持Android平台?
> 支持。目前提供arm v7/v8两种版本，不过需要root权限。

* 是否支持Windows平台?
> 支持。可以直接下载x86/x64两种版本的可执行文件。

* 浏览器方案里是否会增加对Telnet的支持?
> 正在规划。

* 浏览器方案里是否会增加对Http服务的支持?
> 正在规划。

* 是否支持远程访问自定义服务?
> 建议开发者通过远程访问助手来实现。

## [](https://github.com/alibaba/iot_remote_access/wiki#%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B%E7%9B%B8%E5%85%B3)远程访问助手相关
* 能否支持同时对多个设备远程访问？
> 暂时不支持。用户可以通过应用多开的方式实现。

