# Hello Watch

最小的 Apple Watch 原生 Demo：打开后，屏幕中央显示 **Hello World**。
使用 SwiftUI、单个 watchOS App target，最低系统版本 watchOS 10.0。
无第三方依赖，无网络请求，无 iPhone 配套 App。

## 当前验证状态

- 已创建 Swift 源码、Xcode 工程与共享运行 Scheme。
- 已加入 GitHub Actions：编译模拟器版本和未签名的真机版本，保留构建日志。
- 在 Windows 上检查工程文件引用、Info.plist 与 Scheme XML。
- **2026-12-02：首次云端 Xcode 构建成功**，模拟器 Debug 版本与未签名的真机 Release 版本均已通过。
- [查看通过的构建与日志](https://github.com/fkyxjp/hello-watch-demo/actions/runs/46836453300)。
- **尚未验证模拟器运行、屏幕显示或真机安装。** 当前 Windows 本机没有 Apple watchOS SDK。
- 本 Demo 验证目标是「源码 → 编译 → 安装 → 显示文字」；股票行情接入留到这条路径跑通后。

## 在 Mac 上运行

1. 将整个目录复制到 Mac，保留 `HelloWatch` 和 `HelloWatch.xcodeproj` 的相对位置。
2. 使用支持 watchOS 10 或更高版本的 Xcode，安装 watchOS 平台和模拟器组件。
3. 双击 `HelloWatch.xcodeproj`，选择 **HelloWatch** Scheme。
4. 运行目标选择一台系统版本不低于 watchOS 10 的 **Apple Watch 模拟器**。
5. 按 **⌘R**。启动后看到 **Hello World**，即模拟器路径跑通。

仅检查模拟器编译，可在 Mac 的项目目录执行：

```sh
xcodebuild -project HelloWatch.xcodeproj -scheme HelloWatch -configuration Debug -sdk watchsimulator -destination 'generic/platform=watchOS Simulator' -derivedDataPath DerivedData CODE_SIGNING_ALLOWED=NO build
```

这条命令只编译；仍需在模拟器启动 App 才能确认显示结果。

## 安装到自己的 Apple Watch

1. 在 Xcode 的 Settings → Accounts 登录自己的 Apple Account。
2. 在 target 的 Signing & Capabilities 中启用 Automatically manage signing，选择自己的 Team。
3. 把 `com.example.HelloWatch` 改成自己的唯一 Bundle Identifier，例如 `com.yourname.HelloWatchDemo`。
4. 使用 Xcode 的 Devices and Simulators 完成手表连接；根据设备提示完成信任和开发者模式设置。
5. 运行目标改为自己的 Apple Watch，按 **⌘R**。
6. 在真实手表上看到 **Hello World**，才算真机安装路径跑通。

若 Xcode 报签名或设备连接错误，需要按具体错误处理；模拟器编译成功不代表真机签名已完成。

## 只有 Windows 时

Windows 可以编辑这些文件，但不能使用本机 Xcode 编译、运行 watchOS 模拟器或直接安装此原生工程到 Apple Watch。
可以通过 **GitHub Actions 的云端 Mac** 编译，无须自己购买 Mac。

1. 将本工程（包括隐藏目录 `.github`）上传到 GitHub 仓库。
2. 打开仓库的 **Actions → Build Hello Watch**，查看首次推送触发的构建；也可点击 **Run workflow** 手动运行。
3. 等待任务完成。绿色结果表示模拟器与未签名真机版本都已编译成功。
4. 运行详情底部的 **Artifacts → HelloWatch-build-output** 包含编译日志与模拟器 App，保留 7 天。
5. 若失败，把该次 Actions 运行的链接发给我，我会根据日志修复。

当前流程只验证编译，尚未验证模拟器启动或屏幕显示。下载的模拟器 App 不能安装到真实手表。
标准 macOS runner 在公开仓库中免费；私有仓库的用量规则不同。

之后若要在没有本地 Mac 的情况下安装到手表，可以配置云端签名和 TestFlight 分发，
再通过与手表配对的 iPhone 安装。该路线需要加入 Apple Developer Program（通常 99 美元/年，具体以当地价格为准）。
TestFlight 构建通常最多可测试 90 天，需要定期上传新构建。这些分发配置尚未包含在本 Demo 中。

## 参考

- [Apple：创建独立 watchOS App](https://developer.apple.com/documentation/watchos-apps/creating-independent-watchos-apps/)
- [Apple：单 target watchOS App](https://developer.apple.com/documentation/watchkit/wkapplication)
- [GitHub：云端运行环境与公开仓库免费规则](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
- [Apple：TestFlight 安装说明](https://testflight.apple.com/)
- [Apple：开发者会员费用](https://developer.apple.com/help/account/membership/program-enrollment/)
