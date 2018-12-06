## <a name="nsiqlp"></a>创建边缘实例
登录[阿里云物联网平台](https://iot.console.aliyun.com/data_board)，选择 __边缘计算__ ->[ 边缘实例](https://iot.console.aliyun.com/edge_groups)。


![image.png | left | 827x420](https://cdn.nlark.com/lark/0/2018/png/16055/1544060243603-d6e230d3-3c4e-4d52-b642-0ac0d13a5308.png "")

选择 __新增实例 __，输入__实例名称__后，可以选择已存在的__网关产品__或者__新建网关产品__。


![image.png | left | 747x452](https://cdn.nlark.com/lark/0/2018/png/16055/1544060698150-be4bd189-6477-4ab8-98f8-3f8ab750c835.png "")

如果是__新建网关产品__，则如下图显示，输入__产品名称__，选择分类为__边缘计算__->__边缘网关__。


![image.png | left | 747x709](https://cdn.nlark.com/lark/0/2018/png/16055/1544060987501-fcd28030-bccf-4b2b-be2d-8a424126807a.png "")

创建完成后，__新增实例__页会默认选择已创建的__网关产品__。


![image.png | left | 747x565](https://cdn.nlark.com/lark/0/2018/png/16055/1544061147802-bc815d9b-4730-4aa4-b0c3-f46b6b52575b.png "")


接下来，可以选择已存在的__网关设备__或__新建网关设备__。


![image.png | left | 747x560](https://cdn.nlark.com/lark/0/2018/png/16055/1544062371562-44517ef9-f762-4e60-b513-3f00f2bc4fbf.png "")



![image.png | left | 747x478](https://cdn.nlark.com/lark/0/2018/png/16055/1544062429668-7856f571-f0ad-4ae3-a62c-241d7475ef56.png "")


创建完成后，点击__确定__，就可能看到刚才已创建的实例。


![image.png | left | 747x440](https://cdn.nlark.com/lark/0/2018/png/16055/1544062587319-646c0c67-6870-4ced-8f2c-f7272639d84a.png "")

在操作栏里，选择__查看__，进入__实例信息查看页__。<span data-type="color" style="color:#FA541C"><strong>这个页面无需关闭，稍后会在本页面完成远程访问</strong></span>。


![image.png | left | 747x469](https://cdn.nlark.com/lark/0/2018/png/16055/1544062828570-c46b85b9-cf25-455a-b3bb-37d3a2812f1f.png "")

## <a name="kok5ne"></a>获取三元组
如上图所示，创建边缘实例后，在页面下面网关里的操作栏点击__查看__。


![image.png | left | 747x421](https://cdn.nlark.com/lark/0/2018/png/16055/1544063074064-4b42fddf-95c1-49cd-a17e-14a56927653d.png "")

获取三元组，即为: ProductKey, DeviceName, DeviceSecret。这三个值唯一标示了这个设备，在运行时，需要用户指定。
## <a name="1skcga"></a>一键安装
目前一键安装仅支持x86 64为 Ubuntu 和 MacOS。以下以Mac为例，演示如何安装:
使用快捷键，<span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><code>CMD + 空格</code></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> 弹出搜索框，并在搜索框中键入 </span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><code>terminal</code></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> </span></span>:


![image.png | left | 827x523](https://cdn.nlark.com/lark/0/2018/png/16055/1544076225425-ca20fed7-d1b4-4778-ac50-1398aab1e800.png "")

<span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"> 选择第一个选项: </span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)"><strong>终端</strong></span></span><span data-type="color" style="color:rgb(36, 39, 41)"><span data-type="background" style="background-color:rgb(255, 255, 255)">， 将会出现如下页面:</span></span>


![image.png | left | 827x517](https://cdn.nlark.com/lark/0/2018/png/16055/1544076290124-a32e5644-51be-4213-ad89-e3f38aa42e61.png "")

在终端里，键入以下 __命令 __并 __回车 __:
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
刷新阿里云物联网平台的__边缘实例详情页__(即为开头[创建边缘实例的最后页面](#nsiqlp))，此时会发现__远程控制台__和__远程文件管理__已经是可用的状态了。


![image.png | left | 827x409](https://cdn.nlark.com/lark/0/2018/png/16055/1544077004396-38ef7716-5927-477f-888a-390d5d67cf37.png "")

点击 __远程控制台__，输入PC电脑的__登录用户名和密码__后，即可在云端访问PC电脑。


![image.png | left | 827x400](https://cdn.nlark.com/lark/0/2018/png/16055/1544077082003-691f9f9a-37f0-41bc-b553-b8a4c0148638.png "")

用户密码输入正确，即可进入终端页面:


![image.png | left | 827x302](https://cdn.nlark.com/lark/0/2018/png/16055/1544077119277-715675c4-2344-4581-abb8-dc1766875f9b.png "")

点击 __远程文件管理__，键入系统的用户名和密码，即可进入远程文件管理页面。


![image.png | left | 827x399](https://cdn.nlark.com/lark/0/2018/png/16055/1544077195981-a0b7e458-c004-4d56-b4be-23fbf4ada8bf.png "")

在远程文件管理页面里，用户可以自由上传/下载文件。
更多内容请参考 使用手册。
