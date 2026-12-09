# linux-terminal

GNOME Terminal 的垂直标签栏补丁：标签栏可以放在窗口左侧或右侧。

本仓库只保存补丁，不包含上游源码。

- 上游：<https://gitlab.gnome.org/GNOME/gnome-terminal>
- 基线：tag `3.52.0`（`09c8b31`）

## 补丁

| 补丁 | 改动文件 | 说明 |
|------|----------|------|
| `0001-schemas-Enable-left-and-right-tab-positions.patch` | `src/org.gnome.Terminal.gschema.xml` | 启用 `tab-position` 的 `left` / `right` 取值 |
| `0002-notebook-Do-not-expand-tabs-when-the-tab-bar-is-on-t.patch` | `src/terminal-notebook.cc` | 标签栏在左右两侧时，标签保持自然高度，不再被拉伸到占满窗口 |

## 使用

```sh
git clone --depth 1 --branch 3.52.0 https://gitlab.gnome.org/GNOME/gnome-terminal.git
cd gnome-terminal
git am /path/to/linux-terminal/patches/*.patch
```

编译安装打过补丁的版本后，切换标签栏位置：

```sh
gsettings set org.gnome.Terminal.Legacy.Settings tab-position left
```

可选值：`left`、`right`、`top`、`bottom`。
