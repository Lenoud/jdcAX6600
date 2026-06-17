# JDC AX6600 / AX1800 Pro（雅典娜 / Athena）OpenWrt 刷机包

这是给京东云无线宝 **JDC AX6600（雅典娜 / Athena）**、同系列 **AX1800 Pro** 整理的刷机包与操作记录仓库。

> 当前目录中的抓包文件 `*.pcapng` 不属于刷机包，已通过 `.gitignore` 排除，不会上传到仓库。

## 文件清单

| 文件 | 用途 | 大小 | MD5 |
| --- | --- | ---: | --- |
| `uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin` | 不死 U-Boot，用于写入 `APPSBL` / `APPSBL_1` | 655,360 bytes | `5e1817f795ada48335fda9f22545a43e` |
| `immortalwrt-qualcommax-ipq60xx-jdcloud_re-cs-02-squashfs-factory.bin` | ImmortalWrt factory 固件包，可在 U-Boot Web 刷入 | 97,951,594 bytes | `a8b265246c95724de19ff1a202fb806c` |
| `libwrt-qualcommax-ipq60xx-jdcloud_re-cs-02-squashfs-factory.bin` | LibWrt factory 固件包，可在 U-Boot Web 刷入 | 102,293,286 bytes | `55c94ad087f73eb0873829d32d33c64d` |

> 注意：网上教程中常见的 GPT 扩容分区表文件，例如 `gpt-JDC_AX6600_Athena_dual-boot_rootfs2048M_no-last-partition.bin`，当前目录未包含。需要刷大分区时请自行确认来源、型号和 MD5 后再刷。

## 风险提示

刷机、写 U-Boot、写 GPT 分区表都有变砖风险。操作前请确认：

- 设备型号确实为 JDC AX6600 / AX1800 Pro / Athena 相关型号。
- 文件完整，MD5 与本仓库记录一致。
- 已经备份重要分区，尤其是 ART / 无线校准数据。
- 明确自己是在刷 U-Boot、刷 GPT 分区表，还是刷 OpenWrt factory 固件。
- 能接受 TTL / 9008 等救砖成本。

本仓库只是整理刷机包和操作笔记，不对设备损坏、数据丢失或网络中断负责。

## 1. 开启 SSH

部分老版本京东云原厂固件可以通过 ubus / `jdcapi` 修改配置触发 `dropbear`，从而开启 SSH。原理是修改 `/etc/config/dhcp` 中 `odhcpd` 的 `leasetrigger`，再通过 IPv6 NAT6 触发命令执行。

### JavaScript 版本（浏览器控制台执行）

先登录路由器后台，然后打开浏览器 F12 控制台执行：

```js
// 从 Cookie 提取 sessionid（需要先登录）
const sessionid = document.cookie
  .split('; ')
  .find(row => row.startsWith('sessionid='))
  ?.split('=')[1] || '';

const apiUrl = '/jdcapi';

async function setDhcp() {
  try {
    const setRes = await fetch(apiUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        jsonrpc: '2.0',
        id: 1,
        method: 'call',
        params: [
          sessionid,
          'uci',
          'set',
          {
            config: 'dhcp',
            type: 'odhcpd',
            section: 'odhcpd',
            values: { leasetrigger: '/usr/sbin/dropbear' }
          }
        ]
      })
    });
    console.log('设置结果：', await setRes.json());

    const commitRes = await fetch(apiUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        jsonrpc: '2.0',
        id: 1,
        method: 'call',
        params: [
          sessionid,
          'uci',
          'commit',
          { config: 'dhcp' }
        ]
      })
    });
    console.log('提交结果：', await commitRes.json());
  } catch (e) {
    console.error('操作失败:', e);
  }
}

setDhcp();
```

执行后进入原厂后台：

```text
路由设置 → 上网设置 → IPv6 网络设置 → 打开 → 上网方式切到 NAT6 → 保存
```

触发后即可尝试 SSH：

```bash
ssh root@192.168.68.1
```

如果新版 OpenSSH 报错：

```text
Unable to negotiate ... no matching host key type found. Their offer: ssh-rsa
```

使用：

```bash
ssh -oHostKeyAlgorithms=+ssh-rsa -oPubkeyAcceptedAlgorithms=+ssh-rsa root@192.168.68.1
```

## 2. 上传 U-Boot 文件

确认本地有：

```text
uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin
```

上传到路由器 `/root/`：

```bash
scp -O \
  -oHostKeyAlgorithms=+ssh-rsa \
  -oPubkeyAcceptedAlgorithms=+ssh-rsa \
  uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin \
  root@192.168.68.1:/root/
```

也可以用 WinSCP：

```text
协议：SCP
主机：192.168.68.1
端口：22
用户名：root
密码：路由器密码
目标目录：/root/
```

上传后在路由器上校验：

```bash
ls -lh /root/uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin
md5sum /root/uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin
```

应得到：

```text
5e1817f795ada48335fda9f22545a43e  /root/uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin
```

## 3. 写入 U-Boot

> 高风险步骤：写错分区或文件损坏可能导致设备无法启动。

先确认目标分区存在：

```bash
blkid -t PARTLABEL=0:APPSBL -o device
blkid -t PARTLABEL=0:APPSBL_1 -o device
```

正常会输出类似：

```text
/dev/mmcblk0p13
/dev/mmcblk0p14
```

写入：

```bash
dd if=/root/uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin of=$(blkid -t PARTLABEL=0:APPSBL -o device) conv=fsync
dd if=/root/uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin of=$(blkid -t PARTLABEL=0:APPSBL_1 -o device) conv=fsync
```

写入完成后，不要急着断电；确认命令没有报错。

## 4. 进入 U-Boot Web

1. 拔掉路由器电源。
2. 用牙签按住 Reset。
3. 插入电源。
4. 等待红灯闪烁后变为稳定蓝灯。
5. 松开 Reset。
6. 电脑网口设置静态 IP：

```text
IP：192.168.1.2
网关：192.168.1.1
子网掩码：255.255.255.0
```

访问：

```text
http://192.168.1.1/
```

如果能打开 U-Boot Web 页面，说明 U-Boot 已进入。

## 5. 刷 GPT 扩容分区表（可选）

网上常见做法是进入：

```text
http://192.168.1.1/img.html
```

刷入 AX6600/Athena 对应的 GPT 分区表，例如：

```text
gpt-JDC_AX6600_Athena_dual-boot_rootfs2048M_no-last-partition.bin
```

刷完 GPT 后通常等待约两分钟，路由器长亮红灯后断电，再按 Reset 进入 U-Boot。

> 当前仓库未包含 GPT 文件。请确认设备型号、分区表来源和 MD5 后再刷。

## 6. 刷 OpenWrt / ImmortalWrt / LibWrt 固件

进入 U-Boot 首页：

```text
http://192.168.1.1/
```

上传 factory 固件。本仓库当前包含两个 factory 包：

```text
immortalwrt-qualcommax-ipq60xx-jdcloud_re-cs-02-squashfs-factory.bin
libwrt-qualcommax-ipq60xx-jdcloud_re-cs-02-squashfs-factory.bin
```

二选一刷入即可。刷写期间不要断电。

## 7. 刷完后的常见配置

### 2.5G 网口切到 LAN

雅典娜有 2.5G 网口，默认可能分给 WAN。如果你的 WAN 用不上 2.5G，可以在 OpenWrt 后台把 2.5G 口划给 LAN 给 NAS 使用。

大致思路：

1. 进入 LAN 接口物理设置。
2. 取消原 LAN 上不需要的接口，例如 `eth0`。
3. 勾选 2.5G 网口，例如 `eth4`。
4. 进入 WAN / WAN6，把物理接口改到普通千兆口。
5. 保存应用。

不同固件里的接口名可能不同，操作前请先确认每个口对应的 `ethX`。

### 创建最后一个数据分区并挂载

如果刷的是“不带最后一个分区”的 GPT，需要自行创建、格式化、挂载剩余 eMMC 空间。

SSH 到路由器：

```bash
cfdisk /dev/mmcblk0
```

创建新分区后，在 LuCI 后台：

```text
系统 → 挂载点 / 磁盘管理
```

格式化为 `ext4`，然后按需求挂载到：

```text
/opt
```

或：

```text
/overlay
```

用于 Docker / 插件 / 扩展存储。

## 8. 本仓库实测记录

本地文件校验：

```bash
md5 uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin
md5 immortalwrt-qualcommax-ipq60xx-jdcloud_re-cs-02-squashfs-factory.bin
md5 libwrt-qualcommax-ipq60xx-jdcloud_re-cs-02-squashfs-factory.bin
```

对应 MD5：

```text
5e1817f795ada48335fda9f22545a43e  uboot-JDC_AX1800_Pro-AX6600_Athena-20240510.bin
a8b265246c95724de19ff1a202fb806c  immortalwrt-qualcommax-ipq60xx-jdcloud_re-cs-02-squashfs-factory.bin
55c94ad087f73eb0873829d32d33c64d  libwrt-qualcommax-ipq60xx-jdcloud_re-cs-02-squashfs-factory.bin
```

## 参考

- 原始笔记：<https://250.ac.cn/2025/01/12/JDCloud-AX6600-openwrt/>
- Actions-OpenWrt 教程：<https://github.com/lgs2007m/Actions-OpenWrt/blob/main/Tutorial/JDCloud-AX1800-Pro_AX6600-Athena.md>
- Phyng 博客：<https://phyng.com/2024/05/05/ax1800-openwrt.html>
- 夏的博客：<https://xiau.net/2456.html/>

## 许可说明

本仓库整理 README 与操作记录；二进制刷机包、U-Boot、固件文件的版权与许可归各自原作者/项目所有。本仓库不额外声明这些二进制文件的许可证。
