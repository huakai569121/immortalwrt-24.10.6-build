# ImmortalWrt 24.10.6 云编译项目

OpenClash + OpenAppFilter(OAF) + 原生 fullcone NAT + IPv6 NAT6 + nftables/Firewall4 + iStoreOS 风格 UI（首页/主题/商店），x86/64 平台。

## 编译前检查结论（2026-12-06 核实）

| 检查项 | 结果 |
|---|---|
| 源码 tag | `v24.10.6` 存在（另有 v24.10.7） |
| OpenClash 包 | `immortalwrt/luci` 的 `openwrt-24.10` 分支 `applications/luci-app-openclash`，feeds 自动拉取 |
| fullcone NAT | **用 ImmortalWrt 原生**：`firewall4` 自带 `001-firewall4-add-support-for-fullcone-nat.patch`，`DEPENDS` 自动拉入 `kmod-nft-fullcone`。**不要叠加 `mufeng05/openwrt-sonic-fullcone`**——它和原生补丁改同一批 `.uc` 文件（`ruleset.uc`/`zone-fullcone.uc`/`fw4.uc`），必然 `Hunk FAILED`（2026-12-06 实测已炸） |
| 内核符号 | `kmod-nft-tproxy`、`kmod-nft-nat`、`kmod-nf-nat6`、`kmod-nft-offload`、`kmod-tun`、`kmod-inet-diag`、`kmod-tcp-bbr` 均在 v24.10.6 的 `netfilter.mk` / `netsupport.mk` 中确认存在 |
| OpenAppFilter | `destan19/OpenAppFilter` master（最近提交 2026-12-02）；内核模块用 `nf_register_net_hooks` 挂 `NF_INET_PRE_ROUTING`，是 netfilter 通用钩子，不依赖 iptables/nftables 规则表，与 fullcone（NAT 表）挂点不同；workflow 中 clone 到 `package/OpenAppFilter` 随固件编译 |
| 防火墙路线 | 24.10 默认 Firewall4/nftables，配置中已排除 firewall3/iptables/ip6tables/ipset |
| iStoreOS 风格 | 3 个 feed：`istoreos/istore`(main)、`linkease/nas-packages-luci`(main)、`linkease/nas-packages`(master)。首页=`luci-app-quickstart`，主题=`luci-theme-istorenas`(依赖 argon)，商店=`luci-app-store`+`luci-lib-taskd`/`luci-lib-xterm`/`taskd`。`quickstart` 服务要求 x86_64/aarch64/arm，本平台匹配 |
| 镜像格式 | **squashfs-combined**（系统只读+overlay 可写，删 overlay 可恢复出厂，扩容更成熟）；overlay 设 1024MB，f2fs-tools 已编入固件。相比 ext4：无 NVMe 扩容后 sysupgrade 丢配置问题 |

**修正记录**：原需求中的 `ip6tables-mod-nat` 属于 iptables 路线，与 nftables 冲突，已移除；IPv6 NAT 改用 `kmod-nf-nat6` + `kmod-nft-nat`，IPv6 代理由 OpenClash 的 nft-tproxy 处理。**rootfs 5G 已改为 1G**，理由见下。

## 为什么 overlay 不设 5G

1. GitHub Actions artifact 上传有大小限制，5G 镜像传不上去；
2. squashfs-combined 刷到硬盘后只占小分区，后面是空闲空间，用官方脚本扩 overlay 到整盘即可；
3. 1024MB 足够容纳 OpenClash 全量 GeoSite/GeoIP 规则 + 日常插件。
4. squashfs 的系统分区是只读压缩的，你所有改动（配置、插件、规则）都在 overlay 里——改崩了删 overlay 就能恢复出厂，这是 ext4 做不到的。

## 为什么选 squashfs 而不是 ext4

- **扩容更稳**：squashfs 只扩 overlay，系统分区不动。ext4 要只读挂载根分区 + loop 设备 + e2fsck + resize2fs，官方 wiki 明确记录旧版脚本曾损坏 ext4 根分区。
- **可恢复出厂**：squashfs 删 overlay 即回到初始状态；ext4 系统和配置混在一起，改崩只能重刷。
- **NVMe 友好**：官方测试确认 ext4 扩容后 sysupgrade 会丢配置，squashfs 无此问题。
- **镜像更小**：压缩率更高，artifact 上传更快。
- 注意：squashfs overlay ≥100MB 用 f2fs，扩容需要 `f2fs-tools`，已编入固件。

## 使用步骤

### 1. 建仓库并上传文件

在 GitHub 新建一个仓库（建议私有），把本项目全部文件上传：

- `.github/workflows/build.yml`
- `.config`
- `README.md`

注意 `.github` 是隐藏目录，用 `git` 推送最稳妥：

```bash
git init
git add .github .config README.md
git commit -m "ImmortalWrt 24.10.6 build config"
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

### 2. 触发编译

推送后 workflow 自动触发；也可在 Actions 页面手动点 **Run workflow**。

编译约 1.5–3 小时。完成后在 Actions 运行页底部 **Artifacts** 下载固件。

### 3. 刷机

下载 `*-generic-squashfs-combined.img.gz`（如需 UEFI 引导选 `*-squashfs-combined-efi.img.gz`），解压后用 balenaEtcher 或 dd 写入 X86 硬盘。

### 4. 刷机后扩容 overlay 到整盘

```bash
# 备份配置
sysupgrade -b /tmp/backup.tar.gz
# 用 scp 拉到本地保存

opkg update
opkg install parted losetup resize2fs blkid e2fsprogs
# squashfs overlay >=100MB 是 f2fs，脚本需要 f2fs-tools 才能扩文件系统
# 本项目已编入固件；若提示缺失再手动装：opkg install f2fs-tools

wget -O expand-root.sh "https://openwrt.org/_export/code/docs/guide-user/advanced/expand_root?codeblock=3"
chmod +x expand-root.sh
. ./expand-root.sh
sh /etc/uci-defaults/70-rootpt-resize
```

会自动扩分区 → 重启 → 扩文件系统 → 再重启。`df -h` 确认根分区变成约 500G。

### 5. 启用 fullcone（原生，不需要第三方补丁）

ImmortalWrt 的 firewall4 补丁把开关放在 **defaults** 里（全局），并对**开启了 masq 的 zone** 生效：

```bash
# 先确认哪个 zone 是 wan（通常 zone[1]）
uci show firewall | grep -E 'zone\[[0-9]+\]\.(name|masq)'

uci set firewall.@defaults[0].fullcone='1'    # IPv4 全锥
uci set firewall.@defaults[0].fullcone6='1'   # IPv6 全锥
uci set firewall.@zone[1].masq='1'            # 该 zone 必须开 masq 才生效
uci set firewall.@zone[1].masq6='1'
uci commit firewall
/etc/init.d/firewall restart

# 验证：规则里出现 fullcone 表达式
nft list ruleset | grep -i fullcone
# 模块已加载
lsmod | grep -i fullcone
```

注意：fullcone 是对 masq 的替换，不是叠加；关掉 `fullcone` 后才走普通 masq。若 `nft list ruleset` 里没有 fullcone，先查 `lsmod | grep fullcone`——模块没加载说明 `kmod-nft-fullcone` 没编进固件。

### 6. OpenAppFilter 配置要点

- 入口：LuCI → 服务 → 应用过滤（或"管控"菜单）
- 三件套已随固件编译：`kmod-oaf`（内核识别）+ `appfilter`（服务/统计）+ `luci-app-oaf`（界面）
- 打开"应用过滤"和"应用记录"，工作模式用**网关模式**（旁路由模式无法统计下行速率）
- **特征库必须更新**：默认库可能不匹配国内环境，去 openappfilter.com 下载中国区特征库，在"App 特征"页导入
- 与 OpenClash 共存：两者都挂 PREROUTING，OAF 做识别/拦截、OpenClash 做重定向。建议初期 OAF 只开统计和观察，拦截规则小范围试用，确认不影响代理分流后再扩大
- 验证内核模块加载：`lsmod | grep oaf`；查看识别记录：`appfilter` 服务日志

### 7. iStoreOS 风格说明

- 刷机后 LuCI 首页即 iStoreOS 风格向导页（quickstart），默认主题 `istorenas`，默认语言中文
- 侧边栏有 **iStore 商店**（`luci-app-store`），可在线安装更多插件
- 主题和首页由 `files/etc/uci-defaults/99_istoreos_style` 在首次启动时设置；如需改回原生主题：
  ```bash
  uci set luci.main.mediaurlbase=/luci-static/bootstrap
  uci commit luci
  ```
- 注意：iStore 商店装的插件来自第三方源，可能与已编译的 OpenClash/OAF 有依赖冲突。**建议只从商店装不碰网络栈的工具**，不要装第二个代理插件
- quickstart 服务会接管首次配置向导，只在你 x86_64 平台上运行

### 8. OpenClash 配置要点

- 运行模式：**Fake-IP + TUN**
- 内核版本若为 0.48.x，TUN stack 改成 `mixed`（默认 `mips` 在旧内核会启动失败）
- DNS：你已有 AGH 192.168.2.2:3000，建议 AGH 只做去广告，DNS 交给 OpenClash，避免 fake-ip 双栈打架
- 单节点：手动填节点即可，无需订阅、策略组、测速

## 合规提示

以上仅讨论技术实现，实际使用请遵守当地法律法规。
