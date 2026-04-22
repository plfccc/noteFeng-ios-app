# noteFeng iOS App Bootstrap

这个仓库先作为 `noteFeng` 的 iOS 项目启动底座，当前重点不是写业务代码，而是把前置条件、开发流程和可复用的 agent skills 先整理好，方便后面正式开工。

## 当前已完成

- 整理了一版 iOS App 开发前置要求清单
- 筛选并安装了一批适合 iOS 全流程开发的第三方 skills
- 预留了后续设计、研发、测试、TestFlight、提审的工作入口

## 文档入口

- [iOS 开发前置要求](./docs/ios-app-prerequisites.md)
- [已安装 Skills 清单](./docs/skills-stack.md)

## 关键提醒

- 当前工作机是 Windows，可以继续做需求梳理、信息架构、接口设计、文档、仓库管理和 AI 协作。
- 真正的 iOS 编译、模拟器调试、签名、归档、上传 App Store Connect 仍然需要一台 Mac。
- 新安装的 skills 需要重启 Codex 才会在后续会话里自动生效。

## 建议的下一步

1. 先确定产品方向：目标用户、核心场景、付费方式、是否需要登录、推送、内购。
2. 先出一版视觉方向板和关键页面草图，再进入 SwiftUI 结构设计。
3. 在 Mac 上准备 Xcode、签名和测试设备后，再开始项目脚手架搭建。
4. 搭建第一版仓库结构时，优先把设计系统、导航结构、数据模型和接口约定定下来。
