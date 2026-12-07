# StoneVast Pearl 挖矿逐日账本（开放数据集）

一个个人矿工从 **2026-10-17** 起，用一张 **RTX 4070 Laptop 8GB** 显卡挖 **Pearl（PRL）** 的真实逐日净收益记录。

**包含全部亏损日。未做任何平滑、未剔除、未补数。**

## 为什么公开

绝大多数挖矿收益表只贴最好的几天。这个数据集反过来：把 41 天里 20 天亏损的日子也留在这里。
如果你在评估"现在还能不能挖 Pearl"，你需要的是完整样本，而不是营销数字。

## 文件

| 文件 | 说明 |
|---|---|
| `stonevast-pearl-daily.csv` | 逐日净收益（元），含每 TH/s 归一化列，可直接用 Excel / pandas 打开 |
| `spi.json` | 石广挖矿收益指数 SPI 完整快照：指标、极值、关机价、41 天序列 |
| `audit-chain.json` | SHA256 追加式审计链，可验证历史记录未被篡改 |

## 字段说明

`stonevast-pearl-daily.csv`

```
date,netCny,perTHCny
2026-10-17,0.54,0.0092
```

- `date` — 自然日（UTC+8）
- `netCny` — 当日净收益，人民币元，**已扣除电费**
- `perTHCny` — 归一化指标：`netCny / 58.59 TH/s`，用于跨算力横向比较

## 硬件与成本口径

| 项目 | 值 |
|---|---|
| 显卡 | RTX 4070 Laptop 8GB（单卡） |
| 算力 | 58.59 TH/s |
| 整卡功耗 | 85 W |
| 电价 | ¥0.55 / 度 |
| 每日电费 | ≈ ¥1.12 |
| 算法 | pearlhash（SRBMiner-MULTI） |
| 记录起始 | 2026-10-17 |

日净收益 = 当日挖矿产出（按当日币价折算人民币） − 当日电费。

## 主要结论（截至 2026-12-08）

- 连续 41 天，累计净收益 **¥39.27**
- 盈利 21 天 / 亏损 20 天，胜率 **51.2%**
- 每 TH/s 日净收益：当日 **¥0.0816**，7 日均值 **¥0.0606**
- 关机价（净收益归零的币价）：**$0.2776**，当时币价 $1.46，安全边际 **+425.9%**
- 最佳单日 ¥6.85（2026-11-26），最差单日 −¥1.12（2026-11-29 ~ 12-02 连续四日）

## 审计链校验方法

`audit-chain.json` 中每条记录的哈希由下式生成：

```
hash = SHA256(prevHash + "|" + date + "|" + netCny)
```

`netCny` 保留两位小数，`prevHash` 首条为 64 个 `0`，其后为前一条的 `hash`。
你可以用任意语言重算，与文件中的 `hash` 逐条比对。改任何一个历史数字，该日之后的链全部断裂。

```python
import hashlib, json
c = json.load(open('audit-chain.json'))
prev = c['genesis']
for l in c['links']:
    p = f"{prev}|{l['date']}|{l['netCny']:.2f}"
    assert hashlib.sha256(p.encode()).hexdigest() == l['hash'], l['date']
    prev = l['hash']
print('chain verified:', len(c['links']), 'entries')
```

## 引用

- 在线页面：https://www.stonevast.com/spi.html
- 机器可读：https://www.stonevast.com/spi.json
- CSV：https://www.stonevast.com/spi.csv
- 站点快照：https://www.stonevast.com/api.json

引用时请注明来源 `stonevast.com` 与数据截止日期。

## 免责

真实到账数据，非理论估算。挖矿收益随币价、全网难度与电价波动，历史不代表未来。本数据集不构成投资建议。

## License

数据采用 CC BY 4.0，可自由引用与再分析，请注明来源。
