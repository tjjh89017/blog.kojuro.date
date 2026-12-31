---
title: "2026 年末回顧"
subtitle: ""
date: 2026-12-31T16:53:29+08:00
lastmod: 2026-12-31T16:53:29+08:00
draft: false
author: "Date Huang"
authorLink: ""
description: "回顧 2026 年：五場研討會演講、STUNMESH-go、vRouter-Operator 跟 EZIO 三個專案的進度，還有一些雜事。"
license: ""
images: []

tags: ["life", "fosdem", "stunmesh", "ezio", "vyos"]
categories: ["life"]

featuredImage: ""
featuredImagePreview: ""

hiddenFromHomePage: false
hiddenFromSearch: false
twemoji: false
lightbox: true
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
share: true
comment:
  enable: true
seo:
  images: []
---

簡單記錄一下2026年，大概就是一直投稿、一直寫投影片、一直出國演講的一年。

<!--more-->

## 今年在幹嘛

去年2025我只有在COSCUP講了一場，題目是STUNMESH-go。今年變成五場研討會，四場在國外，一場在台北，把手上三個Side Project都拿出去講過一輪了，其中STUNMESH-go三場，vRouter-Operator跟EZIO各一場。

| 月份 | 研討會 | 地點 | 題目 |
|---|---|---|---|
| 1月 | FOSDEM 2026 | 比利時布魯塞爾 | STUNMESH-go: Building P2P WireGuard Mesh Without Self-Hosted Infrastructure |
| 3月 | AsiaBSDCon 2026 | 台灣台北 | Porting STUNMESH-go to FreeBSD and macOS: Building Peer-to-Peer WireGuard Networks |
| 6月 | DevConf.CZ 2026 | 捷克布爾諾 | vRouter-Operator: Bringing GitOps and IaC to Virtual Network Functions in Kubernetes |
| 8月 | Open Source Summit Korea 2026 | 韓國首爾 | EZIO: Predictable, Fast, Scalable BitTorrent-Based Bare Metal Provisioning |
| 9月 | EuroBSDCon 2026 | 比利時布魯塞爾 | Porting STUNMESH-go to FreeBSD and macOS: Building Peer-to-Peer WireGuard Networks |

另外還有兩個有上但沒去，三個排在waitlist，後面會提到。

至於為什麼要這樣一直投，我在[八月那篇AI時代的文章]({{< ref "/posts/2026-08-24-ai-age-engineers" >}})有寫過，現在Code大多交給AI代勞了，人類比較適合做的事情就是傳遞經驗與知識，這也是我開始瘋狂投研討會的原因之一。

## 演講

### FOSDEM 2026

這場是我第一次參加FOSDEM，上的是Network Devroom。STUNMESH-go做的事情是讓兩台都躲在NAT後面的機器，可以直接建立WireGuard連線。它直接共用WireGuard的UDP Port去做STUN，再把加密過的Endpoint放到現成的公開儲存空間交換，例如Cloudflare DNS的TXT record，所以不需要自己架Server。

COSCUP的旅費補助、攤位、BoF，還有遇到比利時國鐵大罷工，差點不知道怎麼從阿姆斯特丹到布魯塞爾的故事，都寫在[FOSDEM的經驗分享]({{< ref "/posts/2026-02-12-fosdem-experience" >}})了，這邊就不重複了。

- [議程頁面](https://fosdem.org/2026/schedule/event/YQWEDC-stunmesh-go_building_p2p_wireguard_mesh_without_self-hosted_infrastructure/)
- [投影片](https://speakerdeck.com/tjjh89017/fosdem-2026-stunmesh-go-building-p2p-wireguard-mesh-without-self-hosted-infrastructure)

### AsiaBSDCon 2026

這場在台北，是今年五場裡面唯一不用出國的。講的是把STUNMESH-go移植到FreeBSD跟macOS的時候，到底壞了哪些東西。BSD的BPF跟Linux的raw socket是很不一樣的模型：`/dev/bpf`要綁在個別的介面上，BPF的offset會因為Link Layer不同而改變，也沒有`SO_BINDTODEVICE`可以用，再加上CGO的問題。

最後的解法是用Go的build tags把各平台的實作拆開，然後每個介面各開一個goroutine去抓封包。

這個研討會除了投影片之外還要寫論文，兩個都放在[GitHub](https://github.com/tjjh89017/stunmesh-go-asiabsdcon2026)上。

### DevConf.CZ 2026

6月19日在捷克布爾諾，這次換vRouter-Operator上場。Router跑在VM裡面的時候，設定也就跟著留在VM裡面，時間一久就會跟原本預期的不一樣。vRouter-Operator把VyOS的設定變成Kubernetes的CRD，用Template跟Binding去產生每一台的設定，再透過QEMU Guest Agent塞進去，不需要SSH，也不需要管理網路。目前支援KubeVirt跟Proxmox VE。

詳細的介紹可以看[vRouter-Operator的文章]({{< ref "/posts/2026-03-28-intro-vrouter-operator" >}})。

- [錄影](https://www.youtube.com/watch?v=yQsc4NWkfoI)
- [投影片](https://speakerdeck.com/tjjh89017/devconf-dot-cz-2026-vrouter-operator-bringing-gitops-and-iac-to-virtual-network-functions-in-kubernetes)

### Open Source Summit Korea 2026

8月12日在韓國首爾，輪到EZIO。EZIO是用BitTorrent把同一份磁碟image灌到很多台機器，而且直接寫進raw disk。部署時間主要看image大小，而不是看有幾台機器，其中一台壞掉也不會卡住其他人。它從2019年開始就跟著Clonezilla一起出貨了。

這次的切入點是AI Cluster，因為這種環境也需要快速重灌一堆機器。EZIO的原理跟數據在[這篇文章]({{< ref "/posts/2026-05-23-ezio-bittorrent-disk-imaging" >}})。

- [錄影](https://www.youtube.com/watch?v=OorhCUAORmg)

### EuroBSDCon 2026

9月11日，又回到布魯塞爾，同一年跑了兩次XD

題目跟AsiaBSDCon那場一樣，不過專案在這半年間又長了一些東西，所以內容多了內建的OpenDHT plugin、Demo，還有給OPNsense用的stunmesh-opnsense。

### 有上但沒去的，還有waitlist的

除了上面五場之外，還有幾個沒有成行的：

| 研討會 | 結果 |
|---|---|
| HKOSCon | 有上沒去 |
| FrOSCon | 有上沒去 |
| ONE Summit 2026 | waitlist |
| Open Source Summit Japan + Automotive Linux Summit + Embedded Linux Conference Asia 2026 | waitlist |
| Open Source Summit + Embedded Linux Conference Europe 2026 | waitlist |

HKOSCon跟FrOSCon兩個都有上，但是時程卡得太緊，最後都去不了。

## 專案進度

演講歸演講，專案還是有在動的。今年在GitHub上總共開了352個PR，merge了345個，另外開了133個issue跟27個新的repo。

### STUNMESH-go

今年動最多的就是它，106個PR，23個release，從v1.6.1一路到v1.17.1。

- 2月有了plugin系統，後來又做了plugin API跟chaining
- 7月內建了OpenDHT plugin，連Cloudflare帳號都不用了，同時License也換成LGPL-3.0
- 多了Windows跟Android，也在一台8年前的MIPS AP上面跑起來了，寫在[這篇]({{< ref "/posts/2026-08-01-stunmesh-go-windows-android-openwrt" >}})
- 旁邊多了一堆周邊repo，像是stunmesh-android、stunmesh-openwrt跟stunmesh-opnsense

### vRouter-Operator

3月發了v1.0.0，12月到v1.4.0，總共76個PR跟9個release。今年多了gRPC agent、rollout mode，還有遠端KubeVirt的支援。

另外還生了一個vRouter-Daemon，在實體機的VyOS上面跑agent，讓不是VM的Router也可以用同一套方式管理。

### EZIO

27個PR，11個release，從v2.0.22到v2.0.32。主要是在讀取的prefetch、cache的修正、swarm自己恢復的能力，還有上傳限速這些地方。

文章的部分倒是寫了三篇：

- [EZIO的完整介紹]({{< ref "/posts/2026-05-23-ezio-bittorrent-disk-imaging" >}})：在1 GbE上部署50 GB的image到32台，EZIO花1,143秒，multicast花2,203秒
- [ezio-fuse]({{< ref "/posts/2026-12-16-ezio-fuse-bittorrent-raw-disk" >}})：用Go寫的FUSE filesystem，讓一般的BitTorrent client也可以直接做種跟還原EZIO的image
- [重看碩論裡的Multicast模型]({{< ref "/posts/2026-12-28-revisit-multicast-time-model" >}})：拿2017年自己寫的模型去跟32筆實測資料比對，發現機率寫對了，後果寫錯了

### 其他的坑

- kezio：Kubernetes-native的裸機部署，跟EZIO有關，已經到v0.3.14
- noahsark：藍光備份工具，9月到10月都在往第一個release努力
- DozenOS：7月開始的VyOS rebrand發行版，有nightly build
- VyOS upstream：merge了兩個PR，分別是[vyos-1x的frr-exporter CLI](https://github.com/vyos/vyos-1x/pull/5324)跟[vyos-build的openssl APT降版修正](https://github.com/vyos/vyos-build/pull/1245)

## 其他雜事

### 得獎

12月拿到了2026 Taiwan AI Impact Awards (IT Matters Awards)的Open Source Contribution Award，報導在這：[2026台灣AI影響力獎「開源貢獻獎」｜黃宇強](https://www.cw.com.tw/ai/article/5145685)。

### 折騰硬體

- 買了一台二手的Cudy TR3000，刷回原廠韌體的時候刷到開不了機，最後靠一條[USB-TTL線救回來]({{< ref "/posts/2026-08-06-cudy-tr3000-uart-rescue" >}})
- 幫Huananzhi X99-CH8的BIOS[塞了Resizable BAR跟UEFI顯示的driver]({{< ref "/posts/2026-10-27-x99-ch8-resizable-bar-bios-mod" >}})，而且沒有燒錄器，直接在板子上刷

### 折騰網路

家裡VyOS的Cloudflare WARP在每天凌晨PPPoE重連之後，偶爾就Handshake不回來。[排查紀錄]({{< ref "/posts/2026-12-12-vyos-cloudflare-warp-handshake-failure" >}})原本寫到問題消失了，結果過幾天又重現，只好再補一段更新。後來確認成功還是失敗，跟封包的來源位址和Source Port有關。

### 跟AI聊天

4月看到一份IPv8的draft，本來只是想[叫Claude嘴一下]({{< ref "/posts/2026-04-17-Asking-Claude-to-Roast-IPv8-And-Accidentally-Learning-Internet-History" >}})，結果一路聊成網路協定演化史。最大的心得是技術正確不等於部署成功。

8月剛過32歲生日沒幾天，又寫了一篇[AI時代工程師的碎念]({{< ref "/posts/2026-08-24-ai-age-engineers" >}})，那篇是撞到5小時限制跑去洗澡的時候想到的。

### Blog

Blog本身也整理了一下，主題換成自己fork的LoveIt，部署改用GitHub Actions Pages，Hugo則是一直跟最新版。

## 明年

明年1月30日是FOSDEM 2027，這次要講的是EZIO，準備了兩個題目：

- 9 years from master's thesis to millions of downloads: EZIO in Clonezilla（Open Research devroom）
- Bare-metal AI clusters: imaging 100+ nodes at once with BitTorrent（HPC devroom，5分鐘的短講）

ezio-fuse跟重看碩論那兩篇，就是在準備這次演講的過程中寫出來的。

## 結語

五場演講，三個專案，布魯塞爾兩次。順利的話，下個月又要為了FOSDEM再跑一次了。
