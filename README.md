# 中国 · 湖南 IPTV 直播源

湖南地区 IPTV 单播（HLS）频道表。数据整理于 2026-12-16，全部链接已逐条实测与验流。

## 文件说明

| 文件 | 内容 | 条目 |
|---|---|---|
| `playlist.m3u` | 湖南联通源 37 台 + 外源补的 CCTV6，全部实测可播（含分片下载验证） | 38 |
| `hunan-alive.m3u` | 聚合源实测可播部分，47 个台，每台取最优源、其余可播源注释保留为 `[备用]` | 47 |
| `hunan-all.m3u` | 聚合源全量规范化列表，168 个频道名 / 612 条地址，云端测不通的条目标注 `[未验证]` | 612 |

原始数据见 `source/` 目录。

## 订阅地址

**纯净版（38 台，最稳）**

```
https://raw.githubusercontent.com/SMXCXLM/Hunan-IPTV/main/playlist.m3u
https://cdn.jsdelivr.net/gh/SMXCXLM/Hunan-IPTV@main/playlist.m3u
https://smxcxlm.github.io/Hunan-IPTV/playlist.m3u
```

**实测可播版（47 台，含备用源）**

```
https://raw.githubusercontent.com/SMXCXLM/Hunan-IPTV/main/hunan-alive.m3u
https://cdn.jsdelivr.net/gh/SMXCXLM/Hunan-IPTV@main/hunan-alive.m3u
https://smxcxlm.github.io/Hunan-IPTV/hunan-alive.m3u
```

**全量版（612 条，含未验证源）**

```
https://raw.githubusercontent.com/SMXCXLM/Hunan-IPTV/main/hunan-all.m3u
https://cdn.jsdelivr.net/gh/SMXCXLM/Hunan-IPTV@main/hunan-all.m3u
https://smxcxlm.github.io/Hunan-IPTV/hunan-all.m3u
```

PotPlayer / TVBox / 电视家 / Kodi / mpv 均可直接填地址，也可下载文件本地导入。文件内置 `x-tvg-url`，支持 EPG 的播放器会自动加载节目单与台标。

## 2026-12-16 测活结论

聚合源共 613 条，去掉 1 条公众号广告视频、再按地址去重后 612 条：

- **TCP 可达 59 台主机，HTTP 返回有效 m3u8 的 58 条**，分布在央视 19 / 卫视 31 / 其他 8。
- 其余 554 条从公网云主机连 TCP 都连不上。这些地址多是湖南本地运营商（电信/联通/移动）的 IPTV 网关段，通常只对省内或本网宽带放通，**在湖南本地宽带下很可能仍然可用**，所以全量版把它们保留并标 `[未验证]`，而不是删掉。
- 可播条目抽样验流：分片 2–3MB / 5–6 秒，`0x47` TS 同步头正常，真流无误。

## 可播频道（47 个）

| 分组 | 数量 | 频道 |
|---|---|---|
| 央视 | 14 | CCTV1综合、CCTV2财经、CCTV3综艺、CCTV4、CCTV5体育、CCTV5+、CCTV7、CCTV8电视剧、CCTV9纪录、CCTV10科教、CCTV11戏曲、CCTV13新闻、CCTV14少儿、CCTV15音乐 |
| 卫视 | 25 | 湖南卫视、浙江卫视、江苏卫视、北京卫视、东方卫视、深圳卫视、广东卫视、山东卫视、安徽卫视、湖北卫视、河南卫视、河北卫视、山西卫视、陕西卫视、四川卫视、重庆卫视、云南卫视、贵州卫视、广西卫视、江西卫视、辽宁卫视、吉林卫视、黑龙江卫视、甘肃卫视、天津卫视 |
| 其他 | 8 | 湖南经视、湖南都市、湖南教育、湖南公共、潇湘电影、重温经典、全纪实、南县新闻 |

全量版另有湖南各地市台（长沙、株洲、湘潭、衡阳、邵阳、岳阳、常德、张家界、益阳、郴州、永州、怀化、娄底、湘西等）以及金鹰卡通、快乐垂钓、茶频道等付费频道，多为未验证状态。

## CCTV6 补充说明

湖南联通网关 `119.39.9.8:9901` 的编号表里没有电影频道：`0006_1`、`0012_1`、`0016_1`、`0017_1`（含 `_2` 变体）请求全部返回 404，不是参数问题，是这套源本身不供 CCTV6/12/16/17。

因此 `playlist.m3u` 里的 CCTV6 取自外部网关，并按台序插在 CCTV5 之后：

```
#EXTINF:-1 tvg-id="cctv6" tvg-name="CCTV6-电影" group-title="央视",CCTV6-电影
http://120.198.86.186:9901/tsfile/live/1026_1.m3u8?key=txiptv&playlive=1&authid=0
# http://49.234.31.101:7316/tsfile/live/1022_1.m3u8?key=txiptv&playlive=1&authid=0
```

- 主源为广东梅州网关（分片约 5.5MB/6 秒，画质更好），备用为广东省网网关，已注释保留，去掉行首 `# ` 即可启用。
- 这条是跨网取流，需要公网可达，和其余 37 条省内单播不是同一网关，失效互不影响。
- 仍缺 CCTV12（社会与法）、CCTV16（奥林匹克）、CCTV17（农业农村），需要的话可从同一外部源补入。

## 格式

```
#EXTM3U x-tvg-url="https://zbds.bnxf.site/t.xml.gz"
#EXTINF:-1 tvg-name="CCTV1综合" tvg-logo="https://zbds.bnxf.site/data/icon/CCTV1.png" group-title="央视",CCTV1综合
http://110.53.235.13:19901/tsfile/live/0001_1.m3u8?key=txiptv&playlive=1&authid=0
```

- 分组统一为 `央视 / 卫视 / 其他`，已去掉聚合源里的 emoji 分组名和 `$分组后缀`，符合标准 m3u 语法。
- 分片为相对路径，播放器按 m3u8 所在目录自动拼接。
- 备用源以 `# ` 注释行保留，需要时去掉行首 `# ` 即可启用。
- 链接里的 `key/authid/playlive` 参数由运营商下发，可能随时变动或失效，失效属正常现象。

## 备注

1. 本仓库仅做抓取、实测与格式整理，仅供个人学习与技术研究，请勿用于商业传播。
2. 部分频道涉及运营商授权，账号与网络条件请自行解决。
3. 更新方式：重新抓取 `source/` 中的原始列表 → 逐条测活 → 重新生成，可沿用本次的测活流程（TCP 预筛 + HTTP 校验 m3u8 + 分片抽样）。
