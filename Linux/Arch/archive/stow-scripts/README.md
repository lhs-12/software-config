<h1><center>Stow 配套脚本</center></h1>

# 概述

使用 GNU Stow 为基础的 dotfiles 部署脚本, 现已使用 Mise Bootstrap 取代. 不再维护.

脚本内部依赖相对 dotfiles 相对路径, 若需要使用, 需要将文件搬迁回原位置才能用.

| 文件                     | 原位置                            |
| ------------------------ | --------------------------------- |
| `.stowrc`                | `dotfiles/.stowrc`                |
| `setup-dotfiles.sh`      | `dotfiles/setup-dotfiles.sh`      |
| `dotfiles-arch-kde.conf` | `dotfiles/dotfiles-arch-kde.conf` |
| `dotfiles-wsl-arch.conf` | `dotfiles/dotfiles-wsl-arch.conf` |

---

这套脚本初次部署 dotfiles 的步骤 (以 KDE Plasma 举例):

```bash
git clone https://github.com/lhs-12/software-config ~/software-config
cd ~/software-config/dotfiles
bash setup-dotfiles.sh dotfiles-arch-kde.conf --auto
git restore . # 回滚 stow adopt 修改
```

# 本方案讲解

来源: [Mise Discussion Comment](https://github.com/jdx/mise/discussions/13934#discussioncomment-18743068)

## 组成

- `setup-dotfiles.sh`: 通用部署脚本. 读取一份软件包清单, 并对每个包调用一次 stow
- `dotfiles-*.conf`: 环境清单, 每个环境一份, 内含 `[FOLD]` / `[NO_FOLD]` 两个包列表, 如 `dotfiles-arch-kde.conf` 和 `dotfiles-wsl-arch.conf`
- `.stowrc`: stow 的默认参数文件; 由于部署脚本在 dotfiles 目录下运行 stow, 因此会自动读取该文件; 里面包含一组 `--ignore` 排除规则
- 顶层包目录: dotfiles 目录下按软件划分的通用配置 (如 `Bash/`, `LazyVim/`)
- 平台专用目录: 比如 `WSL-Arch/` 和 `MSYS2/` 目录, 存放特殊环境的软件包; 在清单里以 `WSL-Arch/Systemd` 这样的形式引用
- 特殊环境的初始化: `setup-wsl-arch.sh` / `setup-msys2.sh` 处理特殊环境的初始化 (git 配置, 字体, 环境检查...), 独立于 stow 流程

每个包的目录结构就是部署后的结构, 每个软件包都是一个迷你的 home 目录:

```text
dotfiles/
├── LazyVim/                        # [FOLD] 单一分支: 整棵树折叠
│   └── .config/nvim/               #   → ~/.config/nvim 成为一个目录链接
├── Pictures/                       # [FOLD] 目标 ~/Pictures 预先存在, 这一层不折叠
│   └── Pictures/
│       ├── Icons/                  #   → ~/Pictures/Icons, 各自折叠成一个目录链接
│       └── Wallpapers/             #   → ~/Pictures/Wallpapers
├── Kitty/                          # [FOLD] 混合: 能折叠的折叠, 父目录已存在的逐文件
│   └── .config/
│       ├── autostart/kitty-quick-terminal.desktop    # 父目录由某个 NO_FOLD 包创建 → 逐文件
│       ├── kitty/                                    # → ~/.config/kitty 成为一个目录链接
│       └── systemd/user/kitty-quick-terminal.service # 同上 → 逐文件
└── Xremap/                         # [NO_FOLD] 全部逐文件
    └── .config/
        ├── autostart/xremap.desktop
        ├── systemd/user/xremap.service
        └── xremap/config.yml       # 即使这个目录是独占的, NO_FOLD 规则仍然逐文件链接
```

清单节选 (`dotfiles-arch-kde.conf`):

```bash
[NO_FOLD]
Xremap      # key remapping

[FOLD]
LazyVim     # Neovim config
Pictures    # personal pictures
Kitty       # terminal
```

## 特性

1. 软件包布局与部署布局一致: stow 的 `-t` 始终是 `$HOME`, 因此软件包的内部目录结构就是部署后链接的结构. 目录即规则, 不需要在配置文件里逐个目录写映射关系
2. 软件配置隔离: 脚本逐包循环, 每个包单独调用一次 stow; 每个包只放自己这个软件的配置, 互不干扰
3. 灵活的组合清单: `dotfiles-<name>.conf` 清晰地记录软件配置的组合; 一个仓库按环境保存多份清单 (arch-kde, wsl-arch). 清单支持行内 `#` 注释, 用空行做逻辑分组, 一行写多个包, 以及用斜杠形式引用多级包 (如 `WSL-Arch/Systemd`)
4. 灵活的按包切换/撤销: 由于配置是隔离的, 一个包可以 `stow -D` 取消链接, 再重新链接. 比如我有两套 Neovim 配置 (LazyVim 和 NeoVim-Test), 切换很方便
5. 两档链接粒度: `--no-folding` 标志区分两种粒度. FOLD 允许将目录折叠成单个符号链接 (适合目标目录基本由仓库管理的情况); NO_FOLD 逐文件链接 (适合目标目录内有非托管文件, 如程序生成文件或本机专属配置)
6. 轻松合并变更: 使用 `--adopt`, 已存在的文件会被拉回 git 仓库并创建链接, 首次部署时现有的配置直接被吸收; 之后所有改动都可以在 VSCode 等编辑器审阅修改, 或者 `git restore .` 快速重置回仓库定义的状态
7. 逐个审阅或快速应用: 默认先展示 stow 的 dry-run 做逐包预览, 每个包单独确认; 给脚本加 `--auto` 则跳过提示
8. 一步到位配置新机器: `git clone` 之后运行 `setup-dotfiles.sh <manifest> --auto` 就完成了; 然后用 git 审阅 adopt 吸收进来的文件 (有些文件或许值得保留), 确认后 `git restore .`, 重置回仓库定义的状态
9. 文件排除: `.stowrc` 的 `--ignore` 正则规则让"和软件相关但不分发"的文件留在包目录里而不被链接. 规则对所有包全局生效, 并随仓库一起版本化

这些特性组合起来, 日常体验很直观:

1. 想知道一台机器上有哪些配置, 看一眼清单
2. 想改某个软件的配置, 打开它的包目录, 布局和真实 home 目录一一对应
3. 想移除一个包或替换成另一套, 只需改一两行并执行一条命令即可

这是一种渐进式披露设计: 清单是第一层概览, 包目录是按需深入的细节层, 复杂度仅在需要时展开. 整个流程线性执行, 每一步小而独立.

## 已知缺点

1. 软链接可能被软件替换: 有些程序会把软链接替换成普通文件, 之后的修改全部落在仓库之外, 没有任何漂移告警. 唯一的办法是用 adopt 重跑脚本并人工核对
2. 无法处理不同环境间的小差异: 有时候同一配置在不同环境有几行差异, 但 stow 只能原样链接. 要么按环境拆成多份完整副本 (内容重复, 编辑要同步), 要么放弃链接改成复制 (脱离 git 管理)
3. 无法处理私密字段: 敏感值不该进公开仓库, 而 stow 没有变量注入, 做不到"仓库里存模板, 部署时填值". 这类文件只能放在 dotfiles 之外
4. 折叠粒度太粗: FOLD/NO_FOLD 是按包手动选择, 只有两档; 不能按目录控制, 依赖人类判断. 判断错了要么错误地折叠了目录 (程序的新文件落进仓库), 要么链接混乱
5. 缺乏部署状态管理: 没法快速看到真实的部署状态, 哪些包已部署, 某个链接是否已被应用替换, 只能去文件系统里翻或者对每个包 dry-run; 清单没法和现实对账
6. 某些软件可能不兼容软链接: 没有通用解决方案, 只能针对具体情况处理
7. 某些环境不适合: 比如 Windows/MSYS2 这类环境, 配置目录很分散, 差异大, `--adopt` 也容易出问题, 因此放弃 stow, 要靠自己写幂等复制脚本

# MSYS2 脚本替代实现

Windows 没用 stow, 而是自己实现幂等复制脚本, 原本写在 `setup-msys2.sh`, 切换到 Mise 后, 旧函数也被废弃, 在此留档.

函数统一的策略是目标已存在且和预期一致就静默跳过, 不一致只告警不覆盖, 由人处理. 代码如下:

```bash
set -Eeuo pipefail
cd "$(dirname "$0")"
BASE_DIR="$PWD"
# 日志颜色
R='\e[31m'; G='\e[32m'; Y='\e[33m'; N='\e[0m'
# 幂等复制: 文件内容相同则跳过
safe_cp() {
    local src="$1" dst="$2"
    [[ ! -e "$src" ]] && { echo -e "${R}ERROR:${N} $src does not exist!"; return 1; }
    if [[ -e "$dst" ]]; then
        cmp -s "$src" "$dst" && return 0
        echo -e "${Y}WARN:${N} $dst differs from $src, copy skipped!"
        return 0
    fi
    mkdir -p "$(dirname "$dst")" && cp "$src" "$dst" && echo -e "${G}OK:${N} CP $src -> $dst"
}
# 符号链接辅助函数. 不用 stow 原因: windows 目录分散不统一 ; --adopt 风险大, 使用更保守策略
# 单个文件/目录创建符号链接
safe_ln() {
    local src="$1" dst="$2"
    [[ ! -e "$src" ]] && { echo -e "${R}ERROR:${N} $src does not exist!"; return 1; }
    if [[ -L "$dst" ]]; then
        local target
        target="$(readlink "$dst")"
        [[ "$target" == "$src" ]] && return 0
        echo -e "${Y}WARN:${N} $dst is a symlink to $target, expected $src. Handle manually and retry!"
        return 0
    elif [[ -e "$dst" ]]; then
        echo -e "${Y}WARN:${N} $dst exists and is not a symlink, skipped. Handle manually and retry!"
        return 0
    fi
    mkdir -p "$(dirname "$dst")"
    ln -s "$src" "$dst" && echo -e "${G}OK:${N} LINK $src -> $dst"
}
# 遍历源目录下每个文件, 单独建立软链接. 适用于目录中存在非托管文件的情况
safe_ln_each() {
    local src_dir="$1" dst_dir="$2"
    [[ ! -d "$src_dir" ]] && { echo -e "${R}ERROR:${N} $src_dir does not exist!"; return 1; }
    mkdir -p "$dst_dir"
    find "$src_dir" -type f | while read -r src; do
        local rel="${src#$src_dir/}"
        safe_ln "$src" "$dst_dir/$rel" || true
    done
}
```

用法示例:

```bash
# Windows 要开启开发者模式, 并设置 MSYS=winsymlinks:nativestrict 让 MSYS2 创建原生符号链接

# 1. 独占目录 → 直接指向
safe_ln "$BASE_DIR/Yazi/.config/yazi" "$APPDATA/yazi/config"
safe_ln "$BASE_DIR/Herdr/.config/herdr/config.toml" "$APPDATA/herdr/config.toml"

# 2. 目标目录里有非托管文件 (程序自己写的) → 逐文件
safe_ln_each "$BASE_DIR/MSYS2/Bash" "$HOME"
# Rime 配置
safe_ln_each "$BASE_DIR/Rime-Ice/.local/share/fcitx5/rime" "$APPDATA/Rime"
# 适配 default.custom.yaml 中的 __include: rime_ice_suggestion:/ 引用(AUR 特殊配置)
# 前提: rime-ice 通过 git clone 安装到 $APPDATA/Rime
# 处理: 放一个空 patch 文件, 并排除git跟踪
echo 'patch:' > "$APPDATA/Rime/rime_ice_suggestion.yaml"
grep -qxF 'rime_ice_suggestion.yaml' "$APPDATA/Rime/.git/info/exclude" 2>/dev/null || echo 'rime_ice_suggestion.yaml' >> "$APPDATA/Rime/.git/info/exclude"

# 3. 需要本机改动或不常变的配置 → 复制, 不链接
for f in ./Pictures/Pictures/Wallpapers/*; do safe_cp "$f" "$HOME/Pictures/Camera Roll/$(basename "$f")"; done
safe_cp ./VSCode/.config/Code/User/settings.json $APPDATA/Code/User/settings.json
```
