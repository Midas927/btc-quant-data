# btc-quant-data

BTC 量化策略研究网站的数据文件，每日自动更新。

- `site_data.json`：回测逐日净值（BTC 五袖子 + 买入持有，2021-01-01–2026-10-17）、前向模拟盘逐日权益（2026-10-19 起，每日更新）、SOL 迁移逐日净值、多币种迁移逐日净值（陆续加入）、策略汇总表。
- 逐日值 = UTC 当日 20:00 的 4h 根收盘后净值/权益；缺口保留为缺失日期，不填充。
- 数据由 `~/workspace/btc-quant/code/export_site_data.py` 生成，每日 20:45（Asia/Shanghai）左右随前向滚动自动推送。
- 网站加载时直接取本文件：`https://raw.githubusercontent.com/Midas927/btc-quant-data/main/site_data.json`
