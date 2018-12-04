# <a name="68hofp"></a>1. 安装部署
当前我们支持 3 种方式部署远程终端服务，根据不同使用场景，用户可以选择适合的方式进行部署。三种方式的优劣势及适合场景如下:


<div class="bi-table">
  <table>
    <colgroup>
      <col width="82px" />
      <col width="137px" />
      <col width="137px" />
      <col width="207px" />
      <col width="184px" />
    </colgroup>
    <tbody>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p"></div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">优势</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">劣势</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">适合场景</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">规划</div>
        </td>
      </tr>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p">源码编译</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">支持自定义裁剪</div>
          <div data-type="p">支持移植到其他平台</div>
          <div data-type="p">便于排查问题</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">需要解决交叉编译中碰到的各种问题</div>
          <div data-type="p"></div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">对硬件资源及其敏感(flash &gt;= 200KB Mem &gt; 50KB)的嵌入式设备上</div>
          <div data-type="p">使用其他两种方式碰到问题对场合</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">支持C语言版本</div>
          <div data-type="p">支持Go语言版本</div>
          <div data-type="p">开放云端通讯协议</div>
        </td>
      </tr>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p">二进制</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">快速集成</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">无法自定义裁剪</div>
          <div data-type="p">平台支持有限</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">对资源不敏感(flash &gt;= 32MB Mem &gt; 1MB)的硬件设备上</div>
          <div data-type="p">x86/arm v7的Linux/Mac上</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">支持linux/mac版本</div>
          <div data-type="p">支持windows版本</div>
          <div data-type="p">支持android/ios版本</div>
        </td>
      </tr>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p">阿里云</div>
          <div data-type="p">边缘计算</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">零集成成本</div>
          <div data-type="p">开箱即用</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">了解阿里云边缘计算软件包</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">资源非常富足的网关设备上，适合已对接或正在对接阿里云边缘计算的厂商</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">支持看门狗，提高可用性</div>
          <div data-type="p"></div>
        </td>
      </tr>
    </tbody>
  </table>
</div>

## <a name="zek3vh"></a>1.1 源码编译
### <a name="mr3yph"></a>1.1.1 Github
`git clone https://github.com/xiaowenhuyuehu/remote_access.git`
### <a name="bevgsz"></a>1.1.2 源码包

<div class="bi-table">
  <table>
    <colgroup>
      <col width="70px" />
      <col width="106px" />
      <col width="108px" />
      <col width="97px" />
      <col width="270px" />
    </colgroup>
    <tbody>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p">版本号</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">发布日期</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">开发环境</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">下载链接</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">更新内容</div>
        </td>
      </tr>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p">v2.0</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">20181130</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">Linux 64</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">
            <a target="_blank" rel="noopener noreferrer nofollow" href="https://asdf.html" class="bi-link">下载链接</a>
          </div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">功能:</div>
          <ol start="1" data-type="unordered-list">
            <li data-type="list-item" data-list-type="unordered-list">
              <div data-type="p">通道复用以支持多终端同时调试;</div>
            </li>
            <li data-type="list-item" data-list-type="unordered-list">
              <div data-type="p">代码优化，以降低内存消耗。</div>
            </li>
            <li data-type="list-item" data-list-type="unordered-list">
              <div data-type="p">删除冗余代码。</div>
            </li>
          </ol>
          <div data-type="p">Bugfix:</div>
          <ol start="1" data-type="unordered-list">
            <li data-type="list-item" data-list-type="unordered-list">
              <div data-type="p">偶现报文解析错误。</div>
            </li>
          </ol>
        </td>
      </tr>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p">v1.0</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">20180330</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">Linux 64</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">已不推荐使用。</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">功能:</div>
          <ol start="1" data-type="unordered-list">
            <li data-type="list-item" data-list-type="unordered-list">
              <div data-type="p">支持单Session远程登录。</div>
            </li>
          </ol>
        </td>
      </tr>
    </tbody>
  </table>
</div>

### <a name="lq5xbh"></a>1.1.3 编译方法
以下基于 Ubuntu 进行演示，如需交叉编译，详细步骤请参考[Github](https://github.com/xiaowenhuyuehu/remote_access)上的介绍。
* 安装scons
`sudo apt-get install -y scons`


![image.png | left | 747x233](https://cdn.nlark.com/lark/0/2018/png/16055/1542597989659-49fda19f-17eb-4cd0-9de2-c85956727f2a.png "")

* 编译
`scons`


![image.png | left | 747x371](https://cdn.nlark.com/lark/0/2018/png/16055/1542597845012-395b917d-4167-43ff-9ffb-a10828f0c3d3.png "")

编译完成后，会生成 2 个二进制文件，一个是静态链接版本，一个是动态链接版本，前者适合在flash充足的设备上部署，后者适合在资源受限的嵌入式设备上部署。


![image.png | left | 747x308](https://cdn.nlark.com/lark/0/2018/png/16055/1542598084602-22208ffc-e8b5-4044-8bc0-be9686269d29.png "")

### <a name="i92vyd"></a>1.1.4 运行方法
我们使用阿里云物联网平台上的设备证书，请参考[这里](https://help.aliyun.com/document_detail/73729.html?spm=a2c4g.11174283.6.584.5fd91668DmxBzt)的流程，新建设备后获取设备证书。
`./RemoteTerminalDaemon_static ProductKey DeviceName DeviceSecret`
或者修改当前目录下的 remote\_terminal.json 文件，修改其中的product\_key device\_name device\_secret。具体配置文件的含义，请参考: [链接](#g38koi)


![image.png | left | 747x317](https://cdn.nlark.com/lark/0/2018/png/16055/1542598655635-954409d6-e7ca-41a3-be11-2f424278bda4.png "")

注意，这里的 ProductKey DeviceName DeviceSecret 需要换成真实的值。


![image.png | left | 747x293](https://cdn.nlark.com/lark/0/2018/png/16055/1542598578035-17df7e8b-1559-4182-9c6a-d7e6a4b65039.png "")


## <a name="k40dwp"></a>1.2 二进制下载
当前仅提供x86和arm版本供用户下载使用，其他平台需要用户手动编译适配。

|  | Linux X86\_64 (Ubuntu 16.04.5) | ARM\_V7 | MacOS  |
| --- | --- | --- | --- |
| v2.0 | [点击下载](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/Ubuntu%E7%89%88/RemoteAccessTerminal_Ubuntu_64_20181202.tar.gz) | 点击下载 | [点击下载](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/MacOS%E7%89%88/RemoteAccessTerminal_Macos_20181202.tar.gz) |

以下以Ubuntu 版本为例，展示如何使用二进制包。
### <a name="ozvakz"></a>1.2.1 安装方法
* 下载二进制后，将二进制解压缩到任意目录，假设是/home/yuehu/:
`tar zxvf remote_access_device_v2.0.tar.gz -C /home/yuehu`
* 进入到目录后，修改文件可执行权限:
 `cd /home/yuehu/remote_access_device_v2.0 && chmod +x RemoteTerminalDaemon_static`
### <a name="l447fq"></a>1.2.2 运行方法
我们使用阿里云物联网平台上的设备证书，请参考[这里](https://help.aliyun.com/document_detail/73729.html?spm=a2c4g.11174283.6.584.5fd91668DmxBzt)的流程，新建设备后获取设备证书。
`./RemoteTerminalDaemon_static ProductKey DeviceName DeviceSecret`
或者修改当前目录下的 `remote_terminal.json` 文件，修改其中的`product_key device_name device_secret`。具体配置文件的含义，请参考: [链接](#g38koi)


![image.png | left | 747x317](https://cdn.nlark.com/lark/0/2018/png/16055/1542598655635-954409d6-e7ca-41a3-be11-2f424278bda4.png "")

注意，这里的 ProductKey DeviceName DeviceSecret 需要换成真实的值。


![image.png | left | 747x293](https://cdn.nlark.com/lark/0/2018/png/16055/1542598578035-17df7e8b-1559-4182-9c6a-d7e6a4b65039.png "")

## <a name="b1rpxw"></a>1.3 基于阿里云IoT边缘计算
### <a name="p26dwe"></a>1.3.1 创建边缘实例
* 登陆到阿里云物联网平台，选择[边缘实例页面](https://iot.console.aliyun.com/edge_groups)


![image.png | left | 827x211](https://cdn.nlark.com/lark/0/2018/png/16055/1542695379109-b467a85f-8ded-40fd-8d48-bf42d79a80d0.png "")

* 创建实例并绑定已存在的网关或新建网关
具体边缘实例的使用方法，可以参考(仅创建边缘实例即可): [链接](https://help.aliyun.com/document_detail/85425.html?spm=a2c4g.11174283.6.550.62b82f21FjM4Zz)


![image.png | left | 827x330](https://cdn.nlark.com/lark/0/2018/png/16055/1542696156330-bc863852-5d22-4072-9be2-ea45d401b022.png "")



![image.png | left | 827x268](https://cdn.nlark.com/lark/0/2018/png/16055/1542696181570-d1e130ea-83c5-4521-bd7a-13180a126f80.png "")

注意，创建完成后，我们需要在实例列表中找到刚创建的实例，获取其设备证书，以完成接下来边缘网关的启动。


![image.png | left | 827x201](https://cdn.nlark.com/lark/0/2018/png/16055/1542696211287-1d817897-b681-4b76-9946-4b363b119e9e.png "")


下图中的红色部分，即为我们启动网关时需要的三元组: ProductKey, DeviceName, DeviceSecret。



![image.png | left | 827x258](https://cdn.nlark.com/lark/0/2018/png/16055/1542696267673-019380b9-95d1-49cc-aeb7-746121566f6e.png "")


### <a name="sn5ncg"></a>1.3.2 启动边缘计算docker
详细请参考阿里云物联网，[搭建边缘环境帮助页](https://help.aliyun.com/document_detail/85389.html?spm=a2c4g.11186623.6.549.517578c7pVS2eR)。假设在Ubuntu下，我们可以执行以下命令:
```plain
1. 获取脚本
wget http://aliyun-iotedge.oss-cn-hangzhou.aliyuncs.com/link-iot-edge.sh

2. 启动镜像
./link-iot-edge.sh {version} {ProductKey} {DeviceName} {DeviceSecret}

请将{version}替换为需要的Docker镜像版本号，此处替换为v1.8及以上。
请将{ProductKey} {ProductKey} {DeviceSecret}替换为1.3.1 中的三元组信息。
在例子里，即为:
./link-iot-edge.sh v1.8 a1XQB2Jlx5w yuehu_rdbg croxLovzIRFwH0RRRRRRRRRRRRR
```

### <a name="imdeqn"></a>1.3.3 验证是否运行成功
* 在物联网平台，可以看到边缘实例状态已经是上线:


![image.png | left | 827x385](https://cdn.nlark.com/lark/0/2018/png/16055/1542696964349-c9875ee1-c27d-4d48-8f30-ab16136e1a22.png "")


# <a name="uyovvm"></a>2. 远程访问
在部署完成后，我们来演示如何使用使用远程访问功能，目前总体分为 2 种方式，一种是浏览器登陆，另一种是在PC机上安装客户端来使用，两者的优劣势及适合场景如下:

<div class="bi-table">
  <table>
    <colgroup>
      <col width="71px" />
      <col width="182px" />
      <col width="240px" />
      <col width="170px" />
    </colgroup>
    <tbody>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p"></div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">优势</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">劣势</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">适合场景</div>
        </td>
      </tr>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p">浏览器</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">用户零使用成本，随时随地打开即用</div>
          <div data-type="p">支持Chrome/IE/Firefox等主流浏览器</div>
          <div data-type="p">支持桌面版和移动终端</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">目前仅支持远程SSH登陆和SFTP协议的远程文件管理</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">仅需要使用SSH/SFTP进行远程访问的场景</div>
        </td>
      </tr>
      <tr height="34px">
        <td rowspan="1" colSpan="1">
          <div data-type="p">客户端</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">几乎支持所有远程访问协议: SSH / SFTP/ FTP / TELNET / windows远程桌面 / android adb 等。 </div>
          <div data-type="p"></div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">用户需要根据不同操作系统下载专用软件</div>
          <div data-type="p">目前仅支Windows/Mac/Ubuntu </div>
          <div data-type="p">桌面版，手机等终端不支持</div>
        </td>
        <td rowspan="1" colSpan="1">
          <div data-type="p">习惯SecureCRT/Putty/WinSCP等桌面版工具的用户</div>
          <div data-type="p">需要访问除SSH/SFTP</div>
          <div data-type="p">服务外的其他服务</div>
          <div data-type="p"></div>
        </td>
      </tr>
    </tbody>
  </table>
</div>

## <a name="oa96qk"></a>2.1 基于阿里云物联网平台
当前仅在物联网平台上的边缘计算页面上有露出，所以需要用户参考[ 1.3 ](#p26dwe)的流程在云端创建好边缘分组。
### <a name="rs1xna"></a>2.1.1 远程SSH登陆
<span data-type="color" style="color:#FA541C"><strong>注意，本功能需要设备上有 SSH 服务，否者无法使用。</strong></span>
* 边缘网关上线后，在边缘分组详情里，找到该网关，点击 远程控制台 按钮:


![image.png | left | 827x371](https://cdn.nlark.com/lark/0/2018/png/16055/1542702136669-2dbe6b6d-78db-4a09-b3a0-5be24c48dac8.png "")

* 输入设备上的linux系统用户名和密码，如同在局域网中SSH访问一样:


![image.png | left | 747x413](https://cdn.nlark.com/lark/0/2018/png/16055/1543889109735-c82745f6-bd49-4fde-a6ad-bd20f6dba99e.png "")

* 若用户名密码校验成功，则会跳转到远程SSH的页面:


![image.png | left | 747x414](https://cdn.nlark.com/lark/0/2018/png/16055/1543889139815-d228ca44-c6a1-4291-b4c1-7cda28a94da4.png "")

* 此时可以在终端页面上执行系统所支持的各种命令，包括vim/vi/top等交互式命令:


![image.png | left | 747x414](https://cdn.nlark.com/lark/0/2018/png/16055/1543889478851-e4f6b0d4-5c27-4534-83a3-7db88b8c492b.png "")


注意，若页面超过 30 分钟未有任何操作，则页面会自动退出，用户需要重新登陆以使用调试功能。
### <a name="nh2ezl"></a>2.1.2 远程SFTP文件管理
<span data-type="color" style="color:#FA541C"><strong>注意，本功能需要设备上有 SSH 服务，否者无法使用。</strong></span>
* 边缘网关上线后，在边缘分组详情里，找到该网关，点击 远程文件管理 按钮:


![image.png | left | 827x369](https://cdn.nlark.com/lark/0/2018/png/16055/1542702712340-a7548ea6-634a-4b06-8bbe-089a0c4f9960.png "")


* 输入设备上的linux系统用户名和密码，如同在局域网中SSH访问一样:


![image.png | left | 747x406](https://cdn.nlark.com/lark/0/2018/png/16055/1543889366955-c7c27101-0c33-44fc-9a74-c0bb30cabaae.png "")


* 若用户名密码校验成功，则会跳转到远程文件管理的页面:


![image.png | left | 747x463](https://cdn.nlark.com/lark/0/2018/png/16055/1543889311173-28764a67-7b56-4135-ac64-a60bc167f298.png "")

如上图显示，我们提供远程目录浏览，文件下载，文件上传，文件(夹)删除及创建等基础功能以满足用户需要。以下我们演示用户常用的文件下载及上传功能:
* 文件下载:


![image.png | left | 827x271](https://cdn.nlark.com/lark/0/2018/png/16055/1542702985144-d2f3d90e-04b1-45f9-ba2d-e3251c21de3f.png "")


* 文件上传:


![image.png | left | 827x288](https://cdn.nlark.com/lark/0/2018/png/16055/1542703023136-4e0fb67f-8557-4590-8f14-f7103b2abe5a.png "")


注意，若页面超过 30 分钟未有任何操作，则页面会自动退出，用户需要重新登陆以使用文件管理功能。
## <a name="uwtulu"></a>2.2 基于阿里云IoT远程访问助手

目前仅支持以下平台，其他平台陆续更新中。

| ​ | Ubuntu 16 64位 | Windows 64位 | MacOS  |
| :--- | :--- | :--- | :--- |
| v2.0 | [​点击下载​](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux64) | [​点击下载​](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Windows%E7%89%88%E6%9C%AC/%E7%B2%BE%E7%AE%80%E7%89%88/RemoteTerminalAssistent_sample_Release.7z) | [​点击下载​](http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Mac%E7%89%88%E6%9C%AC/%E7%B2%BE%E7%AE%80%E7%89%88/RemoteDebugAssistent_Simple_PreRelease.dmg) |

### <a name="g3x6ea"></a>2.2.1 远程SSH登陆
<span data-type="color" style="color:#FA541C"><strong>注意，本功能需要设备上有 SSH 服务，否者无法使用。</strong></span>
* 打开远程访问助手后，输入待访问的设备三元组:


![image.png | left | 827x564](https://cdn.nlark.com/lark/0/2018/png/16055/1543842884730-789a3ebc-c731-49d4-841c-3c8ab65143e1.png "")

* 使用第三方工具，访问本地(<span data-type="color" style="color:#FA541C"><strong>127.0.0.1</strong></span>)的指定端口，如上图所示为7777，注意<span data-type="color" style="color:#FA541C"><strong>端口可能是不是固定的</strong></span>。


![image.png | left | 827x697](https://cdn.nlark.com/lark/0/2018/png/16055/1543843120335-21289676-252d-4d79-990d-c7cd2026e358.png "")

* 输入设备上的linux系统用户名密码后，即可访问设备的SSH服务。


![image.png | left | 827x760](https://cdn.nlark.com/lark/0/2018/png/16055/1543843183671-1e12dfa1-c26e-4f56-a2ba-6f015da07782.png "")


### <a name="mp8smu"></a>2.2.2 远程SFTP文件管理
<span data-type="color" style="color:#FA541C"><strong>注意，本功能需要设备上有 SSH 服务，否者无法使用。</strong></span>
参考[远程登录](#g3x6ea)中，输入远程设备的三元组，使用WinSCP或其他SFTP工具，即可访问设备的SFTP服务。


![image.png | left | 827x451](https://cdn.nlark.com/lark/0/2018/png/16055/1543842745343-08ac777b-34ae-4d62-afbc-ff944ee40256.png "")


### <a name="hhdcsq"></a>2.2.3 远程FTP文件管理
<span data-type="color" style="color:#FA541C"><strong>注意，本功能需要设备上有 FTP 服务，否者无法使用。</strong></span>
* 需要先修改设备侧的 `remote_terminal.json` 配置文件的 listen\_port 项为实际FTP服务端口，默认为21.
```plain
{
	"cloud_ip": "pre-backend-iotx-remote-debug.aliyun.com",
	"cloud_port": "443",
	"cert_path": "root.pem",
	"is_tls_on": 1,
	"is_debug_on": 0,
	"listen_port": 21,
	"listen_ip": "127.0.0.1",
	"product_key": "a1XQB2Jlx5w",
	"device_name": "yuehu_rdbg",
	"device_secret": "croxLovzIRFwH0jrdR0DzC1BZIRYJe2M"
}
```
* 重启远程访问服务，请参考[1.2.2](#i92vyd)中的方法:
```plain
./RemoteTerminalDaemon_static ProductKey DeviceName DeviceSecret

注意，ProductKey DeviceName DeviceSecret 需要替换为真实值。
```
* 打开远程访问助手，输入上面的三元组:


![image.png | left | 827x564](https://cdn.nlark.com/lark/0/2018/png/16055/1543886705303-387dc173-d6ad-4dac-a632-009bc7b98480.png "")

* 使用第三方FTP工具，比如WinSCP来使用，注意Protocol中需要选择为FTP协议。


![image.png | left | 827x487](https://cdn.nlark.com/lark/0/2018/png/16055/1543886825427-45cc0f11-4dd6-423b-8af1-9dc689526576.png "")


### <a name="fh50yr"></a>2.2.4 远程TELNET登陆
<span data-type="color" style="color:#FA541C"><strong>注意，本功能需要设备上有 TELNET 服务，否者无法使用。</strong></span>
* 需要先修改设备侧的 `remote_terminal.json` 配置文件的 listen\_port 项为实际TELNET服务端口，默认为23.
```plain
{
	"cloud_ip": "pre-backend-iotx-remote-debug.aliyun.com",
	"cloud_port": "443",
	"cert_path": "root.pem",
	"is_tls_on": 1,
	"is_debug_on": 0,
	"listen_port": 21,
	"listen_ip": "127.0.0.1",
	"product_key": "a1XQB2Jlx5w",
	"device_name": "yuehu_rdbg",
	"device_secret": "croxLovzIRFwH0jrdR0DzC1BZIRYJe2M"
}
```
* 重启远程访问服务，请参考[1.2.2](#i92vyd)中的方法:
```plain
./RemoteTerminalDaemon_static ProductKey DeviceName DeviceSecret

注意，ProductKey DeviceName DeviceSecret 需要替换为真实值。
```
* 打开远程访问助手，输入上面的三元组:


![image.png | left | 827x564](https://cdn.nlark.com/lark/0/2018/png/16055/1543886705303-387dc173-d6ad-4dac-a632-009bc7b98480.png "")

* 使用第三方Telnet Client工具，比如Putty来使用，注意Protocol中需要选择为Telnet协议。


![image.png | left | 827x798](https://cdn.nlark.com/lark/0/2018/png/16055/1543886956446-ccb2fb3c-3ede-43cd-bc56-83a07aa936c3.png "")


### <a name="kxswnv"></a>2.2.5 远程WINDOWS桌面访问
敬请期待。
### <a name="8umgmn"></a>2.2.6 远程ANDROID ADB访问
敬请期待。
# <a name="abqedu"></a>3. FAQ
## <a name="f1w7rg"></a>3.1 设备侧
### <a name="ty1kol"></a>3.1.1 资源消耗有多大?
官方开源未裁剪版本，需要占用 Flash 148K 字节，内存 30K 字节，仅依赖 openssl 和 nopoll 库。
### <a name="agsohc"></a>3.1.2 能支持哪些OS?
支持Linux/Android/MacOS/Windows等。
### <a name="d2azbg"></a>3.1.3 怎样进行交叉编译?
请参考交叉编译手册。
### <a name="rn1sag"></a>3.1.4 如何裁剪内存空间?
请参考Github内存裁剪方法。
### <a name="g38koi"></a>3.1.5 配置文件怎么配置?
配置文件主要是指定了云端的IP/端口, 本地需要监听的服务IP/端口及日志等级等，配置文件整体是符合JSON格式的。具体内容如下:
```
{
//连接云端的ip或者url，请勿修改。
	"cloud_ip": "backend-iotx-remote-debug.aliyun.com",     
//连接云端的端口，请勿修改。  
	"cloud_port": "443",              
//TSL握手需要的根证书存储路径，无需修改。
	"cert_path": "root.pem",          
//当前阶段该值为0，表示不加密，请勿修改。
	"is_tls_on": 1,      
//是否打开调试模式，可以填0或者1，调试模式下，有更丰富的打印信息.               
	"is_debug_on": 0,            
//监听本地的端口号，一般为需要代理的服务端口号，比如SSH为22，telnet为21，ftp为23等。       
	"listen_port": 22,                  
//监听代理服务的IP号，一般为localhost的IP地址.
	"listen_ip": "127.0.0.1",        
//阿里云IoT物联网平台上的ProductKey，具体请参考: https://help.aliyun.com/document_detail/73729.html?spm=a2c4g.11174283.6.584.5fd91668DmxBzt   
	"product_key": "a1NCDGc4Lkw",
//阿里云IoT物联网平台上的DeviceName，具体请参考: https://help.aliyun.com/document_detail/73729.html?spm=a2c4g.11174283.6.584.5fd91668DmxBzt         
	"device_name": "yuehu_gateway",     
//阿里云IoT物联网平台上的DeviceSecret，具体请参考: https://help.aliyun.com/document_detail/73729.html?spm=a2c4g.11174283.6.584.5fd91668DmxBzt         
	"device_secret": "6X8bMz4GeeqTrx4cX66DYts1udwkxWhU"   
}

product_key device_name device_secret 既可以通过命令行传递，也可以通过配置文件配置，前者优先级最高。
```
注意配置文件不支持热更新，修改配置文件后，请__<span data-type="color" style="color:#FA541C">手动重启远程调试服务进程</span>__。
## <a name="94gdvd"></a>3.2 物联网平台侧
### <a name="q1f9nq"></a>3.2.1 访问入口在哪?
阿里云物联网平台->边缘计算->边缘实例->网关->操作->远程控制台。


![image.png | left | 747x377](https://cdn.nlark.com/lark/0/2018/png/16055/1543887865631-d8d6ed16-3993-4b98-b601-0b701b0c4694.png "")

### <a name="qpoggu"></a>3.2.2 文件管理基于什么协议?
SFTP协议，详细请参考: [https://www.ssh.com/ssh/sftp/](https://www.ssh.com/ssh/sftp/)
### <a name="5qi9dh"></a>3.2.3 远程登陆只能使用SSH协议?
当前通过页面访问的只支持SSH协议，其他协议请使用远程访问助手。
## <a name="wzbkfn"></a>3.3 远程登录助手侧
### <a name="1lv7dg"></a>3.3.1 目前支持哪些平台?
目前已支持Windows/Mac/Ubuntu等平台。
### <a name="w7ychi"></a>3.3.2 为何访问本地端口失败?
本地端口可能是变化的，每次开启都不一样，需要确认端口号正确。

## <a name="ot55xc"></a>4. 联系我们
如果以上解决不了您碰到的问题，欢迎通过以下途径向我们反馈:
钉钉群搜索: 23115744 


![image.png | left | 726x1074](https://cdn.nlark.com/lark/0/2018/png/16055/1543888421293-6d68f80c-7ba6-43c6-8777-c1cceb05d84d.png "")

