# PCEP Finite State Machine （不会在本工程中实现状态机）
## 新的消息及功能（draft-ietf-pce-stateful-pce-12）

| 参数        | 含义           | 普遍定义值  |
| ------------- |:-------------:| -----:|
| Connect      | 一个计时器，该计时器在初始化TCP连接之后启动 | 60s |
| ConnectRetry      | TCP连接未成功的情况下，系统尝试建立TCP连接的次数      |    |
| ConnectMaxRetry | ConnectRetry的最大值      |    5 |
| OpenWait      | 指等待Open消息的时间，期满若没接到，则释放PCEP资源返回Idle状态 | 60 |
| KeepWait      | 指等待Keepalive消息或PCErr消息的时间，期满若未能接到，则释放PCEP资源返回Idle状态      |    |
| OpenRetry | the number of times the system has received an Open message with unacceptable PCEP session characteristics     |    |
| RemoteOK     | 布尔变量，如果系统接收到正确的Open消息，则为1 |  |
| LocalOK      | 布尔变量，如果系统发送到一个有效的的Open消息后又接受了Keepalive消息，则为1      |    |

***

## Idle State:PCEP初始状态。TCPRetry=0,LocalOK=0,RemoteOK=0,OpenRetry=0.
1. 启动PCEP两端的TCP连接
2. 启动连接时间器
3. 转移到TCPPending状态

#### 一旦TCP连接成功，系统将：
1. 发送Open消息。
2. 开启OpenWait时间器。
3. 转移到OpenWait状态。

#### 如果连接失败，若连接尝试次数达到最大允许次数，则系统回到初始状态，如若没有，则进行如下操作：
1. 发起TCP连接
2. 增加ConnectRetry的值
3. 重启连接时间器
4. 停留在TCPPending状态

## OpenWait State：等待Open消息。

#### 如果系统在OpenWait计时器期满之前接收一个Open消息，系统首先检测会话是否处于OpenWait或者KeepWait状态。

#### 如果存在其他的会话发生冲突，执行以下冲突解决方案：
1. 如果该系统已经开启了当前会话且处于较低的IP地址，系统关闭TCP连接，释放资源并转移到Idle状态。
2. 如果该系统已经开启了当前会话且处于较高的IP地址，系统关闭TCP连接，释放资源并转移到Idle状态。
3. 否则，系统核实PCEP会话属性

#### 如果探查出错误，则回到初始状态，反之：
1. 发送Keepalive消息
2. 开始Keepalive计时器
3. 将RemoteOK值设为1

#### 如果此时LocalOK=1，这个系统清除OpenWait计时器和移动到UP状态。

#### 如果LocalOK=0，系统清除OpenWait计时器，开启KeepWait计时器，移动到KeepWait状态。

## KeepWait State：如果Keepalive消息在KeepWait计时器期满之前被接收，设置LocalOK=1，并且：
1. 如果RemoteOK=1，系统清除KeepWait计时器并变换到UP状态
2. 如果RemoteOK=0，系统清除KeepWait计时器，开启OpenWait计时器并变换到OpenWait状态

#### 如果在KeepWait计时器期满之前接收到PCErr消息，则：
1. 若该值不被接收，这节点发送PCErr消息，其中Error-Type=1，且Error-value=6，系同释放资源，关闭TCP连接，移动到初始状态。
2. 若该值可被接受，系统将根据PCErr消息中错误类型调整会话状态，重启KeepWait计时器，并发送新的Open消息。如果RemoteOK=1，系统重启KeepWait计时器并停留在KeepWait状态；如果RemoteOK=0，系统清除KeepWait计时器，打开OpenWait计时器并切换至OpenWait状态。

#### 如果在KeepWait计时器期满之前没有接受到Keepalive消息和PCErr消息，则发送PCErr消息，其中Error-Type=1和Error-value=7，系统释放PCEP资源，关闭TCP连接并切换至Idle状态。

#### 其他情况下切换至初始状态。

## UP State：PCEP两端根据会话情形开始交互消息。

#### 如果Keepalive计时器期满，系统重启Keepalive计时器并发送Keepalive消息。

#### 如果在DeadTimer期满之前没有PCEP消息（Keepalive, PCReq, PCRep, PCNtf）被接收，则系统终止会话，释放资源，关闭TCP连接，切换至Idle状态。

#### 如果接收到畸形消息，则系统终止会话，释放资源，关闭TCP连接，切换至Idle状态。

#### 如果系统检测到PCEP peer正在尝试建立另一个TCP连接，则停止建立TCP连接，发送PCErr消息，其中Error-Type=9。

#### 如果TCP连接失败，释放资源，关闭TCP连接，切换至Idle状态。
