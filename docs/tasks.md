# 项目任务台账

## 未发布

- 本版目标：在 fork 集成上游 [PR #1005](https://github.com/fcitx5-android/fcitx5-android/pull/1005)，以独立包名交付横屏悬浮试用包。
- 实际改动：保留 PR 原提交；合并时保留上游配置对象拷贝与 PR 的悬浮配置转发；CI 独立构建、签名并核验 ARM64 主程序与配套 Rime 插件。
- 目标结果：源码合并已完成；CI 签名包与 HyperOS 实测待验证。
- 验证与交付：静态检查通过。本轮真实构建、安装及游戏触控未验证。试用包和插件各有独立包名，原版和现有词库保持原位。

## 待完善

## 待做

- [ ] 核对 CI 构建与签名；验证 HyperOS 横屏下拖动、缩放、点击透传及竖屏恢复。

## 已完成

- 合入 #1005 的悬浮键盘实现；保留原作者提交历史。

## 已拒绝

## 已失败

- CI run 51809930252 used a missing release unit-test task. Retry uses the upstream PR's debug test task with the 13 geometry tests, and builds the release APKs separately. The PR documents a pre-existing theme-serialization test failure outside this scope.
