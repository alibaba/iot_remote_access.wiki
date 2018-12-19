## <a name="nsiqlp"></a>创建边缘实例
登录[阿里云物联网平台](https://iot.console.aliyun.com/data_board)，选择 **边缘计算** ->[ 边缘实例](https://iot.console.aliyun.com/edge_groups)。

![xx](https://cdn.nlark.com/lark/0/2018/png/16055/1544088950216-f5762948-91ed-4b9f-9115-aa158467b611.png)

选择 **新增实例 **，输入**实例名称**后，可以选择已存在的**网关产品**或者**新建网关产品**。


![image.png | left | 747x452](https://cdn.nlark.com/lark/0/2018/png/16055/1544060698150-be4bd189-6477-4ab8-98f8-3f8ab750c835.png "")

如果是**新建网关产品**，则如下图显示，输入**产品名称**，选择分类为**边缘计算**->**边缘网关**。


![image.png | left | 747x709](https://cdn.nlark.com/lark/0/2018/png/16055/1544060987501-fcd28030-bccf-4b2b-be2d-8a424126807a.png "")

创建完成后，**新增实例**页会默认选择已创建的**网关产品**。


![image.png | left | 747x565](https://cdn.nlark.com/lark/0/2018/png/16055/1544061147802-bc815d9b-4730-4aa4-b0c3-f46b6b52575b.png "")


接下来，可以选择已存在的**网关设备**或**新建网关设备**。


![image.png | left | 747x560](https://cdn.nlark.com/lark/0/2018/png/16055/1544062371562-44517ef9-f762-4e60-b513-3f00f2bc4fbf.png "")



![image.png | left | 747x478](https://cdn.nlark.com/lark/0/2018/png/16055/1544062429668-7856f571-f0ad-4ae3-a62c-241d7475ef56.png "")


创建完成后，点击**确定**，就可能看到刚才已创建的实例。


![image.png | left | 747x440](https://cdn.nlark.com/lark/0/2018/png/16055/1544062587319-646c0c67-6870-4ced-8f2c-f7272639d84a.png "")

在操作栏里，选择**查看**，进入**实例信息查看页**。<span data-type="color" style="color:#FA541C"><strong>这个页面无需关闭，稍后会在本页面完成远程访问</strong></span>。


![image.png | left | 747x469](https://cdn.nlark.com/lark/0/2018/png/16055/1544062828570-c46b85b9-cf25-455a-b3bb-37d3a2812f1f.png "")

## <a name="kok5ne"></a>获取三元组
如上图所示，创建边缘实例后，在页面下面网关里的操作栏点击**查看**。


![image.png | left | 747x421](https://cdn.nlark.com/lark/0/2018/png/16055/1544063074064-4b42fddf-95c1-49cd-a17e-14a56927653d.png "")

获取三元组，即为: ProductKey, DeviceName, DeviceSecret。这三个值唯一标示了这个设备，在运行时，需要用户指定。
## <a name="1skcga"></a>一键安装
目前一键安装仅支持x86 64为 Ubuntu 和 MacOS。以下以Mac为例，演示如何安装:
使用快捷键，<span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><code>CMD + 空格</code></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> 弹出搜索框，并在搜索框中键入 </span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><code>terminal</code></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> </span></span>:


![image.png | left | 827x523](https://cdn.nlark.com/lark/0/2018/png/16055/1544076225425-ca20fed7-d1b4-4778-ac50-1398aab1e800.png "")

<span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> 选择第一个选项: </span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><strong>终端</strong></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)">， 将会出现如下页面:</span></span>


![image.png | left | 827x517](https://cdn.nlark.com/lark/0/2018/png/16055/1544076290124-a32e5644-51be-4213-ad89-e3f38aa42e61.png "")

在终端里，键入以下命令并回车:
```plain
curl -O http://remote-access-oxs.oss-cn-shanghai.aliyuncs.com/%E8%84%9A%E6%9C%AC/auto_run.sh && chmod +x auto_run.sh
```
运行结果如下:


![image.png | left | 827x54](https://cdn.nlark.com/lark/0/2018/png/16055/1544076455170-f8d514b4-a995-4f69-8033-d3a248cd25b1.png "")

## <a name="ozixgp"></a>运行
在上图终端中，键入以下命令(注意，命令中的ProductKey/DeviceName/DeviceSecret需要换成[步骤二](#kok5ne)中获取的三元组):
```plain
./auto_run.sh ProductKey DeviceName DeviceSecret
```

运行结果如下:


![image.png | left | 827x396](https://cdn.nlark.com/lark/0/2018/png/16055/1544076678196-b72d3722-b2d8-4e9b-abd2-c7c11f9681b4.png "")

需要注意的是，命令执行过程中，会要求用户输入系统的密码，也就是登录电脑时输入的用户密码。
## <a name="kbrxkm"></a>远程访问
刷新阿里云物联网平台的**边缘实例详情页**(即为开头[创建边缘实例的最后页面](#nsiqlp))，此时会发现**远程控制台**和**远程文件管理**已经是可用的状态了。


![image.png | left | 827x409](https://cdn.nlark.com/lark/0/2018/png/16055/1544077004396-38ef7716-5927-477f-888a-390d5d67cf37.png "")

点击 **远程控制台**，输入PC电脑的**登录用户名和密码**后，即可在云端访问PC电脑。


![image.png | left | 827x400](https://cdn.nlark.com/lark/0/2018/png/16055/1544077082003-691f9f9a-37f0-41bc-b553-b8a4c0148638.png "")

用户密码输入正确，即可进入终端页面:


![image.png | left | 827x302](https://cdn.nlark.com/lark/0/2018/png/16055/1544077119277-715675c4-2344-4581-abb8-dc1766875f9b.png "")

点击 **远程文件管理**，键入系统的用户名和密码，即可进入远程文件管理页面。


![image.png | left | 827x399](https://cdn.nlark.com/lark/0/2018/png/16055/1544077195981-a0b7e458-c004-4d56-b4be-23fbf4ada8bf.png "")

在远程文件管理页面里，用户可以自由上传/下载文件。

如果需要将设备数据上云，需要单独集成阿里云物联网套件SDK: [LinkKit C SDK](https://github.com/aliyun/iotkit-embedded)

更多内容请参考 使用手册 或钉钉扫描咨询。
![asdf](https://camo.githubusercontent.com/bc61a578aa686d36c550ee657498786a0afdffdf/68747470733a2f2f63646e2e6e6c61726b2e636f6d2f6c61726b2f302f323031382f706e672f31363035352f313534333838383432313239332d36643638663830632d376261362d343363362d383737372d6331636365623035643834642e706e67)
