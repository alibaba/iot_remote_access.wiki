## <a name="nsiqlp"></a>创建边缘实例
登录[阿里云物联网平台](https://iot.console.aliyun.com/data_board)，选择 **边缘计算** ->[ 边缘实例](https://iot.console.aliyun.com/edge_groups)。

![xx](https://img.alicdn.com/tfs/TB1Ir6PyH2pK1RjSZFsXXaNlXXa-2644-1342.png)

选择 **新增实例 **，输入**实例名称**后，可以选择已存在的**网关产品**或者**新建网关产品**。


![image.png | left | 747x452](https://img.alicdn.com/tfs/TB1Q52QyNTpK1RjSZFKXXa2wXXa-2290-1386.png)

如果是**新建网关产品**，则如下图显示，输入**产品名称**，选择分类为**边缘计算**->**边缘网关**。


![image.png | left | 747x709](https://img.alicdn.com/tfs/TB1xgPVyNTpK1RjSZFMXXbG_VXa-1232-1170.png)

创建完成后，**新增实例**页会默认选择已创建的**网关产品**。


![image.png | left | 747x565](https://img.alicdn.com/tfs/TB1hGbSySzqK1RjSZFHXXb3CpXa-1200-908.png)


接下来，可以选择已存在的**网关设备**或**新建网关设备**。


![image.png | left | 747x560](https://img.alicdn.com/tfs/TB1clPIyPDpK1RjSZFrXXa78VXa-1190-892.png)



![image.png | left | 747x478](https://img.alicdn.com/tfs/TB1kHYRyOrpK1RjSZFhXXXSdXXa-1178-754.png)


创建完成后，点击**确定**，就可能看到刚才已创建的实例。


![image.png | left | 747x440](https://img.alicdn.com/tfs/TB1eVnVyMHqK1RjSZJnXXbNLpXa-2300-1356.png)

在操作栏里，选择**查看**，进入**实例信息查看页**。<span data-type="color" style="color:#FA541C"><strong>这个页面无需关闭，稍后会在本页面完成远程访问</strong></span>。


![image.png | left | 747x469](https://img.alicdn.com/tfs/TB1rF2UyMHqK1RjSZFPXXcwapXa-2276-1430.png)

## <a name="kok5ne"></a>获取三元组
如上图所示，创建边缘实例后，在页面下面网关里的操作栏点击**查看**。


![image.png | left | 747x421](https://img.alicdn.com/tfs/TB1aybLyMTqK1RjSZPhXXXfOFXa-2274-1282.png)

获取三元组，即为: ProductKey, DeviceName, DeviceSecret。这三个值唯一标示了这个设备，在运行时，需要用户指定。
## <a name="1skcga"></a>一键安装
目前一键安装仅支持x86 64为 Ubuntu 和 MacOS。以下以Mac为例，演示如何安装:
使用快捷键，<span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><code>CMD + 空格</code></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> 弹出搜索框，并在搜索框中键入 </span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><code>terminal</code></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> </span></span>:


![image.png | left | 827x523](https://img.alicdn.com/tfs/TB1w.jWyMHqK1RjSZFkXXX.WFXa-1360-860.png)

<span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> 选择第一个选项: </span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><strong>终端</strong></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)">， 将会出现如下页面:</span></span>


![image.png | left | 827x517](https://img.alicdn.com/tfs/TB1AWHTyHvpK1RjSZFqXXcXUVXa-1170-732.png)

在终端里，键入以下命令并回车:
```plain
curl -O http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%84%9A%E6%9C%AC/auto_run.sh && chmod +x auto_run.sh
```
运行结果如下:


![image.png | left | 827x54](https://img.alicdn.com/tfs/TB1WKPLyHPpK1RjSZFFXXa5PpXa-1914-126.png)

## <a name="ozixgp"></a>运行
在上图终端中，键入以下命令(注意，命令中的ProductKey/DeviceName/DeviceSecret需要换成[步骤二](#kok5ne)中获取的三元组):
```plain
./auto_run.sh ProductKey DeviceName DeviceSecret
```

运行结果如下:


![image.png | left | 827x396](https://img.alicdn.com/tfs/TB1iXnlySzqK1RjSZPcXXbTepXa-2772-1326.png)

需要注意的是，命令执行过程中，会要求用户输入系统的密码，也就是登录电脑时输入的用户密码。
## <a name="kbrxkm"></a>远程访问
刷新阿里云物联网平台的**边缘实例详情页**(即为开头[创建边缘实例的最后页面](#nsiqlp))，此时会发现**远程控制台**和**远程文件管理**已经是可用的状态了。


![image.png | left | 827x409](https://img.alicdn.com/tfs/TB1xQLSyMHqK1RjSZFgXXa7JXXa-1665-823.png)

点击 **远程控制台**，输入PC电脑的**登录用户名和密码**后，即可在云端访问PC电脑。


![image.png | left | 827x400](https://img.alicdn.com/tfs/TB1HRLIyPDpK1RjSZFrXXa78VXa-1653-603.png)

用户密码输入正确，即可进入终端页面:


![image.png | left | 827x302](https://img.alicdn.com/tfs/TB1YeHZyQvoK1RjSZFwXXciCFXa-1660-802.png)

点击 **远程文件管理**，键入系统的用户名和密码，即可进入远程文件管理页面。


![image.png | left | 827x399](https://img.alicdn.com/tfs/TB12rcdyNnaK1RjSZFBXXcW7VXa-1650-797.png)

在远程文件管理页面里，用户可以自由上传/下载文件。

如果需要将设备数据上云，需要单独集成阿里云物联网套件SDK: [LinkKit C SDK](https://github.com/aliyun/iotkit-embedded)

更多内容请参考 使用手册 或钉钉扫描咨询。
![asdf](https://camo.githubusercontent.com/bc61a578aa686d36c550ee657498786a0afdffdf/68747470733a2f2f63646e2e6e6c61726b2e636f6d2f6c61726b2f302f323031382f706e672f31363035352f313534333838383432313239332d36643638663830632d376261362d343363362d383737372d6331636365623035643834642e706e67)
