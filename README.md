# iOS 化工程（第 1 步：空壳验证）

目标：确认 **Ren'Py 7.4.11 引擎 + 现代 Xcode** 能编出可在 iPhone 16 Pro 上运行的 App。
这一步不碰游戏数据、不改引擎代码，只是"能不能活"的体检。

## 产物
`RenPyShell-unsigned.ipa` —— 未签名，用 Sideloadly 配你的免费 Apple ID 现签。

## 流程
1. GitHub Actions（`macos-15-intel` 免费 runner）：
   - 下载 Ren'Py SDK 7.4.11 + renios（iOS 支持包，61.6 MB）
   - 用 SDK 自带演示项目 `the_question` 当占位工程
   - `renpy.sh launcher ios_create` / `ios_populate` 生成 Xcode 工程
   - `xcodebuild -sdk iphoneos CODE_SIGNING_ALLOWED=NO` 编译
   - 打包成未签名 ipa
2. 本机用 Sideloadly 签名安装，验证：能进主菜单、能点、能存档。

## 已知风险（编译期就会暴露）
- `macos-15-intel` 这个 runner 标签若不可用 → 换 `macos-15` + 装 Rosetta。
- 7.4.11 工程的 `IPHONEOS_DEPLOYMENT_TARGET` 很低，已被强制抬到 15.0。
- 7.4.11 用 OpenGL ES；iOS 26 上是否仍可用，只有实机能回答（这正是本步要验的）。

## 通过之后
- 通过 → 走方案 A：同一个空壳，把 3.15 GB `game/` 塞进 `Payload/*.app/game/` 再签，当天出成品。
- 不通过 → 先解决 7.4.11 的 Xcode/iOS 兼容（或改用 Ren'Py 8.x 引擎 + 把游戏脚本迁到 py3），再谈播放器。
