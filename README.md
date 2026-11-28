<div align="center">

# YiyiAddon Hotfix Patches

**YiyiAddon 官方独立热修补丁分发通道**

[![Website](https://img.shields.io/badge/Official%20Site-yiyiaddon.asia-2e7d5b?style=flat-square)](https://www.yiyiaddon.asia/)
[![Main Releases](https://img.shields.io/badge/Main%20Releases-fxjcangku%2Fyiyiaddon-3b6ea5?style=flat-square)](https://github.com/fxjcangku/yiyiaddon/releases)
[![Loader](https://img.shields.io/badge/Loader-Fabric-dbd0b4?style=flat-square)](https://fabricmc.net/)
[![Verify](https://img.shields.io/badge/Integrity-SHA--256%20Verified-1f6f54?style=flat-square)](#安全校验机制)

</div>

---

## 仓库定位

本仓库仅用于托管 **YiyiAddon 游戏内按需热修补丁包（`.jar`）**，供已安装正式版的玩家在客户端首页一键增量修复已知问题。

- **与正式发布隔离**：不替代主仓库正式版本，不进入官网正式下载列表，也不计入正式版下载统计。
- **按需无打扰**：补丁仅在游戏内 YiyiAddon 首页展示详细更新内容，不强制弹窗打扰；遇到强制版本升级或更高正式版发布时自动失效并让位。
- **全量合入下一正式版**：所有热修内容都会完整合并到下一公开正式版中。

> 首次安装或下载正式版本，请前往 **[YiyiAddon 官方网站](https://www.yiyiaddon.asia/)** 或 **[主发布仓库 Releases](https://github.com/fxjcangku/yiyiaddon/releases)**。

---

## 补丁包专用编号规范

热修补丁包统一使用独立专用编号 **`<正式版>-p<序号>`**（例如 `1.5-p1`、`1.5-p2`，对应标签 `patch-1.5-p1`），与正式版（`1.5`、`1.6`）彻底隔离；游戏内首页自动显示为 **`补丁包版 1.5-P1`**。

---

## 支持矩阵

| Minecraft 版本 | Windows x64 | macOS Apple Silicon (ARM64) | 资产命名规范 |
| :--- | :---: | :---: | :--- |
| **26.2** | `win64` | `mac64` | `yiyiaddon-<正式版>-p<序号>-26.2-<平台>.jar` |
| **26.1.2** | `win64` | `mac64` | `yiyiaddon-<正式版>-p<序号>-26.1.2-<平台>.jar` |
| **26.3** | `win64` | `mac64` | `yiyiaddon-<正式版>-p<序号>-26.3-<平台>.jar` |
| **1.21.11** | `win64` | `mac64` | `yiyiaddon-<正式版>-p<序号>-1.21.11-<平台>.jar` |

---

## 安全校验机制

客户端在下载并应用任何补丁包之前，都会自动执行以下完整校验，任意一项未通过均立即中止且保留原模组包：

1. **HTTPS 白名单来源**：仅允许通过官方加速通道或本仓库 HTTPS Release 附件下载。
2. **SHA-256 摘要强校验**：下载完成后与下发元数据中的 64 位 SHA-256 摘要逐字节核对。
3. **包体与契约检查**：校验 `fabric.mod.json` 模组 ID、版本号防降级、目标 Minecraft 版本与平台原生库（`yiyiaddon-package.json`）。
4. **原子换包与自动重启**：退出游戏释放文件锁后自动替换 `mods/` 中的旧包并重新启动游戏；所有配置、点位与存档均完整保留。

---

## 相关链接

- 官方网站：[https://www.yiyiaddon.asia/](https://www.yiyiaddon.asia/)
- 正式版发布：[https://github.com/fxjcangku/yiyiaddon/releases](https://github.com/fxjcangku/yiyiaddon/releases)
