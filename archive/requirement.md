# 需求文档：健身科普情报搜集系统

## 目标

自动化搜集健身/运动科学领域的最新内容，基于 `intel-goals/focus-topics.md` 中定义的关注方向进行过滤与评分，每日生成一份情报日报，并将结构化信息存入本地数据库。

---

## 数据来源

### 1. RSS 订阅

订阅以下类型的 RSS 源，自动拉取新文章：

- 运动科学期刊 RSS（如 JSCR、EJSS、Sports Medicine 等）
- 健身科普媒体 RSS（如 Examine.com、MASS Research Review）
- 研究人员个人博客 / Substack（如 Brad Schoenfeld、Eric Helms 等）

### 2. PubMed 论文搜索

使用 NCBI E-utilities REST API 搜索最新论文。

**API Key**：从环境变量 `PUBMED_API_KEY` 读取

**搜索接口（ESearch）**
```
GET https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi
  ?db=pubmed
  &term={query}
  &retmax=50
  &retmode=json
  &api_key={PUBMED_API_KEY}
```

**详情接口（EFetch）**
```
GET https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi
  ?db=pubmed
  &id={pmid1,pmid2,...}
  &retmode=xml
  &rettype=abstract
  &api_key={PUBMED_API_KEY}
```

**搜索词示例**（来自 `intel-goals/focus-topics.md`）：

| 切片 | 搜索词 |
|------|--------|
| 肌肥大机制 | `"muscle hypertrophy"[MeSH] AND ("2024"[dp]:"2026"[dp])` |
| 力量训练 | `resistance training[MeSH] AND hypertrophy AND ("2024"[dp]:"2026"[dp])` |
| 运动健康 | `"physical activity"[MeSH] AND mortality AND ("2024"[dp]:"2026"[dp])` |
| 生活方式 | `smoking AND "skeletal muscle" AND ("2024"[dp]:"2026"[dp])` |
| 训练迷思 | `"resistance training" AND "systematic review"[pt] AND ("2024"[dp]:"2026"[dp])` |

> 每次运行时基于 `focus-topics.md` 中的关键词动态生成搜索词列表。


### 3. 网络搜索（Tavily）

使用 Tavily Search API 搜集网络上的最新健身科普内容、媒体报道、博主文章等。

**API Key**：从环境变量 `TAVILY_API_KEY` 读取

```python
from tavily import TavilyClient
client = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])
results = client.search(query="muscle hypertrophy research 2025", max_results=10)
```

---

## 处理流程

```
[数据源] → [内容抓取] → [LLM 过滤 & 评分] → [日报生成] → [实体提取 & 存库]
```

### 步骤一：内容抓取

- 并行拉取 RSS、PubMed、Google Scholar、Tavily 的内容
- 标准化为统一结构：`{ title, abstract/summary, source, url, date, raw_content }`

### 步骤二：LLM 过滤 & 评分

将每条内容连同 `intel-goals/focus-topics.md` 的评分标准一起输入 LLM：

- **过滤**：对照 `intel-goals/exclude-topics.md`，剔除不相关内容
- **评分**：按 1–5 分标准打分，并注明匹配的垂直切片
- **摘要**：生成 2–3 句中文摘要，面向普通健身爱好者

输出结构：
```json
{
  "score": 4,
  "slice": "肌肥大与增肌机制",
  "summary_cn": "...",
  "reason": "颠覆常见认知：...",
  "keep": true
}
```

### 步骤三：日报生成

保留 `score >= 3` 的内容，按评分排序，生成 Markdown 日报文件：

```
reports/YYYY-MM-DD.md
```

日报结构：
- 今日摘要（总条数、各切片分布）
- 5 分内容（重点推荐）
- 4 分内容
- 3 分内容

### 步骤四：实体提取 & 存入 SQLite

从高分内容中提取关键实体及关系，存入本地 SQLite 数据库。

**数据库文件**：`data/intel.db`

**表结构**：

```sql
-- 文章表
CREATE TABLE articles (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    title       TEXT NOT NULL,
    source      TEXT,           -- pubmed / rss / scholar / tavily
    url         TEXT,
    published   DATE,
    abstract    TEXT,
    summary_cn  TEXT,
    score       INTEGER,        -- 1-5
    slice       TEXT,           -- 对应垂直切片名称
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 实体表
CREATE TABLE entities (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT NOT NULL,  -- 如 "muscle hypertrophy"、"Brad Schoenfeld"
    type        TEXT,           -- concept / person / journal / study
    UNIQUE(name, type)
);

-- 关系表（文章 ↔ 实体）
CREATE TABLE article_entities (
    article_id  INTEGER REFERENCES articles(id),
    entity_id   INTEGER REFERENCES entities(id),
    relation    TEXT,           -- 如 "discusses"、"authored_by"、"published_in"
    PRIMARY KEY (article_id, entity_id, relation)
);
```

---

## 环境变量

| 变量名 | 说明 |
|--------|------|
| `TAVILY_API_KEY` | Tavily Search API Key |
| `PUBMED_API_KEY` | NCBI E-utilities API Key |

从项目根目录 `.env` 文件加载（`.env` 不纳入版本控制）。

---

## 目录结构

```
健身自媒体agent/
├── intel-goals/
│   ├── focus-topics.md       # 关注内容 & 评分标准（LLM prompt 来源）
│   └── exclude-topics.md     # 过滤规则
├── data/
│   └── intel.db              # SQLite 数据库
├── reports/
│   └── YYYY-MM-DD.md         # 每日情报日报
├── .env                      # API Keys（不提交）
└── requirement.md            # 本文档
```
