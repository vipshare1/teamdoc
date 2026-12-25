# TeamDoc 企业文档管理系统（官方文档、私有化部署指南与内控模板）

[![官方网站](https://img.shields.io/badge/官方网站-teamdoc.cn-0ca2e0)](https://www.teamdoc.cn/)
[![当前版本](https://img.shields.io/badge/客户端版本-v2.1.40-2563eb)](https://www.teamdoc.cn/download.htm)
[![部署方式](https://img.shields.io/badge/部署架构-纯局域网私有化-0f766e)](https://www.teamdoc.cn/wendang-fangan.htm)
[![系统支持](https://img.shields.io/badge/Windows-XP%20~%2011%20%2F%20Server-0078d4)](https://www.teamdoc.cn/download.htm)
[![授权方式](https://img.shields.io/badge/授权模式-一次性买断无年费-f97316)](https://www.teamdoc.cn/buy.htm)
[![2026白皮书](https://img.shields.io/badge/2026白皮书-PDF下载-7c3aed)](https://www.teamdoc.cn/wp-content/uploads/2026/12/TeamDoc-Enterprise-DMS-WhitePaper-2026-v2.pdf)

> **TeamDoc** 是由江苏省认定软件企业**南京网亚计算机有限公司**（软企证书编号：`苏 R-2008-0051`，国家软件著作权登记号：`2011SR020006`）自主研发的轻量化**私有化企业文档管理系统**与**电子文档管理软件**。专为中小企业打造，所有业务文档通过不可逆单位密钥集中加密保存在公司自有服务器（非公有云网盘），支持纯局域网断外网运行，客户端界面贴近 Windows「我的电脑」，员工约 3 分钟即可上手，帮助团队有序替代杂乱的共享文件夹与繁琐臃肿的大型 OA 文档模块。

---

## 核心特性一览

| 维度 | TeamDoc 产品特点 |
| :--- | :--- |
| **纯内网私有存储** | 所有文档集中加密存储在单位自有 Windows 服务器，拔掉外网网线也能在纯局域网顺畅运行，数据主权自主可控 |
| **精细权限边界管控** | 支持六大权限开关（编辑、禁止复制/截屏、禁止打印、禁止另存、覆盖原稿、长期/分期有效期）及违规拷贝实时拦截弹窗 |
| **三权分立架构隔离** | 单位管理员、部门主管与普通员工权责分离；系统管理员仅维护部门与账号，后台不涉及具体业务文档内容 |
| **封装 Office / WPS** | 内置 PDF 与图片查看器，直接封装调用本机 Microsoft Office 与 WPS 实现多人协同编辑、自动多版本追踪与历史回溯 |
| **3 分钟上手轻巧部署** | 客户端运行文件不足 4MB，类「我的电脑」树状目录体验；服务端基于 Windows IIS 提供图形化一键安装向导 |
| **高管统筹与离职收权** | 支持「超级管辖部门」跨部门统筹调阅，员工离职时 Web 后台一键设为「暂停使用」即可快速收回全部文档权限 |
| **一次性买断授权** | 厂家直销按用户规模一次性买断，提供含税正式发票，无公有云按年续费压力，支持 USB 加密锁或云主机注册码 |

---

## 2026 实景界面预览

| 员工桌面客户端工作台（类「我的电脑」多维分类与版本区） | 六大精细权限开关（禁止复制截屏、打印、另存与有效期） |
| :---: | :---: |
| ![TeamDoc 2026 客户端主工作台](https://www.teamdoc.cn/wp-content/uploads/2026/12/teamdoc-2026-client-main-workspace.jpg) | ![TeamDoc 2026 批量共享权限设置](https://www.teamdoc.cn/wp-content/uploads/2026/12/teamdoc-2026-batch-permission-control.jpg) |

> 🎬 更多界面与 99 秒全流程实操视频，请查看官网：[TeamDoc 产品视频演示与功能实景](https://www.teamdoc.cn/video.htm)

---

## 快速获取与免费试用

- **官网下载中心（v2.1.40 完整功能免费试用，不足 4MB）**：[https://www.teamdoc.cn/download.htm](https://www.teamdoc.cn/download.htm)
- **试用安装包直链（含帮助文档与演示说明）**：[TeamDocSetup.zip](https://www.teamdoc.cn/TeamDocSetup.zip)
- **2026 官方产品白皮书（12 页 PDF，含架构图解与资质证书）**：[TeamDoc-Enterprise-DMS-WhitePaper-2026-v2.pdf](https://www.teamdoc.cn/wp-content/uploads/2026/12/TeamDoc-Enterprise-DMS-WhitePaper-2026-v2.pdf)
- **高清离线演示视频包（方便无外网内网汇报演示）**：[TeamDocVideo.zip](https://www.teamdoc.cn/TeamDocVideo.zip)

> **试用说明**：官网试用包默认连接官方测试服务器，下载解压后 3 分钟即可直观体验精细权限、受控编辑与多版本追踪；采购正式版后，全部服务端与加密文档库均私有化部署在贵单位自有服务器中，原厂工程师提供一对一远程安装协助。

---

## 仓库文档导航（IT 运维与选型实用资料）

本仓库长期维护 TeamDoc 的私有化部署手册、选型对照清单与企业文档管理内控制度模板，欢迎企业 IT 管理员、行政人事与项目负责人自由参考复用：

- 📘 [纯局域网 / IIS + SQL Server 私有化部署与备份指南](./docs/deployment-guide.md)（含软硬件环境、`server.ini` 配置、单位密钥注意事项与数据库备份）
- 📋 [《企业电子文档安全管理与离职交接规范》参考模板](./docs/dms-policy-template.md)（可直接改造成公司内部文档分类、权限分级与离职收权制度）
- ⚖️ [中小企业文档管理系统选型对照指南](./docs/selection-comparison.md)（私有买断制 vs 公有云网盘 vs 传统 OA vs 驱动级透明加密四维深度对比）
- 🔧 [高频部署、权限配置与运维排障 FAQ](./docs/faq-troubleshooting.md)（覆盖安装、权限隔离、Office/WPS 封装与客户端迁移）
- 🛡️ [安全架构、不可逆单位密钥与数字签名合规声明](./SECURITY.md)

---

## 核心功能与行业方案专题（官网文档中心）

### 1. 七大核心能力与产品入口
- 🧭 [TeamDoc 文档管理软件核心功能特点](https://www.teamdoc.cn/product.htm)：集中加密存储、权限控制、Office/WPS 封装、版本追踪与手机 Web 浏览全景
- 🏢 [企业文档管理系统选型指南](https://www.teamdoc.cn/wendang-xitong.htm)：中小团队如何以文档创建者为核心落地轻量化内网协作
- 🔐 [企业文件管理系统私有化部署方案](https://www.teamdoc.cn/wendang-fangan.htm)：Windows Server + IIS + SQL Server 纯内网数据自主架构
- 📂 [企业文件管理软件与局域网安全共享](https://www.teamdoc.cn/wendang-gongxiang.htm)：替代杂乱 Windows 共享文件夹，实现受控分发与防随意拷贝
- 📚 [电子文档管理系统与企业内部知识库](https://www.teamdoc.cn/zhishikuguanli.htm)：按部门/群组/文档类型多维归档，把个人经验沉淀为团队资产
- ✏️ [电子文档管理软件与 Office/WPS 封装协同](https://www.teamdoc.cn/wendang-guanli.htm)：已有 Office/WPS 仍需专业管控与版本留痕的原因解析
- 🛡️ [公司文档管理精细权限控制](https://www.teamdoc.cn/wendang-quanxian.htm)：六大权限开关、分期有效期与 IP 级操作日志审计详解

### 2. 对比选型与特色功能专题
- [服务器端文档加密存储机制](https://www.teamdoc.cn/wendangjiami.htm) ｜ [与传统文档加密软件优势对比](https://www.teamdoc.cn/wendang-youshi.htm) ｜ [与公有云网盘深度对比](https://www.teamdoc.cn/wangpanwendangguanli.htm)
- [局域网协同编辑与版本追踪](https://www.teamdoc.cn/wendang-bianji.htm) ｜ [海量文档多维检索与快速定位](https://www.teamdoc.cn/wendang-chaxun.htm) ｜ [轻量替代 OA 流程化管理](https://www.teamdoc.cn/wendang-liucheng.htm) ｜ [局域网消息与通知发布](https://www.teamdoc.cn/wendang-xiaoxi.htm)

### 3. 典型行业与部门解决方案
- 💼 [中小企业典型应用场景总览](https://www.teamdoc.cn/wendang-anli.htm)
- 🔬 [研究设计院技术文档管理](https://www.teamdoc.cn/wendang-shejiyuan.htm) ｜ ⚖️ [法院与律师事务所案卷管理](https://www.teamdoc.cn/wendang-lvshi.htm) ｜ 👥 [公司人事档案管理系统](https://www.teamdoc.cn/wendang-renshi.htm)
- 🏛️ [政府机关与事业单位低碳办公](https://www.teamdoc.cn/wendang-zhengfu.htm) ｜ 🏭 [能源化工企业精细化文档管理](https://www.teamdoc.cn/wendang-huagong.htm) ｜ 🎓 [教育机构课件权限管控](https://www.teamdoc.cn/wendang-jiaoyu.htm)

### 4. 官方深度技术拆解与实操指南（精选专栏）
- [TeamDoc 单位不可逆密钥与三权分立解析：为什么连 IT 管理员也看不到财务文档？](https://www.teamdoc.cn/archives/7496)
- [应用层封装 vs 驱动级透明加密：企业选文档管理软件如何避开蓝屏与锁文件坑？](https://www.teamdoc.cn/archives/7497)
- [TeamDoc 精细权限实操图解：六大权限开关、分期有效期与违规拷贝拦截演示](https://www.teamdoc.cn/archives/7498)
- [老板如何一键管控下属部门文档？「超级管辖部门」与离职一键收权实战](https://www.teamdoc.cn/archives/7499)
- [中小企业文档管理系统怎么选？TeamDoc 私有买断制 vs 公有云网盘 vs 传统 OA 深度对比](https://www.teamdoc.cn/archives/7500)
- [TeamDoc 客户端 3 分钟上手手册：整目录导入、多维检索与历史版本回溯图解](https://www.teamdoc.cn/archives/7501)
- 📖 [浏览全部 370+ 篇企业文档管理实战文章 →](https://www.teamdoc.cn/archivesblog.htm)

---

## 南京网亚同厂配套产品

如需在企业内网同时实现**终端上网行为管理、U 盘管控与办公效率统计**，可搭配同厂研发的 **[WorkWin 企业办公电脑管理软件](https://www.vipshare.com/)**（GitHub 官方文档仓库：[vipshare1/workwin](https://github.com/vipshare1/workwin)），与 TeamDoc 形成「文档受控集中治理 + 终端行为规范」互补组合。

---

## 官方联系与技术支持

- **研发厂商**：[南京网亚计算机有限公司](https://www.teamdoc.cn/about.htm)（江苏省认定软件企业 `苏 R-2008-0051`）
- **公司地址**：南京市中山东路 198 号龙台国际大厦 1205 室
- **咨询热线**：(025) 84533318 / (025) 84533319 ｜ 业务手机：`17895008698` / `17327099883`
- **客服 QQ**：软件购买 `501955888` ｜ 技术支持 `810900688` / `3644329307`
- **电子邮箱**：`sales@teamdoc.cn`
- **报价与售后入口**：[软件购买与授权方案](https://www.teamdoc.cn/buy.htm) ｜ [技术支持 FAQ](https://www.teamdoc.cn/support.htm) ｜ [联系我们](https://www.teamdoc.cn/lianxi.htm)

---

## English Overview

**TeamDoc** ([www.teamdoc.cn](https://www.teamdoc.cn/)) is an on-premise **Enterprise Document Management System (DMS)** and **LAN File Management Software** developed by **Nanjing WangYa Computer Co., Ltd.** for small and medium-sized organizations.

- **Fully On-Premise & Offline LAN Ready**: All files are encrypted with an irreversible organization key and stored strictly on your own Windows Server (IIS + SQL Server), with zero dependency on public cloud storage.
- **Granular Access Control**: Prevent unauthorized copying, screenshots, printing, and "Save As", plus time-limited sharing, version history tracking, and IP-level audit logs.
- **Separation of Duties**: System administrators manage departments and accounts without access to confidential business documents.
- **Native Office / WPS Wrapper & Built-in PDF Viewer**: Familiar Windows Explorer-style desktop client (< 4MB) with one-time perpetual licensing and no mandatory annual subscription.
