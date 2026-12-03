# AGENTS.md

供参与 langchain-brightdata 工作的编码智能体和人员遵循的规则：langchain-brightdata 是 Bright Data 网页数据 API 的 LangChain 工具，由此仓库发布到 PyPI。这里的一些文件用于发布流程，因此在修改前请先阅读硬性规则。发布步骤见 `RELEASING.md`。

## 命令

请在虚拟环境中从仓库根目录运行（CI 测试 Python 3.9 和 3.13）：

```sh
pip install -e ".[dev]"
python -m pytest -q
ruff check .
python scripts/release_guard.py --pr
```

PR 准备就绪前，所有命令都必须通过；CI 会运行相同的命令。ruff 在两个位置固定了版本，即 `pyproject.toml` 中的 dev extra 和 `.github/workflows/ci.yml`：请保持两者同步。打包版本也以相同方式在 `ci.yml` 和 `publish.yml` 之间共享。

PR 准备就绪前，还要按照 `main` 对整个差异运行安全审查。在 Claude Code 中使用 `/security-review`；其他智能体运行各自的等效检查。修复每项发现，或在 PR 描述中说明它为何不是问题。在 GitHub 上，`security.yml` 会在每个 PR 中运行扫描器，无需 API 密钥。

## 硬性规则

- 绝不要重命名仓库或 `.github/workflows/publish.yml`。PyPI 只信任从此仓库中的该文件上传的内容。
- 将 PyPI 上传步骤直接保留在 `publish.yml` 中。绝不要将其移入可复用工作流或复合操作。
- 绝不要向上传步骤添加 `skip-existing`。防护检查会在 `publish.yml` 中提及它的任何情况下失败，包括注释，因此绝不要在该文件中的任何位置写出这个名称。
- 绝不要更改 `pyproject.toml` 中的 `[project].name`。仅在维护者要求时更改 `[project].version`。
- 绝不要在工作流中重写版本。发布版本以提交到 `pyproject.toml` 中的版本为准。
- 测试必须保持离线。pytest-socket 会阻止网络，而 `tests/conftest.py` 会强制使用虚假 API 密钥。绝不要在测试中使用真实密钥。
- `tests/fixtures/` 保存经过清理的真实 API 回复录制内容。绝不要提交真实 API 密钥、区域名称或客户数据。只有维护者才能重新录制它们。
- `tests/unit_tests/snapshots/tool_contract.json` 记录 LLM 从每个工具中看到的内容。仅在有意为之时更改它（`UPDATE_TOOL_CONTRACT=1`，参见 `tests/unit_tests/test_tool_contract.py`），并让他人审核差异。
- 绝不要推送 `v*` 标签，也绝不要批准 `pypi` 环境。发布由维护者负责。
- 未经维护者审核，绝不要编辑 `publish.yml`、`ci.yml`、`security.yml`、`evals.yml`、`evals/web_fetch/grade.py`、`evals/web_fetch/judge/judge.mjs`、`evals/web_fetch/cases.json` 中的 `threshold` 和 `known_fails` 列表、`evals/search/grade.py`、`evals/search/judge/judge.mjs`、`evals/search/judge/precheck.mjs`、`evals/search/cases.json` 中的 `threshold` 和 `known_fails` 列表、`evals/scraper_search/cases.json` 中的阈值、`scripts/release_guard.py`、`RELEASING.md` 或 `AGENTS.md`。
- 每个新 GitHub Action 都要像现有步骤一样，通过完整的提交 SHA 固定版本并附上版本注释：`uses: owner/action@<full sha> # vX.Y.Z`。

## 各部分所在位置

- `langchain_brightdata/`：软件包。`brightdata_search.py`（BrightDataSERP）、`brightdata_web_fetch.py`（BrightDataWebFetch）、`brightdata_scraper.py`（BrightDataWebScraperAPI 及其数据集 ID）、`_utilities.py`（API 封装）。
- `langchain_brightdata/brightdata_search_scrapers.py`：BrightDataSearchScrapers。它读取 docs.brightdata.com 上的公开爬虫工具目录，并且不发送 API 密钥。`_scraper_search.py` 保存其排名逻辑，这是一个不使用网络的纯函数。
- `tests/conftest.py`：每项测试都会获得的虚假密钥。
- `tests/unit_tests/`：离线、重放、LangChain 标准、工具契约和发布防护测试。
- `tests/fixtures/`：重放测试提供的录制回复。
- `scripts/release_guard.py`：发布检查，包括每个 PR 上的 `--pr` 和 `publish.yml` 中的 `--tag`。
- `.github/workflows/ci.yml`：代码检查、测试、防护和必需检查 `ci-ok`。
- `.github/workflows/publish.yml`：唯一会上传到 PyPI 的工作流。
- `evals/web_fetch/`：BrightDataWebFetch 的实时评估。`cases.json` 列出页面、无效输入和已知失败项。`run.py` 使用真实 API 调用工具（`python -m evals.web_fetch.run`，需要 `BRIGHTDATA_TEST_API_KEY`，会产生付费调用）。`grade.py` 根据 Bright Data 的回复判断工具是否完成任务，并保存发布必须达到的标准；`tests/unit_tests/test_eval_web_fetch.py` 会对它进行离线测试。`capture_reference.mjs` 在真实浏览器中打开每个页面，而 `judge/judge.mjs` 是内容评判器（Claude，通过 `claude` CLI），会读取工具返回的每个页面；`node evals/web_fetch/judge/test_validate.mjs` 会离线测试其自身检查。
- `evals/search/`：BrightDataSERP 的实时评估。`cases.json` 列出搜索、必须拒绝的输入和已知失败项。`run.py` 使用真实 API 调用工具（`python -m evals.search.run`，需要 `BRIGHT_DATA_API_KEY`），`grade.py` 保存规则，`judge/` 保存代码检查（`precheck.mjs`）和三个 Claude 评判器，每个评判器各回答一个问题（`judge.mjs`）。在观察模式下：它会报告结果，但目前不会阻止发布。
- `evals/scraper_search/`：BrightDataSearchScrapers 排名的离线评估。`cases.json` 保存 126 个已标注查询和阈值，`catalogue_snapshot.json` 是固定版本的目录，`grade.py` 对排名评分（`python -m evals.scraper_search.grade`，无需密钥，不使用网络）。`tests/unit_tests/test_eval_scraper_search.py` 会在每个 PR 上运行它。
- `.github/workflows/evals.yml`：每周、按需以及每次发布前运行评估（由 `publish.yml` 调用）。不会在拉取请求上运行。
- `.github/workflows/security.yml`：扫描密钥泄露（gitleaks）、存在漏洞的依赖项（pip-audit）、高风险代码（bandit）、工作流错误（zizmor）和 CodeQL 发现；`security-ok` 是其唯一结果。
- `.github/dependabot.yml`：每周更新固定版本的操作。
