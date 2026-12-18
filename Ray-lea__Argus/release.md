tag: v0.9.1
name: Argus v0.9.1
published_at: 2026-12-17T20:01:33Z
prerelease: False

**简体中文** · [繁體中文](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/zh-TW.md#091---2026-12-17) · **English** · [Español](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/es-ES.md#091---2026-12-17) · [Deutsch](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/de-DE.md#091---2026-12-17) · [日本語](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/ja-JP.md#091---2026-12-17) · [한국어](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/ko-KR.md#091---2026-12-17) · [Français](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/fr-FR.md#091---2026-12-17) · [Русский](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/ru-RU.md#091---2026-12-17) · [Türkçe](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/tr-TR.md#091---2026-12-17) · [Português (Brasil)](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/pt-BR.md#091---2026-12-17) · [עברית](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/he-IL.md#091---2026-12-17) · [Українська](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/uk-UA.md#091---2026-12-17) · [العربية](https://github.com/Ray-lea/Argus/blob/v0.9.1/changelog/ar-SA.md#091---2026-12-17)

## 简体中文

### 修复

- **任务栏监控与新版任务栏**：较新的 Windows 11 把通知图标与时钟放进了任务栏按钮所在的区域。v0.9.0 因此误判“托盘旁”没有空余：按钮居中时退到“任务栏左侧”，按钮靠左或在垂直任务栏上时不显示。现在任务栏监控可正常显示在托盘旁。（[#639](https://github.com/Ray-lea/Argus/issues/639)、[#640](https://github.com/Ray-lea/Argus/issues/640)、[#641](https://github.com/Ray-lea/Argus/issues/641)）
- **任务栏监控时有时无**：尝试修复 Windows 11 任务栏按钮居中时（例如在其他显示器上），任务栏监控反复消失又出现、使用截图工具后消失的问题。开始按钮的位置改为以实际读到的按钮为准。
- **管理员运行与免安装版**：开启“允许以管理员身份运行”后，以普通权限运行另放的免安装版，打开的是该免安装版本身，不再转而打开已授权的安装版。需要管理员权限时，以管理员身份运行它即可。
- **界面偏好保存**：修复两次保存重叠时界面偏好文件末尾残留旧内容，此后每次保存都失败、偏好回到默认值的问题。这样损坏的文件在下次保存时自动修复，保留原有偏好与窗口位置，原文件另存为 `preferences.json.bad`。

## English

### Fixes

- **Taskbar monitor on the newer taskbar**: Newer Windows 11 builds place the notification icons and the clock in the same area as the taskbar buttons. v0.9.0 therefore found no room at “Next to tray”: the monitor moved to the “Left side” on a taskbar with centered buttons, and did not show on a left-aligned or vertical taskbar. The taskbar monitor now shows next to the tray again. ([#639](https://github.com/Ray-lea/Argus/issues/639), [#640](https://github.com/Ray-lea/Argus/issues/640), [#641](https://github.com/Ray-lea/Argus/issues/641))
- **Taskbar monitor appearing and disappearing**: Attempted to fix the taskbar monitor repeatedly disappearing and reappearing on a Windows 11 taskbar with centered buttons, such as on a secondary display, and disappearing after a screenshot tool was used. The Start button's position now comes from the button as read.
- **Run as administrator and the portable version**: With “Allow running as administrator” on, running a separately kept portable version with standard permissions now opens that version, rather than the authorized installed version. To use administrator permissions, run it as administrator.
- **Saving interface preferences**: Fixed the interface preferences file keeping the end of earlier content when two saves overlapped, after which every save failed and preferences returned to their defaults. A file damaged this way is repaired on the next save, keeping existing preferences and window positions, and the original is kept as `preferences.json.bad`.

---

## 下载文件说明 / Download files

### 简体中文

日常使用建议选择安装版，便于更新和维护。

| | 安装版（推荐） | 免安装版 |
|---|---|---|
| **文件** | x64：`Argus_0.9.1_x64-setup.exe`<br>ARM64：`Argus_0.9.1_arm64-setup.exe` | x64：`Argus_0.9.1_x64.exe`<br>ARM64：`Argus_0.9.1_arm64.exe` |
| **使用方式** | 安装至 `Program Files`，安装与更新需管理员授权 | 单文件，下载后直接运行 |
| **版本更新** | 应用内下载并安装 | 仅提示新版本，需手动下载并替换 EXE |
| **快捷方式与卸载入口** | 安装时自动创建 | 无 |
| **特权服务与任务管理器替换**（如已启用） | 随版本更新自动同步 | 替换 EXE 后，需在“设置 → 权限”中单击“更新服务” |

- 两个版本共用当前 Windows 账户的设置与历史数据。
- 特权服务和 PawnIO 均为可选组件，可在设置中按需安装或启用。

### English

The installer is recommended for everyday use, as it is easier to update and maintain.

| | Installer (recommended) | Portable version |
|---|---|---|
| **File** | x64: `Argus_0.9.1_x64-setup.exe`<br>ARM64: `Argus_0.9.1_arm64-setup.exe` | x64: `Argus_0.9.1_x64.exe`<br>ARM64: `Argus_0.9.1_arm64.exe` |
| **Setup** | Installs to `Program Files`; installing and updating require administrator permission | Single executable; runs directly after download |
| **Updates** | Downloaded and installed in the app | Notification only; download and replace the EXE manually |
| **Shortcuts and uninstall entry** | Created during installation | None |
| **Privileged service and Task Manager replacement** (if enabled) | Updated together with Argus | After replacing the EXE, click **Update service** in Settings → Permissions |

- Both versions share the settings and history of the current Windows account.
- The privileged service and PawnIO are optional components that can be installed or enabled in Settings as needed.

---

[代码签名策略（Code signing policy）](https://github.com/Ray-lea/Argus/blob/main/README.md#code-signing-policy) · [Code signing policy (English)](https://github.com/Ray-lea/Argus/blob/main/readme/README.en.md#code-signing-policy)
