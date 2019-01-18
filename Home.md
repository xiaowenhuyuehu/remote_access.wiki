# 产品介绍

远程访问是阿里云物联网平台对外提供的子功能(即**Link IoT Edge Lite**设备上运行的服务**，而不需要设备具备公网独立IP。比如设备部署在杭州，使用4G SIM卡上网，我们借助本软件可以在上海远程SSH登录到设备上。

> 几个典型场景:
> 1. 如果网络正常，MQTT数据链路出现异常(比如设备离线/消息上报丢失等)，开发者可以基于本功能远程SSH登陆到设备上，便于分析故障原因。

1. 假如项目在A城市完成交付，开发者在B城市可以远程SSH/Telnet登陆到设备上进行后期运维，降低出差成本。
1. 为实现内网穿透，传统手段是部署VPN或者使用类似花生壳类似路由器功能，现在只需要设备侧集成本软件就能免费且稳定的远程访问到设备上的系统服务。

# [](https://github.com/alibaba/iot_remote_access/wiki#%E4%BA%A7%E5%93%81%E6%9E%B6%E6%9E%84)产品架构

本产品是阿里云物联网平台**数据上云通道**独立通道(WebSocket)与阿里云打通提供设备远程运维能力。<br />
![image.png](https://cdn.nlark.com/yuque/0/2019/png/209889/1547791482741-2109dcf7-b30d-4eab-9e9d-83576e292360.png#align=left&display=inline&height=430&linkTarget=_blank&name=image.png&originHeight=860&originWidth=1504&size=148347&width=752#align=left&display=inline&height=427&linkTarget=_blank&originHeight=860&originWidth=1504&width=746)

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
| 支持的用户操作系统 | Windows/Mac/Linux/Android/IOS 等安装浏览器即可 | Windows/Mac/Ubuntu |
| 阿里云账户体系 | 用户名+密码 | AccessKey+AccessSecret |
| 创建的设备类型 | 边缘计算网关并创建边缘实例 | 网关或设备，具备三元组即可 |

> 一些概念:
> 1. AccessKey/AccessSecret的详细介绍: [阿里云访问控制](https://help.aliyun.com/document_detail/28637.html) 。
1. 三元组的详细介绍: [阿里云物联网平台设备证书](https://help.aliyun.com/document_detail/73729.html)。


业务架构图:<br />
![image.png](https://cdn.nlark.com/yuque/0/2019/png/209889/1547781811841-968fd52b-1037-4463-870c-86b2d64d8d06.png#align=left&display=inline&height=685&linkTarget=_blank&name=image.png&originHeight=1370&originWidth=1918&size=568008&width=959#align=left&display=inline&height=533&linkTarget=_blank&originHeight=1370&originWidth=1918&width=746)

# [](https://github.com/alibaba/iot_remote_access/wiki#%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)快速入门

只需要3分钟，即可在Ubuntu/Mac上快速体验本功能。详见: [阿里云IoT远程访问3分钟快速入门](https://github.com/alibaba/iot_remote_access/wiki/%E9%98%BF%E9%87%8C%E4%BA%91IoT%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE3%E5%88%86%E9%92%9F%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8)

# [](https://github.com/alibaba/iot_remote_access/wiki#%E8%BD%AF%E4%BB%B6%E4%B8%8B%E8%BD%BD)软件下载
## [](https://github.com/alibaba/iot_remote_access/wiki#%E8%AE%BE%E5%A4%87%E4%BE%A7)设备侧
为降低开发者的集成成本，我们提供了常用平台的二进制版本，用户下载后，按照部署手册即可快速安装。对于当前尚未支持的平台，需要开发者基于[源码](https://github.com/alibaba/iot_remote_access)，自行移植。

| 操作系统 | 下载链接 | 部署手册 |
| --- | --- | --- |
| <br /><br /> | [ARM v7 软浮点](http://link-iot-edge-packet.oss-cn-shanghai.aliyuncs.com/arm-linux-gnueabi/link-iot-edge-lite-armv7-v1.8.1.tar.gz?spm=a2c4g.11186623.2.16.1e612940D96jT8&file=link-iot-edge-lite-armv7-v1.8.1.tar.gz) | [链接](https://aaa) |
|  | [ARM v7 硬浮点](http://link-iot-edge-packet.oss-cn-shanghai.aliyuncs.com/arm-linux-gnueabihf/link-iot-edge-lite-armv7-hf-v1.8.1.tar.gz?spm=a2c4g.11186623.2.17.1e612940D96jT8&file=link-iot-edge-lite-armv7-hf-v1.8.1.tar.gz) | [链接](https://aaa) |
|  | [ARM v8](http://link-iot-edge-packet.oss-cn-shanghai.aliyuncs.com/aarch64-linux-gnu/link-iot-edge-lite-aarch64-v1.8.1.tar.gz?spm=a2c4g.11186623.2.18.1e612940D96jT8&file=link-iot-edge-lite-aarch64-v1.8.1.tar.gz) | [链接](https://aaa) |
|  | [X86 64 位](http://link-iot-edge-packet.oss-cn-shanghai.aliyuncs.com/x86-64-linux-gnu/link-iot-edge-lite-x86-64-v1.8.1.tar.gz?spm=a2c4g.11186623.2.19.1e612940D96jT8&file=link-iot-edge-lite-x86-64-v1.8.1.tar.gz) | [链接](https://aaa) |
| <br /> | [Win7 以上 32 位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/Windows%E7%89%88%E6%9C%AC/RemoteAccessDaemon_Win32.zip?spm=a2c4g.11186623.2.21.1e612940D96jT8&file=RemoteAccessDaemon_Win32.zip) | [链接](https://aaa) |
|  | [Win7 以上 64 位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/Windows%E7%89%88%E6%9C%AC/RemoteAccessDaemon_Win64.zip?spm=a2c4g.11186623.2.20.1e612940D96jT8&file=RemoteAccessDaemon_Win64.zip) | [链接](https://aaa) |
| MacOS | [OSX 10.10以上](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%84%9A%E6%9C%AC/iot_gateway_start_lite.sh?spm=a2c4g.11186623.2.22.1e612940D96jT8&file=iot_gateway_start_lite.sh) | [链接](https://aaa) |

> 一些说明
> 1. 上表会不定期更新，默认是最新版本。
1. 二进制版本不支持用户自定义裁剪，如果需要个性化配置，请参考源码编译指南


## [](https://github.com/alibaba/iot_remote_access/wiki#%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B)远程访问助手
远程访问助手是为了让开发者在个人PC上访问诸如远程桌面，远程ADB，远程Telnet，远程FTP等当前浏览器上尚不支持的设备服务。详细用户请参考: [远程访问助手使用手册](https://github.com/alibaba/iot_remote_access/wiki/%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)

| 操作系统 | 下载链接 | 使用手册 |
| --- | --- | --- |
| <br /><br /> | [X86 32位命令行版](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux32) | [链接](https://aaa) |
|  | [X86 64位命令行版](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux64) | [链接](https://aaa) |
|  | [X86 32位图形界面版](https://a) | [链接](https://aaa) |
|  | [X86 64位图形界面版](https://aaa) | [链接](https://aaa) |
| Windows | [Win7 以上64位](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Windows%E7%89%88%E6%9C%AC/%E7%B2%BE%E7%AE%80%E7%89%88/RemoteAccessAssistant_Win64.zip) | [链接](https://aaa) |
| MacOS | [OSX 10.10以上](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Mac%E7%89%88%E6%9C%AC/%E7%B2%BE%E7%AE%80%E7%89%88/RemoteDebugAssistent_Simple.dmg) | [链接](https://aaa) |

> 注意:
> 1. 上表会不定期更新，默认是最新版本。

# [](https://github.com/alibaba/iot_remote_access/wiki#%E7%A7%BB%E6%A4%8D%E6%8C%87%E5%8D%97)源码编译指南
## [ARM Linux 交叉编译](https://aa)
## [MIPS Linux 交叉编译](https://aa)
## [X86 Linux 编译](https://aa)
## [MacOS编译](https://aa)
# 常见问题
## [软件包相关](https://aa)
## [源码编译相关]()
## [设备数据上云相关](https://aa)
## [兼容性自测相关]()
## [收费相关]()
# 最佳实践
## [Linux远程SSH连接及远程文件文件管理](https://github.com/xiaowenhuyuehu/remote_access/wiki/)
## [Linux远程Telnet登录](https://github.com/xiaowenhuyuehu/remote_access/wiki/)
## [Windows远程桌面访问](https://github.com/xiaowenhuyuehu/remote_access/wiki/)
## [Android远程ADB调试](https://github.com/xiaowenhuyuehu/remote_access/wiki/)
## [MacOS远程桌面连接](https://github.com/xiaowenhuyuehu/remote_access/wiki/)
## [4G工业路由器远程Web服务](https://github.com/xiaowenhuyuehu/remote_access/wiki/)
## [Linux 内网穿透反向隧道](https://github.com/xiaowenhuyuehu/remote_access/wiki/)
