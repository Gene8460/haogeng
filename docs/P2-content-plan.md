# P2 容规划 —— haogeng.net 长尾流量

> 状态：待老板拍板。拍板后再动手写代码和文案。
> 前置：P1 静态站生成器必须先上线（`node scripts/build-static.js .`），否则新文章页没有 URL 体系依托。

---

## 一、P2 到底解决什么问题

P1 做完，站点有 162 个页面，但**全是产品说明书型页面**。搜这类词能接住：

- `1WG-4.05A`（型号）
- `173cc diesel micro tiller`（参数）
- `Liuzhou Haogeng`（品牌）

搜这类词**一篇都接不住**（这才是有量的词）：

- `how to choose a micro tiller for small farms`
- `diesel vs gasoline tiller kenya`
- `which water pump for irrigation 2 inch or 3 inch`
- `micro tiller for paddy field`
- `tiller maintenance schedule`

买家在搜索"怎么选"，不是在搜"某个型号的参数"。P2 就是补上这层。

---

## 二、页面类型（4 类）

| 类型 | 作用 | 数量建议 | 商业价值 |
|---|---|---|---|
| **选型指南** How to choose | 买家决策前期，流量最大 | 每品类 3 篇 × 6 语种 | 高 |
| **对比页** Compare | 决策中期 | 4-6 篇 | 高（最容易转化） |
| **使用/维护** How to use & maintain | 长尾 + 专业度 + 减少售后扯皮 | 每品类 1-2 篇 | 中（但做信任） |
| **FAQ** | 长尾 + 结构化数据富摘要 | 每语种 1 页 + 品类页内嵌 | 中 |

---

## 三、首批文章清单（EN 母稿 10 篇 + 对比 4 篇 + FAQ 1 页）

### 选型指南
| slug | 内容 | 对应落地页 |
|---|---|---|
| `how-to-choose-a-micro-tiller` | 170/173/178/186 + 汽油/柴油怎么按地块选 | `/en/micro-tiller.html` |
| `gasoline-vs-diesel-micro-tiller` | 油料成本 vs 机价 vs 备件（肯尼亚/东非核心篇） | `/en/micro-tiller.html` |
| `micro-tiller-vs-ditching-machine` | 一机两用怎么算账 | `/en/micro-tiller.html` |
| `micro-tiller-for-smallholder-farms` | 0.5-2 公顷小农场景 | `/en/micro-tiller.html` |
| `micro-tiller-for-orchards-and-vineyards` | 果园/葡萄园行间 | `/en/micro-tiller.html` |
| `how-to-choose-a-water-pump` | 口径/扬程/流量/自吸/柴油井泵 | `/en/water-pump.html` |
| `self-priming-vs-centrifugal-pump` | 自吸泵 vs 离心泵 | `/en/water-pump.html` |

### 使用/维护
| slug | 内容 |
|---|---|
| `micro-tiller-maintenance-schedule` | 换刀/换油/离合/皮带/存放 |
| `how-to-start-and-operate-a-micro-tiller` | 起步、换挡、挂犁、常见故障 |

### 对比页
| slug | 内容 |
|---|---|
| `170-vs-173-vs-178-vs-186-micro-tiller` | 四个排量横向对比（参数自动填） |
| `2-inch-vs-3-inch-water-pump` | 2 寸 / 3 寸泵 |
| `belt-drive-vs-direct-drive-pump` | 皮带款 vs 直连款 |

### FAQ
| slug | 内容 |
|---|---|
| `micro-tiller-faq` | 25-30 条：能买多少台/多久交货/怎么付款/配件怎么订/操作培训/语言说明书 等 |

> ⚠️ FAQ 里**不写价格、不写交货天数、不写付款方式**——这些只有老板知道真实政策。留成「询盘里告诉我们」句式，或老板给真实政策后再补。

---

## 四、URL 规则（跟 P1 一样，一上线就不能改）

```
/{en,zh,sw,es,ru,fr}/guides.html                    指南索引页（6）
/{en,zh,sw,es,ru,fr}/guide/{slug}.html              文章页（10-14 × 6）
/{en,zh,sw,es,ru,fr}/faq.html                       FAQ 页（6）
```

实现：在 `js/seo-urls.js` 加三个函数（浏览器端 + 生成器共用）：

```js
function guidePath(slug, lang){ return '/'+lang+'/guide/'+slug+'.html'; }
function guidesIndexPath(lang){ return '/'+lang+'/guides.html'; }
function faqPath(lang){ return '/'+lang+'/faq.html'; }
```

slug 用英文全局统一（各语种共用同一个 slug，只换路径前缀），这样 hreflang 互指最省事。

---

## 五、关键设计：参数用占位符自动填，杜绝"文章和产品表打架"

**问题**：文章里写"3.5 kW / 5-15 HP"，产品表以后改成别的，就会变成内容不一致 —— 对 SEO 和客户信任都是负分。

**做法**：文章正文里写占位符，生成器从 `js/products.js` 现取现填：

```
{% raw %}额定功率 {{spec:1WG-4.05A:Rated power}}，耕幅 {{spec:1WG-4.05A:Working width}}，{% endraw %}
{% raw %}重 {{spec:1WG-4.05A:Net weight}}。{% endraw %}
```

生成器渲染时 → "额定功率 3.5 kW / 5-15 HP @ 3600 rpm，耕幅 800-1050 mm（可调），重 105 kg。"

好处：
1. 参数永远和产品表一致，**不需要老板反复校对数字**
2. 产品更新 → 文章自动更新
3. 生成器报告能列出"文章引用了不存在的型号/字段"，写错立刻暴露
4. 改一个字段，10 篇文章一起改

**这条是这个方案里最重要的东西。** 有了它，AI 起草文章就不会出现"编参数"的风险 —— 参数根本不是 AI 写的，是从你的产品表读出来的。

### AI 可以写什么 / 不能写什么

| AI 可以写 | AI 不能写（要老板给或删掉） |
|---|---|
| 选型逻辑、对比思路、场景描述 | 价格、单价、折扣 |
| 从 products.js 取的全部技术参数 | 交货周期、库存量、产能数字 |
| 结构化小标题、FAQ 问题措辞 | 客户证言、订单案例、出口数据 |
| 维护步骤、操作说明 | 认证状态（KEBS 等）、售后承诺条款 |
| 翻译 | 保修条款（除非产品表里有 `Warranty: 1 year` 这类真实字段） |

---

## 六、内容文件与生成器改造

### 新增 `content/articles.js`
结构跟 `js/products.js` 一致，方便同一套工具处理：

```js
var ARTICLES = [
  {
    slug: "how-to-choose-a-micro-tiller",
    cat: "tiller",                 // 关联品类（用于自动内链）
    title: { en: "...", sw: "...", es: "...", ru: "...", fr: "...", zh: "..." },
    desc:  { en: "..." },          // meta description
    date:  "2026-11-20",
    img:   "guide-choose-tiller.jpg",
{% raw %}    body:  { en: "## ...\n\n段落...{{spec:1WG-4.05A:Rated power}}..." },{% endraw %}
    faq:   [ { q: {en:"..."}, a: {en:"..."} }, ... ]   // 可选，渲染成 FAQPage
  }
];
```

**母稿策略**：EN 先写全 → 老板校术语 → 批量翻 5 语。缺语种时回落 EN，并在生成器报告里列出（跟 i18n 缺 key 一个机制）。**zh 不值得重投入**（出口站，中文只服务华人经销商），可以最后做或不做。

### `scripts/build-static.js` 新增
- `buildArticle(article, lang)` → `/{lang}/guide/{slug}.html`
- `buildFaq()` → `/{lang}/faq.html`
- `buildGuidesIndex()` → `/{lang}/guides.html`
- 首页加「选型指南」区块（每语种 6 篇精选 + 入口）
- 品类页加「相关指南」+ 内嵌 FAQ 区块（FAQPage 结构化数据挂在这里）
- 产品页底部加「相关指南」（消孤岛页）
- 导航栏加「Guides」项，页脚加指南索引链接
- sitemap 加全部新 URL + `xhtml:link` 互指 + lastmod
- 报告：缺翻译的文章、引用了不存在型号的文章、图片缺失的文章

---

## 七、结构化数据

- **Article**：`headline`、`datePublished`、`dateModified`(BUILD_DATE)、`author`=Organization、`publisher`、`image`、`mainEntityOfPage`、`inLanguage`
- **FAQPage**：只在页面**可见**的 FAQ 区块上标（Google 要求可见，否则可能被罚）
- **BreadcrumbList**：已有，每篇文章加"首页 › 指南 › 本文"
- ⚠️ 不给文章加 `offers`（同上，价格为 0 会被整块忽略）

---

## 八、内部链接（决定收录速度，比文章数量更重要）

每篇文章必须带 3-5 条内链，闭环：

```
文章 ──→ 品类落地页 ──→ 产品页 ──→ 相关指南 ──→ 文章
```

- 文章正文提到具体型号时，**自动链到该产品页**（占位符机制顺带做掉）
- 每个产品页底部挂 2-3 篇相关指南
- 品类页挂 3-5 篇指南 + FAQ
- 首页挂指南入口

孤岛页（谁都不链它）Google 基本不收录。

---

## 九、语言与市场优先顺序（建议）

| 批次 | 语种 | 对应市场 | 理由 |
|---|---|---|---|
| **第一批** | EN + SW + FR | 全球 / 肯尼亚·坦桑·埃塞 / 西非 | 主战场 |
| 第二批 | ES | 拉美 | 有量但不是当前重点 |
| 第三批 | RU | 独联体 | 有量但不是当前重点 |
| 可选 | ZH | 华人经销商 | 优先级最低 |

第一批工作量：10 选型 + 4 对比 + 1 FAQ = 15 篇 × 3 语种 + 3 索引 = **48 个新页面**。

⚠️ **市场提醒**：173 型号在肯尼亚撞二手 Honda 红海（既有业务结论），面向肯尼亚/东非的文章里**不要把 173 当主推**，主推 170 / 178 / 186；对比页可以做，但要写成"按排量选"而不是"173 最好"。

---

## 十、工作流（老板拍板才动手）

1. **我起草 EN 母稿**（10 选型 + 4 对比 + 1 FAQ），参数全部用占位符，不编任何数字
2. **老板只校两件事**：① 想主打哪个型号 ② 术语/口吻（有没有写错市场情况，比如把肯尼亚写成坦桑尼亚）
3. 老板回稿 → **我做 SW / FR / ES / RU 翻译**（同一套占位符，翻译只动文字不动数字）
4. 生成器跑 → 报告 → 老板看页面
5. 上线 → GSC 提交 sitemap → 2 个月看曝光

---

## 十一、验收标准

- 每篇 ≥600 词，1 个 H2 + 3-4 个 H3，3 条以上内链，1 张首图
- 首图必须是工厂/产品实拍（Article 缺 image 会被降权）
- 生成器报告里「缺翻译」「引用不存在型号」两项必须清零
- GSC 提交后 7 天内开始有索引，60 天看 "how to" / "vs" 类词曝光
- 全站零假价格、假交货期、假证言

---

## 十二、不用等拍板就能做的部分（低风险技术底座）

1. `js/seo-urls.js` 加 `guidePath` / `guidesIndexPath` / `faqPath`
2. `content/articles.js` 骨架 + 空数组
{% raw %}3. `scripts/build-static.js` 加 spec 占位符解析器 `{{spec:型号:字段}}`（先只做解析和报告，不写文章）{% endraw %}
4. 报告里加「占位符引用检查」

这四样做完，文章随时可以灌进去，不用再改生成器。

---

## 十三、执行记录（2026-11-14）

### 已完成

1. `js/seo-urls.js`：加 `guidesIndexPath` / `guidePath` / `faqPath`（浏览器 + 生成器共用一份）
2. `js/i18n.js`：6 个语种各加 `nav.guides` + `articles` 字典块（indexTitle / indexLead / related / allGuides / backToGuides / updated / published / faqTitle / faqLead / readMore）
3. `content/articles.js`：骨架 + 结构说明 + 第一篇 EN 母稿
4. `scripts/build-static.js`：
{% raw %}   - `{{spec:型号:字段}}` 占位符解析（写错进报告，必须清零）{% endraw %}
   - `[[model:型号]]` / `[[cat:品类|文字]]` / `[[home|文字]]` 三种站内链接占位符（跨语种自动改路径）
   - `buildGuidesIndex` / `buildArticle` / `buildFaq` 三个页面生成器
   - 首页挂指南区块、品类页与产品页挂相关指南、导航加 Guides 入口（该语种无文章时不加，避免死链）
   - sitemap 加新 URL；报告加「文章缺翻译 / 参数占位符错误 / 文章缺首图」
5. `css/style.css`：`.guide-grid` `.guide-card` `.article-body` `.article-faq` `.article-related` `.article-cover` 等样式（v14 → v15）
6. 首篇 EN 母稿：`how-to-choose-a-micro-tiller`

### 待办

- 老板校 EN 母稿：术语、口吻、**主推哪个排量**（173 在肯尼亚撞二手红海，面向东非建议主推 170 / 178 / 186）
- EN 定稿后做 SW / FR 翻译（占位符不动，只动文字）
- 剩余 14 篇 EN 母稿
- 数据待澄清（**未擅自改动**）：`1WG-4.1B` 名称写 "Diesel" 但参数是汽油；`1WG-4.05ZM` 的 `features.zh` 写 "173cc gasoline" 但发动机是柴油 → 生成出的 URL 会与页面标题对不上
- 首图：当前用 `news-showroom.jpg`（真实展厅照）顶着，正式图待补

---

## 2026-11-15 执行记录 · 阶段 A（基建）

| 项 | 结果 |
|---|---|
| 页面数 | 165 → **171**（新增 `/{lang}/factory.html` × 6 语种） |
| T1 参数跨语种 | `specValue()` 改为「先在 `specs.en` 定位行号 → 取目标语种同一行」，并新增「各语种参数行数与 en 一致」报告（当前 0 问题） |
| 工厂页 | 新 URL `/{lang}/factory.html`；`js/seo-urls.js` 加 `factoryPath()`；`js/i18n.js` 加 `factory` 字典（6 语种）+ `nav.factory`；生成器加 `buildFactory()`，JSON-LD 为 WebPage + BreadcrumbList，**不含 offers** |
| 图集 | `news-showroom.jpg` / `news-assembly.jpg` / `news-packing.jpg` + `tiller-001.jpg` / `ditch-001.jpg` / `pump-001.jpg`（全部现有实拍，无新造图） |
| 首页入口 | about 区第 4 张卡片「工厂实拍」，按语种指向 `/{lang}/factory.html` |
| CSS | 新增 `.factory-gallery` / `.factory-photo` / `.factory-block`，`style.css?v=15` → `v=16`（index.html + product.html 同步） |
| 自检 | `node scripts/build-static.js .` → i18n 齐全、参数占位符全解析、sitemap 171 条无重复；`python scripts/seo_check.py` → **全部通过** |

**文案红线**：工厂页只复用站内既有事实（CNC 激光切割/折弯/切管/焊接、国家实用新型专利、4WD 微耕机为国家农机推广产品、斯里兰卡单年 300 台），不写产能、面积、人数、认证清单、出口国家数。

**后续**：B 英文 10 篇（→180）· C SW+FR（→204）· D ES+RU（→228）· E ZH（→240）。


---

## 2026-11-15 执行记录 · 阶段 B（英文母稿 10 篇）

| 项 | 结果 |
|---|---|
| 页面数 | 171 → **180**（新增 `/{lang}/guide/*.html` × 10 + `/{lang}/guides.html` + `/{lang}/faq.html`） |
| 文章 | 10 篇 EN：选型 5（how-to-choose-a-micro-tiller / gasoline-vs-diesel / smallholder / orchards-and-vineyards / how-to-choose-a-water-pump）+ 对比 3（170-vs-173-vs-178-vs-186 / tiller-vs-ditching / self-priming-vs-centrifugal）+ 使用维护 2（maintenance-schedule / how-to-start-and-operate） |
| 每篇规格 | 600–1100 词 · 1 个 H2 + 3–4 个 H3 · ≥3 条内链 · 6–8 条 FAQ；FAQ 合计 **78 条** 聚合到 `/en/faq.html` |
{% raw %}| 参数 | 全部走 `{{spec:型号:字段}}`，从 `js/products.js` 现取现填，文章与产品表永远一致；生成器报告「参数占位符错误」= **0** |{% endraw %}
| 内链 | `[[model:]]` / `[[cat:]]` / `[[home]]` 占位符，跨语种自动改路径；产品页新增「Related guides」区块，按品类自动挂对应指南 |
| 首图 | 全部换成现有实拍：`tiller-001/002/005/007/009/011.jpg`、`ditch-002.jpg`、`pump-001/003.jpg`、`news-assembly.jpg` |
| 结构化数据 | Article + FAQPage + BreadcrumbList + WebPage（**无 offers**），无 `price:0` |
| 上线 | 提交 `2b3210e` 已 push；线上实测 `/en/guides.html`、`/en/faq.html`、`/en/guide/*.html` 全部 200 |

### 本阶段修掉的两个生成器 bug

**1. 型号含双引号的产品无法解析（`inlineMd` 转义顺序）**

泵类产品的 `model` 字段带英寸符号：`2" Centrifugal`、`3" Centrifugal`、`Self-Priming 2~3"`、`Fire 2"`、`195 Diesel`。
原来的 `inlineMd()` 先整体 `esc()`（把 `"` 变成 `&quot;`）再解析 `[[model:...]]`，导致查不到型号，占位符渲染成方括号文字。

改为「占位符先解析 → 转义 → 回填」：占位符换成哨兵 token → 整体转义 → 按 token 回填 HTML。
同时 `[[model:型号|文字]]` 支持可选锚文本，泵类链接显示产品名（`2-inch Centrifugal Pump`）而不是型号原文。

**2. 泵的 `model` 字段与 `id` 字段不是一回事**

`productByModel()` 匹配的是 `model` 字段，不是 `id`。泵的 `id` 是 `2in-Centrifugal`，`model` 是 `2" Centrifugal`，写错会静默解析成裸文本。**已核对 23 个产品的 `model` 值**（tiller 11 + ditching 4 + pump 8）。

### 内容红线自检

10 篇正文 grep `price|USD|lead time|payment terms|MOQ|testimonial|certificate|stock` → 唯一命中是「the petrol machines still win on purchase price」这句**相对比较**，不含任何具体价格、交期、付款条件、证言或认证声明。

### 后续

{% raw %}C SW + FR（→204）· D ES + RU（→228）· E ZH（→240）。翻译时**只动文字不动数字**：`{{spec:}}` `[[model:]]` `[[cat:]]` 原样保留，型号与单位不翻译。{% endraw %}

## 2026-11-15 执行记录 · 阶段 B.1（顶部导航补「常见问题」入口）

提交 `2dc6b1b`，185 files changed。页面数不变（180）。

**问题**：`/{lang}/faq.html`（78 条问答）原本只能从 `/{lang}/guides.html` 进入 —— 首页一跳到 FAQ 页面是 **2 跳**，且首页 / 品类页 / 产品页全都没有入口。FAQ 页是最容易被搜索引擎收录成"答案页"的一块内容。

**改动**：

| 文件 | 改动 |
|---|---|
| `scripts/build-static.js` | `addGuidesNav` → `addContentNav`，一次注入「选型指南 / 常见问题」两个入口；链接**追加在导航末尾**（原来 Guides 被插在最前面，顺序不合理）；注入前先 trim 掉 nav 内尾部空白 |
| `js/i18n.js` | 6 语种 `nav` 各加 `faq: "FAQ"` |
| `css/style.css` | 新增 `@media (max-width: 1100px) { .menu { gap: 13px; } }`（C/D/E 完成后导航变 8 项，防中屏溢出）；`?v=16` → `?v=17` |
| `index.html` / `product.html` | CSS 版本号同步 bump |

**死链防护**：注入条件仍是 `articlesOfLang(lang).length` —— 该语种没有文章时，`guides.html` / `faq.html` 两个页面根本不生成，导航也不会出现这两个链接。目前 zh/sw/es/ru/fr 0 篇 → 导航无这两个入口（线上实测 `zh/` 的 `nav-faq` 计数 = 0）。

**线上实测**：`/en/` → `nav-faq` 1 处、`style.css?v=17` 1 处；`/en/faq.html`、`/en/guides.html`、产品页均 200；`/zh/` 无 `nav-faq`；sitemap 180 条。`seo_check.py` 八项全过。

## 2026-11-15 执行记录 · 阶段 C（斯瓦希里语 + 法语 10 篇）

提交 `91793b3`。页面数 **180 → 204**（+24 = 2 语种 × (10 篇文章 + guides 索引 + faq 聚合)）。

### 为什么 SW / FR 先做

老板拍板「EN 10 篇 + 全 6 语种」，语种顺序按主战场排：**EN → SW（肯尼亚/东非）→ FR（西非）→ ES（拉美）→ RU（独联体）→ ZH（华人经销商，最后做）**。

### 做法：`_meta_lang/` 覆盖层 + 按索引合并 FAQ

原 `_asm.py` 的写法是「每语种把 FAQ 数组 append 进去」，一旦多语种就会**条目重复**；而 `faqText(f, lang, where)` 的取值是 `f.q[lang] || f.q.en`，取不到就**回落成英文** —— SW/FR 的 FAQ 页面会混进大段英文。

改成：EN 母稿仍放 `_meta/*.json`，每个译语种单独放 `_meta_lang/<slug>.<lang>.json`（`title` / `desc` / `faq[{q,a}]`），组装时

1. 以 `_meta/*.json` 为底，叠加 `_meta_lang/` 覆盖层，得到每语种一份完整条目；
2. **FAQ 按索引合并**：`entry['faq'][i]['q'][lang] = ...` —— 第 i 条问答在所有语种间一一对应，不会重复、也不会掉进英文回落；
3. 正文从 `_bodies/<slug>.<lang>.md` 读取，缺失即该语种不生成文章（`[文章缺翻译]` 报错）。

组装脚本仍是沙盒临时文件 `_asm.py`（**不入库**），生成物只有 `content/articles.js`。

### 本阶段产出

| 项 | 数量 |
|---|---|
| 正文分片 `_bodies/*.sw.md` / `*.fr.md` | 20 篇（每篇 1 个 H2 + 3–4 个 H3，3 条以上内链） |
| 元数据覆盖层 `_meta_lang/*.json` | 20 个（title + desc + 6–8 条 FAQ） |
| 新增页面 | `/sw/guide/*` 10、`/fr/guide/*` 10、`/sw/guides.html`、`/fr/guides.html`、`/sw/faq.html`、`/fr/faq.html` |
| FAQ 聚合 | 每语种 78 条（10 篇 × 6–8 条），FAQPage 结构化数据同步生成 |

### 翻译红线执行情况

{% raw %}- **数字全部走 `{{spec:}}` 占位符**（`Rated power` / `Working width` / `Max total head` / `Net weight` …），生成时从 `js/products.js` 现取现填，译文不可能写错参数；{% endraw %}
- 泵类型号带英寸符号（`2" Centrifugal`），组装时用 `@@` 占位再还原成 ASCII 双引号，避免与 Python 字符串引号冲突；
- 术语沿用站内既有叫法：SW `matrekta / mashine ya makorongo / pampu ya maji`、FR `motoculteur / machine à fosses / pompe à eau`；产品显示名直接取 `js/products.js` 的 `name[sw]` / `name[fr]`；
- **英文漏词自检**：对 20 篇译文做词表扫描，命中并修正：`throughout` → `kwa kipindi chote cha msimu`、`gears` → `gear`、`blade` → `mata`、`meta`（错字）→ `mata`、`fixed` → `thabiti`；FR 侧扫描命中项经复核全部是法语正词（machine / diesel / simple / service …），无需改。

### 验证（本地 + 线上）

| 项 | 结果 |
|---|---|
| 页面数 | 204（sitemap 204 条，无重复） |
| 生成器报告 | `[i18n 缺失]` 0 · `[文章缺翻译]` 0 · `[参数占位符错误]` 0 · `[文章缺首图]` 0 · 参数行数 6 语种与 en 一致 |
| `seo_check.py` | 八项全过（JSON-LD 206 页可解析、hreflang 双向互指、canonical 自指、无乱码、sitemap 全覆盖） |
{% raw %}| 占位符残留 | 全库 grep `{{spec:` 与 `[Rated power]` = 0 |{% endraw %}
| 语言泄漏 | SW/FR 的 78 条 FAQ 与 EN 逐条比对，重复 = 0 |
| 线上实测 | `/sw/` `/fr/` `/sw/guides.html` `/fr/guides.html` `/sw/faq.html`（78 条）`/fr/faq.html`（78 条）`/sw/guide/*` `/fr/guide/*` 全部 200；EN 文章页 hreflang 已指向 sw/fr 对应译文，语言切换器也指向译文页 |

### 副作用（预期内）

- EN 文章页新增 `hreflang="sw"` / `hreflang="fr"` 互指，语言切换器 SW/FR 从首页改为跳对应译文页；
- SW / FR 首页、品类页、产品页顶部导航出现「Guides / FAQ」入口，产品页出现「Miongozo zinazohusiana / Guides associés」相关指南区块。

### 后续

D ES + RU（→228）· E ZH（→240）。临时文件 `_asm.py` `_meta/` `_meta_lang/` `_bodies/` `_articles_header.txt` **只留在沙盒**（`~/.claude/workspace/haogeng-p0-sandbox`），不入库。

---

## Stage D / E / F —— ES + RU + ZH 全部补齐 + 工厂实拍入口（2026-11-16，线上 204 → 240 页）

老板指示「赶紧把网站做出来，haogeng.net 很多地方都没有数据」→ Stage D（ES+RU）与 Stage E（ZH）恢复上线，并合并本轮工厂实拍交互改造。线上页数 **204 → 240**。

### Stage D（西语 + 俄语）→ 228 页（曾上线，后被 `bb2599a` 撤回，本次一并恢复）

| 语种 | 指南 | 索引 | FAQ | 新增页 |
|---|---|---|---|---|
| ES | 10 篇 | `/es/guides.html` | `/es/faq.html`（78 条） | 12 |
| RU | 10 篇 | `/ru/guides.html` | `/ru/faq.html`（78 条） | 12 |

### Stage E（中文）→ 240 页

| 语种 | 指南 | 索引 | FAQ | 新增页 |
|---|---|---|---|---|
| ZH | 10 篇 | `/zh/guides.html` | `/zh/faq.html`（78 条） | 12 |

6 语种现共 **60 篇文章页 + 6 个指南索引 + 6 个 FAQ 聚合页 + 6 个工厂页**，总页数 240。

### Stage F：工厂实拍「点击入口」改造（本轮新增，老板提的「工厂实拍没有点击按钮」）

原方案只写了 `nav.factory` 字典项，**导航 HTML 从未接入**，工厂页等于没有入口。本次补齐：

| 改动 | 文件 | 说明 |
|---|---|---|
| 导航接入「工厂实拍」 | `scripts/build-static.js`（`addContentNav`） | 首页 `<nav class="menu" id="menu">` 与内页 `<ul class="nav-menu" id="navMenu">` **两套导航结构都注入**「工厂实拍」入口，排在「媒体报道」之后、「选型指南」之前；6 语种各一条 |
| 照片可点开大图 | `scripts/build-static.js`（`factoryGalleryHtml`） | 每张实拍图包一层 `<a class="factory-photo-link" href="/images/xxx.jpg" target="_blank" rel="noopener">`，纯 HTML 无 JS；图下加「查看大图」提示（`factory.full`，6 语种） |
| 图集下方加 CTA | `scripts/build-static.js`（`buildFactory`） | 6 张图**正下方**直接给「获取报价」按钮（原来要翻到页面最底部才看得到） |
| 导航字号/间距 | `css/style.css`、`css/product.css` | 导航字号 16 → 15px，间距 24 → 20px（≤1180px 时 13px）；加第 9 项后不再换行 |
| 汉堡断点前移 | `css/style.css`、`css/product.css` | 折叠断点 640px → 1100px，平板宽度也出汉堡，避免第 9 项挤爆导航 |
| 词条缩短（4 处） | `js/i18n.js` | RU `why`: «Преимущества» → «Плюсы»；RU `tagline` → «Сельхозтехника»；FR `factory`: «Notre usine» → «L'usine»；FR `inquiry`: «Demander un devis» → «Devis» |
| **修掉一个线上老 bug** | `js/main.js` | 内页的 `#navToggle` / `#navMenu` **从来没被绑定** → 手机上工厂页/指南页/FAQ 页/文章页/品类页的 ☰ 按钮点了没反应、且**整站无导航**。本次让首页 `#menuToggle` 与内页 `#navToggle` 两套都绑定 |
| 资源版本 | `index.html`、`product.html`、`404.html` | js `?v=39`、`css/style.css?v=18`、`css/product.css?v=7`（旧值 37/17/6，避免 CDN 缓存旧文件） |

### 验证

| 项 | 结果 |
|---|---|
| 页面数 | 240（sitemap 240 条，重复 0） |
| 生成器报告 | `[i18n 缺失]` 0 · 6 语种 × 10 篇正文齐全 · FAQ 每语种 78 条 · `[参数占位符错误]` 0 · 参数行数 6 语种与 en 一致 |
| `seo_check.py` | 八项全过（JSON-LD 242 页可解析、hreflang 双向互指、canonical 自指、sitemap 全覆盖、无乱码、脚本版本一致） |
{% raw %}| 占位符残留 | 244 个静态页全扫 `{{spec:` / `[[model:` / `[[cat:` / `[Rated power]` = **0** |{% endraw %}
| 导航回归（Playwright） | 6 语种 × 4 类页面 × 14 档宽度 = 336 组：>1100px **无一链接换行**、每页固定 9 项；≤1100px 汉堡可展开且含「工厂实拍」 |
| 照片可点 | 6 张图链接全部 200（image/jpeg），点击新标签打开原图；CTA 指向 `/{lang}/#contact` |
| 旧版本对比 | 线上原 204 页 → 现 240 页；新增 es/ru/zh 各 12 页 + 6 语种导航与工厂页改造 |

### 仍未做（等老板给料，不编）

价格表 / 交期 / 付款方式 / MOQ / 产能数字 / 厂房面积 / 员工数 / 认证清单 / 出口国家数 / 客户证言 —— 一律不编。立创机械成立年份、统一社会信用代码、`Warranty: 1 year` 实质确认、`1WG-4.1B`（名称写 Diesel 但参数是汽油）与 `1WG-4.05ZM`（features.zh 写 173cc 汽油但发动机是柴油）两处数据不一致**只 flag 不擅改**。

---

## 插曲：Pages 构建失败，线上冻结在 204 页（2026-11-16 11:20 → 12:30）

推 `f3f1c9a`（240 页）后线上一直没变。查 GitHub Actions：`pages build and deployment` 这条内部 workflow **连续 5 次失败**（Stage C 的 docs 提交、Stage D、revert、本次提交、本次修复），失败步骤都是 `Build with Jekyll`：

```
Rendering Liquid: docs/P2-content-plan.md
{% raw %}Error: Liquid syntax error (line 376): Variable '{{spec:...'{% endraw %}
```

**根因**：本仓库的 Pages 走 **Jekyll** 动态构建，所有 `.md` / `.html` 会被 **Liquid** 渲染。开发日志里写的双花括号占位符写法被 Liquid 当成变量 → 语法错误 → 构建整体失败 → **部署根本没发生**，所以线上一直停在最后一次成功构建（2026-11-15 13:18Z，204 页）。

**修法**（踩了两个坑）：
1. 把 `README.md` 和 `docs/P2-content-plan.md` 里裸露的双花括号用 Jekyll 的 raw 块包起来；
2. 第一次按"整段代码块包一次"处理，导致 **raw 块嵌套**，Liquid 报 `Unknown tag 'endraw'` —— 改成**逐行包裹**（包裹标签与内容同行，Liquid 渲染后输出与原文完全一致）才干净。

并在 `scripts/seo_check.py` 加了**第 9 项检查**：扫描仓库内所有 `.md` / `.html`，裸双花括号、raw 块嵌套错乱、raw 未闭合一律判失败——以后再往文档里写占位符，不会再把线上打挂。

> 教训：文档里出现 Liquid 语法 = 线上发布事故。以后写文档避免裸双花括号，或统一逐行 raw 包裹。

---

## 2026-11-16 工厂实拍换图（老板指定素材）

老板指令：产品展厅用 `D:/外贸/商品调研/1.jpeg`、生产装配用 `2.jpeg`、质检与打包用 `3.jpg`。

三张都是老板自己厂里的真实照片（展厅里挂"桂耕动力"标牌的成品微耕机 / 装配线上正在装机的工人 / 仓库里成排待发货的整机），比原来的图库图更能立信任。

**做法**：原位替换 `images/news-showroom.jpg`、`news-assembly.jpg`、`news-packing.jpg` 三张文件（不动任何 HTML / 不动 URL），因为这三个文件同时被工厂实拍页图集、首页"In the News"新闻区、以及文章《Micro Tiller Maintenance Schedule》的封面引用 —— 换文件一次，三处同步生效，图注文字也不用改（本来就是"产品展厅 / 生产装配 / 质检与打包"）。

**图片处理**（Pillow 12.3）：
- EXIF 方向校正 + 转 RGB（源图都是竖构图 1440x1920 / 1440x2560 / 1280x1706）；
- 缩到最长边 1200px、去掉 EXIF（不带拍摄设备/GPS 信息上线）→ JPEG q84 progressive 401/452/292 KB；
- 同步重生成 `.webp`（q78, method 6）248/248/151 KB —— 站点 `<picture>` 优先走 webp。

**裁切检查**：`.factory-photo img` 是 `height:190px; object-fit:cover`，首页 `.news-photo` 是 `aspect-ratio:4/3` —— 竖图都会被裁成横带，实拍截图确认三张裁出来分别是"成品机+标牌""装配工位""成排待发货整机"，主体都能认出来，没有裁废。

页面数仍为 240，`seo_check.py` 九项全过。

---

## 2026-11-16 换图后老板看到的是旧图 —— 图片 URL 必须带版本号

上一条记录（换工厂实拍三张图）推上去后，老板反馈：`/zh/factory.html` 上"图片没有变化，要点图片才会有变化"。

**现象**：页面上还是旧图，点开大图才是新图。

**根因**：GitHub Pages + Cloudflare 对 `images/` 下的文件发 `Cache-Control: max-age=14400`（**4 小时**），而图片 URL 没变（`/images/news-showroom.jpg`）。老板浏览器里存着旧图，页面 HTML 刷新了但图片 URL 一样 → 直接复用旧缓存。
"点开大图是新图"是因为 `<picture>` 里老浏览器优先下的是 `.webp`（旧的被缓存了），而 `<a href>` 指向的是 `.jpg`（老浏览器根本没下过，点开时是新请求）。

**修法**（一次性把这类问题根掉）：
- `js/seo-urls.js` 新增 `IMG_V`（当前 = 2）+ `imgUrl(file)` —— 浏览器端和生成器共用同一份版本号；
- `scripts/build-static.js` 新增 `versionImages()`，写每个页面时把所有 `/images/xxx` 统一补成 `?v=IMG_V`（模板里写不写版本都行）；
- 根目录 `index.html` / `product.html` 是直接对外提供的静态页（不经过生成器），里面的图片引用手工补 `?v=2`；
- `js/products.js` / `js/product.js` 客户端拼的图片路径改走 `imgSrc()` / `imgAbs()`，版本号从 `HaogengUrls.IMG_V` 取，不各自硬编码；
- 全部 js 的缓存版本 39 → 40（改了 seo-urls / products / product）；
- `scripts/seo_check.py` 新增**第 10 项**：扫全部 240 页 + 两个根模板的 3747 处图片 URL，版本号必须都等于 `js/seo-urls.js` 里的 `IMG_V`；客户端 JS 里不允许再出现没带版本号的图片路径。第 8 项的正则也补了连字符文件名（`seo-urls.js` 之前被漏检）。

**以后换图的规矩**：换 `images/` 里任何一张图 → 把 `js/seo-urls.js` 的 `IMG_V` +1 → 跑 `node scripts/build-static.js .` → 跑 `python scripts/seo_check.py` → 提交推送。第 10 项会强制你记得 bump。


## 2026-11-16 产品页三大块空白 —— 生成器 pickI18n 不认数组

**现象**：老板报「产品中心里面的所有机器，适用场景 / 核心特性 / 详细参数都是空白」。

**不是数据缺失**：`js/products.js` 里 23 个产品 × 6 语种 × 3 块内容 100% 齐全
（bestFor 5 条 / features 10-11 条 / specs 14-16 行，全量审计缺失项 = 0）。

**真因**：`scripts/build-static.js` 的 `pickI18n(obj, lang)` 只处理字符串字段
（`typeof v === 'string'`），而 specs / features / bestFor 是**数组型**多语言字段
（`{en:[...], zh:[...]}`）→ pickI18n 返回空串 → 三块容器渲染成空标签。
浏览器端 `js/product.js` 的同名函数能取数组，所以老式 `product.html?id=` 路由一直正常，
只有静态生成的 138 个产品页是空的 —— 视觉上像是"内容没做出来"。

**修法**：
- `scripts/build-static.js` 新增 `pickI18nList(obj, lang)`（数组专用：当前语种 → en → 任意语种）
- `detailHtml()` 的 bestFor / features / specs 三处改用 `pickI18nList`
- JSON-LD 的 `additionalProperty` 同样改用 `pickI18nList`
  （顺带修复：Product 结构化数据里的 14-16 条规格以前也是空的 → 现在有了，
  Google 商品规格富摘要解锁）
- **参数表分行只认半角冒号**是第二个坑：中文参数行用的是全角「：」，
  老代码 `line.indexOf(':')` 返回 -1 → 整行塞进一个合并单元格。
  改成正则 `/^(.+?)\s*[:：]\s*(.+)$/`，生成器与 `js/product.js` 两边同步
- 全部 js 缓存版本 40 → 41（i18n / seo-urls / products / main / product）

**验证**：138 个产品页全量核对 —— 适用场景 ≥5 条、核心特性 ≥10 条、参数表 ≥14 行、
无合并单元格行，异常页 0；seo_check 10 项全过；本地 Playwright 渲染 0 报错。

**防复发**：数据侧再补一条断言 —— 任何产品、任何语种，bestFor / features / specs
不允许为空或行数不足（生成器报告里已有「参数表行数 6 语种与 en 一致」这项，可再加
「三块内容非空」检查）。空块优先怀疑 `pickI18n` 而不是先去补文案。


## 2026-11-16 底部「选型指南」点了没反应 —— 标题不是链接 + 页脚没有任何站内链接

**老板原话**：网站最底部选型指南点击没有反应，到不了其他页面。

**根因（两条，都已修）**：
1. 首页「选型指南」区块标题是纯 `<h2 class="section-title">`，**没有 href** —— 长得像链接，点了毫无反应（实测 `cursor=auto`、URL 不变）。出在生成器 `scripts/build-static.js` 的 `guidesSectionHtml()`。
2. 全站页脚原来**只有一行版权**（`<footer>` 里两个 `<p>`），**一个站内链接都没有**。所以老板滚到最底部，除了电话/邮箱/询盘按钮，没有任何能去别的页面的入口。

**改动**：
| 文件 | 改动 |
|---|---|
| `scripts/build-static.js` | `guidesSectionHtml()`：标题改成真链接 `<h2 class="section-title"><a href="/{lang}/guides.html">…</a></h2>`（6 语种一次到位） |
| `scripts/build-static.js` | 新增 `addFooterNav(html, lang)`，在 `writeFile()` 里统一调用 → **240 页每页页脚都加一行站内导航**：首页 / 产品中心 / 选型指南 / FAQ / 工厂实拍 / 联系我们 |
| `css/style.css` | 新增 `.section-title a`（绿色下划线 + 悬停变绿，一眼看出可点）、`.footer-nav`（深色页脚上的浅色链接行） |
| `index.html` / `product.html` | `css/style.css?v=18` → `?v=19` |

**文案来源**：页脚导航全部取现有 i18n `nav.*` 键（home / products / guides / faq / factory / contact，6 语种已齐），**没有新增任何文案、没有编任何数据**。

**验证**：
- 重新生成 240 页；`python scripts/seo_check.py` **十项全过**（canonical / hreflang / sitemap / Liquid / 图片版本号）
- 脚本核对：240 页**全部**有页脚导航，页脚导航里的 href **零失效**
- 本地 Playwright 实点：点标题 → 跳 `/zh/guides.html`；点页脚「选型指南」→ 跳 `/zh/guides.html`；手机端同样跳转成功；页面零报错
- 桌面/手机页脚截图：`haogeng-review/local_zh_footer_nav.png`、`local_zh_mobile_footer.png`

**顺带查清（不是本次改动）**：全站真实链接**没有别的死链**。后台逐链点测（7 个页面 × 全部链接）报出的「点了没跳转」全是自指链接 —— 语言切换按钮指向当前页、在 `/zh/guides.html` 上点导航「选型指南」指向自己、工厂实拍图片是 `target="_blank"` 开大图，属正常。


## 2026-11-16 裸域名 haogeng.net 还是旧站 —— 根目录从「模板」改成「跳转页」

**发现**：老板报底部「选型指南」没反应时顺带查出来，线上 `https://haogeng.net/`（裸域名）是**改造前的旧英文站**：没有选型指南、没有 FAQ、没有工厂实拍、页脚也没导航，只有一份 canonical 指向 `/en/`。

**根因（典型的「生成物和模板共用同一个文件」漂移）**：仓库根目录的 `index.html` **既是首页模板、又是线上 `/` 的页面**。生成器读它当模板、生成 `/{lang}/index.html`，但**根目录那份从没被更新过** —— 所以模板改了 20 多次，裸域名还是第一版。

**改法**：
| 文件 | 改动 |
|---|---|
| `templates/index.html` | 原根目录 `index.html` 移到这里（`git mv`，历史保留），**内容一字未改** |
| `scripts/build-static.js` | 模板改从 `templates/index.html` 读；新增 `buildRootRedirect()`，`main()` 里写出根目录 `index.html` |
| `scripts/seo_check.py` | 第 1/2/8/10 项的 `index.html` 改成 `templates/index.html`；第 2 项新增 5 条根页检查（meta refresh / canonical / noindex / hreflang / 语言直链） |
| `404.html` | canonical 从 `https://haogeng.net/` 改成 `https://haogeng.net/en/`；`style.css?v=18` → `?v=19` |

**根页行为**：`/` → 跳 `/en/`（meta refresh + `location.replace`，JS 保留 hash，所以 `/#products` → `/en/#products`）；页面本体是带 logo 的品牌兜底页 + 6 语种直链（English / 中文 / Kiswahili / Español / Русский / Français），即使 JS 和 meta refresh 都失效也能点进去；`noindex, follow` + canonical → `/en/`，避免和 `/en/` 重复内容。

**验证**：
- 重建后 240 个生成页 **diff 为零**（模板内容没变，只有根页新增）→ 说明改动没碰到任何一个已上线页面
- `python scripts/seo_check.py` **十项全过**
- 本地实测：裸域名 → `/en/`；`/#products` → `/en/#products`；**关掉 JS 也照样跳**（meta refresh 兜底）；`/zh/` 不受影响

**以后**：首页模板改 `templates/index.html`，根目录 `index.html` 是**生成物**，别手改（下次 `node scripts/build-static.js .` 会覆盖）。


## 2026-11-16 选型指南卡片「阅读指南」点了没反应 —— CTA 是纯文本冒充链接

**发现**：老板报「选型指南下面的六个小方块点击阅读指南 →都没有反应」。

**根因（跟「底部选型指南」同一个病根）**：`scripts/build-static.js` 的 `guideCardsHtml()` 把卡片 CTA 渲染成 `<span class="guide-card-cta">阅读指南 →</span>` —— **没有 href**。实测：`getAttribute('href')` = null、computed `cursor` = auto、点击后 URL 不变。长得像链接，其实是个纯文本。

**改法**：

| 文件 | 改动 |
|---|---|
| `scripts/build-static.js` | `guideCardsHtml()` 的 CTA 由 `<span>` 改成真链接 `<a class="guide-card-cta" href="{guidePath}">` |
| `css/style.css` | `.guide-card` 加 `position: relative`；新增 `.guide-card-title a::after` 用 `inset: 0` 撑满卡片（stretched link，整张卡片可点，DOM 里仍只有一个真链接）；`.guide-card-cta` 加 `position: relative; z-index: 2` 提到卡片遮罩之上 + hover 下划线 |
| `templates/index.html` / `product.html` / `404.html` | `style.css?v=19` → `?v=20` |

**验证**：
- 全站扫描 212 个含卡片页：390 个卡片标题**全部**带链接、96 个 CTA **全部**是 `<a>`、**0** 个残留 `<span>`
- 本地 Playwright：桌面点 CTA → 跳 `/zh/guide/...`；点卡片**描述文字** → 也跳（stretched link 生效）；手机 390px 点 CTA → 跳；无 JS 报错
- `node scripts/build-static.js .` → 240 页 + sitemap.xml；`python scripts/seo_check.py` → 十项全过
- 线上（提交 58fc9cf，Pages 构建 success）：`/zh/` 6 个 CTA、`/zh/guides.html` 10 个、`/en/` 6 个、`/sw/` 6 个，残留 span 0 个，css v=20；真浏览器点 CTA / 点描述文字均正常跳转

**教训（写进长期记忆）**：老板报「点了没反应」，十有八九是**纯文本元素冒充链接**。诊断顺序固定：先查 `getAttribute('href')` + computed `cursor`，再看生成器源码；页面是服务端渲染的，**改 `scripts/build-static.js`，不是改 js 里的前端脚本**。


## 2026-11-16 首页「关于我们」第 1 张卡片改成老板原话 —— 工贸一体 / 工厂直出 / 全部立创自产

**老板原话**（拍板放在首页「关于我们」第 1 张卡片，标题「工贸一体 · 自有工厂」）：

> 我们是工贸一体，你拿到的是工厂直出的机器。所有机型都是广西立创工厂生产，不从别的工厂进货贴牌。

**为什么值得单独做**：这是全站最强的信任牌 —— 海外买家对中国农机出口商最大的顾虑就是「贸易商贴牌」，老板本人给的这句话直接把它堵死。

**改动**：

| 文件 | 改动 |
|---|---|
| `js/i18n.js` | 6 个语种 `about.c1` 的 title + text。**es / ru / fr 原本最弱**（只说「我们背后有立创机械」），一并补成同强度的说法，标题也补上「工贸一体」概念 |
| `templates/index.html` | 英文兜底文案同步（模板里的 `data-i18n` 兜底值）；js 版本 `v=41` → `v=42` |
| `product.html` | js 版本 `v=41` → `v=42` |

**关键坑**：`js/i18n.js` 改了**必须 bump js 版本号**。静态页是服务端渲染（`applyI18n()` 把 `data-i18n` 元素内容替换成目标语种），但页面仍会加载 `js/i18n.js`；老用户浏览器里缓存着旧 i18n.js 时，客户端 i18n 会把服务端渲染好的**新文案覆盖回旧的**。bump 到 v=42 才根治。

**6 语种成稿**：

- zh：`我们是工贸一体，你拿到的是工厂直出的机器。所有机型都是广西立创工厂生产，不从别的工厂进货贴牌。`
- en：`We combine manufacturing and international trade in one company. What you receive is shipped straight from our own plant: every model we sell is made by Guangxi Lichuang Machinery. We do not buy machines from other factories and put our label on them.`
- es / ru / fr / sw：同义成稿（es/ru/fr 的标题分别改成 `Industria y Comercio Integrados · Fábrica Propia` / `Производство и Торговля в одной компании · Собственный Завод` / `Industrie et Commerce Réunis · Notre Usine`）

**验证**：`node scripts/build-static.js .` → 240 页；`python scripts/seo_check.py` → 十项全过；6 语种首页 `about.c1` 文案逐条核对；线上真浏览器（等客户端 i18n 跑完 1.5s）显示的仍是新文案 → 证明没有旧 i18n.js 覆盖。提交 `ba0354b`，Pages 构建 success。

**没动的地方**：首页「关于我们」的 `about.lead` 保留（它讲的是公司主体与货源稳定，跟卡片的「证明」分工不同）。工厂实拍页原本也保留 —— 老板当场指出「这里没有改」，见下一节。

---

## 2026-11-16 工厂实拍页第 1 段改成同一句 —— 全站口径统一（老板指出「这里没有改」）

**老板指正**：工厂实拍页第 1 段还是老话「自有制造工厂 / 我们所有机型都在同一集团的广西立创工厂生产。不从别的工厂进货贴牌，中间也没有贸易商——你拿到的是工厂直出的机器。」—— 跟首页卡片不是一套口径，要求一起改。

**改法（不另写一套说法，直接复用）**：`factory.s1Title` + `factory.s1Text` 换成与首页 `about.c1` **完全相同**的一套文案，6 语种同步。全站一个口径，以后改一句两处同时变，不会再漂。

| 文件 | 改动 |
|---|---|
| `js/i18n.js` | 6 语种 `factory.s1Title` / `factory.s1Text` 与 `about.c1` 对齐 |
| `templates/index.html` / `product.html` | js 版本 `v=42` → `v=43` |

**验证**：`node scripts/build-static.js .` → 240 页；`python scripts/seo_check.py` → 十项全过；6 语种工厂页 s1 标题+正文逐条核对；线上 6 语种工厂页与首页卡片文案完全一致。提交 `6372f99`，Pages 构建 success。

**教训**：改文案时先问「这句在全站还有没有第二处副本」。这次首页改完、工厂页留着旧话，两处口径不一致 —— 老板一眼就看出来。**同一句核心口径就该只存一份**（同一个 i18n key 在两个位置被引用），别手抄两遍。

## 首页「工厂实拍」卡片去重 —— 标题即按钮（2026-11-16）

**老板原话**：「工厂实拍，这个页面不需要两个工厂实拍，只要上面第一个有按钮就可以了。」（贴的是首页「关于我们」第 4 张卡片：标题「工厂实拍」+ 正文「浩耕是桂耕农机的出口公司…」）

**问题**：那张卡里 `h3` 是「工厂实拍」，下面又挂了一个同名按钮「工厂实拍」（中文下 `factory.title` 与 `nav.factory` 是同一个词），同一个词在一张卡里出现两次。

**顺带修掉的老 bug**：那个按钮用的是 `btn btn-ghost`，而 `.btn-ghost` 是「白字 + 白边 + 透明底」，给深色背景（首页 hero、内页橙色 CTA 条）用的 —— 落在白卡片上**完全看不见**（`color: rgb(255,255,255)` / `background: transparent`）。

**改法**：
- 删掉下面那个重复按钮
- 标题改成真链接：`<h3 class="about-card-title"><a href="/{lang}/factory.html" data-i18n="factory.title">…</a><span class="about-card-arrow">→</span></h3>`
- 整张卡片可点（stretched link：`.about-card-wide{position:relative}` + `a::after{inset:0}`），点标题、点正文都跳工厂页
- `css/style.css` v=20 → v=21（`templates/index.html` / `product.html` / `404.html` 三个文件同步 bump）
- 没动 `js/i18n.js` → js 版本仍是 v=43

**验证**：240 页重新生成、`seo_check` 十项全过；本地 + 线上 Playwright 实测 6 语种标题 `cursor:pointer`、点击标题/正文都跳到 `/{lang}/factory.html`；线上 HTML 已是新结构、css v=21。

**提交**：`740b5d0`（代码）→ Pages 构建 success。

**教训**：同一个词别在一张卡里当两次标题/按钮；深色背景专用的 `.btn-ghost` 放到白底元素上 = 隐形按钮（页面看起来「没有按钮」，实际 DOM 里有）。

---

## 2026-12-01 老板报「苹果手机里点图片进不了其他页面，只能停在主页」—— 全站图片补真链接

**老板原话**：「www.haogeng.net 我的网站为什么在苹果手机自带的浏览器上点图片进不了其他页面，只能停留在主页，是什么原因」

**诊断（先复现再改，不猜）**：用 Playwright 的 **WebKit**（就是 Safari 的渲染内核）开 **iPhone 视口 390×844 + 触摸**，对线上站 6 语种逐页扫：

- 根域名 → `/en/` 跳转正常；页面无 JS 报错；☰ 菜单能开、导航链接能跳；页脚链接正常；产品卡的图能跳产品页 —— **不是 Safari 的问题、不是缓存、不是 JS 报错、不是移动端菜单**
- 真正的死图是**首页「媒体报道」那 3 张工厂实拍照**：它们的 `<img>` 外面**没有 `<a>`**。浏览器里点一张普通图片 = 点了个图片，不会跳页 —— 表现就是「点了没反应、还停在主页」。
- 同一批照片在「工厂实拍」页是能点的（点开原图），所以老板会误以为「有的图能点有的不能」。

**改法（改生成器/模板，不改 js/）**：页面是服务端渲染的，改前端脚本对已上线页无效。

| 位置 | 改成 |
|---|---|
| 首页 3 张实拍照 | 整张图包 `<a href="/{lang}/factory.html" class="news-photo-link">`（同标签页跳「工厂实拍」，不新开标签 —— iOS Safari 新标签容易被当成「没反应」） |
| 首页实拍照下方 | 加一个带文字的入口 `<p class="news-photos-cta"><a href="/{lang}/factory.html" data-i18n="nav.factory">工厂实拍</a> →</p>`（`data-i18n` 由 `applyI18n()` 服务端渲染成 6 语种） |
| 首页「桂耕农机」logo | 包 `<a>` → 工厂实拍页 |
| 产品页主图 / 多角度图集 / 配件大图 | 包 `<a href="/images/xxx.jpg" target="_blank" rel="noopener" title="查看大图">`（复用现成 i18n key `factory.full`，不新造文案） |
| 指南文章封面 | 包 `<a>` → 对应品类页 |
| 根目录跳转页 logo | 包 `<a>` → `/en/` |

**配套**：`css/style.css` v=21 → v=22、`css/product.css` v=7 → v=8（`templates/index.html` / `product.html` / `404.html` 三个文件同步 bump）；新增 `.news-photo-link` / `.news-photos-cta` / `.about-logo-link` / `.pd-photo-link` / `.article-cover-link` 样式。

**验证**：
- 全站 244 页 1129 张 `<img>` 扫描：**0 张**「没有 `<a>`」的死图（改之前是首页 3 张实拍照 + 7 个 logo + 60 个配件图 + 60 个指南封面）
- `python scripts/seo_check.py` 十项全过
- Playwright（**WebKit + Chromium** 各一遍，iPhone 视口 + 触摸）11/11 用例通过：首页 3 张实拍照 / CTA / 桂耕 logo / 产品卡图 → 跳对应页面；产品页主图、图集 → 新标签打开原图；指南封面 → 品类页
- 点击点做 `elementFromPoint` 命中测试：图片中心命中的就是图片本身（**没有隐形浮层挡住点击**）
- 线上 `https://haogeng.net/en/` 已是新结构（`style.css?v=22`），线上 WebKit 实测同样 11/11

**提交**：`250c98c`（代码）→ Pages 构建 success。

**教训**：
1. 「点了没反应」= **假链接**：先 `getAttribute('href')` 看是不是 null，再看 computed `cursor` 是不是 auto；改的地方在 `scripts/build-static.js`（页面服务端渲染），**改完要扫全站同类元素**，别只修被点的那一个。
2. 图片配 `<a>` 时**先想清楚跳哪**：同页内锚点（`#home`）在 iPhone 上等于「没反应」，新标签（`target="_blank"`）在 iOS Safari 上容易被忽略 —— 首页这种「点图要去另一个页」的场景一律同标签页跳。
3. 改完用**站点的真实引擎**验：Safari 的问题只有 WebKit 内核能复现，Chromium 通过不代表 iPhone 通过。
