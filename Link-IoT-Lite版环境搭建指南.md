# Link IoT Edge环境搭建指南

本文以x86 Linux为例，演示如何搭建Link IoT Edge Lite版本运行环境。总体说来用户有以下两种方式使用Link IoT Edge Lite版本:

|  | 源码编译 | 二进制软件包 |
| -------- | -------- | -------- |
| 支持CPU平台| ARM/MIPS/PPC     | Arm V7/V8 及x86 |
| 支持操作系统| Linux/Windows/MacOS/Android  | Linux/Android |
| Flash资源| Linux(<1MB)/Windows(<200MB) | 30MB|
| 内存资源 | < 1MB | < 2 MB|
| 优势 | 源码开放，支持裁剪，支持平台多 | 开箱即用，几乎零集成成本|
| 劣势 | 可能碰到一些交叉编译问题，需要自行解决 | 目前支持的平台较少，且不支持自定义裁剪，Falsh占用较多|

> 备注
> 1. Lite 版包括[远程运维通道](https://github.com/alibaba/iot_remote_access)和[设备数据上云通道](https://github.com/aliyun/iotkit-embedded)两部分。若设备是MIPS/PPC架构，需要开发者自行移植这两份源码。也可以参考[此仓库](https://github.com/xiaowenhuyuehu/iotkit-embedded)的做法，将两者整合在一起编译。 
> 2. 整体产品和技术架构及Windows版本信息，请参考wiki主页: https://github.com/alibaba/iot_remote_access/wiki

# 二进制软件包方式
下面介绍x86 Linux上的运行方法。
## 下载软件
```
1. 进入一个临时目录
$cd /tmp/
2. 下载软件
$curl -O http://iotedge-packet-daily-build.oss-cn-hangzhou.aliyuncs.com/x86-64-linux-gnu/iot-edge-lite-x86-64.tar.gz
3. 查看软件下载结果
$ls -alh iot-edge-lite-x86-64.tar.gz
-rw-rw-r-- 1 yuehu yuehu 7.4M 1月  10 09:58 iot-edge-lite-x86-64.tar.gz
```
## 解压
```
1. 仍然在/tmp目录，执行一下操作，解压到根目录/
$ sudo tar zxvf iot-edge-lite-x86-64.tar.gz -C /
2. 查看解压结果
$ ls -alh /linkedge
```

## 运行
### 物联网平台创建边缘实例

1. 先创建边缘网关, 详细请参考: [创建边缘网关](https://help.aliyun.com/document_detail/85187.html)

2. 再创建边缘实例，详细请参考: [创建边缘实例](https://help.aliyun.com/document_detail/100759.html)

3. 查看实例详情:
![undefined](https://img.alicdn.com/tfs/TB18SiFBxnaK1RjSZFBXXcW7VXa-2280-1408.png)  

4. 在实例详情页，点击**查看**，获取网关三元组:
![undefined](https://img.alicdn.com/tfs/TB1fsigBCzqK1RjSZFLXXcn2XXa-2242-1026.png) 

### 一键运行
在设备上执行以下命令:
`sudo /linkedge/gateway/build/script/iot_gateway_start_lite.sh` 可以看到以下输出信息:
![undefined](https://img.alicdn.com/tfs/TB1K4eaBwDqK1RjSZSyXXaxEVXa-2728-754.png) 

### 查看服务运行状态
在设备上执行以下命令:
`sudo /linkedge/gateway/build/script/iot_gateway_status_lite.sh` 可以看到以下输出信息:

![undefined](https://img.alicdn.com/tfs/TB1PcagBCzqK1RjSZFLXXcn2XXa-1940-400.png) 

### 查看云端状态
1. 刷新物联网平台的实例详情页，可以看到**远程连接**及**远程文件管理**可用:
![undefined](https://img.alicdn.com/tfs/TB15eKjBpzqK1RjSZSgXXcpAVXa-2268-1384.png) 

2. 具体使用远程连接和远程文件管理，请参考: [远程运维管理](https://help.aliyun.com/document_detail/99135.html)

# 源码编译方式
主要包含两部分源码:
1. 设备数据上云通道: [iotkit-embedded](https://github.com/aliyun/iotkit-embedded)
2. 设备远程运维通道: [iot_remote_access](https://github.com/alibaba/iot_remote_access)

开发者需要根据github上的wiki，自行完成交叉编译生成二进制。也可以参考[这个仓库](https://github.com/xiaowenhuyuehu/iotkit-embedded)，将二者整合在一起。

> windows版本的下载和使用，请参考: [windows版本](https://github.com/alibaba/iot_remote_access/wiki)