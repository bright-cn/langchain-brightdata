# 爬虫搜索评估

此评估衡量 `BrightDataSearchScrapers` 为简短查询找到正确爬虫工具的能力。它仅对排名评分（`langchain_brightdata/_scraper_search.py`），并使用固定版本的目录副本。它离线运行，不使用模型或 API 密钥，而且每次运行都会给出相同答案。

## 评估内容

126 个查询，每个查询都标注了用户可接受为答案的抓取工具。

- `in_top_5`：可接受的爬虫工具位于返回的前 5 项中。
- `first_place`：可接受的抓取工具是返回的第一项。
- `absent_site_flagged`：查询指定了目录中没有的网站，工具会通过在 `unmatched_words` 中列出该网站的词来说明这一点。

前两项基于目录中存在相应网站的 86 个查询统计。第三项基于其余 40 个查询统计。

阈值位于 `cases.json` 中，由维护者设置。

## 标准答案的制作方式

- 查询是在未查看目录的情况下编写的。它们分为五种风格：网站和数据类型、仅网站、仅类别、随意表述，以及冷门或不存在的网站。
- 一名标注员为每个查询标出了可接受的爬虫工具。另一名独立标注员检查了其中 32 个，并在 32 个中全部达成一致。
- 用例分为两部分。`tuning` 部分用于改进排名。`hidden` 部分对所有调整排名的人员保密，并在代码冻结后运行了一次。
- `catalogue_snapshot.json` 是 2026-12-02 的目录（1,304 个抓取工具）。其 sha256 记录在 `cases.json` 中，评分程序会拒绝与其不匹配的文件。

## 运行方式

```sh
python -m evals.scraper_search.grade
```

它会输出三个分数、各风格的分数以及每个未命中项。当任一分数低于其阈值时，退出代码为 1。

```sh
python -m evals.scraper_search.grade --split hidden
python -m evals.scraper_search.grade --ranker baseline
```

`--ranker` 还接受 `oracle` 和 `shuffle`。它们用于检查评分程序本身：来自标准答案的预期结果必须达到 100%，而随机重排会返回随机爬虫工具，其分数必须接近 0。`baseline` 是最初的排名方法，即统计匹配词数量。

相同检查也会在单元测试（`tests/unit_tests/test_eval_scraper_search.py`）中运行，因此每个拉取请求都会运行此评估。
