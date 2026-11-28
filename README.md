# 分散站点的 DNSSEC 迁移与缓存窗口

DNSSEC 演练资料是简化的合成 DS、DNSKEY、NS 与解析视图。签名观测为上游验证设施的结果，站点与地址均为示例。

使用 Node.js 22.23.4。运行 `npm test` 检查资料，运行 `npm run data` 查看数据源及记录数。
`npm run data -- zones` 只输出这个来源的记录。

## 输入资料

每个来源使用 UTF-8 NDJSON，每行一个对象。id 为源内的记录或业务标识，是否可重复由来源定义决定。多来源记录按各自时间字段解释。

- `data/zones.ndjson`。可用字段为 `id name old new`。old、new 为旧和新的权威设施标识。name 为实验域名。
- `data/parents.ndjson`。可用字段为 `id at zone ns ds ttl`。父区的 NS、DS 合在同一份发布观测内，ttl 秒。
- `data/children.ndjson`。可用字段为 `id at zone server key digest validUntil rrAddress checked`。digest 代表 DNSKEY 与 DS 的合成摘要对应值。checked 为验证设施的签名结果。
- `data/views.ndjson`。可用字段为 `id at resolver zone parent reachable cacheUntil`。reachable 为本地实际可达的权威，parent 指该解析视图观察到的父区记录，cacheUntil 为站点本地记录到期时刻。
- `data/changes.ndjson`。可用字段为 `id at kind zone key`。kind 为 retire-request、key-withdrawn、authority-offline 或 restore-request。key 对应签名密钥标识。

`src/data.mjs` 提供按来源读取原始对象的入口，`data/format.json` 保存导出字段和引用的对应关系。
