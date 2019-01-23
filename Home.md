<h1>产品介绍</h1>
<p>远程访问是阿里云物联网平台对外提供的子功能(即<strong>Link IoT Edge Lite</strong>版本)，可以帮助开发者<strong>跨公网</strong>访问<strong>设备上运行的服务</strong>，而不需要设备具备公网独立IP。比如设备部署在杭州，使用4G SIM卡上网，我们借助本软件可以在上海远程SSH登录到设备上。</p>
<p><br /></p>
<blockquote>
  <p>几个典型场景:</p>
  <ol style="padding-left: 2em;">
    <li>如果网络正常，MQTT数据链路出现异常(比如设备离线/消息上报丢失等)，开发者可以基于本功能远程SSH登陆到设备上，便于分析故障原因。</li>
    <li>假如项目在A城市完成交付，开发者在B城市可以远程SSH/Telnet登陆到设备上进行后期运维，降低出差成本。</li>
    <li>为实现内网穿透，传统手段是部署VPN或者使用类似花生壳类似路由器功能，现在只需要设备侧集成本软件就能免费且稳定的远程访问到设备上的系统服务。</li>
  </ol>
</blockquote>
<p><br /></p>
<h1 id="bc04b5f6"><a href="https://github.com/alibaba/iot_remote_access/wiki#%E4%BA%A7%E5%93%81%E6%9E%B6%E6%9E%84" target="_blank"></a>产品架构</h1>
<p><br /></p>
<p>本产品是阿里云物联网平台<strong>数据上云通道</strong>(MQTT)的有力补充，使用另外一条<strong>独立通道</strong>(WebSocket)与阿里云打通提供设备远程运维能力。</p>
<p><br /></p>
<p><img alt="image.png" src="https://cdn.nlark.com/yuque/0/2019/png/209889/1547791482741-2109dcf7-b30d-4eab-9e9d-83576e292360.png#align=left&amp;display=inline&amp;height=430&amp;linkTarget=_blank&amp;name=image.png&amp;originHeight=860&amp;originWidth=1504&amp;size=148347&amp;width=752" style="max-width: 600px; width: 752px;" /></p>
<p><br /></p>
<blockquote>
  <p>需要注意以下几点:</p>
  <ol style="padding-left: 2em;">
    <li>建议将本功能作为一个<strong>独立进程</strong>部署在设备上，这样才能保证真正的通道独立。</li>
    <li>阿里云物联网平台数据通道不限于MQTT协议，也可以使用CoAP/HTTP等多种协议。详细介绍请参考: <a href="https://help.aliyun.com/document_detail/30540.html" target="_blank">设备多协议链接</a> 。</li>
    <li>LInk IoT Edge 开源版本并未整合数据通道，开发者可以根据实际情况，选择适合自己的多语言SDK(C/Android/NodeJS/Java/Python/IOS)完成数据上云，详细介绍请参考: <a href="https://help.aliyun.com/document_detail/42648.html" target="_blank">设备端SDK</a> 。</li>
    <li>为便于嵌入式设备集成，我们也clone了一份<a href="https://github.com/aliyun/iotkit-embedded" target="_blank">物联网套件c版本SDK</a>并集成了本软件，开发者也可以选择基于<a href="https://github.com/xiaowenhuyuehu/iotkit-embedded" target="_blank">此版本</a>进行一键编译。</li>
  </ol>
</blockquote>
<h1 id="d41d8cd9"><br /></h1>
<h1 id="5a5451b5">业务架构</h1>
<p><br /></p>
<p>当前我们提供 2 种方式远程访问设备服务，两种方式各有优劣，对比如下:</p>
<table class="lake-table" style="width: 721px;">
  <colgroup>
    <col width="152">
    </col>
    <col width="258">
    </col>
    <col width="310">
    </col>
  </colgroup>
  <tbody>
    <tr>
      <td style="background-color: #91D5FF;">
        <p>对比项</p>
      </td>
      <td style="background-color: #91D5FF;">
        <p>浏览器方式</p>
      </td>
      <td style="background-color: #91D5FF;">
        <p>客户端方式</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>支持的设备服务类型</p>
      </td>
      <td>
        <p>SSH, SFTP, HTTP</p>
      </td>
      <td>
        <p>SSH, SFTP, HTTP, FTP, ADB, 远程桌面等</p>
      </td>
    </tr>
    <tr>
      <td style="background-color: #F5F5F5;">
        <p>支持的用户操作系统</p>
      </td>
      <td style="background-color: #F5F5F5;">
        <p>Windows/Mac/Linux/Android/IOS 等安装浏览器即可</p>
      </td>
      <td style="background-color: #F5F5F5;">
        <p>Windows/Mac/Ubuntu </p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p>阿里云账户体系</p>
      </td>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p>用户名+密码</p>
      </td>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p>AccessKey+AccessSecret</p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p>创建的设备类型</p>
      </td>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p>边缘计算网关并创建边缘实例</p>
      </td>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p>网关或设备，具备三元组即可</p>
      </td>
    </tr>
  </tbody>
</table>
<blockquote>
  <p>一些概念: </p>
  <ol>
    <li>AccessKey/AccessSecret的详细介绍: <a href="https://help.aliyun.com/document_detail/28637.html" target="_blank">阿里云访问控制</a> 。</li>
    <li>三元组的详细介绍:  <a href="https://help.aliyun.com/document_detail/73729.html" target="_blank">阿里云物联网平台设备证书</a> 。</li>
  </ol>
</blockquote>
<p><br /></p>
<p>业务架构图:</p>
<p><img alt="image.png" src="https://cdn.nlark.com/yuque/0/2019/png/209889/1547781811841-968fd52b-1037-4463-870c-86b2d64d8d06.png#align=left&amp;display=inline&amp;height=685&amp;linkTarget=_blank&amp;name=image.png&amp;originHeight=1370&amp;originWidth=1918&amp;size=568008&amp;width=959" style="max-width: 600px; width: 959px;" /></p>
<p><br /></p>
<p><br /></p>
<h1 id="e11d9bba"><a href="https://github.com/alibaba/iot_remote_access/wiki#%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8" target="_blank"></a>快速入门</h1>
<p><br /></p>
<p>只需要3分钟，即可在Ubuntu/Mac上快速体验本功能。详见: <a href="https://github.com/alibaba/iot_remote_access/wiki/%E9%98%BF%E9%87%8C%E4%BA%91IoT%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE3%E5%88%86%E9%92%9F%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8" target="_blank">阿里云IoT远程访问3分钟快速入门</a></p>
<p><br /></p>
<h1 id="8733b8fe"><a href="https://github.com/alibaba/iot_remote_access/wiki#%E8%BD%AF%E4%BB%B6%E4%B8%8B%E8%BD%BD" target="_blank"></a>软件下载</h1>
<h2 id="85f088b6">设备侧</h2>
<p><br /></p>
<p>为降低开发者的集成成本，我们提供了常用平台的二进制版本，用户下载后，按照部署手册即可快速安装。对于当前尚未支持的平台，需要开发者基于<a href="https://github.com/alibaba/iot_remote_access" target="_blank">源码</a>，自行移植。</p>
<table class="lake-table" style="width: 657px;">
  <colgroup>
    <col width="176">
    </col>
    <col width="240">
    </col>
    <col width="240">
    </col>
  </colgroup>
  <tbody>
    <tr>
      <td style="background-color: #91D5FF;">
        <p>操作系统</p>
      </td>
      <td style="background-color: #91D5FF;">
        <p>下载链接</p>
      </td>
      <td style="background-color: #91D5FF;">
        <p>部署手册</p>
      </td>
    </tr>
    <tr>
      <td rowspan="4" colspan="1">
        <p><br /></p>
        <p><br /></p>
        <p>Linux/Android</p>
      </td>
      <td>
        <p><a href="http://link-iot-edge-packet.oss-cn-shanghai.aliyuncs.com/arm-linux-gnueabi/link-iot-edge-lite-armv7-v1.8.1.tar.gz?spm=a2c4g.11186623.2.16.1e612940D96jT8&amp;file=link-iot-edge-lite-armv7-v1.8.1.tar.gz" target="_blank">ARM v7 软浮点</a></p>
      </td>
      <td>
        <p><a href="https://www.yuque.com/yuehu/link_iot_edge_lite/yrtgp0" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td style="background-color: #F5F5F5;">
        <p><a href="http://link-iot-edge-packet.oss-cn-shanghai.aliyuncs.com/arm-linux-gnueabihf/link-iot-edge-lite-armv7-hf-v1.8.1.tar.gz?spm=a2c4g.11186623.2.17.1e612940D96jT8&amp;file=link-iot-edge-lite-armv7-hf-v1.8.1.tar.gz" target="_blank">ARM v7 硬浮点</a></p>
      </td>
      <td>
        <p><a href="https://www.yuque.com/yuehu/link_iot_edge_lite/yrtgp0" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p><a href="http://link-iot-edge-packet.oss-cn-shanghai.aliyuncs.com/aarch64-linux-gnu/link-iot-edge-lite-aarch64-v1.8.1.tar.gz?spm=a2c4g.11186623.2.18.1e612940D96jT8&amp;file=link-iot-edge-lite-aarch64-v1.8.1.tar.gz" target="_blank">ARM v8</a></p>
      </td>
      <td colspan="1">
        <p><a href="https://www.yuque.com/yuehu/link_iot_edge_lite/yrtgp0" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p><a href="http://link-iot-edge-packet.oss-cn-shanghai.aliyuncs.com/x86-64-linux-gnu/link-iot-edge-lite-x86-64-v1.8.1.tar.gz?spm=a2c4g.11186623.2.19.1e612940D96jT8&amp;file=link-iot-edge-lite-x86-64-v1.8.1.tar.gz" target="_blank">X86 64 位</a></p>
      </td>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p><a href="https://www.yuque.com/yuehu/link_iot_edge_lite/avuqtq" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" rowspan="2" style="background-color: #FFFFFF;">
        <p><br /></p>
        <p>Windows</p>
        <p><br /></p>
      </td>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p><a href="http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/Windows%E7%89%88%E6%9C%AC/RemoteAccessDaemon_Win32.zip?spm=a2c4g.11186623.2.21.1e612940D96jT8&amp;file=RemoteAccessDaemon_Win32.zip" target="_blank">Win7 以上 32 位</a></p>
      </td>
      <td colspan="1">
        <p><a href="https://www.yuque.com/yuehu/link_iot_edge_lite/qbsh53" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p><a href="http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/Windows%E7%89%88%E6%9C%AC/RemoteAccessDaemon_Win64.zip?spm=a2c4g.11186623.2.20.1e612940D96jT8&amp;file=RemoteAccessDaemon_Win64.zip" target="_blank">Win7 以上 64 位</a></p>
      </td>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p><a href="https://www.yuque.com/yuehu/link_iot_edge_lite/qbsh53" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p>MacOS</p>
      </td>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p><a href="http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%AE%BE%E5%A4%87%E4%BE%A7%E5%8F%AF%E6%89%A7%E8%A1%8C%E7%A8%8B%E5%BA%8F/MacOS%E7%89%88/iot-edge-macos.tar.gz" target="_blank">OSX 10.10以上</a></p>
      </td>
      <td colspan="1">
        <p><a href="https://www.yuque.com/yuehu/link_iot_edge_lite/puyxgu" target="_blank">链接</a></p>
      </td>
    </tr>
  </tbody>
</table>
<blockquote>
  <p>一些说明</p>
  <ol style="padding-left: 2em;">
    <li>上表会不定期更新，默认是最新版本。</li>
    <li>二进制版本不支持用户自定义裁剪，如果需要个性化配置，请参考源码编译指南。</li>
    <li>Android设备的部署方法，请参考: <a href="https://www.yuque.com/yuehu/link_iot_edge_lite/fz2ole" target="_blank">链接</a></li>
  </ol>
</blockquote>
<h2 id="d41d8cd9"><br /></h2>
<h2 id="5b9427d2">远程访问助手</h2>
<p><br /></p>
<p>远程访问助手是为了让开发者在个人PC上访问诸如远程桌面，远程ADB，远程Telnet，远程FTP等当前浏览器上尚不支持的设备服务。详细用户请参考: <a href="https://github.com/alibaba/iot_remote_access/wiki/%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C" target="_blank">远程访问助手使用手册</a></p>
<p><br /></p>
<table class="lake-table" style="width: 721px;">
  <colgroup>
    <col width="240">
    </col>
    <col width="240">
    </col>
    <col width="240">
    </col>
  </colgroup>
  <tbody>
    <tr>
      <td style="background-color: #91D5FF;">
        <p>操作系统</p>
      </td>
      <td style="background-color: #91D5FF;">
        <p>下载链接</p>
      </td>
      <td rowspan="1" style="background-color: #91D5FF;">
        <p>使用手册</p>
      </td>
    </tr>
    <tr>
      <td rowspan="4" colspan="1">
        <p><br /></p>
        <p><br /></p>
        <p>Linux(Ubuntu/CentOS)</p>
      </td>
      <td>
        <p><a href="http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux32" target="_blank">X86 32位命令行版</a></p>
      </td>
      <td rowspan="1">
        <p><a href="https://aaa" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td style="background-color: #F5F5F5;">
        <p><a href="http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Ubuntu%E7%89%88%E6%9C%AC/iotx_ssh_agent_linux64" target="_blank">X86 64位命令行版</a></p>
      </td>
      <td rowspan="1" style="background-color: #F5F5F5;">
        <p><a href="https://aaa" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p><a href="https://a" target="_blank">X86 32位图形界面版</a></p>
      </td>
      <td colspan="1">
        <p><a href="https://aaa" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p><a href="https://aaa" target="_blank">X86 64位图形界面版</a></p>
      </td>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p><a href="https://aaa" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p>Windows</p>
      </td>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p><a href="http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Windows%E7%89%88%E6%9C%AC/%E7%B2%BE%E7%AE%80%E7%89%88/RemoteAccessAssistant_Win64.zip" target="_blank">Win7 以上64位</a></p>
      </td>
      <td colspan="1">
        <p><a href="https://aaa" target="_blank">链接</a></p>
      </td>
    </tr>
    <tr>
      <td colspan="1" style="background-color: #FFFFFF;">
        <p>MacOS</p>
      </td>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p><a href="http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E6%A1%8C%E9%9D%A2%E7%89%88%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E5%8A%A9%E6%89%8B/Mac%E7%89%88%E6%9C%AC/%E7%B2%BE%E7%AE%80%E7%89%88/RemoteDebugAssistent_Simple.dmg" target="_blank">OSX 10.10以上</a></p>
      </td>
      <td colspan="1" style="background-color: #F5F5F5;">
        <p><a href="https://aaa" target="_blank">链接</a></p>
      </td>
    </tr>
  </tbody>
</table>
<blockquote>
  <p>注意:</p>
  <ol style="padding-left: 2em;">
    <li>上表会不定期更新，默认是最新版本。</li>
  </ol><a href="https://github.com/alibaba/iot_remote_access/wiki#%E7%A7%BB%E6%A4%8D%E6%8C%87%E5%8D%97" target="_blank"></a>
</blockquote>