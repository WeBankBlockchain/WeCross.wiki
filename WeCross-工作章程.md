# WeCross 工作章程

## CIP 章程

CIP 全称 WeCross Improvement Proposals，用来描述 WeCross 一个或多个模块的功能特性、接口规范、协议设计和逻辑流程等实现细节，WeCross 在实现任何新功能、解决场景需求时都需要输出 CIP 并提交社区讨论。

### CIP 内容构成

- 功能简介：简述该 CIP 提出的背景、预期要解决的问题和使用的场景，发起CIP提案时，该章节为必填
- 模块架构：CIP 涉及哪些模块、与其他模块的联系、逻辑架构图
- 功能列表：总体的功能列表，各模块的功能列表
- 接口设计：各模块功能接口的名称、入参、出参和逻辑概要描述
- 协议设计：如果该 CIP 提案涉及网络、互联逻辑，提供网络通信协议的流程和字段设计
- 数据结构：如果该 CIP 提案涉及数据落盘存储，提供数据存储的数据结构设计
- 时序图：主要模块功能的流程时序图
- 兼容性：与旧版本 WeCross、已搭建的 WeCross 跨链网络的兼容性分析
- 安全分析：跨链数据、账户、资产和通信的安全性分析
- 版权声明：声明 CIP 涉及的第三方版权或有相关专利等信息

### CIP 工作流

CIP工作流包含以下阶段：

1. 提案阶段(Proposal)：发起人按照 CIP 模板，填写 CIP 的功能简介，提交 Issue，由 Maintainer 审核
1. 方案阶段(Draft)：Maintainer 认可该CIP提案后，为 Issue 赋予明确的标签。发起人需要在14天内将 CIP 提案模板中的所有章节补全，期间，发起人可以与 Maintainer 进行多轮共同沟通，共同完善方案
1. 投票阶段(Vote)：CIP 的所有章节完成以后，Maintainer 和 Committer 共同审阅 CIP 方案，发起讨论和投票，决定是否采纳该 CIP
1. 采纳阶段(Accepted)：Maintainer 此 CIP 纳入版本规划，发起者可以一起参与开发
1. 结束(Final)：CIP 功能随版本发布后，将该 CIP 标识为结束状态
1. 拒绝(Reject)：CIP 功能未通过投票或被放弃，该 CIP 标识为拒绝状态

工作流案例图：

![图片](https://user-images.githubusercontent.com/12828840/83001889-ecd4b180-a03e-11ea-939a-30348301cecc.png)

## Issue 章程

社区开发者在发现了代码BUG、功能缺陷或是对 WeCross 有任何建议，且篇幅不足以写作 CIP，都可以以 Issue 的形式提出意见。

Issue 没有固定格式，请尽可能简明清晰地描述问题、建议，并给出案例和问题表现，并加上涉及模块、特性或类型的标签。

## PR 章程

社区开发者都可以针对代码中的BUG、不足和功能点发起 Pull request 来申请对代码的修改，Pull request 包含以下阶段：

1. 提交阶段：发起人拉取代码分支，修改代码，提交 Pull request
1. 项目组中 Reviewer 及以上级别的成员对代码进行 Review
1. Review 通过后，为代码标记 Approved 或 Rejected，当 Approved 达到一定比例，该 Pull request 具备合入资格
1. Maintainer 对拥有合入资格的 Pull request 进行最后检查，没有问题后合入源码库。

![图片](https://user-images.githubusercontent.com/12828840/83002211-5ce33780-a03f-11ea-9d84-7d3ff2c0a347.png)

