---
title: "ezio-fuse: Seed and Restore EZIO Disk Images with Any BitTorrent Client"
subtitle: "A small FUSE filesystem that turns a hex file name into a disk offset"
date: 2026-12-16T21:10:00+08:00
lastmod: 2026-12-16T21:52:56+08:00
draft: false
author: "Date Huang"
authorLink: ""
description: "EZIO writes BitTorrent data straight to a raw partition, but only EZIO can seed from or restore to the raw disk directly. ezio-fuse is a FUSE filesystem that shows a block device as files named by a hex offset, so qBittorrent, Transmission or plain libtorrent can seed and restore EZIO torrents, and rsync or curl can restore them too. This post shows how it works, how to use it, and what it costs in speed."
license: ""
images: []

tags: ["ezio", "ezio-fuse", "fuse", "bittorrent", "bt", "imaging", "deployment", "libtorrent", "qbittorrent", "rsync", "go"]
categories: ["ezio"]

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
share:
  enable: true
comment:
  enable: true
seo:
  images: []
---

In [the EZIO post]({{< ref "/posts/2026-05-23-ezio-bittorrent-disk-imaging" >}}) I explained how EZIO moves a raw disk image with BitTorrent and writes each block straight to the partition. That part works well. But it has one limit: any machine that seeds from the raw disk or restores to it must run EZIO. A normal BitTorrent client can handle an EZIO torrent only as files in a directory, not on the raw disk.

I have worked on EZIO for nearly nine years, and I will talk about that journey at FOSDEM 2027. Before the talk, I started to revisit some of my original design decisions. EZIO puts the mapping from torrent data to disk blocks inside a custom libtorrent storage backend. So I asked: what if that logic moved out of the BitTorrent client and into the filesystem layer?

[ezio-fuse](https://github.com/tjjh89017/ezio-fuse) is the result. It is a small FUSE filesystem in Go. It shows a block device as files, so qBittorrent, Transmission or any other client can read and write the disk as if it were a download folder. It is an experiment, not a replacement for EZIO: it trades some performance for flexibility and interoperability. This post explains the idea, shows how to use it with BitTorrent and with plain file tools, and shows what it costs in speed compared with native EZIO.

<!--more-->

## Why a filesystem

EZIO is fast because it is a custom libtorrent disk backend. It calls `pread()` and `pwrite()` on the partition and never touches a filesystem. The cost is that only EZIO understands this layout. A standard client such as qBittorrent only works with regular files. To seed or restore with it, the disk blocks must first exist as BitTorrent files in a directory. It cannot read them from the raw disk or write them to it directly.

A FUSE filesystem sits below all clients. If the disk looks like a folder with the right files in it, every client that can write files in place can use it.

## The idea: the file name is the offset

An EZIO torrent holds one file for each used range of a partition. The name of each file is the hex byte offset of that range on the partition. So the torrent already says where each byte goes. ezio-fuse only has to read the name.

The mount is one flat directory. For each byte:

```text
physical offset = N + offset from the name + offset in the file
```

N is the value of `--offset`, and is 0 by default. A valid name is hex digits only, with no `0x` and no extension. Zero padding does not matter: `20000` and `0000000000020000` are the same file.

This means ezio-fuse needs no torrent knowledge. It reads no `.torrent` file and no manifest. It only opens, reads and writes files whose name is a number. The client does all the BitTorrent work, including the hash check.

The two modes behave differently:

- **Read-only (seed).** Every valid name below the device size exists, and its file ends at the device end. The directory listing is empty, because ezio-fuse does not know which offsets a client will ask for.
- **Read-write (restore).** The directory starts empty, like a download folder. The client creates each file, sets its size, and writes it. The list of files lives in memory and is gone at unmount.

A file in read-only mode is longer than the range in the torrent. That is fine: the client reads only the bytes it needs.

## How to use it

Release binaries for amd64 and arm64 are on the [releases page](https://github.com/tjjh89017/ezio-fuse/releases). Or build it with `go install github.com/tjjh89017/ezio-fuse/cmd/ezio-fuse@latest`.

Mount the device on `<save path>/<torrent name>`. For a torrent named `sda1` and the save path `/mnt/ezio`, mount on `/mnt/ezio/sda1`. The client then finds each file of the torrent in the mount. Its own files, such as resume data, stay outside.

These commands run ezio-fuse as root. The README also explains how to run it without root. Check the device with `lsblk` first, because `--rw` on the wrong disk overwrites it.

Seed from a source disk that nothing changes, read-only:

```sh
sudo -v
sudo mkdir -p /mnt/ezio/sda1
sudo ezio-fuse --device /dev/sda1 --ro --allow-other /mnt/ezio/sda1 &
pid=$!
# Wait for the log line with "mounted". The file 0 is the whole partition.
sudo cmp -n 1048576 /mnt/ezio/sda1/100000 /dev/sda1 0 1048576 && echo same bytes
# Add the torrent to the client with save path /mnt/ezio, and seed.
# When done, stop the client, then:
sudo umount /mnt/ezio/sda1
wait "$pid"; echo "ezio-fuse exit code: $?"
```

Restore to a target disk:

```sh
sudo -v
sudo mkdir -p /mnt/ezio/sda1
sudo chmod 0555 /mnt/ezio/sda1    # nothing can write here when not mounted
sudo ezio-fuse --device /dev/sdb1 --rw --allow-other /mnt/ezio/sda1 &
pid=$!
# Wait for the log line with "mounted", then check it:
mountpoint -q /mnt/ezio/sda1 && echo mounted
# Add the torrent to the client with save path /mnt/ezio, and download.
# When the download is complete, stop the client, then:
sudo umount /mnt/ezio/sda1
wait "$pid"; echo "ezio-fuse exit code: $?"    # 0: the disk is synced
```

The `chmod 0555` line matters. If the mount is missing, the client writes into the plain directory below it and still reports 100%. With mode 0555 owned by root, nothing can write there.

The client must write each file in place, under its own name. ezio-fuse refuses names like `.part` or `.!qB` and logs a warning. qBittorrent works with its defaults. For Transmission, set `"rename-partial-files": false`, `"incomplete-dir-enabled": false` and `"torrent-added-verify-mode": "full"`. The README has a table for more clients.

## Beyond BitTorrent: rsync, cp, wget and curl

The mount does not care which program writes the files. rsync, cp, wget and curl see regular files. They do not need to know the image format or where the data sits on the disk. The file name already says that. So BitTorrent is one way to move the data, not a requirement.

The source must be a directory with one regular file for each extent, named by its hex offset and exactly as long as the extent. The files of an EZIO torrent look like that. For example, a normal client can download the torrent once into a normal directory, and that directory can then be the source.

Mount the target as in the restore example above, then copy into it. With rsync:

```sh
rsync -r --inplace --whole-file /srv/sda1/ /mnt/ezio/sda1/
```

With curl, one file at a time, from an HTTP server that serves the same files:

```sh
curl -sf -o /mnt/ezio/sda1/100000 http://server/sda1/100000
```

wget works the same way with `-O NAME`. After the copy, unmount and wait for exit code 0, the same as with a BitTorrent client.

The limits, and why:

- **No temporary files and no rename.** A name must be a hex offset, so ezio-fuse refuses every other name, and rename gives `EPERM`. rsync needs `--inplace`. Without it, rsync writes a temporary file first, the copy fails, and the disk does not change.
- **No sparse mode.** A tool that skips zero blocks leaves the old disk data in those blocks, without an error. Do not use `cp --sparse=always`, `rsync --sparse` or `dd conv=sparse`. Use `cp --sparse=never`, because cp also skips the holes of a sparse source by default.
- **A read-only mount lists no files.** ezio-fuse does not know which offsets exist, so `rsync -r` from a read-only mount copies nothing. Also, each file there ends at the device end, so it is not a source of extent-sized files.
- **The exit code is the proof.** As with BitTorrent, the data is on the disk only after a clean unmount and exit code 0.

What these tools do not give you is what BitTorrent adds: a hash for each piece, checked before the data counts as done, and peers that share the load. rsync and curl copy from one source to one target.

The end-to-end tests in CI cover these tools on loop devices, on amd64 and arm64, and compare the whole device after each case. rsync and the plain file tools (cp, dd and others) run on the Ubuntu runner and in Debian, Fedora and Alpine containers. wget, curl and aria2c restore over HTTP from a local server. A weekly stress job repeats random rounds with rsync, cp and dd. I have no speed numbers for these tools.

## Performance

The short answer: seeding from disk is close to native EZIO when the extents are large. A restore is clearly slower, and small extents make it worse. ezio-fuse gives you compatibility with normal clients. If you want the fastest restore, use EZIO.

### How I measured

- GitHub Actions runners, Ubuntu, 4 vCPU and about 16 GB of RAM. The image is a file on the runner disk, attached as a loop device. This is not a real block device.
- Synthetic data, not a real ext4 or partclone image. "Large" extents are 4 to 64 MiB per file, about 110 files. "Small" extents are 1 to 64 KiB per file, about 110,000 files. The small case is on purpose a heavy one.
- One seeder and one leecher on the same machine, over the loopback network, TCP only. The other end is always native EZIO on tmpfs, so only one side changes.
- The setups that are compared run in turn in the same job, in a new order each time, with the page cache dropped before each run. Each value is the median of 5 runs.
- libtorrent 2.0.12 (in EZIO and in the Python test client) and qBittorrent 5.1.4. Each client keeps its own settings. They are not equalised: for example, EZIO has a much bigger disk queue than the libtorrent test client, and qBittorrent uses its defaults.

The charts show speed ratios to native EZIO in the same job, so EZIO = 1.00 and higher is better. The measured speeds in MB/s are in three more charts after the ratio table. Different jobs ran on different machines, so do not compare one row with another. Disk results are noisy: a difference of about 0.1 is not reliable.

"libtorrent + plain directory" is the same libtorrent client writing normal files in a normal directory, without ezio-fuse. It helps to see how much of the gap comes from FUSE and how much from the client.

All data from all runs passed the check: every restored extent matched the source. The run is public: [Bench EZIO](https://github.com/tjjh89017/ezio-fuse/actions/runs/49777362063).

### Seeding

**Seeding from disk: speed relative to native EZIO, higher is better**

{{< echarts "100%" "24rem" >}}
{"backgroundColor":"transparent","animation":false,"legend":{"top":0,"left":"center","itemWidth":12,"itemHeight":12},"tooltip":{"trigger":"axis","axisPointer":{"type":"shadow"}},"grid":{"left":8,"right":44,"top":72,"bottom":28,"containLabel":true},"xAxis":{"type":"value","name":"Speed relative to EZIO (higher is better)","nameLocation":"middle","nameGap":26,"axisLine":{"show":true,"lineStyle":{"color":"#8c8c8c"}},"min":0,"max":1.2,"interval":0.2,"splitLine":{"lineStyle":{"type":"solid","width":1,"opacity":0.3}},"splitArea":{"show":false}},"yAxis":{"type":"category","axisLine":{"lineStyle":{"color":"#8c8c8c"}},"inverse":true,"data":["amd64, large","arm64, large","amd64, small","arm64, small"],"axisTick":{"show":false},"splitArea":{"show":false},"splitLine":{"show":false}},"series":[{"name":"libtorrent + ezio-fuse","type":"bar","barMaxWidth":14,"barGap":"20%","itemStyle":{"color":"#257de0","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0,"textBorderColor":"transparent"},"data":[{"value":0.84,"label":{"formatter":"0.84"}},{"value":1.0,"label":{"formatter":"1.00"}},{"value":0.93,"label":{"formatter":"0.93"}},{"value":0.6,"label":{"formatter":"0.60"}}],"markLine":{"silent":true,"symbol":"none","lineStyle":{"type":[6,4],"width":1.5,"color":"#8c8c8c"},"label":{"formatter":"EZIO = 1.00","position":"start","color":"#8c8c8c"},"data":[{"xAxis":1}]}},{"name":"libtorrent + plain directory","type":"bar","barMaxWidth":14,"barGap":"20%","itemStyle":{"color":"#00b894","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0,"textBorderColor":"transparent"},"data":[{"value":0.96,"label":{"formatter":"0.96"}},{"value":1.0,"label":{"formatter":"1.00"}},{"value":1.05,"label":{"formatter":"1.05"}},{"value":1.01,"label":{"formatter":"1.01"}}]}]}
{{< /echarts >}}

Seeding from disk is close to EZIO for large extents (0.84 and 1.00). With small extents, amd64 holds at 0.93, but arm64 drops to 0.60.

### Restore

**Restore to disk, transfer only: speed relative to native EZIO, higher is better**

{{< echarts "100%" "28rem" >}}
{"backgroundColor":"transparent","animation":false,"legend":{"top":0,"left":"center","itemWidth":12,"itemHeight":12},"tooltip":{"trigger":"axis","axisPointer":{"type":"shadow"}},"grid":{"left":8,"right":44,"top":72,"bottom":28,"containLabel":true},"xAxis":{"type":"value","name":"Speed relative to EZIO (higher is better)","nameLocation":"middle","nameGap":26,"axisLine":{"show":true,"lineStyle":{"color":"#8c8c8c"}},"min":0,"max":1.2,"interval":0.2,"splitLine":{"lineStyle":{"type":"solid","width":1,"opacity":0.3}},"splitArea":{"show":false}},"yAxis":{"type":"category","axisLine":{"lineStyle":{"color":"#8c8c8c"}},"inverse":true,"data":["amd64, large","arm64, large","amd64, small","arm64, small"],"axisTick":{"show":false},"splitArea":{"show":false},"splitLine":{"show":false}},"series":[{"name":"libtorrent + ezio-fuse","type":"bar","barMaxWidth":14,"barGap":"20%","itemStyle":{"color":"#257de0","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0,"textBorderColor":"transparent"},"data":[{"value":0.68,"label":{"formatter":"0.68"}},{"value":0.74,"label":{"formatter":"0.74"}},{"value":0.41,"label":{"formatter":"0.41"}},{"value":0.23,"label":{"formatter":"0.23"}}],"markLine":{"silent":true,"symbol":"none","lineStyle":{"type":[6,4],"width":1.5,"color":"#8c8c8c"},"label":{"formatter":"EZIO = 1.00","position":"start","color":"#8c8c8c"},"data":[{"xAxis":1}]}},{"name":"qBittorrent + ezio-fuse","type":"bar","barMaxWidth":14,"barGap":"20%","itemStyle":{"color":"#f47230","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0,"textBorderColor":"transparent"},"data":[{"value":0.67,"label":{"formatter":"0.67"}},{"value":0.73,"label":{"formatter":"0.73"}},{"value":0.34,"label":{"formatter":"0.34"}},{"value":0.19,"label":{"formatter":"0.19"}}]},{"name":"libtorrent + plain directory","type":"bar","barMaxWidth":14,"barGap":"20%","itemStyle":{"color":"#00b894","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0,"textBorderColor":"transparent"},"data":[{"value":1.0,"label":{"formatter":"1.00"}},{"value":0.69,"label":{"formatter":"0.69"}},{"value":1.13,"label":{"formatter":"1.13"}},{"value":0.86,"label":{"formatter":"0.86"}}]}]}
{{< /echarts >}}

This chart counts the time from adding the torrent until the client reports the download as complete. It does not include the final sync. Here the gap is clear: 0.68 to 0.74 with large extents, and 0.19 to 0.41 with small extents. qBittorrent + ezio-fuse is a little slower than libtorrent + ezio-fuse. The plain directory is near EZIO in most jobs, so most of the gap comes from the FUSE path, not from the client.

The arm64 large job shows the plain directory below ezio-fuse (0.69 against 0.74). I think this is disk noise; the ranges of the runs overlap there.

The restore is only done when the data is on the disk. The next chart adds the client stop and the final sync. Every setup must sync, so on disk the gap gets smaller: 0.77 and 0.86 with large extents. With small extents it stays large on arm64 (0.30 and 0.35).

**Restore to disk, until the data is synced: speed relative to native EZIO, higher is better**

{{< echarts "100%" "28rem" >}}
{"backgroundColor":"transparent","animation":false,"legend":{"top":0,"left":"center","itemWidth":12,"itemHeight":12},"tooltip":{"trigger":"axis","axisPointer":{"type":"shadow"}},"grid":{"left":8,"right":44,"top":72,"bottom":28,"containLabel":true},"xAxis":{"type":"value","name":"Speed relative to EZIO (higher is better)","nameLocation":"middle","nameGap":26,"axisLine":{"show":true,"lineStyle":{"color":"#8c8c8c"}},"min":0,"max":1.2,"interval":0.2,"splitLine":{"lineStyle":{"type":"solid","width":1,"opacity":0.3}},"splitArea":{"show":false}},"yAxis":{"type":"category","axisLine":{"lineStyle":{"color":"#8c8c8c"}},"inverse":true,"data":["amd64, large","arm64, large","amd64, small","arm64, small"],"axisTick":{"show":false},"splitArea":{"show":false},"splitLine":{"show":false}},"series":[{"name":"libtorrent + ezio-fuse","type":"bar","barMaxWidth":14,"barGap":"20%","itemStyle":{"color":"#257de0","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0,"textBorderColor":"transparent"},"data":[{"value":0.77,"label":{"formatter":"0.77"}},{"value":0.86,"label":{"formatter":"0.86"}},{"value":0.63,"label":{"formatter":"0.63"}},{"value":0.35,"label":{"formatter":"0.35"}}],"markLine":{"silent":true,"symbol":"none","lineStyle":{"type":[6,4],"width":1.5,"color":"#8c8c8c"},"label":{"formatter":"EZIO = 1.00","position":"start","color":"#8c8c8c"},"data":[{"xAxis":1}]}},{"name":"qBittorrent + ezio-fuse","type":"bar","barMaxWidth":14,"barGap":"20%","itemStyle":{"color":"#f47230","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0,"textBorderColor":"transparent"},"data":[{"value":0.77,"label":{"formatter":"0.77"}},{"value":0.86,"label":{"formatter":"0.86"}},{"value":0.54,"label":{"formatter":"0.54"}},{"value":0.3,"label":{"formatter":"0.30"}}]},{"name":"libtorrent + plain directory","type":"bar","barMaxWidth":14,"barGap":"20%","itemStyle":{"color":"#00b894","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0,"textBorderColor":"transparent"},"data":[{"value":0.95,"label":{"formatter":"0.95"}},{"value":0.82,"label":{"formatter":"0.82"}},{"value":1.05,"label":{"formatter":"1.05"}},{"value":1.01,"label":{"formatter":"1.01"}}]}]}
{{< /echarts >}}

The same numbers as a table (speed relative to native EZIO, higher is better):

<div style="overflow-x: auto;">

| Test | Job | libtorrent + ezio-fuse | qBittorrent + ezio-fuse | libtorrent + plain directory |
| --- | --- | ---: | ---: | ---: |
| Seed | amd64, large | 0.84 | - | 0.96 |
| Seed | arm64, large | 1.00 | - | 1.00 |
| Seed | amd64, small | 0.93 | - | 1.05 |
| Seed | arm64, small | 0.60 | - | 1.01 |
| Restore, transfer | amd64, large | 0.68 | 0.67 | 1.00 |
| Restore, transfer | arm64, large | 0.74 | 0.73 | 0.69 |
| Restore, transfer | amd64, small | 0.41 | 0.34 | 1.13 |
| Restore, transfer | arm64, small | 0.23 | 0.19 | 0.86 |
| Restore, with sync | amd64, large | 0.77 | 0.77 | 0.95 |
| Restore, with sync | arm64, large | 0.86 | 0.86 | 0.82 |
| Restore, with sync | amd64, small | 0.63 | 0.54 | 1.05 |
| Restore, with sync | arm64, small | 0.35 | 0.30 | 1.01 |

</div>

Native EZIO = 1.00 in every row. I did not test qBittorrent as a seeder.

### Measured throughput

These are the measured speeds behind the ratios, in MB/s (1 MB/s = 10<sup>6</sup> bytes per second). Higher is better. In each chart, the bar and its number are the median of 5 runs, and the thin line goes from the slowest to the fastest run. The jobs ran on different CPUs, so compare the values only inside one job, not between jobs. These are numbers from small CI runners, not limits of the hardware.

**Seeding from disk, in MB/s, higher is better**

{{< echarts "100%" "30rem" >}}
{"backgroundColor":"transparent","animation":false,"legend":{"top":0,"left":"center","itemWidth":12,"itemHeight":12,"data":["EZIO","libtorrent + ezio-fuse","libtorrent + plain directory"]},"tooltip":{"trigger":"item"},"grid":{"left":8,"right":16,"top":72,"bottom":28,"containLabel":true},"xAxis":{"type":"value","min":0,"max":450,"name":"MB/s (higher is better)","nameLocation":"middle","nameGap":26,"axisLine":{"show":true,"lineStyle":{"color":"#8c8c8c"}},"splitLine":{"lineStyle":{"type":"solid","width":1,"opacity":0.3}},"splitArea":{"show":false}},"yAxis":{"type":"category","inverse":true,"data":["​","amd64, large","​​","​​​","​​​​","arm64, large","​​​​​","​​​​​​","​​​​​​​","amd64, small","​​​​​​​​","​​​​​​​​​","​​​​​​​​​​","arm64, small","​​​​​​​​​​​"],"axisLine":{"lineStyle":{"color":"#8c8c8c"}},"axisTick":{"show":false},"splitArea":{"show":false},"splitLine":{"show":false}},"series":[{"name":"EZIO","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#c2408a","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":[{"value":407,"name":"amd64, large"},"-","-","-",{"value":418,"name":"arm64, large"},"-","-","-",{"value":218,"name":"amd64, small"},"-","-","-",{"value":361,"name":"arm64, small"},"-","-"]},{"name":"libtorrent + ezio-fuse","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#257de0","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":["-",{"value":344,"name":"amd64, large"},"-","-","-",{"value":416,"name":"arm64, large"},"-","-","-",{"value":204,"name":"amd64, small"},"-","-","-",{"value":216,"name":"arm64, small"},"-"]},{"name":"libtorrent + plain directory","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#00b894","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":["-","-",{"value":390,"name":"amd64, large"},"-","-","-",{"value":417,"name":"arm64, large"},"-","-","-",{"value":228,"name":"amd64, small"},"-","-","-",{"value":366,"name":"arm64, small"}]},{"name":"min-max","type":"boxplot","z":5,"boxWidth":[4,8],"tooltip":{"show":false},"silent":true,"itemStyle":{"color":"#000000","borderColor":"#000000","borderWidth":2,"shadowColor":"#ffffff","shadowBlur":3},"data":[[328,407,407,407,417],[315,344,344,344,400],[334,390,390,390,409],"-",[417,418,418,418,418],[413,416,416,416,421],[416,417,417,417,418],"-",[216,218,218,218,222],[203,204,204,204,207],[228,228,228,228,230],"-",[360,361,361,361,362],[210,216,216,216,220],[357,366,366,366,371]]}]}
{{< /echarts >}}

**Restore to disk, transfer only, in MB/s, higher is better**

{{< echarts "100%" "38rem" >}}
{"backgroundColor":"transparent","animation":false,"legend":{"top":0,"left":"center","itemWidth":12,"itemHeight":12,"data":["EZIO","libtorrent + ezio-fuse","qBittorrent + ezio-fuse","libtorrent + plain directory"]},"tooltip":{"trigger":"item"},"grid":{"left":8,"right":16,"top":72,"bottom":28,"containLabel":true},"xAxis":{"type":"value","min":0,"max":700,"name":"MB/s (higher is better)","nameLocation":"middle","nameGap":26,"axisLine":{"show":true,"lineStyle":{"color":"#8c8c8c"}},"splitLine":{"lineStyle":{"type":"solid","width":1,"opacity":0.3}},"splitArea":{"show":false}},"yAxis":{"type":"category","inverse":true,"data":["​","amd64, large","​​","​​​","​​​​","​​​​​","arm64, large","​​​​​​","​​​​​​​","​​​​​​​​","​​​​​​​​​","amd64, small","​​​​​​​​​​","​​​​​​​​​​​","​​​​​​​​​​​​","​​​​​​​​​​​​​","arm64, small","​​​​​​​​​​​​​​","​​​​​​​​​​​​​​​"],"axisLine":{"lineStyle":{"color":"#8c8c8c"}},"axisTick":{"show":false},"splitArea":{"show":false},"splitLine":{"show":false}},"series":[{"name":"EZIO","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#c2408a","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":[{"value":361,"name":"amd64, large"},"-","-","-","-",{"value":506,"name":"arm64, large"},"-","-","-","-",{"value":265,"name":"amd64, small"},"-","-","-","-",{"value":393,"name":"arm64, small"},"-","-","-"]},{"name":"libtorrent + ezio-fuse","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#257de0","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":["-",{"value":247,"name":"amd64, large"},"-","-","-","-",{"value":374,"name":"arm64, large"},"-","-","-","-",{"value":110,"name":"amd64, small"},"-","-","-","-",{"value":91,"name":"arm64, small"},"-","-"]},{"name":"qBittorrent + ezio-fuse","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#f47230","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":["-","-",{"value":240,"name":"amd64, large"},"-","-","-","-",{"value":369,"name":"arm64, large"},"-","-","-","-",{"value":89,"name":"amd64, small"},"-","-","-","-",{"value":77,"name":"arm64, small"},"-"]},{"name":"libtorrent + plain directory","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#00b894","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":["-","-","-",{"value":361,"name":"amd64, large"},"-","-","-","-",{"value":350,"name":"arm64, large"},"-","-","-","-",{"value":300,"name":"amd64, small"},"-","-","-","-",{"value":336,"name":"arm64, small"}]},{"name":"min-max","type":"boxplot","z":5,"boxWidth":[4,8],"tooltip":{"show":false},"silent":true,"itemStyle":{"color":"#000000","borderColor":"#000000","borderWidth":2,"shadowColor":"#ffffff","shadowBlur":3},"data":[[258,361,361,361,468],[227,247,247,247,311],[220,240,240,240,259],[250,361,361,361,371],"-",[327,506,506,506,649],[350,374,374,374,439],[365,369,369,369,423],[324,350,350,350,420],"-",[253,265,265,265,317],[108,110,110,110,114],[88,89,89,89,90],[268,300,300,300,357],"-",[330,393,393,393,404],[89,91,91,91,93],[75,77,77,77,79],[255,336,336,336,414]]}]}
{{< /echarts >}}

**Restore to disk, until the data is synced, in MB/s, higher is better**

{{< echarts "100%" "38rem" >}}
{"backgroundColor":"transparent","animation":false,"legend":{"top":0,"left":"center","itemWidth":12,"itemHeight":12,"data":["EZIO","libtorrent + ezio-fuse","qBittorrent + ezio-fuse","libtorrent + plain directory"]},"tooltip":{"trigger":"item"},"grid":{"left":8,"right":16,"top":72,"bottom":28,"containLabel":true},"xAxis":{"type":"value","min":0,"max":350,"name":"MB/s (higher is better)","nameLocation":"middle","nameGap":26,"axisLine":{"show":true,"lineStyle":{"color":"#8c8c8c"}},"splitLine":{"lineStyle":{"type":"solid","width":1,"opacity":0.3}},"splitArea":{"show":false}},"yAxis":{"type":"category","inverse":true,"data":["​","amd64, large","​​","​​​","​​​​","​​​​​","arm64, large","​​​​​​","​​​​​​​","​​​​​​​​","​​​​​​​​​","amd64, small","​​​​​​​​​​","​​​​​​​​​​​","​​​​​​​​​​​​","​​​​​​​​​​​​​","arm64, small","​​​​​​​​​​​​​​","​​​​​​​​​​​​​​​"],"axisLine":{"lineStyle":{"color":"#8c8c8c"}},"axisTick":{"show":false},"splitArea":{"show":false},"splitLine":{"show":false}},"series":[{"name":"EZIO","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#c2408a","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":[{"value":184,"name":"amd64, large"},"-","-","-","-",{"value":246,"name":"arm64, large"},"-","-","-","-",{"value":146,"name":"amd64, small"},"-","-","-","-",{"value":241,"name":"arm64, small"},"-","-","-"]},{"name":"libtorrent + ezio-fuse","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#257de0","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#ffffff","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":["-",{"value":142,"name":"amd64, large"},"-","-","-","-",{"value":211,"name":"arm64, large"},"-","-","-","-",{"value":91,"name":"amd64, small"},"-","-","-","-",{"value":84,"name":"arm64, small"},"-","-"]},{"name":"qBittorrent + ezio-fuse","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#f47230","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":["-","-",{"value":142,"name":"amd64, large"},"-","-","-","-",{"value":212,"name":"arm64, large"},"-","-","-","-",{"value":79,"name":"amd64, small"},"-","-","-","-",{"value":71,"name":"arm64, small"},"-"]},{"name":"libtorrent + plain directory","type":"bar","stack":"one","barCategoryGap":"20%","itemStyle":{"color":"#00b894","borderRadius":[0,4,4,0]},"label":{"show":true,"position":"insideLeft","fontSize":12,"fontWeight":"bold","color":"#1a1a1a","textBorderWidth":0},"tooltip":{"formatter":"{a}<br/>{b}<br/>median: {c} MB/s"},"data":["-","-","-",{"value":175,"name":"amd64, large"},"-","-","-","-",{"value":202,"name":"arm64, large"},"-","-","-","-",{"value":153,"name":"amd64, small"},"-","-","-","-",{"value":243,"name":"arm64, small"}]},{"name":"min-max","type":"boxplot","z":5,"boxWidth":[4,8],"tooltip":{"show":false},"silent":true,"itemStyle":{"color":"#000000","borderColor":"#000000","borderWidth":2,"shadowColor":"#ffffff","shadowBlur":3},"data":[[166,184,184,184,217],[129,142,142,142,166],[138,142,142,142,155],[144,175,175,175,196],"-",[209,246,246,246,318],[203,211,211,211,247],[208,212,212,212,262],[198,202,202,202,243],"-",[145,146,146,146,184],[91,91,91,91,93],[77,79,79,79,79],[151,153,153,153,188],"-",[224,241,241,241,246],[80,84,84,84,85],[70,71,71,71,72],[217,243,243,243,248]]}]}
{{< /echarts >}}

The same jobs also ran on tmpfs, to see the software limit without a disk. There the restore gap is bigger: libtorrent + ezio-fuse reaches 0.16 to 0.37 of EZIO, while libtorrent with a plain directory reaches 0.69 to 0.94. That is the clearest view of the FUSE cost.

These numbers are indicative only. The runners are small, both ends share one machine, there is no real network, and the data is synthetic. I have not tested on real hardware yet.

### Where the time goes

I ran each job once more with `--debug` and counted the FUSE requests. Some of the causes below are measured, some are only my reading of the numbers.

**Large extents, restore: writes wait in line.** Measured: each write is 16 KiB, one BitTorrent block. Only one write per file is in progress at a time, and at most two for the whole mount. ezio-fuse does not use all its CPU: on tmpfs on amd64, the download took 6.9 s and ezio-fuse used 3.0 s of CPU. My reading is that the limit is the round trip of each write, one after the other, not the work in the daemon.

**Small extents, restore: many small requests.** Measured: writes are 7.4 KiB on average, and there are many extra 4 KiB reads, about two for each file. The CPU time of libtorrent plus ezio-fuse is 3.5 to 7 times that of EZIO, and 4.7 to 8.1 times for qBittorrent. My reading is that the fixed cost of each request and each file dominates, and CPU is one of the limits. Not verified: the 4 KiB reads may come from partly written pages at the start and end of a file, which the kernel reads first.

**Small extents, seeding: reads more than needed.** Measured: ezio-fuse reads 6.7 to 6.9 times the data size, against 2.0 times with large extents (the client reads everything once for its hash check, so 2.0 is normal). Not verified: in read-only mode every file reaches the device end, so kernel readahead can read past the extent into data that the client does not need. If that is true, it is a good place to improve.

One more point, also not tested: in the small-extent restore jobs, ezio-fuse ran at 77 to 110 MB/s, close to what a 1 GbE link can carry (about 118 MB/s). On a 1 GbE network the network may hide most of the gap. A faster network would show it.

## Things to know

**Use TCP for a restore with libtorrent-based clients.** Over uTP, clients such as qBittorrent can pause for 60 s or more when the target disk is slower than the network. The data stays correct, and this also happens without ezio-fuse. In qBittorrent, set "Peer connection protocol" to TCP.

**100% in the client does not mean that the data is on the disk.** The restore is complete only after these steps:

1. Stop the client, or remove the torrent, so that it closes its files.
2. Unmount: `sudo umount /mnt/ezio/sda1`, or send SIGTERM to ezio-fuse.
3. Wait until ezio-fuse exits with code 0. It syncs the device before it exits. Any other exit code means that the restore failed.

**A restore cannot resume after an unmount.** The list of created files lives in memory. After an unmount the client sees an empty directory and downloads again.

**Never skip the hash check for a restore.** An option that skips it reports 100% while the disk keeps its old data. Also keep the default disk write mode in qBittorrent. "Write-through" and "Disable OS cache" sync the whole device after each write and are very slow.

**Blocks outside the torrent keep their old data.** ezio-fuse does not erase the rest of the disk, and an interrupted restore leaves a partly written disk.

## What's next

Two ideas are open as issues. Neither is implemented.

- [Direct I/O with parallel writes (#1)](https://github.com/tjjh89017/ezio-fuse/issues/1). Today the kernel allows only one cached write per file at a time, which fits the "writes wait in line" result above. The plan is an opt-in option, with the cached mode kept as the default until a benchmark decides. It will not reduce the number of requests, so I do not expect much for small extents. It also loses readahead, so it is not meant for seeding.
- [fuse-iomap (#2)](https://github.com/tjjh89017/ezio-fuse/issues/2). With this kernel patch series by Darrick J. Wong, a FUSE server only tells the kernel where the data of a file is on a block device, and the kernel does the I/O itself. Each ezio-fuse file is one contiguous extent, so it is a very good fit. But the series is not merged in mainline Linux, so this is a long-term item.

The code is on GitHub: <https://github.com/tjjh89017/ezio-fuse>. ezio-fuse is free software under the GNU General Public License, version 2 or later. If you try it with a client or a disk that I did not test, I would like to hear how it goes.
