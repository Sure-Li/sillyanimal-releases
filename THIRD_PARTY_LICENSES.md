# 第三方开源组件与上游归属声明 / Third-Party Licenses

本软件包含自有专有代码与自制美术素材（见根目录 `LICENSE`），同时包含或衍生自以下开源项目与第三方开源组件。各开源组件的版权与许可条款仍归其各自著作权人所有。

---

## 1. S0u1/silly-cat

- 上游项目地址：<https://github.com/S0u1/silly-cat>
- 许可协议：MIT License

以下为上游项目原始 MIT License 与版权声明全文：

```text
MIT License

Copyright (c) 2026 S0u1

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 2. ailcc/silly-cat（互动设计与机制参考归属）

部分桌面宠物互动设计、娱乐玩法与交互细节借鉴、改编自 `ailcc/silly-cat` 的公开设计思路（包括相关互动模式与桌面宠物交互灵感），在此致谢并保留相应归属说明。

---

## 3. 开源桌面框架与第三方依赖库

本应用使用 **Tauri 2** 构建桌面外壳，并依赖 Rust 与 Node.js 社区开源库，主要组件及其许可协议包括：

- **Tauri 2 (`tauri`, `tauri-build`, `tauri-plugin-updater`, `tauri-plugin-single-instance`, `@tauri-apps/cli`)** — Dual-licensed under Apache-2.0 OR MIT（<https://github.com/tauri-apps/tauri>）
- **Serde (`serde`, `serde_json`)** — Apache-2.0 OR MIT
- **Tokio (`tokio`)** — MIT
- **base64 (`base64`)** — Apache-2.0 OR MIT
- **minisign-verify (`minisign-verify`)** — ISC
- **tempfile (`tempfile`)** — Apache-2.0 OR MIT
- **windows-sys (`windows-sys`)** — Apache-2.0 OR MIT（仅 Windows 构建目标）
- **objc2 / objc2-app-kit** — MIT（仅 macOS 构建目标）
- 其余传递依赖（`Cargo.lock` 与 `package-lock.json` 中声明）各自适用 Apache-2.0、MIT、BSD、ISC 等对应开源协议。

上述第三方开源组件均在各自适用的开源协议条款下合法使用。
