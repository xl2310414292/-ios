# 米风计算器 (MiCalcClone for iOS)

仿小米计算器风格的原生 SwiftUI iOS 轻量版，支持 iOS 16+，内置 GitHub Actions 云端自动编译脚本，可一键生成**未签名 `.ipa`** 供自签或巨魔（TrollStore）安装。

## 包含模块

1. **计算（标准 / 科学）**：实时预览表达式结果、可滚动历史记录（点击任意历史条目可回填重新编辑）、一键切换中文财务大写金额、角度/弧度切换与常用科学函数。
2. **换算**：汇率换算（内置参考汇率 + 支持右上角一键联网更新）、数字大写、亲戚称呼计算器、BMI 身体质量指数（中国成人标准）、8 类单位换算（长度、面积、体积、重量、温度、速度、时间、数据存储）。
3. **理财**：房贷计算器（商业贷款 / 公积金 / 组合贷，等额本息 / 等额本金及前 12 期还款明细）、中国个税与五险一金计算器（1–12 月累计预扣法明细）。

## 如何云端编译出未签名 IPA（无需 Mac）

1. 在 GitHub 上新建一个仓库（公开或私有均可）。
2. 将本压缩包**解压后的所有文件**（注意包含隐藏目录 `.github/workflows/build-ipa.yml`）上传到该仓库根目录并推送到 `main` 分支。
   - 如果直接在 GitHub 网页上传文件，请确认 `.github/workflows/build-ipa.yml` 也已上传成功。
3. 打开仓库顶部的 **Actions** 页面，点击左侧的 **Build Unsigned IPA**。
4. 点击右侧 **Run workflow**（如果你是刚 push 到 `main`，会自动开始构建），等待约 2–3 分钟编译完成。
5. 点进已完成的构建记录，在底部 **Artifacts** 区域下载 `MiCalcClone-unsigned-ipa`，解压即可得到 `MiCalcClone-unsigned.ipa`。

## 自签安装说明

* **TrollStore（巨魔）**：直接导入 `MiCalcClone-unsigned.ipa` 安装即可永久有效。
* **Sideloadly / AltStore / SideStore / 爱思助手 / 轻松签**：直接选择 `MiCalcClone-unsigned.ipa`，使用你的 Apple ID 或个人证书签名安装即可。
* 如需修改应用显示名称或 Bundle ID，可编辑 `MiCalcClone/Info.plist` 中的 `CFBundleDisplayName` 和 `project.yml` 中的 `PRODUCT_BUNDLE_IDENTIFIER` 后重新触发构建。
