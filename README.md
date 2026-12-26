# surge-hagezi

把 [HaGeZi DNS Blocklists](https://github.com/hagezi/dns-blocklists) 的 Pro mini 清單轉成 Surge `DOMAIN-SET` 格式，每 12 小時自動更新。

Surge `[Rule]`（放在 DIRECT 白名單之後）：

```
DOMAIN-SET,https://raw.githubusercontent.com/zniqowpe/surge-hagezi/main/pro.mini.surge.txt,REJECT
```
