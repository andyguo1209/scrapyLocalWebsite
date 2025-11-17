# scrapyLocalWebsite

## 项目简介
- 基于 Scrapy 的多站点采集项目，覆盖香港政府新闻公报、资讯网站、百科知识等内容，并统一写入 MongoDB，辅助下游内容分析。
- 通过 `scrapyLocalWebsite/spiders` 下的通用模版与专题爬虫快速扩展新站点，内建代理、节流、去重、错误重试以及文本抽取工具，适合持续运行。

## Git 仓库
- 代码托管地址：`git@github.com:andyguo1209/scrapyLocalWebsite.git`
- 如果本地尚未初始化，可执行：
  ```bash
  git init
  git remote add origin git@github.com:andyguo1209/scrapyLocalWebsite.git
  git fetch origin
  ```

## 目录速览
- `main.py`：本地调试入口，使用 Scrapy `cmdline.execute` 运行指定爬虫。
- `scrapy.cfg`：Scrapyd/命令行默认配置，指定 settings 模块。
- `scrapyLocalWebsite/items.py`：定义新闻、外链监控与百科等 Item 数据结构。
- `scrapyLocalWebsite/pipelines.py`：MongoDB 入库、全站外链监控、百度百科重试等管道。
- `scrapyLocalWebsite/middlewares.py`：住宅代理/数据中心代理/Charles 代理等下载中间件。
- `scrapyLocalWebsite/utils.py`：公共工具（操作系统路径、文本过滤、语言检测、MD5、LLM 抽取等）。
- `scrapyLocalWebsite/spiders/`：通用爬虫模板、政府新闻（繁/简/英）、二级站点、百科爬虫等实现。

## 环境准备
1. **基础依赖**
   ```bash
   python -m venv .venv && source .venv/bin/activate
   pip install -U pip
   pip install scrapy fake-useragent trafilatura langdetect beautifulsoup4 lxml requests \
               pymongo redis pybloom_live esdk-obs-python itemadapter
   ```
   - 若需要使用 `pressReleases` 系列，请确认能够访问 `redis` 实例（`10.1.71.158:6379`，密码在源码中）。
   - `esdk-obs-python` 提供 `ObsClient`，供布隆过滤器备份到华为云 OBS。
2. **外部服务**
   - MongoDB：默认写入 `ods.news_article` 与 `ods.news_article_add`，连接串位于 `scrapyLocalWebsite/settings.py`。
   - Redis：`新聞公報*` 爬虫以 Redis Set 去重，避免重复抓取。
   - 共享磁盘/OBS：通用模板使用 `Utils.get_share_path()` 或 `_template_general_text` 中的 `get_share_path()` 保存 Bloom 文件并同步到 OBS。需要在运行环境设置 `OBS` 的 `AK/SK`（示例在 `_template_general_text.py`）。

## 配置说明
- `scrapyLocalWebsite/settings.py`
  - `MONGO_URI`/`MONGO_DATABASE`/`MONGO_COLLECTION_*`：控制新闻正文、增量表与百科表。
  - `ITEM_PIPELINES`：默认开启 `MongoDBPipeline`，如要启用外链监控、百科入库，请添加 `AllWebsiteCrawlPipeline` 或 `BaibuBaikePipeline`。
  - `DOWNLOADER_MIDDLEWARES`：默认启用住宅代理，如需改成数据中心代理或本机调试，可在对应爬虫 `custom_settings` 中覆盖。
  - 自动节流（`AUTOTHROTTLE_*`）、`DEPTH_LIMIT`、`DOWNLOAD_TIMEOUT`、`HTTPERROR_ALLOWED_CODES` 已配置为线上参数，请根据目标站点灵活调整。
  - `ENV` 字段用来区分 `dev/product`，若爬虫需要区分环境，可通过 `crawler.settings.get('ENV')` 读取。
- `main.py`
  - 通过修改 `cmdline.execute('scrapy crawl <spider_name>'.split())` 来快速调试单个爬虫，文件底部罗列了常用命令。
- `scrapy.cfg`
  - Scrapyd 部署或命令行默认读取 `scrapyLocalWebsite.settings`，如需多环境部署可新增 `[deploy:*]` 配置。

## 运行方式
1. 激活虚拟环境并确保 Mongo/Redis/OBS 网络连通。
2. 使用 Scrapy 命令：
   ```bash
   scrapy list              # 查看可用爬虫
   scrapy crawl 新聞公報SC   # 运行指定爬虫
   scrapy crawl crawl_all   # 运行全站外链发现爬虫
   ```
3. 或在 `main.py` 中取消/新增一行 `cmdline.execute`，直接 `python main.py` 调试。
4. 运行时 Scrapy 会自动输出日志到控制台，如需文件日志可在 `settings.py` 中打开 `LOG_FILE`。

## 功能清单
| 功能 | 说明 | 关键文件 |
| --- | --- | --- |
| 通用站点采集模版 | `_template_general_text.py` & `_template_general_text_v1.py` 封装了请求调度、HTML 清洗、`trafilatura` 正文抽取、日期对齐、代理切换与 Bloom 去重逻辑，可继承后仅填入 `name/allowed_domains/start_urls/source` 即可运行。 | `scrapyLocalWebsite/spiders/_template_general_text*.py` |
| 政府新闻公报爬虫 | `pressReleasesTC.py`、`pressReleasesSC.py`、`pressReleasesEN.py` 针对 info.gov.hk 制定列表解析、正文抽取、Redis 去重及多语言支持，默认抓取最近 3 天的新稿。 | `scrapyLocalWebsite/spiders/pressReleases*.py` |
| 二级政府站点抓取 | `second_gov_crawler.py` 包含多个蜘蛛（`pml_srpa`、`pml_policyaddress`、`pml_nd` 等），分别处理特定栏目或 PDF/HTML 综合页面。 | `scrapyLocalWebsite/spiders/second_gov_crawler.py` |
| 全站外链发现 | `all_website_crawler.py` 在采集正文的同时监控站内外链接，未被列入 `allowed_domains` 的外部链接会写入 `CrawlWebsiteItem`，用于“引用域名”挖掘。 | `scrapyLocalWebsite/spiders/all_website_crawler.py`, `scrapyLocalWebsite/items.py`, `scrapyLocalWebsite/pipelines.py:AllWebsiteCrawlPipeline` |
| 百科知识入库 | `baidubaike_knowledge.py` 按编号访问百度百科，`BaibuBaikePipeline` 负责判断验证码/页面不存在并写入 `baidubaike` 主表及 `baidubaike_retry`。 | `scrapyLocalWebsite/spiders/baidubaike_knowledge.py`, `scrapyLocalWebsite/pipelines.py` |
| 数据写入与增量控制 | `MongoDBPipeline` 将正文写入 `news_article` 与 `news_article_add`；`AllWebsiteCrawlPipeline` 维护外链域名权重；`BaibuBaikePipeline` 处理百科。 | `scrapyLocalWebsite/pipelines.py` |
| 代理与网络控制 | `middlewares.py` 提供住宅代理、不同区域的数据中心代理及 Charles 本地代理，中间件 ID 可以在全局或爬虫 `custom_settings` 中切换。 | `scrapyLocalWebsite/middlewares.py` |
| 文本清洗与辅助函数 | `utils.py` 包括 OS 判断、共享目录定位、MD5 生成、文本噪声过滤、语言检测、日期解析、LLM（Dify）抽取等工具；通用模版也引用其中的大部分逻辑。 | `scrapyLocalWebsite/utils.py` |

## 二次开发建议
- **新增站点**：继承 `TemplateGeneralTextSpider`（或其 V1 版本），设置 `name/allowed_domains/start_urls/source`，必要时实现 `custom_title_filter_keywords`、`url_filter_keywords`、`need_bloom`、`is_use_llm_extract_data` 等钩子。
- **启用去重**：将 `need_bloom` 设为 `True` 时需确保共享路径可写，并正确配置 OBS AK/SK；若只在本地调试可关闭布隆并通过 Mongo/Redis 控制增量。
- **定制解析**：如站点结构特殊，可复写 `get_content` 或重写 `parse` 绕过通用逻辑，`pressReleases*` 即示例。
- **入库/数据流向**：若需要写入新的 Mongo 集合或推送到别的系统，可在 `pipelines.py` 中新增类并在 `ITEM_PIPELINES` 按优先级挂载。
- **代理/节流**：对高并发、敏感站点可在爬虫 `custom_settings` 临时覆盖 `DOWNLOAD_DELAY`、`CONCURRENT_REQUESTS` 及 `DOWNLOADER_MIDDLEWARES`，避免影响全局配置。
- **运行校验**：发布前建议执行 `scrapy check`、`scrapy list` 确认配置无误，并在测试库验证 `news_article_add` 是否持续出现新文档。

通过以上说明即可了解项目现状、快速运行爬虫，并清楚各个功能模块，方便后续同事继续扩展与维护。```
