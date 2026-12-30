# clash-rules

clash 规则文件。

## Custom_Clash_Full.ini

基于 Aethersailor Custom_OpenClash_Rules 的 Full 订阅转换模板，**MiSub 兼容版**，供 MiSub 的「自定义远程规则 URL」直接引用：

```
https://raw.githubusercontent.com/suziliyuan/clash-rules/main/Custom_Clash_Full.ini
```

### 相对上游原版的改写（MiSub 兼容）

MiSub 的 INI 解析器处理不了上游原版的以下写法，直接引用会生成错误配置（如 Clash Verge 报 `proxy [1800] not found`），所以本文件做了等价改写，规则内容不变：

- 远程规则行去掉 `clash-domain:` / `clash-classic:` 前缀，只保留规则文件 URL 本身；
- 远程规则行去掉行尾的更新间隔参数（如 `,1800`、`,28800`）；
- 地区等筛选分组的正则去掉 `(?i)` 内联标志（MiSub 用 JS 正则并自带 `i` 标志），并多包一层括号以适配 MiSub 解析器剥掉最外层括号的行为；
- 「送中节点」分组的筛选关键词写成 `(送中机)`，否则 MiSub 会把裸关键词当成节点名。

### 自定义分组

- 新增手动选择分组「送中节点」，筛选节点名中包含「送中机」的节点；
- 「送中节点」是 📹 YouTube 分组的第一个选择。

注意：如果订阅里没有名字带「送中机」的节点，MiSub 生成配置时会自动修剪掉这个空分组，YouTube 分组会顺延到下一个选择。
