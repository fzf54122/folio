<p align="center">
  <img src="build/icons/128x128.png" width="96" height="96" alt="Folio 图标">
</p>

# 🗂️ Folio

**应用菜单里有两个同名入口，该改哪一个？**

Folio 集中显示 Deepin 和其他 Linux 桌面上的 `.desktop` 文件，标明用户目录、系统目录和 Flatpak 导出目录之间的覆盖关系。想换图标或改启动命令，可以编辑用户副本，保留系统原件。删除前会自动备份。

[产品页](https://fzf54122.github.io/folio/) · [安装](#安装) · [功能](#功能) · [开发](#开发) · [作品集](https://fzf54122.github.io/)

## 功能

- **多路径扫描**：`~/.local/share/applications`、`/usr/share/applications`、flatpak 导出目录等，遵循 XDG union 语义并标注覆盖关系
- **编辑**：表单编辑常用字段 + 源码视图直改，未在表单中的字段（本地化 Name、Desktop Actions）原样保留
- **新建**：模板向导，固定写入用户目录
- **删除**：删除前自动备份到 `~/.local/share/desktop-manager/backup/`
- **系统文件只读**：`/usr/share` 下的文件不直接改，引导复制到用户目录（union 覆盖系统项），避免提权风险

## 安装

从 [Releases](https://github.com/fzf54122/folio/releases) 下载 deb 包安装：

```bash
sudo dpkg -i deepin-desktop-manager_<version>_amd64.deb
# 依赖缺失时
sudo apt-get install -f
```

运行时依赖 `libnotify4`（deb 包已声明）。

## 开发

```bash
npm install
npm run dev      # 开发模式
npm test         # 单元测试（parser / editor）
npm run dist     # 构建 + 打包到 release/（dir）
npm run dist:deb # 构建 + 打包 deb
```

## 技术栈

Electron 22（兼容 deepin 20.9 的 glibc 2.28）+ electron-vite + Vue 3 + Naive UI。

主进程负责文件 IO（原子写入 + 备份），渲染进程通过 contextBridge 暴露的 API 通信，开启 contextIsolation。

## 已知问题排查

**Plank / Dock 图标模糊或无法固定**：deb 包内 desktop 文件的 `StartupWMClass` 必须与 Electron 实际窗口类一致（本应用为 `deepin-desktop-manager`）。若安装旧版本后出现图标异常，可手动修正 `/opt/desktop-manager` 下或 `/usr/share/applications/deepin-desktop-manager.desktop` 中的 `StartupWMClass` 字段，然后重启 Plank（`pkill plank && nohup plank &`）。

## 许可证

[MIT](LICENSE)