# Muse 用量挂件（Scriptable）

Muse 用量小组件，跑在 iOS Scriptable 上。Fork 自 [Lu6618/muse-usage-widget](https://github.com/Lu6618/muse-usage-widget)，数据已换成我自己的。

## 原理

Scriptable 不直连 Muse，也登不进 Muse 账号，只能读 GitHub raw JSON：

```
本机 Muse 定时跑 subscription-status
  -> scripts/update_muse_usage.py 生成 data/muse_usage.json
  -> 推送到本仓库
  -> Scriptable 读 raw.githubusercontent.com/.../data/muse_usage.json
  -> 桌面小组件
```

JSON 里只有套餐、已用百分比、重置时间、额外 tokens 余量，没有账号、没有密钥，可以放心放公开 raw。

## 文件

- `scriptable-widget.js` — 挂件脚本，粘贴进 Scriptable 就能用（v3，暖米白卡，小尺寸优化过）
- `scripts/update_muse_usage.py` — 本机 updater，解析 `subscription-status status`
- `data/muse_usage.json` — 当前实测数据（见下）

## 当前实测

- 套餐：Free（无订阅）
- 本周已用：**0%**
- 重置：**12-09 23:33**
- 额外 tokens：已用 0%，还剩 1B tokens left

## 手机上安装

1. App Store 装 Scriptable
2. 新建脚本，粘贴 `scriptable-widget.js` 全文，命名 `Muse 用量`
3. `DATA_URL` 已指向本仓库，无需再改：
   `https://raw.githubusercontent.com/daihy8759/muse-usage-widget/main/data/muse_usage.json`
4. 长按桌面 → + → Scriptable → 选这个脚本，小号最好看，中号（v4 已修好显示不全）/大号也支持
5. 点挂件会在 Scriptable 里重新跑一次脚本（手动刷新）

## 自动更新

- 挂件自己每 15 分钟请 iOS 刷新一次，具体时间 iOS 说了算，不是实时的
- 数据端有定时任务每 30 分钟跑一次 updater 并 push：
- 数据无变化（套餐、已用百分比、重置时间、额外 tokens 都一样）时 updater 不重写文件、不推送，不会产生空提交。
  `python3 scripts/update_muse_usage.py --out data/muse_usage.json`
- 离线时挂件显示上次缓存的数据，并标“缓存”

## JSON 格式

```
{
  "updated_at": "2026-12-02T23:42:42+08:00",
  "source": "subscription-status",
  "plan": "Free",
  "percent_used": 0,
  "resets_at": "2026-12-09T23:33:00+08:00",
  "resets_at_text": "12-09 23:33",
  "additional_tokens": {
    "percent_used": 0,
    "left_label": "1B tokens left"
  }
}
```
