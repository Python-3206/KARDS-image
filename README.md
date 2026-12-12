# KARDS-image

KARDS 卡牌原图镜像，按**卡牌花费 (cost)** 拆分为多个小压缩包，按需下载、省流量。

## 文件列表

| 文件 | 张数 | 大小 |
|---|---|---|
| `cards.json` | 1745 张卡牌数据（含 CallToArms「战火号召」新卡） | 0.7 MB |
| `0k.zip` | 43 | 16.0 MB |
| `1k-1.zip` / `1k-2.zip` | 151 + 151 | ~60 MB ×2 |
| `2k-1.zip` / `2k-2.zip` / `2k-3.zip` | 124 / 123 / 123 | ~50 MB ×3 |
| `3k-1.zip` / `3k-2.zip` | 181 + 181 | ~71 MB ×2 |
| `4k-1.zip` / `4k-2.zip` | 145 + 145 | ~57 MB ×2 |
| `5k.zip` | 159 | 62.3 MB |
| `6k.zip` | 103 | 40.2 MB |
| `7k.zip` | 48 | 18.7 MB |
| `maxk.zip`（花费 ≥ 8） | 68 | 26.5 MB |

## 压缩包结构

```
<阵营>/<中文卡名>_<英文id>.png
```

- 阵营目录：中立 / 德国 / 意大利 / 日本 / 法国 / 波兰 / 澳新军团 / 美国 / 芬兰 / 苏联 / 英国
- 文件名后缀即卡牌 `id`，与 `cards.json` 一一对应
- 单个花费档超过 ~72MB 时拆分为 `-1` `-2` … 多个分片，内容连续无重叠

## 获取（LFS）

zip 均通过 Git LFS 存储：

```bash
git clone git@github.com:Python-3206/KARDS-image.git
# 全部拉取
cd KARDS-image && git lfs pull
# 只拉某几档花费
git lfs pull --include="1k-*.zip"
```

## 提交历史

- `0a4297a` 更新至 1745 张（旧 1646 + CallToArms 95 新卡 + 4 衍生牌；5 张旧卡改费用）
- `cd7d0ca` 初始备份（1646 张）