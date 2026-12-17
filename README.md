# zmoa-ohos-builder

zmoa 鸿蒙（Flutter ohos）release `.app` 打包专用 CI 仓库。在 GitHub Actions 的 macOS runner 上，把 zmoa 工程打成 **prod 签名的 App Pack（`.app`）**，可直接上传 AppGallery Connect 提审，产物发布到 release `ohos-latest`。

> **本仓库是 PUBLIC。** 选公开是为了让 Actions（含 macOS runner）免费运行、不吃私有仓库计费分钟。代价是下面这些对任何人可下载：workflow 文件、`src-cache` release 里的**工程源码快照**、`ohos-latest` release 里的 **`.app`**。Actions secrets（签名证书 / 密码 / Profile）仍然不可被外部读取。

## 公开仓库的可见面

| 内容 | 匿名可访问 | 说明 |
|---|---|---|
| `.github/workflows/ohos-release.yml` | 是 | 只有参数和步骤，无密钥 |
| `src-cache` 的 `src-zmoa-ohos.tar.gz` | 是 | 工程完整源码 + `pubspec.yaml` 里 18 个 `path:` 依赖闭包（`/Users/zcj/D/work_zbcx/harmonyos/sdk/zfpub4*`） |
| `cli-tools` 的 Command Line Tools zip | 是 | 华为命令行工具安装包（也可改用 secret `OHOS_CLI_TOOLS_URL` 不公开） |
| `ohos-latest` 的 `.app` | 是 | 拿着可解包看代码资源，**请勿把源码/包公开**时改走私有仓库 + self-hosted runner |
| Actions secrets | 否 | 证书、密码、Profile 只在 runner 内解密 |
| Actions 日志 | 是 | 含 bundleName / 版本号 / 证书信息，不含密码 |

## 目录

```
.github/workflows/ohos-release.yml   # 唯一工作流：还原快照 → 装命令行工具/Flutter → 注入签名 → 打 .app → 发布
README.md
```

## 需要的 Repository Secrets

| Secret | 内容 |
|---|---|
| `OHOS_KEYSTORE_B64` | `oa.p12` 的 base64（`base64 -i oa.p12`） |
| `OHOS_PROFILE_B64` | `oa.p7b` 的 base64 |
| `OHOS_CERT_B64` | `oa.cer` 的 base64 |
| `OHOS_STORE_PASSWORD` | keystore 密码（明文） |
| `OHOS_KEY_PASSWORD` | key 密码（明文） |
| `OHOS_KEY_ALIAS` | 别名，`key` |
| `OHOS_CLI_TOOLS_URL`（可选） | Command Line Tools zip 的直链；不设则从 `cli-tools` release 资产取 |

仓库本身不放任何私钥、密码。

## 需要准备的 Release

| Tag | 资产 | 说明 |
|---|---|---|
| `src-cache` | `src-zmoa-ohos.tar.gz` | 保留绝对路径的源码快照，解包到 `/` 后 `/Users/zcj/...` 原样恢复 |
| `cli-tools` | `commandline-tools-mac-<arch>-26.0.0.865.zip` | 华为官网下载的 Command Line Tools（内嵌 SDK / hvigorw / ohpm / node），架构需与 runner 匹配 |
| `ohos-latest` | 构建产物 `.app` | 由 workflow 自动创建/覆盖 |

## 触发构建

Actions → **HarmonyOS .app Build** → Run workflow，参数：

| 参数 | 说明 | 默认 |
|---|---|---|
| `build_id` | 产物文件名标识 | `release` |
| `source_tag` / `source_asset` | 源码快照 release / 文件名 | `src-cache` / `src-zmoa-ohos.tar.gz` |
| `cli_tools_tag` / `cli_tools_asset` | 命令行工具 release / zip 名 | `cli-tools` / `commandline-tools-mac-arm64-26.0.0.865.zip` |
| `project_path` | 解包后的工程绝对路径 | `/Users/zcj/D/work_zbcx/harmonyos/code/zmoa` |
| `build_name` / `build_number` | versionName / versionCode | `4.1.6` / `1000001` |
| `runner` | runner 标签（arm64 用 `macos-15`，x64 用 `macos-15-intel`） | `macos-15` |
| `release_tag` | 产物发布 release | `ohos-latest` |

命令行：

```bash
gh workflow run ohos-release.yml -R flutter-zcj/zmoa-ohos-builder \
  -f build_name=4.1.6 -f build_number=1000001
```

## 本地等价构建命令

```bash
cd /Users/zcj/D/work_zbcx/harmonyos/code/zmoa
env -u NODE_OPTIONS \
  DEVECO_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
  HOS_SDK_HOME=/Applications/DevEco-Studio.app/Contents/sdk \
  /Users/zcj/D/work_zbcx/Android/env/flutter_flutter/bin/flutter build hap \
    --release --target-platform ohos-arm64 --no-tree-shake-icons \
    --build-name=4.1.6 --build-number=1000001
cd ohos && hvigorw assembleApp --mode project -p product=default -p buildMode=release --no-daemon
```

## 已知前提 / 注意

1. **签名配置**：workflow 会用 secrets 里的明文密码在 runner 上生成 `ohos/build-profile.json5`（本地 `build-profile-prod.txt` 里是 DevEco 本机加密串，换机器解不开）。`storePassword` / `keyPassword` 目前本地验证为同一个密码 `zgis123!`，`keyAlias=key`。
2. **必须 `--no-tree-shake-icons`**：工程内多个图标字体共用一个 family，release 开启 tree-shake 会报 `IconTreeShakerException`。
3. **版本号**：`flutter build hap` 会用 `local.properties` 的 `flutter.versionName/versionCode` 覆盖 `AppScope/app.json5`，所以必须显式传 `--build-name` / `--build-number`。
4. **runner 架构**：本机是 Intel x64（darwin-x64），GitHub 的 `macos-15` 是 arm64。若 `commandline-tools-mac-arm64-*` 不存在或不可用，把 `runner` 改成 `macos-15-intel` 并上传 x64 版 zip；实在不行改用 self-hosted runner（内网 Mac，无需下载工具）。
5. **Flutter SDK**：workflow 克隆 `https://gitcode.com/CPF-Flutter/flutter_flutter.git` 的 `oh-3.44.9-release` 分支（与本机一致）。首次构建会下载 ohos engine 产物，耗时较长。
6. **源码快照不包含** `.dart_tool` / `.flutter-plugins*` / `ohos/local.properties` / 签名文件，这些由 workflow 重新生成或从 secrets 注入。
7. **提审**：本仓库只负责产出 `.app`。上传与提审可在 AGC 网页手动操作，或后续接 `harmony-ops` / 华为 Connect API 自动上传（需要服务账号凭证，放 secrets）。
