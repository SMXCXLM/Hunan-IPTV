# 中国 · 湖南联通 IPTV 直播源

湖南联通 IPTV 单播（HLS）频道表，2026-12-16 全量实测可播。

## 订阅地址

| 用途 | 地址 |
|---|---|
| 原始文件（推荐） | `https://raw.githubusercontent.com/SMXCXLM/Hunan-IPTV/main/playlist.m3u` |
| jsDelivr 加速 | `https://cdn.jsdelivr.net/gh/SMXCXLM/Hunan-IPTV@main/playlist.m3u` |
| GitHub Pages | `https://smxcxlm.github.io/Hunan-IPTV/playlist.m3u` |

PotPlayer / TVBox / 电视家 / mpv 等直接填上面的地址即可，也可以下载 `playlist.m3u` 本地导入。

## 频道

共 37 个台，已按 `央视 / 卫视 / 湖南` 分组。

| 分组 | 数量 | 频道 |
|---|---|---|
| 央视 | 13 | CCTV1综合、CCTV2财经、CCTV3综艺、CCTV4国际、CCTV5体育、CCTV7军农、CCTV8电视剧、CCTV9纪录、CCTV10科教、CCTV11戏曲、CCTV13新闻、CCTV14少儿、CCTV15音乐 |
| 卫视 | 23 | 湖南卫视、浙江卫视、江苏卫视、北京卫视、深圳卫视、山东卫视、安徽卫视、湖北卫视、河南卫视、河北卫视、山西卫视、陕西卫视、四川卫视、重庆卫视、云南卫视、贵州卫视、广西卫视、江西卫视、辽宁卫视、吉林卫视、黑龙江卫视、甘肃卫视、天津卫视 |
| 湖南 | 1 | 湖南公共 |

源里没有 CCTV6（电影）、CCTV12（社会与法）、CCTV16（奥林匹克）、CCTV17（农业农村）。

## 格式说明

```
#EXTM3U
#EXTINF:-1 tvg-id="cctv1" tvg-name="CCTV1-综合" group-title="央视",CCTV1-综合
http://119.39.9.8:9901/tsfile/live/0001_1.m3u8?key=txiptv&playlive=0&authid=0
```

- 每条是标准 HLS 主节目单，接口返回滚动更新的 `#EXTINF` 分片列表，分片为相对路径，播放器会自动拼接。
- 分片体积约 2MB / 6 秒，码率 2.7Mbps 左右，`0x47` TS 同步头正常。
- `source/` 目录是本频道表的原始表格（频道名,播放地址），方便二次处理。

## 备注

1. 服务器 `119.39.9.8:9901` 同时是湖南联通 IPTV 的运营后台（需账号登录），取流路径 `tsfile/live/` 对外开放。
2. 实测从公网云主机可直接拉流，未遇到 IP 白名单限制；但运营商侧可能随时改授权参数 `key/authid` 或更换 IP，失效属正常，需要重新抓取。
3. 仅供个人学习与技术研究，请勿用于商业传播，账号与网络条件请自行解决。
