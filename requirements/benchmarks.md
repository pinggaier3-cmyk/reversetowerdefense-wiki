# Reverse Tower Defense — 对标参考表（benchmarks.md）

- 抓取日期：**2026-12-18**
- SERP 来源说明：本次用 **Bing（美国英语）前 10** + 搜索工具返回的结果列表 作为参照。**Google 结果页本次没有直接抓到**，排序可能与 Google 不同；正式立项或上线后建议在本地浏览器复核一次 Google 前 10。
- 页面厚度：用各站 sitemap 的 URL 数统计（英文页 = 去掉 /de /es /ja /pt-br /th 等语言前缀后的数量）。

---

## 1. SERP 前排快照

### `reverse tower defense wiki`
| 来源 | 前排结果（按出现顺序） |
| --- | --- |
| 搜索工具 | 1. https://www.reverse-tower-defense.wiki/ · 2. https://www.reversetowerdefensewiki.online/ · 3. https://reversetowerdefense.space/ · 4. https://www.reversetowerdefense-wiki.wiki/en · 5. https://www.reversetowerdefensewiki.wiki/ |
| Bing 前 10 | 1. reverse-tower-defense.wiki/about · 2. reverse-tower-defense.wiki · 3. reversetowerdefense-wiki.wiki/en · 4. reversetowerdefenses.wiki/tier-list · 5. tdsfanmade.fandom.com（Tower Defense Simulator 同人，撞词） · 6. reversetowerdefense.com · 7. reversetowerdefense.wiki/guides · 8. creatorexchange.io · 9. reversetowerdefenses.wiki/guides/getting-started · 10. reversetowerdefensewiki.wiki/platforms |

### `reverse tower defense codes`
| 来源 | 前排结果（按出现顺序） |
| --- | --- |
| 搜索工具 | 1. https://www.gamsgo.com/blog/reverse-tower-defense-codes · 2. https://www.reversetowerdefensewiki.wiki/codes/Reverse-Tower-Defense-codes · 3. https://www.reverse-tower-defense.wiki/ · 4. https://www.robloxtools.net/codes/reverse-tower-defense · 5. YouTube 3FvufhzVm40（标题是 "REVERSED TOWERDEFENSE"，属于另一款游戏） |
| Bing 前 10 | 1. reversetowerdefense.space/codes · 2. gamsgo.com · 3. bloxarchive.com · 4. progameguides.com **Retro** Tower Defense（撞词） · 5. bloxnew.com · 6. reversetowerdefense-wiki.wiki/en/codes · 7. reversetowerdefense.wiki/codes · 8. codedrop.gg · 9. twinfinite.net **Retro** Tower Defense（撞词） · 10. progameguides.com Build a Tower Defense（撞词） |

### 长尾词
| 词 | Bing 前排 |
| --- | --- |
| reverse tower defense music notes | progameguides · ofzenandcomputing · techwiser · YouTube · bloxodes · reversetowerdefense.space · YouTube · bylab.app · reversetowerdefense.wiki · reversetowerdefenses.wiki |
| reverse tower defense tier list | reversetowerdefense.space · reversetowerdefenses.wiki · ofzenandcomputing · treyexgaming · rosenberryrooms · roonby · YouTube · reversetowerdefense.com · reversetowerdefenses.wiki/players/best-loadouts · randomtowerdefense.miraheze.org（撞词） |
| reverse tower defense units | treyexgaming · rosenberryrooms · ofzenandcomputing · reversetowerdefense.com · reverse-tower-defense.wiki/units · roonby · progameguides · reversetowerdefense.space · GitHub 数据集 · reverse-tower-defense.wiki |
| reverse tower defense runes | Bing 把 “reverse” 理解成了电话反查 / 翻译，返回 Whitepages、Reverso 等无关结果（Bing 特性）；搜索工具返回 grindnstrat.com/reverse-tower-defense-runes-guide/ 居首 |

**判断**：选品阶段（约 12 月中旬早些时候）记录的是「wiki / codes 第一页没有 Fandom / Game8 / IGN」。到 12-18，情况已变：**前排已被 6–8 个精准域名的同类 wiki 站 + 大量 codes 追踪站占满**，竞争明显比选品时激烈。好消息是多数竞品内容偏薄、更新停在 12-14～12-16，且有撞词和事实错误可以利用。

---

## 2. 竞品逐个拆解

| 竞品 URL | 覆盖范围（sitemap） | 最近更新 | 明显弱点 | 我方切入点 |
| --- | --- | --- | --- | --- |
| https://www.reverse-tower-defense.wiki/ | 英文约 42 个 URL（另有 de/es/ja/pt-BR/th 首页）；分类：guide、units、maps、items、farming、challenges、codes | sitemap：216 条停在 12-14，18 条为 12-18（Bass Booster 页） | 页面多但偏「概述」：skill tree 页不列节点，crafting 页不列配方，unit stats 页缺具体数值；codes 页停在 12-14 | 用表格给出技能树全节点、合成配方、单位能量/来源；标注核对日期 |
| https://www.reversetowerdefensewiki.online/ | 英文 17 个 URL（6 篇文章：progression、crates、bass booster、notes、review、leaderboard） | 12-16 | 首页仍写「1.5M+ Visits / 5.2K+ Favorites」（官方现为 7.18M / 26.8K），数据过时；文章多为「community-reported」「uncertain」 | 用官方 API 实时数据 + 明确来源；把不确定项单独标注而不是整页含糊 |
| https://reversetowerdefense.space/ | 英文 51 个 URL，覆盖 codes、guide、units、farming、secrets、maps、rankings、updates | 12-16 | codes 页正文把游戏写成「Reversed Tower Defense」，并称其「progress-based unlocks」；更新停在 12-16 | codes 页明确区分 Reverse / Reversed / Retro 三款同名近似游戏，附 Place ID 核对 |
| https://www.reversetowerdefense-wiki.wiki/en | 英文 45 个 URL | 12-16 | codes 页是模板占位文案（「Unlocking the Secrets of Reverse Tower Defense Codes… Learn strategies, tips, and more!」） | 直答式 codes 页 + FAQ 结构化数据 |
| https://www.reversetowerdefensewiki.wiki/ | 英文 45 个 URL | 12-16 / 12-17 | 混入与本游戏无关的页面：best tower、tower types、flash game、steam、summon a zombie horde、monster horde、roguelike；属于泛词铺页 | 只写本游戏真实机制，主题聚焦更容易获得相关性 |
| https://reversetowerdefense.wiki/ | 23 个 URL | 12-14 | 音符页摘要写「Eight hidden musical notes」，与多数来源的 10 个不符；规模小 | 音符页逐个配颜色、位置、视频时间戳，写明 10 个 |
| https://reversetowerdefenses.wiki/ | 62 个 URL（含 pt），覆盖最全，含 runes、skill tree、crate odds、nightmare、tier list | 12-18 | 使用 Astro；codes 页写「code drops still arrive in short bursts」，controls 页写在「Codes / Shop / gift UI」兑换，与 Discord 转述「不会有 codes / 没有兑换界面」矛盾 | 在 codes / FAQ 页引用官方转述并注明来源，给出群组 +20% Gold 等真实免费奖励 |
| https://reversetowerdefense.com/ | 9 个 URL | 12-17 | 页面少 | — |
| https://www.gamsgo.com/blog/reverse-tower-defense-codes | 单篇 codes + tier list | 12-18 | 内容扎实、更新及时；但属于充值导购站博客，夹带 Robux 购买推广 | 以 wiki 结构 + 站内互链 + 每日更新时间戳竞争 |
| https://www.robloxtools.net/codes/reverse-tower-defense | 单篇 | 12-17 | 列出 RETRO / FREETIX / NEW 为「Check」，容易让玩家误以为可用 | 不列未核实码，单独设「未证实 / 勿信」说明 |
| https://bloxodes.com/articles/reverse-tower-defense-musical-notes | 单篇音符攻略 | 12-16 | 单篇，缺少与 Bass Booster 合成、Maestro 徽章的完整串联 | 音符页串联 Maestro 徽章、Bass Booster 合成和 tier list |
| https://gamestouse.com / gamsgo / treyexgaming / rosenberryrooms / ofzenandcomputing（tier list） | 单篇 | 12-16～12-18 | 各家档位不一致；treyexgaming 版出现其他来源都没有的单位名（Saltglass Seer 等） | 做「双榜对照」（战役 / 无尽）并写明分歧原因 |

---

## 3. 总体切入策略

1. **事实准确度**：竞品里存在音符数量错误、游戏名混淆、过时数据、模板占位文案。我方每页标注「Last verified: 2026-12-18」并引用官方 API 数据（CCU、徽章、通行证）。
2. **codes 页差异化**：既然 0 个活跃码且官方被转述为「不会有 codes」，codes 页不要硬编；改成「状态 + 官方转述 + 真实免费奖励（群组 +20% Gold、成就、音符任务）+ 同名游戏避坑」，并保留 Active/Expired 分区结构以便日后更新。
3. **表格密度**：技能树节点、合成配方、符文、地图奖励，多数竞品没有完整表格，这是可以超越的地方。
4. **长尾优先**：`music notes`、`runes`、`crates` 三个联想词的前排以单篇博客为主，适合首日 #8–10。
5. **风险提示**：同类站数量多，首月收录与排名需要按 AnvilWiki 第 6 步诊断节奏观察；若 2–3 天后核心词仍在第二页以后，优先补长尾内页。
