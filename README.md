# VerveCode Release 说明

仓库地址：`git@github.com:yhongm/VerveCode.git`  
Releases 页面：<https://github.com/yhongm/VerveCode/releases>

---

## 下载方式

- **Android**：
  - 优先通过 **Google Play** 安装：<https://play.google.com/store/apps/details?id=com.yhongm.vervecode>
  - 也可直接在本页 Assets 中下载 `.apk` 安装包侧载安装。
- **iOS**：
  - 在本页 Assets 中下载 `.ipa` 安装包。

---

## ⚠️ iOS 安装重要提示（未签名 IPA，需自签名）

本仓库 Release 提供的 iOS `.ipa` 安装包为**未签名版本（Unsigned IPA）**，直接安装会被 iOS 系统拦截并提示无法验证完整性。

请在下载 `.ipa` 后，使用以下任一方式自行签名后再安装到 iOS 真机：

1. **Sideloadly / AltStore / SideStore（推荐，使用个人 Apple ID 自签名）**
   - 下载并打开 Sideloadly / AltStore / SideStore，连接 iPhone 并登录你的 Apple ID。
   - 选择从本页面下载的 `.ipa` 文件进行签名并安装。
   - 安装完成后，前往 iPhone **「设置 → 通用 → VPN 与设备管理」** 中信任对应的开发者证书即可打开使用。
2. **个人/企业 Apple 开发者证书重签名（Xcode / `codesign` / 第三方签名工具）**
   - 使用你自己的 Apple Developer 证书与描述文件（Provisioning Profile）对 `.ipa` 重签名后通过 Xcode 或 Apple Configurator / `devicectl` 安装。
3. **TrollStore（适用于支持的核心版本）**
   - 若设备已安装 TrollStore，可直接导入 `.ipa` 永久签名安装。

---

## English Notice (iOS Unsigned IPA)

- **Android**: Install via [Google Play](https://play.google.com/store/apps/details?id=com.yhongm.vervecode) or download the `.apk` from GitHub Releases.
- **iOS**: The `.ipa` attached to GitHub Releases is **unsigned**. You must **self-sign** it before installing on an iOS device (for example using **AltStore**, **SideStore**, **Sideloadly** with your Apple ID, your own Apple Developer certificate, or **TrollStore** on supported devices). After signing with a personal Apple ID, trust the developer profile in **Settings → General → VPN & Device Management**.
