---
title: "VyOS 上 Cloudflare WARP (wgcf) Handshake 失敗排查紀錄"
subtitle: "從 Reserved Bytes、wireguard-go、Network Namespace 一路查到 IPv6 Source Address"
date: 2026-12-12T15:37:50+08:00
lastmod: 2026-12-16T10:53:02+08:00
draft: false
author: "Date Huang"
authorLink: ""
description: "家裡 VyOS 用 wgcf 接 Cloudflare WARP，每天凌晨 PPPoE 重連後偶爾就再也 Handshake 不回來。這篇整理了一連串的排查：Reserved Bytes、wireguard-go、Network Namespace、跨 Client 測試，最後發現換一個完整的 IPv6 Source Address 就能成功，並在更新後的 PPPoE 重連中抓到 WireGuard 暫時用錯 Underlay Source。"
license: ""
images: []

tags: ["vyos", "wireguard", "cloudflare", "warp", "wgcf", "IPv6", "pppoe", "nftables", "conntrack", "troubleshooting"]
categories: ["network"]

featuredImage: ""
featuredImagePreview: ""

hiddenFromHomePage: false
hiddenFromSearch: false
twemoji: false
lightgallery: true
ruby: true
fraction: true
fontawesome: true
linkToMarkdown: true
rssFullText: false

toc:
  enable: true
  auto: false
code:
  copy: true
  maxShownLines: 200
math:
  enable: false
  # ...
mapbox:
  # ...
share:
  enable: true
  # ...
comment:
  enable: true
  # ...
library:
  css:
    # someCSS = "some.css"
    # located in "assets/"
    # Or
    # someCSS = "https://cdn.example.com/some.css"
  js:
    # someJS = "some.js"
    # located in "assets/"
    # Or
    # someJS = "https://cdn.example.com/some.js"
seo:
  images: []
  # ...
---

家裡的 VyOS 用 wgcf 註冊的 Cloudflare WARP 帳號建了一個 WireGuard 介面，只把 Fastly 的流量丟進去。每天凌晨四點 PPPoE 重連之後，WARP 偶爾就再也 Handshake 不回來。這篇紀錄一下這次排查的過程，雖然最後問題消失了，但 Root Cause 其實還沒有確認。

<!--more-->

{{< admonition tip "2026-12-16 更新" >}}
問題後來又重現了，升級 Kernel 並沒有修好。這次確認只換 WireGuard 的 Source Port 就能重現成功和失敗，而且 Cloudflare 其實有回 ICMPv6 port unreachable。詳見文末的 [2026-12-16 更新](#update-20261216)。
{{< /admonition >}}

先講結論：更新 VyOS 並重開機，用原本的 wgcf Profile 重建介面之後，WARP 恢復正常，也通過了一次 PPPoE 重連和後續好幾次 Rekey。過程中最有價值的兩個發現是：

1. **舊 Kernel 不是一定會失敗。** 同一台 VyOS、同一把 Key、同一個 Endpoint 和 Listen Port，只要把 LAN 裡另一台 Debian 成功時用的完整 IPv6 Address 暫時搬到 VyOS 上，就能成功 Handshake 和 Rekey。
2. **PPPoE 重連時，WireGuard 確實曾經選錯 Underlay Source。** 更新後重連的那幾秒，WireGuard 拿 WARP Tunnel 自己的 IPv6 當 Outer Source 往 Cloudflare 送封包，約 5 秒後才改用新的 PPPoE IPv6。

{{< admonition note "關於文中的位址" >}}
文中所有 Public IPv4、IPv6 Address、Public Key 和 WARP Client ID 都已經換成文件用的範圍或 Placeholder。我家的位址用 `192.0.2.0/24` 和 `2001:db8:1::/48`、`2001:db8:2::/48`；Cloudflare WARP 的 Endpoint 用 `203.0.113.0/24` 和 `2001:db8:cf::1`。RFC1918 等私有位址則保留原樣。
{{< /admonition >}}

## 環境

| 項目 | 設定 |
|---|---|
| Router | VyOS Rolling，原版本 `2026.12.05-0016-rolling` |
| Kernel（更新前） | `6.18.65-1-vyos` |
| Kernel（更新後） | `6.18.67-1-vyos` |
| WAN | `pppoe0`，MTU 1492，實體介面 `eth0` |
| PPPoE 重連 | cron `0 4 * * *`，執行 `/config/user-data/restart_pppoe.sh` |
| IPv6 | WAN 用 RA/SLAAC；DHCPv6-PD 配發 LAN Prefix 給 `br0` |
| LAN | `br0`，IPv4 `172.30.0.1/24`，MTU 1500 |
| WARP Interface | `wg10000`，MTU 1280 |
| WARP MSS | IPv4 1240；IPv6 1220 |
| AllowedIPs | `0.0.0.0/0`, `::/0` |
| PersistentKeepalive | 25 秒（試過 15 秒，沒有改善） |
| per-client-thread | 啟用，更新前後都有 |
| Endpoint | `203.0.113.1`、`203.0.113.2`、`2001:db8:cf::1` 等，Port 試過 2408、4500 |
| wgcf 資料 | `/config/user-data/wgcf/wgcf-account.toml`、`wgcf-profile.conf` |
| 正常對照組 | `wg102`，一般 WireGuard Peer，Keepalive 15 秒 |
| 外部 Client | Windows 官方 WireGuardNT；Debian SID，Kernel `7.3.7+deb14-amd64` |

網路拓樸大致如下：

```mermaid
flowchart LR
    PC["Windows / Debian LAN Client"] --> BR["br0"]
    BR --> FWD["FORWARD / SNAT"]
    WG["wg10000 / wgtest"] --> OUT["Local OUTPUT"]
    FWD --> PPP["pppoe0 on eth0"]
    OUT --> PPP
    PPP --> ISP["ISP"]
    ISP --> CF["Cloudflare WARP"]
    FASTLY["Fastly static routes"] --> WG
```

Fastly 的分流是 Main Routing Table 裡的 Static Route，不是 PBR，設定裡沒有 `policy route` 或 `policy local-route`。

NAT 的部分，IPv4 WAN 的 SNAT 不限來源：

```text
set nat source rule 10000 outbound-interface name 'pppoe0'
set nat source rule 10000 protocol 'all'
set nat source rule 10000 translation address 'masquerade'
```

IPv6 WAN 的 NAT66 只匹配 `fd00::/8`：

```text
set nat66 source rule 10000 outbound-interface name 'pppoe0'
set nat66 source rule 10000 protocol 'all'
set nat66 source rule 10000 source prefix 'fd00::/8'
set nat66 source rule 10000 translation address 'masquerade'
```

另外還有 IPv4 SNAT 10005 和 NAT66 10004，匹配 `oifname wg10000`，給 Tunnel 內的流量用。WAN 的 INPUT 和 FORWARD 都允許 established/related。

## 症狀

故障的時候，WireGuard 每隔約 5 秒就重送一次 Handshake Initiation，dmesg 裡一直出現 `Retrying handshake ... because we stopped hearing back after 15 seconds`，最長一次超過 1 小時 39 分鐘都沒有成功 Handshake。

一開始用 `wgcf trace` 看到 `warp=off`，但我這裡本來就不是全部流量走 WARP，所以這只能說那個 HTTP 請求沒有走 WARP，不能當作 Tunnel 壞掉的證據。真正的證據要看 WireGuard 的狀態和封包。先打開 Kernel 的 dynamic debug：

```bash
echo 'module wireguard +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
sudo dmesg -wT
sudo wg show wg10000
```

在 `pppoe0` 上抓封包，只看得到一直重送的 148-byte 封包，完全沒有 92-byte 的回應：

```text
2001:db8:1:1::100 -> 2001:db8:cf::1
UDP, length 148, udp sum ok
# 重複送出，但無 92-byte 回程封包
```

IPv4 也一樣可以重現，Conntrack 顯示 `[UNREPLIED]`。同一台 Router 上的一般 WireGuard Peer `wg102` 則一直都正常 Rekey，PPPoE 重連後也沒問題，所以整條 WAN 壞掉或 WireGuard 本身壞掉的可能性比較低。

這裡順便整理一下怎麼用 UDP Payload 長度判斷 WireGuard 封包：

| Payload bytes | Message Type | 用途 |
|---:|---|---|
| 148 | 1 | Handshake Initiation |
| 92 | 2 | Handshake Response |
| 64 | 3 | Cookie Reply |
| 32 | 4 | 空的 Transport Data（Keepalive） |
| 大於 32 | 4 | 帶有加密資料的 Transport Data |

用 UDP 4500 的時候，tcpdump 常常會把它誤判成 `UDP-encap: ESP`，不過看 Message Type 和長度一樣可以判斷。另外 Persistent Keepalive 本身不需要對方回覆，RX 沒增加不一定代表壞掉。正常情況下，Initiator 有在送流量時大約 120 秒會觸發 Rekey，Session Key 在 180 秒後失效。

## 排查過程

### Endpoint、Port、DSCP

最先試的是換各種參數：

- 把 Remote Port 換成 `2408` 或 `4500`，有時候會立刻恢復 Handshake，但過一陣子又失敗。
- 換 Local Port（包括 6000）和 Keepalive Interval，沒有穩定改善。
- 用 nftables 把 DSCP AF41（IPv4 TOS `0x88`）改成 CS0，封包確實改了，但還是沒有 Response。
- 換 IPv4、IPv6 Endpoint 都找不到穩定的解法。

所以沒辦法把問題簡化成某個 Port、DSCP 或某個 Endpoint IP。

### Reserved Bytes 與 WARP Client ID

Cloudflare 在 2019 年介紹 WARP 架構的文章提到，WARP 會在 WireGuard Header 裡 3 bytes 的 Reserved Field 帶入 Client ID，用來改善 ECMP 選路和 Session Roaming。標準的 WireGuard Client 還是可以用，只是路由的可靠度可能比較差。而 wgcf 產生的標準 WireGuard Profile 不會帶這個欄位。

我透過 wgcf 的 Registration API 查到這個帳號的 Client ID，然後建了一個暫時的 `inet warp_reserved` nftables table：

- Outbound postrouting：匹配 `pppoe0`、WARP Endpoint、Local/Remote Port，把 Client ID 寫進去。
- Inbound prerouting：把 Reserved Bytes 清掉，再交給 Kernel WireGuard。
- 原本 Inbound 的 Bitmask 印出來的形式和預期不同，所以改成用每種 Message Type 的固定 Header 去匹配，避免歧義。

抓到的 IPv4 封包 Header 長這樣，IPv6 也一樣，UDP Checksum 正常：

```text
01 <CLIENT_ID> ...  # Handshake Initiation，<CLIENT_ID> 為 3 bytes
```

為了確定 Rewrite 沒有弄壞封包，我用 Python 的 BLAKE2s 對一個 148-byte 的 Initiation 重新算 MAC1：

| MAC1 | Hex |
|---|---|
| 封包內的 MAC1 | `2364386b8547e02be759cc116dd04050` |
| Reserved Bytes 歸零後計算 | `2364386b8547e02be759cc116dd04050` |
| 保留 Reserved Bytes 計算 | `1448a598034d4b048ae1bfdba72b829f` |

可以看到 Linux 算出來的標準 MAC1 沒有被破壞，Reserved Bytes 是在 MAC1 產生之後才塞進去的。不過這不能證明 Cloudflare 會接受整個 Handshake，也不能證明我的 Rewrite 符合他們伺服器的實作。

結果是補上 Client ID 之後，IPv4 和 IPv6 還是會失敗。後來 Windows、Debian 和 VyOS 都在 Reserved Bytes 為零的情況下成功過，所以這個 Workaround 沒有必要留著，直接清掉：

```bash
sudo nft delete table inet warp_reserved
```

### 最小化的 Kernel WireGuard：wgtest

接著想排除 VyOS 的設定。我直接建了一個不受 VyOS 管理的介面，不設 Tunnel Address、不加 Route、不設 MTU/MSS，這樣原本的 Fastly Route、Tunnel NAT 等差異都不會影響。測試前要先停掉原本的介面、Windows 和其他用同一把 Key 的 Client。

```bash
sudo ip link add wgtest type wireguard
sudo bash -c 'wg-quick strip /config/user-data/wgcf/wgcf-profile.conf | wg setconf wgtest /dev/stdin'
sudo wg set wgtest listen-port 6000 \
    peer "$(sudo wg show wgtest peers)" \
    endpoint 203.0.113.1:2408 persistent-keepalive 25
sudo ip link set wgtest up
sudo wg show wgtest
```

結果是 `0 B received, 740 B sent`，也就是 5 次 148-byte 的 Initiation，一樣失敗。

### Userspace 的 wireguard-go

為了排除 Kernel Module，換成 wireguard-go `0.0.20250522` 試試看，用同一份 Profile，一樣不設 Tunnel IP 和 Routing，Local Port `60517`，Endpoint `203.0.113.1:2408`。

```bash
# 在另一個 Terminal 啟動後再套用設定
sudo env WG_I_PREFER_BUGGY_USERSPACE_TO_POLISHED_KMOD=1 LOG_LEVEL=debug \
    /config/user-data/wireguard-go -f wgtest
```

```text
14:36:40 Sending handshake initiation
14:36:45 Handshake did not complete after 5 seconds
14:36:50 Handshake did not complete after 5 seconds
```

在 `pppoe0` 上確認 UDP Checksum 正常、DSCP 是 CS0、DF Flag 有設，148-byte 的 Initiation 一直送，一樣沒有回應。

這裡踩到一個坑：`ip link set wgtest down` 之後還是看得到 wireguard-go 的封包。當 Windows 也同時開著同一把 Key，兩邊一起送 Handshake，Windows 也跟著失敗了一陣子，刪掉測試介面後才恢復。所以多個 Client 同時用同一個 Peer 的測試結果，不能當作獨立的 A/B Test。重做的時候我把 `wg10000` 也整個刪掉，確定只有一個 Client，wireguard-go 還是失敗。

清理時用這幾個指令，注意不要把正式在用的 wireguard-go Process 一起砍掉：

```bash
sudo ip link del wgtest
pgrep -af wireguard-go
sudo wg show interfaces
```

### Network Namespace：改走 FORWARD 加 SNAT

再來想確認是不是只有 Router 本機送出的封包（OUTPUT Path）有問題。做法是開一個 Network Namespace `warptest`，在裡面建 WireGuard，讓它像 LAN Client 一樣經過 PREROUTING、FORWARD 再從 `pppoe0` 出去。

```mermaid
flowchart LR
    A["Host WG"] --> B["OUTPUT"]
    C["warptest WG"] --> D["veth"]
    E["LAN Client"] --> F["br0"]
    D --> G["PREROUTING / FORWARD"]
    F --> G
    B --> H["POSTROUTING"]
    G --> H
    H --> I["pppoe0"]
```

Transit Network 用 `198.18.255.0/30`，使用前要先確認沒有衝突。

```bash
sudo ip netns add warptest
sudo ip link add warp-host type veth peer name warp-ns
sudo ip link set warp-ns netns warptest
sudo ip addr add 198.18.255.1/30 dev warp-host
sudo ip link set warp-host up
sudo ip -n warptest addr add 198.18.255.2/30 dev warp-ns
sudo ip -n warptest link set warp-ns up
sudo ip -n warptest link set lo up
sudo ip -n warptest route add default via 198.18.255.1
sudo ip -n warptest link add wgtestns type wireguard
sudo bash -c 'wg-quick strip /config/user-data/wgcf/wgcf-profile.conf | ip netns exec warptest wg setconf wgtestns /dev/stdin'
PEER=$(sudo ip netns exec warptest wg show wgtestns peers)
sudo ip netns exec warptest wg set wgtestns listen-port 60517 \
    peer "$PEER" endpoint 203.0.113.1:2408 persistent-keepalive 25
sudo ip -n warptest link set wgtestns up
```

原本的 IPv4 WAN Masquerade 不限 Source，所以不用另外加 NAT。實測結果：

```text
warp-host: 198.18.255.2:60517 -> 203.0.113.1:2408
           ttl 64, bad udp cksum, length 148
pppoe0:    192.0.2.10:60517 -> 203.0.113.1:2408
           ttl 63, udp sum ok, length 148
```

`warp-host` 上的 bad checksum 是 Partial Checksum / Offload 還沒算完的正常現象，出口的 Checksum 是對的。TTL 少 1 而且 SNAT 成功，表示封包確實走了 Forwarding。結果是 `0 B received, 888 B sent`，6 次 Initiation，還是失敗。我也試過改用 Windows 成功時的 WAN Source Port `51243`，清掉對應的舊 Conntrack Flow 再測，依然失敗，不過那次沒有留下完整的 WAN capture。

所以不是只有 Host OUTPUT Path 會失敗，Namespace 也不能當作 Workaround。清理：

```bash
sudo ip -n warptest link del wgtestns 2>/dev/null
sudo ip netns del warptest
sudo ip link del warp-host 2>/dev/null
```

### 跨 Client 測試與時鐘

接下來把同一份 Profile 拿到其他 Client 上測：

| 環境 | IPv4 | IPv6 |
|---|---|---|
| VyOS Kernel WG（原始及最小介面） | 失敗 | 曾間歇成功，也有失敗 |
| VyOS wireguard-go | 失敗 | 未完成獨立測試 |
| VyOS Namespace WG | 失敗 | 未測試 |
| Windows WireGuardNT | 曾成功，但成功時的 capture 沒留下 | 未單獨確認 |
| Debian SID Kernel WG | 失敗 | 初始 Handshake 與 Rekey 都成功 |

中間也懷疑過 TAI64N 的 Replay Protection。WireGuard 的 Responder 會拒絕 Timestamp 沒有大於已記錄最大值的 Initiation，如果同一把 Key 的 Client 時鐘不一致，就可能被默默丟掉。實際檢查：

| Host | 時間同步結果 |
|---|---|
| VyOS | Chrony 正常，Stratum 4，System Time 約快 161 µs，三個 NTP Source Reach 377 |
| Windows | `w32tm /query /status` 顯示沒有同步，用 Local CMOS Clock |
| Debian SID | `timedatectl` 顯示 System clock synchronized: yes，NTP active |

VyOS 和 Windows 的時間輸出不是同一時間抓的，不能直接拿來算 Offset，我也沒有做精確的 `w32tm /stripchart` 對照。後面舊 VyOS 換了 Source IPv6 就成功，讓 Timestamp 的嫌疑降低，但還不能說完全排除。

## 關鍵突破：完整的 IPv6 Source Address

### Debian 的 IPv4 失敗，IPv6 成功

Debian SID 在 VyOS 的 LAN 裡，用同一份 wgcf Profile，Local Port 56738。

- IPv6 第一次成功之後切到 IPv4 `203.0.113.1:2408`：RX 停在 92 B（前一次 IPv6 留下的），WAN capture 一直重送 148 B，沒有回應。
- 重建 Debian 的 wgtest，改回 IPv6 `[2001:db8:cf::1]:2408`：14:52:30 初始 Handshake 成功。
- 14:54:43 完成 Rekey，RX 增加到 184 B。

```text
14:54:43.140891  TX 32 B
14:54:43.141136  TX 148 B
14:54:43.148126  RX 92 B
14:54:43.148901  TX 32 B
```

在 `pppoe0` 上看到 Initiation 到 Response 大約 6.99 ms，Hop Limit 63，回程的 Flow Label 是 `0x8ba33`。

### 比較 VyOS 的 IPv6 Source

| Source | Address | 結果 |
|---|---|---|
| VyOS PPPoE（故障時） | `2001:db8:1:1::100` | 失敗，之前也間歇成功過 |
| VyOS br0 原生 EUI-64 | `2001:db8:2:1:<EUI-64 IID>` | 失敗 |
| Debian LAN | `2001:db8:2:1::d` | 成功 |
| VyOS 借用 Debian 的 IP | `2001:db8:2:1::d` | **成功，包含 Rekey** |

後三個都用同一個 Endpoint 和 Local Port 56738。VyOS 改用 `br0` 自己的 Global IPv6（透過 Host Route 的 `src`）時還是不能 Handshake，所以也不能簡單說成是 WAN `/64` 和 LAN `/64` 的差別。

### 把 Debian 的 IP 暫時搬到 VyOS

先停掉 Debian 的 WireGuard，拿掉 Debian 的 IPv6 Address。第一次搬的時候遇到 DAD Failure：

```text
inet6 .../128 scope global dadfailed tentative
Error: Invalid source address.
```

原因是位址還沒通過 DAD，可能原本的 Client 還在用，或是又被自動加回去了，跟 `/128` 的 Prefix Length 無關。後來把 Debian 的 LAN IPv6 整個停掉，再加到 VyOS 上就通過 DAD 了。不要用 `nodad` 硬蓋掉 Duplicate Address。

以下步驟只是為了診斷。要從 IPv4 管理介面或 Console 操作，並確認原本的 Client 已經不再用這個位址：

```bash
# Debian：先刪除測試 WG，暫停指定 LAN interface 的 IPv6（記下原本的 sysctl 值）
sudo ip link del wgtest
# 把 LAN_IF 換成實際的介面名稱
sudo sysctl -w "net.ipv6.conf.${LAN_IF}.disable_ipv6=1"
```

```bash
# VyOS：不要和原本的 wg10000 或其他同一把 Key 的 Client 同時使用
SRC=2001:db8:2:1::d
DST=2001:db8:cf::1
sudo ip -6 addr add "$SRC/128" dev br0
# 確認 DAD 通過、沒有 tentative/dadfailed 再繼續
ip -6 addr show dev br0
sudo ip -6 route replace "$DST/128" dev pppoe0 src "$SRC"
ip -6 route get "$DST"
sudo ip link add wgtest type wireguard
sudo bash -c 'wg-quick strip /config/user-data/wgcf/wgcf-profile.conf | wg setconf wgtest /dev/stdin'
sudo wg set wgtest listen-port 56738 \
    peer "$(sudo wg show wgtest peers)" endpoint "[$DST]:2408" persistent-keepalive 25
sudo ip link set wgtest up
```

結果：

```text
15:03:43.897029  TX 32 B
15:03:43.898100  TX 148 B
15:03:43.904723  RX 92 B
15:03:43.906018  TX 32 B
latest handshake: 4 seconds ago
transfer: 184 B received, 520 B sent
```

Initiation 到 Response 大約 6.62 ms，回程 Flow Label 和 Debian 成功時一樣是 `0x8ba33`，Hop Limit 是 VyOS 本機的 64。Flow Label 相同只是一個一致的觀察，不足以證明打到同一台 Backend。

**這是整次排查中最有鑑別力的測試：同一台舊 VyOS、同一個 Kernel、同一條 PPPoE、同一把 Key 和同一個 Endpoint，只換成成功過的完整 Source Address，就能正常 Rekey。** 不過這些測試是依序做的，不是同時進行的受控實驗，還是可能受到時間或 Server State 影響，我也沒有做多輪的 A/B/A。

測完之後，先在 VyOS 上刪掉測試介面、臨時 Route 和借來的位址，再把 Debian 的 IPv6 設定恢復：

```bash
sudo ip link del wgtest
sudo ip -6 route del "$DST/128" dev pppoe0
sudo ip -6 addr del "$SRC/128" dev br0
# Debian（原值為 0 時）: sudo sysctl -w "net.ipv6.conf.${LAN_IF}.disable_ipv6=0"
```

### NAT66 與 Conntrack

既然跟 IPv6 Source 有關，就要確認 NAT66 有沒有動到 WARP 的 Underlay。實際的 nftables 輸出：

```text
oifname "pppoe0" ip6 saddr fd00::/8 counter packets 0 bytes 0 masquerade comment "SRC-NAT66-10000"
oifname "wg10000" counter packets 265 bytes 80650 masquerade comment "SRC-NAT66-10004"
```

測試用到的 WAN/LAN Global Address 都不在 `fd00::/8` 裡，WAN NAT66 的 Counter 是 0。另一條只匹配 Tunnel 的出口，跟 WARP Underlay 無關。

成功的 Flow 在 Conntrack 裡長這樣：

```text
udp 17 161
src=2001:db8:2:1::d
 dst=2001:db8:cf::1 sport=56738 dport=2408
src=2001:db8:cf::1
 dst=2001:db8:2:1::d sport=2408 dport=56738
[ASSURED] mark=0 use=1
```

Original 和 Reply Tuple 是對稱的，沒有 NAT66 Translation，雙向都有流量。我沒有對每個失敗的 Source IP 都做完整的 Conntrack 清除再重測，所以不能完全排除歷史狀態，但 NAT66 規則本身沒什麼嫌疑。

正常來說，VyOS 本機的 WireGuard 應該用 `pppoe0` 的 Global IPv6 當 Underlay Source，這也是 RFC 6724 Default Source Address Selection 通常會選的。也可以用 Preferred Source Route 指定其他本機合法的 Global IPv6，例如 `br0` 上 Delegated Prefix 的位址，前提是 ISP 的路由和 Source Validation 允許。

### 討論過但沒部署的 Privacy IPv6

PPPoE 每次重連都可能換 IPv6 Prefix，所以把某個完整的 `/128` 寫死不適合當永久解。當時想過幾個方向：

- PPPoE 設 `use_tempaddr=2`，用 RA Address 的 `mngtmpaddr` 產生 Temporary Address。
- `br0` 的 PD Address 用 `mngtmpaddr` 搭配 `use_tempaddr`，不過 PD 更新時可能要重新套用 Template。
- VyOS DHCPv6-PD 指定固定的 IID（這不是 Privacy Extension），CLI 和數值範圍要照當前版本確認。
- 用新的 Source Address 或 UDP Port 做 Flow 的 A/B Test，而不是去改 Bridge MAC。

這些都沒有實際驗證，最後恢復正常也不是靠它們。

## 更新 VyOS 並重建 wg10000

最後把 VyOS 的 Kernel 從 `6.18.65-1-vyos` 升到 `6.18.67-1-vyos`。原本 `wg10000` 的設定在測試過程中已經刪掉了，暫存的 `/run/warp-test.conf` 重開機後也不見了，所以用持久保存的 wgcf Profile 重建，不重新註冊帳號。

重建的原則：

- 保留原本的 WARP Key 和 Tunnel Address。
- MTU 1280、MSS 1240 / 1220、Keepalive 25。
- Local Port `<LOCAL_PORT>`，Remote `[2001:db8:cf::1]:4500`。
- `per-client-thread` 維持啟用。
- 不加 Reserved Rewrite、Preferred Source Host Route 或 Privacy IPv6。
- Fastly Static Routes、Tunnel SNAT / NAT66 照原本設定。

先確認 Profile 裡的 Key 和正在用的一致，又不要把 Private Key 印在終端上：

```bash
cd /config/user-data/wgcf
# 如果 Profile 不見了但 Account 檔案還在，可以用 wgcf generate 重新產生
# 沒有必要就不要執行 wgcf register
awk '/^PrivateKey/{print $3}' wgcf-profile.conf | wg pubkey
```

VyOS 的設定（在設定模式執行，Tunnel Address 要照 Profile 裡實際的 IPv4/IPv6 填）：

```bash
configure
set interfaces wireguard wg10000 description 'Cloudflare WARP wgcf'
set interfaces wireguard wg10000 mtu '1280'
set interfaces wireguard wg10000 ip adjust-mss '1240'
set interfaces wireguard wg10000 ipv6 adjust-mss '1220'
set interfaces wireguard wg10000 port '<LOCAL_PORT>'
set interfaces wireguard wg10000 per-client-thread
set interfaces wireguard wg10000 private-key "$(awk '/^PrivateKey/{print $3}' /config/user-data/wgcf/wgcf-profile.conf)"
set interfaces wireguard wg10000 peer cloudflare allowed-ips '0.0.0.0/0'
set interfaces wireguard wg10000 peer cloudflare allowed-ips '::/0'
set interfaces wireguard wg10000 peer cloudflare public-key '<PEER_PUBLIC_KEY>'
set interfaces wireguard wg10000 peer cloudflare address '2001:db8:cf::1'
set interfaces wireguard wg10000 peer cloudflare port '4500'
set interfaces wireguard wg10000 peer cloudflare persistent-keepalive '25'
# 另外執行兩條 set interfaces wireguard wg10000 address ...
# 使用 Profile 裡的 IPv4/IPv6 Tunnel Address，並確認介面沒有 disable
commit
save
exit
```

## 更新後的 PPPoE 重連：抓到 Source Address 異常

### 重連前

```text
ip -6 route get 2001:db8:cf::1
... dev pppoe0 proto static src 2001:db8:1:2::100

interface: wg10000
listening port: <LOCAL_PORT>
endpoint: [2001:db8:cf::1]:4500
latest handshake: 59 seconds ago
transfer: 60.98 MiB received, 562.24 KiB sent
persistent keepalive: every 25 seconds
```

不只是 Handshake 成功，已經有實際的資料在跑。接著用每天排程的同一支 Script 手動重連：

```bash
sudo /config/user-data/restart_pppoe.sh
```

重連後 Routing Lookup 有正常更新成新的位址：

```text
2001:db8:cf::1 from :: dev pppoe0 proto static
src 2001:db8:1:3::100 metric 20 pref medium
```

### 封包時間軸

| 時間 | Outer Source IPv6 | UDP Payload | 事件 |
|---|---|---:|---|
| 15:26:24.064425 | WARP Tunnel IPv6 | 32 | Keepalive，Source 異常 |
| 15:26:24.065003 | WARP Tunnel IPv6 | 148 | Initiation，沒有 Response |
| 15:26:28.177663 | WARP Tunnel IPv6 | 80 | Transport Data，Source 異常 |
| 15:26:29.184288 | 新 PPPoE IPv6 | 148 | Initiation |
| 15:26:29.494889 | Cloudflare Endpoint | 92 | Response（約 310.60 ms） |
| 15:26:29.496081 | 新 PPPoE IPv6 | 32 | Keepalive |
| 15:26:29.589963 | 新 PPPoE IPv6 | 80 | Transport Data |
| 15:26:43.895012 | 新 PPPoE IPv6 | 80 | Transport Data |
| 15:26:45.056258 | 新 PPPoE IPv6 | 148 | 再次 Initiation |
| 15:26:45.063290 | Cloudflare Endpoint | 92 | Response（約 7.03 ms） |
| 15:26:45.064442 | 新 PPPoE IPv6 | 32 | Keepalive |

那個異常的來源位址是 WARP Tunnel 本身的 IPv6（`<WARP_TUNNEL_IPV6>`），不是 PPPoE 的 IPv6，而且它真的出現在 `pppoe0` 上的 Outer UDP 封包。

大約 5 秒後恢復用正常的 PPPoE IPv6，又過了大約 16 秒再成功一次 Handshake。這 16 秒不是一般 120 秒的 Rekey 週期，可能是 Data Packet 沒有回應而觸發的重新 Handshake，但我沒有足夠的 Data Plane Capture 可以確認是哪個 Timer。之後又觀察到正常 Rekey 兩三次，這次 PPPoE 重連算是通過。

我目前的猜測是：PPPoE 重連時舊的 WAN Global IPv6 被拿掉，Default Route 和新 IPv6 Address 準備好的時間點不一樣，WireGuard 做 IPv6 Route Lookup 時暫時選到了另一個 Global Address，也就是 WARP Tunnel 的 IP。等新的 WAN 位址可用、Route Cache 或 Endpoint 的 Source 狀態更新之後，就自己恢復了。

這個解釋符合封包，但我當時沒有同時跑 `ip monitor address route`，所以沒辦法確定是位址可用性、Source Selection、Route Cache 還是其他時序問題。它也不能解釋更新前所有長時間的失敗，因為更新前曾經在正確的 WAN Source 下持續失敗。

## Kernel Changelog 比對

既然更新後就好了，當然會去翻 Linux 6.18.66 和 6.18.67 的 Changelog：

| Release | 相關 Patch | 評估 |
|---|---|---|
| 6.18.66 | `ipv6: fix cached route reuse for control messages`（upstream `f778e80b3daf5033fb996f45c2b5d0ce1e82c0a7`） | 修正 connected IPv6 UDP/ping Socket 在特定 SO_MARK cmsg 下錯誤沿用 Route Cache，沒有證據顯示 WireGuard 的傳送路徑會走到 |
| 6.18.67 | `ipv6: Flush exception route while replacing nexthop.`（upstream `9401b428b5d4dfe1fd5752973fd02b4e9cd05536`） | 修正 nexthop replacement 造成 IPv6 Exception Route 的 Reference 問題，主要症狀是移除裝置時卡住，跟這次沒有直接對應 |

其他像 IPv6 gateway link state、UDP early demux、Netfilter flowtable 的修正也看過，但都沒有證據顯示這次有走到那些程式路徑。舊 Kernel 在借用 IPv6 的測試裡是成功的，而 Userspace 和獨立的 Debian Client 也失敗過，我也沒有做 Kernel Downgrade 或同一個 WAN Flow 的版本對照。所以不能說是 Kernel 升級修好的。

## Root Cause：目前能說到哪裡

| 假設 | 目前判斷 | 主要證據與限制 |
|---|---|---|
| Source IPv6 / UDP Flow 相關處理 | **強烈支持為相關因素** | 舊 VyOS 換成 Debian 成功的完整 IPv6 後可以 Rekey，但還缺多輪 A/B/A |
| Cloudflare ECMP / Backend / Peer State | 主要假設 | 2019 年的 WARP 架構文章提過 Flow 改變會造成 Session 分配問題，但沒有 Cloudflare 端的紀錄 |
| ISP 特定 Flow / 回程路徑 | 還沒排除 | 不同 Flow 結果不同，沒做手機熱點或其他線路對照 |
| PPPoE 重連時的 Source Selection | **已觀察到異常** | 15:26:24 到 15:26:29 暫時用 Tunnel IPv6，之後自己恢復，未證實是原本長時間故障的原因 |
| Linux IPv6 Route Cache / Socket State | 還有可能 | 有 Source 異常，但沒有版本的單變因測試，也沒有同步的 Netlink Event |
| IP Reputation / Blacklist | 沒有直接證據 | 不同來源位址表現不同，不等於被列入黑名單 |
| WireGuard Kernel Module 的 Bug | 嫌疑低 | wireguard-go 也失敗，舊 Kernel 換 Source IP 後成功 |
| VyOS Local OUTPUT Path | 嫌疑低 | Namespace 經過 FORWARD 加 SNAT 也失敗 |
| Fastly Static Route / Tunnel MTU / MSS | 嫌疑低 | 不設 Tunnel IP、Route、MTU/MSS 的最小介面一樣失敗 |
| NAT66 規則 | 嫌疑極低 | 規則只匹配 ULA，Counter 為 0，成功的 Flow 沒有 NAT66 |
| 缺少 WARP Reserved Bytes | 不是必要條件 | 加了還是失敗，標準 Header 的多個 Client 都成功過 |
| DSCP / 特定 Local Port | 不足以解釋 | CS0 和 AF41 都失敗過，不同 Port 也都失敗過 |
| NTP / Timestamp Replay | 嫌疑低，未完全排除 | 沒有做精確的 Offset 或 Server 端 Replay State 驗證 |
| per-client-thread | 嫌疑低 | 更新前後都有開，沒設定的測試介面也失敗 |
| NIC Driver / Offload | 沒直接測 | `pppoe0` capture 的 Checksum 正常，但不是在實體線路上抓的 |

有一個原則要特別記住：**在 WAN 上沒看到回程封包，不代表 Cloudflare 沒有送。** 封包可能根本沒離開實體網卡，可能在 ISP 或上游被丟掉，也可能回程沒到達 Router 的 Capture Point。現有的證據不足以判斷是哪一端的問題。

## 下次再發生時的 Runbook

### 先保留現場，不要急著重啟 WG

```bash
date -Is
uname -r
ip -6 addr show dev pppoe0
ip -6 addr show dev br0
ip -6 addr show dev wg10000
ip -6 route get 2001:db8:cf::1
sudo wg show wg10000
sudo conntrack -L -f ipv6 -p udp --dst 2001:db8:cf::1
```

記下 `latest handshake`、RX/TX Counter、Endpoint、Local Port、實際的 Outer Source 和 WAN Prefix。

### 同時看 Netlink Event 和封包

這次最可惜的就是沒有同時抓 Netlink Event，下次要開三個 Terminal 一起看：

```bash
# Terminal 1
sudo ip -6 -ts monitor address route
```

```bash
# Terminal 2
sudo tcpdump -ni pppoe0 -tttt -vv \
    'ip6 and udp and host 2001:db8:cf::1'
```

```bash
# Terminal 3
sudo watch -n 1 'wg show wg10000'
```

需要留原始 Capture 的話：

```bash
sudo tcpdump -ni pppoe0 -s 0 -w /tmp/warp-debug.pcap \
    'udp and (host 203.0.113.1 or host 2001:db8:cf::1)'
```

PCAP 裡會有 Public IP 等資訊，分享前要注意。另外只過濾目的 IP 的 capture 不能用來斷言回程一定不存在，必要時改用 Local Port 過濾。

### 判斷順序

```mermaid
flowchart TD
    A["PPPoE Restart"] --> B{"WG Outer UDP 有 TX?"}
    B -->|No| C["檢查 Route / Socket / Interface"]
    B -->|Yes| D{"Source IP 正確?"}
    D -->|No| E["檢查 IPv6 address readiness 與 cache"]
    D -->|Yes| F{"有 92 B Response?"}
    F -->|No| G["保存 capture / 比較同 IP 不同 Port 與上游路徑"]
    F -->|Yes| H{"latest handshake 更新且資料正常?"}
    H -->|No| I["檢查 handshake 驗證及 data plane"]
    H -->|Yes| J["觀察至少兩次 Rekey"]
```

如果再發生，依序這樣測：

1. 先確認 PPPoE 新的 IPv6 Address 已經 Ready，WireGuard 的 Outer Source 也正確。不要只看 `ip route get`。
2. 其他條件固定，用 `sudo wg set wg10000 listen-port 0` 隨機換 Port，測試 Flow Hash 的假設。這會讓 Session 短暫中斷，也要確認 WAN Firewall 允許 established/related 的回程。
3. 必要時重建測試 Interface 來排除 Runtime State，而且同一把 Private Key 只能有一個 Client 在用。
4. 做原 Source、新 Source、原 Source 的 A/B/A，或在不同的合法位址上比較 Port，不要再長期借用 Debian 的位址。
5. 還是找不到的話，再測手機熱點或其他 ISP、NIC Offload、實體線路 Capture，需要時拿官方 WARP Client 和 wgcf 對照。

測完都要恢復原本設定。不要清空整張 Conntrack Table，不要亂調 System Clock，也不要把實驗用的 `/128` 或 nftables Rewrite 當成正式的修法。

## 結論

目前的狀態：

- [x] VyOS / Kernel 更新到 6.18.67。
- [x] 用原本的帳號重建 `wg10000`。
- [x] 保留 per-client-thread、原生 WireGuard Header 和原本的 NAT。
- [x] 原生 PPPoE IPv6 下正常 Handshake，有實際資料傳輸。
- [x] 手動 PPPoE 重連一次後自己恢復，之後成功 Rekey 兩三次。
- [x] 抓到重連期間短暫用 WARP Tunnel IPv6 當 Underlay Source。
- [ ] 每天凌晨四點自動重連的長期觀察。
- [ ] 如果再發生，保留同步的 Netlink Event 和 PCAP。
- [ ] 如果再發生，做完整的 Source Address / Port A/B/A。
- [ ] 確認最終的 Root Cause（Cloudflare、ISP、Linux Networking 或其他）。

目前的做法就是維持現有設定，不為了驗證特別 Downgrade Kernel，也不加 Privacy IPv6 或 NAT 的 Workaround。接下來觀察 3 到 7 天的日常重連，如果都穩定，這次就算是 mitigated / no longer reproducible，而不是已經找到 Root Cause。

這次最大的收穫是：WARP 這種東西出問題時，Source Address 和 UDP Flow 本身就是一個變因。只換 Port 或 Endpoint 測不出來的東西，換一個完整的 Source Address 就有可能看到不同結果。也不要太快把問題歸咎給 IP 黑名單、Cloudflare Backend 或某個 Kernel Patch，證據還不夠的時候，就老實寫「還沒確認」。

## 2026-12-16 更新：問題重現，關鍵是 Source Port {#update-20261216}

12/16 凌晨四點 PPPoE 重連之後，WARP 又 Handshake 不回來了。當時已經是 `6.18.67-1-vyos`，所以升級 Kernel 並沒有解決問題。

### Cloudflare 其實有回應

之前抓封包只過濾 UDP，所以只看得到一直重送的 Initiation。這次把 ICMPv6 Destination Unreachable 也加進來：

```bash
sudo tcpdump -ni pppoe0 \
    '(udp and host 2001:db8:cf::1) or (icmp6 and ip6[40] = 1)'
```

每個 Initiation 送出去大約 6 ms 後，就會收到一個 port unreachable：

```text
2001:db8:1:1::100.55778 > 2001:db8:cf::1.4500: UDP, length 148
2001:db8:cf:ffff::1 > 2001:db8:1:1::100: ICMP6, destination unreachable,
    unreachable port, 2001:db8:cf::1 udp port 4500
```

ICMP 的來源不是 Endpoint 本身，而是另一個屬於 Cloudflare 網段的位址（這裡一樣換成文件用的範圍）。當時的 Outer Source、Route 和 Conntrack 都正常，也沒有經過 NAT。

### 只換 Source Port 的 A/B/A

Source IPv6、Endpoint、Remote Port 和 Key 都不變，只改 Local Port：

```bash
sudo wg set wg10000 listen-port <PORT>
```

| 順序 | Local Port | 結果 |
|---:|---:|---|
| 1 | 55778 | 失敗，收到 port unreachable |
| 2 | 51821 | 15 秒內沒有 Handshake |
| 3 | 51822 | 成功 |
| 4 | 55778 | 又收到 port unreachable，既有的 Session 也不通 |
| 5 | 51822 | 約 2 秒內重新 Handshake |

之後手動重連 PPPoE，Source IPv6 換掉了，重連前能通的 Port 48349 就不通，又換了兩次隨機 Port 才恢復。

### 修正後的判斷

成敗跟「Source Address + Source Port」的組合有關。目前最合理的解釋是 Cloudflare 依 Flow Hash 分流，有些組合會被送到不收這個 UDP Port 的機器。這樣前面的現象就說得通了：

- 問題常在 PPPoE 重連後出現，因為 Source IPv6 變了，分流結果也跟著變。
- 借用 Debian 的 `/128` 會成功，因為換了一個 Flow。
- 換 Port 有時有效，卻不是穩定的解法，因為下次換 IP 又要重新碰運氣。

還沒確認的部分：

- Cloudflare 內部的實際原因。分流是從外部行為推測的，沒有 Cloudflare 端的紀錄。
- 之前的失敗是不是都同一個原因，因為當時沒有抓 ICMP。
- IPv4 Endpoint 和其他 Remote Port 是否有相同行為，這次沒有測。

### Workaround：重連後自動換 Port

因為 Source IPv6 每次重連都會變，固定 `listen-port` 沒有用。我在 `restart_pppoe.sh` 的最後面加上檢查，WARP 不通就換一個隨機 Port：

```bash
# WARP recovery
# Wait for a usable global IPv6 address, so WireGuard does not pick a wrong source address.
tries=0
while [ $tries -lt 60 ] && ! ip -6 addr show dev pppoe0 scope global -tentative 2>/dev/null | grep -q inet6; do
    tries=$((tries + 1))
    sleep 1
done
sleep 5

# Cloudflare rejects some source address and port combinations.
# Try random source ports until traffic passes through the tunnel.
tries=0
while ! ping -n -q -I wg10000 -c 3 -w 25 1.1.1.1 >/dev/null 2>&1; do
    if [ $tries -ge 30 ]; then
        logger -t warp-recovery "WARP still down after $tries port changes"
        exit 1
    fi
    tries=$((tries + 1))
    sudo wg set wg10000 listen-port 0
done
logger -t warp-recovery "WARP up on port $(sudo wg show wg10000 listen-port) after $tries port changes"
```

完整跑過一次 PPPoE 重連，從斷線到 WARP 恢復大約 2 分 9 秒：

```text
warp-recovery: WARP up on port 42387 after 2 port changes
```

這只是 Workaround，不是根治。Router 重開機，或 PPPoE 在其他時間自己斷線重連時，這支 Script 不會執行，需要的話要另外排程檢查。

## 參考資料

1. [WireGuard: Protocol & Cryptography](https://www.wireguard.com/protocol/)：Handshake、Timer、TAI64N、Cookie / MAC 與 Replay Protection。
2. [Cloudflare: The Technical Challenges of Building Cloudflare WARP (2019)](https://blog.cloudflare.com/warp-technical-challenges/)：ECMP、Client ID、Reserved Bytes 的歷史說明，不一定等於現在的內部部署。
3. [wgcf Issue #483](https://github.com/ViRb3/wgcf/issues/483)、[Xray-core Issue #1730](https://github.com/XTLS/Xray-core/issues/1730)：Reserved Bytes 的社群實作參考，不是 Cloudflare 的官方規格。
4. [WireGuard: Routing & Network Namespaces](https://www.wireguard.com/netns/)：UDP Socket 會留在建立 Interface 時的 Namespace。
5. [RFC 6724: Default Address Selection for Internet Protocol Version 6](https://www.rfc-editor.org/rfc/rfc6724)
6. [Linux 6.18.66 Changelog](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.18.66)
7. [Linux 6.18.67 Changelog](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.18.67)
8. [Linux IP sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html)：IPv6 `use_tempaddr`、DAD 等參數。
9. [wireguard-go](https://git.zx2c4.com/wireguard-go/)、[WireGuardNT](https://git.zx2c4.com/wireguard-nt/)
10. [wgcf](https://github.com/ViRb3/wgcf)
