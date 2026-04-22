# iOS 开发 Skills 清单

更新时间：2026-04-23

这些 skills 已经安装到本机：

`C:\Users\Administrator\.codex\skills`

重启 Codex 后它们才会在新的会话里自动生效。

## 1. 这次新安装的第三方 skills

| Skill | 方向 | 我为什么选它 | 热度参考 | 来源 |
| --- | --- | --- | --- | --- |
| `swiftui-pro` | SwiftUI 页面开发 | iOS UI 主力技能，适合项目早期和中期长期使用 | `3.6k+ stars` | https://github.com/twostraws/SwiftUI-Agent-Skill |
| `swiftui-design-principles` | 视觉与界面美感 | 专门补“页面要更有美感、更 polished”的设计规则 | `9+ stars` | https://github.com/arjitj2/swiftui-design-principles |
| `swift-concurrency-pro` | 并发与异步 | 避免现代 Swift 并发写法出错 | `369+ stars` | https://github.com/twostraws/Swift-Concurrency-Agent-Skill |
| `swift-testing-pro` | 测试 | 让 Swift Testing 更像真正可维护的项目测试，而不是只会写样板 | `285+ stars` | https://github.com/twostraws/Swift-Testing-Agent-Skill |
| `swiftdata-pro` | 数据层 | 如果项目会采用 SwiftData，这个技能很省心 | `285+ stars` | https://github.com/twostraws/SwiftData-Agent-Skill |
| `ios-simulator-skill` | 构建和模拟器调试 | 适合后面在 Mac 上做 xcodebuild、模拟器运行和回归 | `826+ stars` | https://github.com/conorluddy/ios-simulator-skill |
| `ios-accessibility` | 无障碍 | 从设计到实现都能提前避免 accessibility 补救式返工 | `139+ stars` | https://github.com/dadederk/iOS-Accessibility-Agent-Skill |
| `asc-signing-setup` | 签名 | 处理 Bundle ID、证书、描述文件、签名同步 | `759+ stars` | https://github.com/rorkai/app-store-connect-cli-skills |
| `asc-xcode-build` | 构建与归档 | 管理版本号、构建号、archive/export/upload | `759+ stars` | https://github.com/rorkai/app-store-connect-cli-skills |
| `asc-testflight-orchestration` | TestFlight | 管理测试组、测试用户、测试说明 | `759+ stars` | https://github.com/rorkai/app-store-connect-cli-skills |
| `asc-release-flow` | 提审与发布 | 覆盖提审准备、提交流程、常见首发阻塞项 | `759+ stars` | https://github.com/rorkai/app-store-connect-cli-skills |

## 2. 已经内置、后面也很有用的 skills

这些已经在当前 Codex 环境里可用，不需要额外安装：

- `imagegen`：做视觉方向图、插图概念稿、图标方向探索
- `mermaid-diagram`：画信息架构图、页面流程图、系统流程图
- `github:gh-fix-ci`：后面接 GitHub Actions 之后很实用
- `github:gh-address-comments`：PR review 反馈闭环
- `doc`：如果后面要交需求文档、规格文档、提案文档

## 3. 我对这批 skills 的使用建议

### 最值得优先用的

- `swiftui-pro`
- `swiftui-design-principles`
- `swift-concurrency-pro`
- `swift-testing-pro`

这四个最适合用来把“好看”和“能长期维护”一起兼顾住。

### 当项目进入中后期再重点启用的

- `ios-simulator-skill`
- `asc-signing-setup`
- `asc-xcode-build`
- `asc-testflight-orchestration`
- `asc-release-flow`

这批更偏工程化和发布链路，等你切到 Mac 真正开始打包、签名、分发时价值最大。

## 4. 推荐的默认组合

如果后面你让我直接开始做项目，我会默认优先组合这些：

- UI 与美感：`swiftui-pro` + `swiftui-design-principles`
- 并发与状态：`swift-concurrency-pro`
- 测试：`swift-testing-pro`
- 本地数据：`swiftdata-pro`
- 发布链路：`asc-signing-setup` + `asc-xcode-build` + `asc-testflight-orchestration` + `asc-release-flow`

## 5. 注意事项

- `ios-simulator-skill` 和 `asc-*` 这类技能真正发挥价值时，需要 Mac、Xcode 和 Apple 账号链路准备好。
- `swiftui-design-principles` 的热度不算高，但它和你“前端要有美感”这个目标高度匹配，所以我还是保留了。
- 如果你后面会先在 Figma 出稿，我建议下一轮再补装一个 `Figma -> SwiftUI` 类 skill，直接把设计稿落到组件实现会更快。
