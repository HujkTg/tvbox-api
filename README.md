[README.md](https://github.com/user-attachments/files/36303538/README.md)
# 影视仓 / TVBox 接口（自制，托管于 GitHub）

一份自用的影视仓（TVBox 系）接口配置。只聚合公开的 Apple CMS 采集源，不存储任何影片内容。

## 接口地址

```
https://raw.githubusercontent.com/你的GitHub用户名/tvbox-api/main/tvbox.json
```

把「你的GitHub用户名」换成实际用户名即可，例如用户名是 abc，地址就是
`https://raw.githubusercontent.com/abc/tvbox-api/main/tvbox.json`。

在影视仓 / TVBox 的「设置 → 配置地址」里填这条地址。

（可选）在仓库 Settings → Pages 里选 main 分支根目录发布后，也可以用
`https://abc.github.io/tvbox-api/tvbox.json`，部分网络下 github.io 不如 raw 稳定。

## 站点列表

| key | 名称 | 协议 | 地址 |
| --- | --- | --- | --- |
| jyzy | 金鹰 | HTTP / JSON | http://jyzyapi.com/api.php/provide/vod/ |
| wujin | 无尽 | HTTP / JSON | http://api.wujinapi.me/api.php/provide/vod/ |

两个都是 `type: 1`（苹果 CMS v10 直连），不需要 spider jar。

## 兼容性

- 安卓 4.4.2 老盒子：两个站点都是纯 HTTP，不依赖新版本 TLS，老系统可直接加载。
- 所有站点均支持分类浏览、搜索、详情与 m3u8 直链播放，不经过解析接口。

## 自己改源

直接编辑 `tvbox.json` 的 `sites` 数组，加一条：

```json
{
  "key": "唯一英文标识",
  "name": "显示名称",
  "type": 1,
  "api": "http://采集站域名/api.php/provide/vod/",
  "searchable": 1,
  "quickSearch": 1,
  "filterable": 1,
  "ext": ""
}
```

判断一个采集源能不能用：浏览器打开 `接口地址?ac=detail&pg=1`，返回 JSON 且 `list[0].vod_play_url` 有内容才算可用；返回 XML（RSS）的站点不适合 `type: 1`。

改完提交推送，客户端重新加载配置即生效（GitHub 的 raw 有缓存，通常 1～5 分钟）。

## 维护建议

- 采集站会失效，某个站点搜不到东西时先单独检查它的 `?ac=list`。
- 想要多仓（一个地址里挂多个仓库）：把本文件地址和别人的仓库地址写成一行一个的 `multi.txt`，影视仓填这个 txt 的地址即可。

## 说明

本项目只做接口聚合配置，不托管、不分发任何影视文件，内容均来自各公开采集站。
