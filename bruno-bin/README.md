# Bruno 官方二进制包

本地管理 `bruno-bin`，提供 `bruno`，与 AUR/其他来源的 `bruno` 冲突。
仅支持 x86_64，使用官方完整 DEB（含 Electron 及其资源），不混用系统 Electron。
构建不会安装应用或修改现有 Bruno 用户配置。

```sh
make srcinfo
make check
make build-bruno-bin
# 审阅构建产物后再自行决定是否安装；本仓库不自动安装。
```

构建额外需要 Arch 的 `asar`、Python 和 Node.js；不要使用 `makepkg -s/-i`
隐式安装。保留 Chromium 沙箱，包内 `chrome-sandbox` 设为 root 所有的 4755，
不添加 `--no-sandbox`。`package()` 复制源文件，支持复用源码重新打包。

## 版本与 AUR 对照

2026-12-03 核查，[官方 latest API](https://api.github.com/repos/usebruno/bruno/releases/latest)
返回 [v4.4.0](https://github.com/usebruno/bruno/releases/tag/v4.4.0)，发布于 2026-11-24。
DEB SHA-256 与 API asset `digest` 一致：
`5d9e05b4fd2c4ecfbf24fc4280622d4c3a17db22c5ab709eea8ab13db46cf2a0`。

[AUR bruno-bin](https://aur.archlinux.org/packages/bruno-bin) 的 Git HEAD 为
`ba20941e7f87d9dc1105b36a2394561773dbbaa2`（2026-11-04，4.3.0-1）。
该提交仅更新版本和 DEB 校验值。AUR 配方直接展开 DEB，本包保留隐私修补、
与 DEB 运行依赖对应的 Arch 依赖，以及 `chrome-sandbox` 的 setuid 权限。

## 自动更新和遥测

补丁以经过校验的 DEB 内 `resources/app.asar` 为依据。PostHog key 直接编译进发布包。

- `src/store/preferences.js`：将 `autoupdate.downloadUpdates`、`telemetry.enabled`
  的默认值及缺失字段的 fallback 从 true 改为 false。已有显式偏好不被重写。
- `src/ipc/updater.js`：`registerAutoUpdater()` 在配置更新器、网络检查和定时器前
  检查 `process.resourcesPath/portable.json`，存在则直接返回。
  包内加入空 JSON 标记并移除 `app-update.yml`；因此即使旧偏好开启更新，也不启动更新器。
- `web/static/js/index.*.js`：移除两个编译进去的 PostHog key。
  事件捕获在 key 为空时返回；onboarding feature flag 获取同样检查 key，
  因此不会在偏好载入前或 opt-out 的旁路事件中初始化客户端。
  这比仅改默认值更严格：该包无法通过偏好开关重新启用 PostHog，更新也由 pacman 管理。
- `src/utils/license.js`：在请求序列化边界去掉激活、后台验证、试用及升级链接
  请求中的可选 `appDistinctId` / `posthogDistinctId`，避免授权链路继续携带遥测关联 ID。
  不删除授权必需的设备标识。

修补对上游代码模式和 key 数量有严格断言；更新改变结构时构建失败，须人工审阅。
重新打包时保留上游 `app.asar.unpacked` 的原生模块布局。`check()` 比对原始及最终
ASAR 的条目布局，再次解包并核对版本、默认值、PostHog key 移除情况和 portable 守卫。
`make check` 另含离线修补回归测试。

用户请求、授权、试用和更新日志仍可联网。例如，显式激活试用会提交设备标识。

## 更新

1. 查询官方 latest Release，检查 tag、发布日期和 Linux amd64 DEB 的 API digest。
2. 修改 PKGBUILD 版本、修订号及固定校验值，核对许可文件。
3. 人工检查新 DEB 中偏好、更新器及所有 PostHog 调用，按需修改 `privacy.py` 和测试。
   不使用 `SKIP` 或跳过完整性验证来应付上游变化。
4. 更新 `privacy.py` 的 source 校验值，运行根目录 `make srcinfo`、`make check`、
   `make build-bruno-bin`，审阅归档内容、沙箱权限及版本。不自动发布或同步 AUR。
