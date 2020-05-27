# WeCross模块分类

WeCross将主要功能分为四个模块，分别是通用区块链接口模块（UBI）、异构链互联协议模块（HIP）、可信事务机制模块（TTM）和多边跨域互联模块（MIG）。

Issue中有 UBI、HIP、TTM 和 MIG 四个标签，用于标识该 Issue 涉及哪个模块。

![图片](https://user-images.githubusercontent.com/12828840/82997450-f8bd7500-a038-11ea-861c-ba2b8d98c129.png)

## 通用区块链接口模块

通用区块链接口模块聚焦对不同区块链平台，如 FISCO BCOS、Hyperledger Fabric 的适配和接入，使 WeCross 能正常地连接和调用这些区块链，发送区块链交易。

### 模块代码范围

- Stub：区块链适配器接口模块的维护和优化，抽象多种区块链的抽象接口类
- FISCO BCOS Stub：FISCO BCOS 区块链的适配器，项目地址 https://github.com/WeBankFinTech/WeCross-BCOS2-Stub
- Hyperledger Fabric Stub：Hyperledger Fabric 区块链的适配器 https://github.com/WeBankFinTech/WeCross-BCOS2-Stub

## 异构链互联协议模块

异构链互联协议模块聚焦 WeCross 跨链路由间的互联，区块链信息的同步，交易和区块链调用的转发。

### 模块代码范围

- P2P：P2P 网络模块，负责处理跨链路由间的互联和信息同步
- RPC：RPC 接口模块，负责处理来自 HTTPS、SDK 和 控制台 的 Restful 请求
- Remote Stub：远程 Stub 模块，负责将来自远程的区块链请求转发上链

- 可信事务机制模块

可信事务机制聚焦模块聚焦 WeCross 的跨链事务，包括两阶段事务和 HTLC 事务。

### 模块代码范围

- 2PC：两阶段事务模块，负责处理两阶段事务的接口和逻辑
- HTLC：哈希时间锁定事务，负责处理哈希时间锁定事务的合约、接口和逻辑

## 多边跨域互联模块

多边跨域互联模块聚焦治理链，包括治理合约、治理交互和治理工具。

### 模块代码范围

待定