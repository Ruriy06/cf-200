# Cloudflare 200 节点优选地址

- 香港 100 + 美国 100，共 200 个唯一 IP，港美不重叠。
- 全部为 Cloudflare 官方 IPv4。
- 香港 100：广州中国移动探针两轮 ping 最大 8.930ms、零丢包（2026-12-22）。
- 美国 100：沿用固定 US100 候选，本次未重测。
- 格式：`IP:443#地区`，供 edgetunnel / cfnew 的 ADD.txt 或自定义优选地址使用。
- 数据来源：`D:\a2\overnight-20261222\hk100-gz-cmcc-hkg-stable9.0-loss0-us100-20261222.txt`（2026-12-22 stable9.0-loss0）。
- `sub.luriy.top` 的 edgetunnel `ADD.txt` 已引用本仓库的 Raw 地址，客户端更新订阅即可拉取。

Raw: `https://raw.githubusercontent.com/Ruriy06/cf-200/main/addresses.txt`
