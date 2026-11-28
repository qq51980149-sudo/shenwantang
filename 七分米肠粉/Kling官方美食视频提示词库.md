# Kling AI 官方美食视频提示词库（摘录存档）

来源（均为 Kling/可灵官方）：
- 官方美食专题页：https://kling.ai/topics/ai-food-video（Kling AI Team 发布，含真实成片与可复制提示词）
- 官方使用指南提示词公式：可灵 AI 使用指南（轻雀文档，docs.qingque.cn）
摘录时间：2026-11-28，小一按 Boss 指令查阅学习。方法提炼已入技能 video_prompt_craft 第八节。

## 官方公式

提示词 = 主体（主体描述）+ 运动 + 场景（场景描述）+（镜头语言 + 光影 + 氛围）
- 核心三件：主体、运动、场景；细节靠多个描述短句列举补齐。
- 主体运动不宜过于复杂，须是片段时长内能完整展现的动作。

## 美食五原则（官方专题页）

1. **贴近、填满画面**：极致特写让菜品充满画框，质感（融化、酥皮、酱汁光泽）就是整个镜头；距离杀死食欲。
2. **一个英雄动作**：全片只让一件事动——拉丝、蒸汽、淋酱、倒注、滋滋作响。点名这一个英雄动作让它扛起全片；一个可信的细节胜过整盘菜一起动。
3. **暖光 + 浅景深**：暖而柔的光与浅景深让食物发光、视线锁住英雄口。口径句：「warm appetising light, shallow depth of field」。
4. **放慢**：慢动作让食物显贵——拉伸、蒸汽、淋落都变催眠；是让普通食物片停住滑动的最易一招。
5. **真实菜品走图生视频**：菜单/外卖 listing 上的真实菜品，用它本人的照片图生视频、只提示运动，保证宣传与实物一致；画幅按投放平台原生导出（抖音/Reels 9:16），不事后裁切。

## 官方可复制提示词（6 条，英文原文）

1. 芝士拉丝（文生视频·食欲镜头）：
"Cinematic close-up food shot, a slice of hot pizza being lifted from a whole pizza, gooey melted cheese stretching in long strings, wisps of steam rising, glistening toppings and fresh basil, warm appetizing light, shallow depth of field, gentle slow motion, photorealistic and mouth-watering."

2. 汉堡蒸汽（图生视频·只写运动）：
"Steam curls and drifts slowly upward from the hot gourmet burger, gentle continuous motion, the melted cheese glistening, everything else held still, warm restaurant light, photorealistic."
（官方注：图生视频只描述动的东西，不描述菜品本身。）

3. 鸡尾酒倒注：
"Cinematic close-up of a colourful cocktail being poured over ice in a chilled glass, a citrus twist garnish, condensation beading on the glass, bright bar lighting, bubbles rising, slow motion, photorealistic and refreshing."

4. 牛排滋滋作响：
"Cinematic close-up of a steak sizzling on a hot grill, flames licking the edges, juices glistening, smoke curling up, char marks forming, warm dramatic light, shallow depth of field, slow motion, photorealistic and mouth-watering."

5. 甜点淋酱：
"Cinematic close-up of warm chocolate sauce drizzling over a stack of pancakes with melting butter, syrup cascading down the sides, a dusting of powdered sugar, soft morning light, shallow depth of field, slow motion, photorealistic and indulgent."

6. 拉面挑起（与肠粉夹起最近的同类）：
"Cinematic close-up of chopsticks lifting noodles from a steaming bowl of ramen, rich broth and a soft-boiled egg, wisps of steam rising, warm moody light, shallow depth of field, slow motion, photorealistic and comforting."

## 官方 FAQ 要点

- **提示动作、不要提示盘子**：卖点在运动与暖光；静态菜品只会生成出「一张恰好在微微动的照片」。
- **光线要暖且有方向**：侧光或逆光穿过蒸汽最开胃；平、匀的光像产品目录图。
- 文生视频的菜是生成的、不对应真实菜品，只适合氛围/片头/B-roll；凡声称是某道真实菜品的，必须用实物照片图生视频或实拍。

---

# 附：长提示词库来源（GitHub/Facebook/站点，2026-11-28 小一检索）

Boss 要求「越长越好」的优质美食提示词库，检索结果：

## GitHub 仓库（真·长提示词，生产级完整稿）
1. **flaqai/awesome_seedance_2_5**（与我们即梦 Seedance 同系，最对口）：120 条完整长稿，含模式/时长/画幅、逐段时间轴、声音设计、失败约束负面清单。美食例：《清晨面包坊 ASMR》30 秒——四段逐秒（微距压面团回弹→俯拍滑过割包扬粉→炉内膨胀开裂变金→掰开脆壳蒸汽升起停英雄画面）+ 声音只留动作声清单 + 负面（额外手指/食品穿模/烤炉变形/过量面粉/品牌文字）。
2. **flaqai/awesome-kling-4-0**（同作者）：52 条完整长稿，每条含模式、锚点、世界几何、逐时导演、表演、声音与失败约束；含 Food/travel 合集 4 条。
3. **bestimageai/awesome-minimax-h3-video-prompts**：100 条食谱式长稿，Food and beverage 类 4 条（面包工艺、面条上桌、气泡饮品微距）。

## 站点库
4. **Awesome Video Prompts（semonxue）**：8,397 条库中美食 330 条，每条带完整提示词原文+源片+所用模型，55% 为 Seedance 2.0——可按菜品/动作检索抄稿。
5. **AIVideoHub**：Kling 3.0 结构化长稿（场景/角色/动作/摄影机/音频五段式），如蜂蜜淋松饼微距（液体物理+负面：人造光泽、塑料质感、盘子滑动）。

## Facebook（实情）
FB 上没有开放的成体系美食提示词库，多为引流帖（评论关键词换链接、付费 Vault）。一例外：自称 Food Commercial Director 的作者贴出多段式「系统提示词」（9:16 竖屏冰块变食物病毒片），全文挂在其 Substack（sifuyik.substack.com）。结论：FB 只适合蹲个别作者，库还是 GitHub 与上面两个站点全。
