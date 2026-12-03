# 发布 langchain-brightdata

在 `main` 上的提交中推送 `v*` 标签会运行 `.github/workflows/publish.yml`：测试（`.github/workflows/ci.yml`）、发布防护（`scripts/release_guard.py --tag`）和构建。只有这三项全部通过后，上传任务才会开始，并等待维护者批准 `pypi` 环境。PyPI 通过可信发布接收上传，因此任何位置都不会存储令牌。发布运行一次只执行一个，排在某个运行后等待的所有运行都会保留，不会取消（`queue: max`）。

## 一次性设置

在 GitHub 上，通过仓库设置（Settings、Environments）创建 `pypi` 环境，并配置：

- “Required reviewers”：维护者。
- “Prevent self-review”：关闭。否则，推送标签的唯一维护者无法批准自己的发布。
- “Allow administrators to bypass configured protection rules”：关闭。
- “Deployment branches”：“Selected branches and tags”，然后选择“Add deployment branch or tag rule”，将 Ref type 设为 Tag，并将模式设为 `v*`。

如果没有此设置，GitHub 会在首次使用时创建不受保护的环境。防护程序会在每次发布时读取该环境，并在环境缺失、没有必需审核者、允许管理员绕过或允许任意分支或标签部署时拒绝发布。它无法替你配置这些设置，也不会检查审核者身份、自我审核或 `v*` 规则。

在 GitHub 上添加两个仓库密钥（Settings、Secrets and variables、Actions）：`BRIGHTDATA_TEST_API_KEY`，即测试账户的 Bright Data API 密钥；以及用于内容评判器的 `ANTHROPIC_API_KEY`。评估会在每次发布前和每周一次使用前者读取页面，并使用后者评判页面。缺少任一密钥时，评估任务都会显示“not checked”，并停止发布。

在 PyPI 上，以项目 Owner 身份（“Your projects”、“Manage”、“Publishing”）：为 `luminati-io/langchain-brightdata` 添加可信发布者，工作流设为 `publish.yml`，环境设为 `pypi`，然后移除环境为 Any 的发布者。Any 发布者会允许来自某个分支、且修改了 `publish.yml` 的标签绕过批准步骤直接上传。在 rc1 之前执行此操作也是安全的，因为发布任务已使用 `pypi` 环境。

## 可选：先让指定测试人员试用某个分支

这里的任何操作都不会发布到 PyPI。可选择：

- 从该分支构建 wheel，并私下发送 `.whl` 文件：`pip install build==1.6.1`，然后运行 `python -m build`（wheel 会生成在 `dist/` 中）；或者
- 让测试人员安装该分支：`pip install "git+https://github.com/luminati-io/langchain-brightdata@<branch>"`。仓库是公开的，因此任何人都能看到该分支。

## 发布步骤

每个版本都先以候选发布版（rc）形式发布。只有明确要求时，pip 才会安装 rc，因此用户仍会获得上一个正式版。

1. 打开一个 PR，将 `pyproject.toml` 中的 `[project].version` 设置为 `X.Y.Zrc1`。当 `ci-ok` 变绿后合并。
2. 找到该 PR 在 `main` 上生成的提交（`git log` 会显示其 SHA），然后为其添加标签并推送该标签：
   ```sh
   git fetch origin
   git log -1 origin/main
   git tag vX.Y.Zrc1 <sha>
   git push origin vX.Y.Zrc1
   ```
3. 在 Actions 选项卡中，打开“Publish to PyPI”运行。当测试、防护、构建和评估全部通过后，批准 `pypi` 环境（Review deployments）。
4. 在干净的虚拟环境中安装并检查 rc：
   ```sh
   pip install langchain-brightdata==X.Y.Zrc1
   python -c "from importlib.metadata import version; from langchain_brightdata import BrightDataSERP, BrightDataWebFetch, BrightDataWebScraperAPI; print(version('langchain-brightdata'))"
   ```
   `pip install --pre langchain-brightdata` 也可以使用，但它会获取最新的预发布版本，而该版本可能不是当前这个。如果 pip 尚未看到新版本，请等待一分钟。如果更改涉及某个工具，请使用你自己的密钥进行一次真实调用。
5. 如果 rc 没问题，请打开一个 PR，将版本设置为 `X.Y.Z`，合并该 PR，在该提交上标记 `vX.Y.Z`，批准发布，然后再次使用 `pip install langchain-brightdata==X.Y.Z` 检查。如果 rc 有问题，请在 PR 中修复，并以相同方式发布 `X.Y.Zrc2`。

防护程序会拒绝：

- 当 PyPI 上没有未被撤回的 `X.Y.ZrcN` 时发布正式版 `X.Y.Z`，
- 在 `X.Y.Z` 已发布到 PyPI 后发布 `X.Y.Z` 的 rc，
- 与已提交的 `[project].version` 不匹配的标签，
- 已存在于 PyPI 上的版本，无论是否被撤回，
- 不在 `main` 上的已标记提交，
- 不是由该标签启动的 `publish.yml` 运行，
- 缺失或未受保护的 `pypi` 环境。

## 防护消息的含义

守护程序会为每个失败项输出一行信息，大多数消息都会说明该如何处理。下表涵盖了需要进一步说明的情况。对 `pyproject.toml` 和工作流文件的检查也会在每个拉取请求中运行（`--pr`，即 `ci.yml` 的 `guard` 作业）。花括号中的文本会在运行时填充。

| 消息 | 处理方式 |
|---|---|
| `pyproject.toml not found; run the guard on the repository root` | 恢复 `pyproject.toml`。 |
| `.github/workflows/publish.yml not found; the release workflow must have exactly that name` | 以该名称恢复文件。PyPI 只信任该文件。 |
| `publish.yml has no step that uses pypa/gh-action-pypi-publish@<ref>; upload to PyPI from a step in publish.yml` | 将上传步骤放回 `publish.yml`，并通过提交 SHA 固定版本。 |
| `publish.yml mentions skip-existing (line {number}); remove it, a duplicate upload must fail` | 删除该行，即使它只是注释。 |
| `{path} mentions gh-action-pypi-publish; only publish.yml may upload to PyPI` | 从该文件中移除相关提及。`.github/dependabot.yml` 除外。 |
| `tag {tag} does not match pyproject {version}; set [project].version to {tag_version} or tag v{version}` | 为已提交的版本添加标签。 |
| `{version} is already on PyPI; bump [project].version and tag the new version` | 通过 PR 提升版本；PyPI 绝不会两次接收同一版本。 |
| `{X.Y.Z} is already on PyPI, so pip never installs an rc of it by default; set [project].version to the next version's rc (for example {X}.{Y}.{Z+1}rc1) and tag that` | 发布下一个版本的 rc。 |
| `{version} has no release candidate on PyPI; set [project].version to {X.Y.ZrcN}, tag v{X.Y.ZrcN}, test it with pip install --pre, then release {version}` | 先发布消息中指定的 rc（步骤 1 到 4）；已存在于 PyPI 上的 rc 会被跳过，无论是否被撤回。 |
| `workflow ref {ref} is not {expected}; release only from publish.yml, started by pushing tag {tag}` | 只能通过向此仓库推送标签来发布。 |
| `origin/main is not available; check out with fetch-depth: 0 so the guard can see main` | 恢复防护任务检出步骤中的 `fetch-depth: 0`。 |
| `HEAD is not on main; tag a commit that is already on main` | 先合并，然后为 `main` 上的提交添加标签。 |
| `could not check whether HEAD is on main (git exit {code}: {output}); check that the checkout is a full git clone` | 检查防护任务的检出步骤，然后重新运行所有任务。 |
| `the pypi environment is missing or unprotected (not found); in repository settings create it with a required reviewer, admins unable to bypass, and deployments limited to v* tags` | 按照一次性设置中的说明创建它。如果它已存在，请检查防护任务是否仍有 `actions: read` 和 `GITHUB_TOKEN`。 |
| `the pypi environment is missing or unprotected ({gaps}); in repository settings create it with a required reviewer, admins unable to bypass, and deployments limited to v* tags` | 使用一次性设置中的配置修复它列出的每项缺口。 |
| `could not read the pypi environment from GitHub (HTTP {status}); try again later` | 遇到 401 或 403 时，检查防护任务是否有 `actions: read`。否则稍后重新运行所有任务。 |

网络或 JSON 错误：稍后重新运行所有任务。

## 回滚

- 绝不要删除或重复使用某个版本：PyPI 会永远拒绝它曾见过的文件名。绝不要移动或删除已发布的标签。
- 首选方法：通过 PR 在 `main` 上还原有问题的更改，然后按上述方式通过 rc 发布 `X.Y.(Z+1)`。
- 仅在有问题的版本会导致安装失败时撤回它。`pip install langchain-brightdata` 会跳过被撤回的版本，但 `==X.Y.Z` 等精确版本固定仍可安装它。只有 PyPI 项目 Owner 才能撤回版本。
- 被撤回的版本仍算作已存在于 PyPI 上，而被撤回的 rc 不再算作其正式版对应的 rc。

## 发布运行失败时

| 任务 | 失败内容 | 处理方式 |
|---|---|---|
| tests | 已标记提交上来自 `ci.yml` 的代码检查、测试或 `--pr` 防护 | 偶发故障只需选择“Re-run all jobs”。否则请通过 PR 修复，然后发布下一个未使用的版本。 |
| guard | 发布检查 | 阅读消息，并参见上表。 |
| evals | `evals.yml` 中的实时评估。其摘要会说明具体情况：“fail”表示工具执行了 Bright Data 回复不允许的操作，或某个用例低于标准（该用例的大多数运行未通过，且它不在 `evals/web_fetch/cases.json` 的已知失败列表中）；“not checked”表示缺少密钥、Bright Data 提供的页面过少，或内容评判器未能对某个用例作出结论 | 如果“fail”是工具的问题：通过 PR 修复，然后发布下一个未使用的版本。如果“fail”是用例低于标准：阅读摘要；如果 Bright Data 或页面只是短时异常，请选择“Re-run all jobs”；仅当失败会持续存在时，才通过 PR 将该用例添加到已知失败列表。“not checked”：检查密钥，然后选择“Re-run all jobs”。 |
| build | `dist/` 中没有恰好包含该标签对应的 wheel 和 sdist，或 wheel 无法安装和导入 | 通过 PR 修复，然后发布下一个未使用的版本。 |
| publish | 批准被拒绝，或上传失败：通常是可信发布（OIDC）或 `pypi` 环境的问题 | 检查一次性设置中的 PyPI 可信发布者，然后重新运行所有任务。 |

下一个未使用的版本是尚无标签的版本（下一个 rc，或者当 `vX.Y.Z` 已有标签时使用 `X.Y.(Z+1)rc1`），因此绝不要移动旧标签。重新运行时，始终使用“Re-run all jobs”；这样做是安全的，因为重复上传会失败而不是被跳过。绝不要使用“Re-run failed jobs”，因为它会复用之前的防护结果和构建产物（保留 7 天），导致防护程序不再运行 PyPI 检查。
