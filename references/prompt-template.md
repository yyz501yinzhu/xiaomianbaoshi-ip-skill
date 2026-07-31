# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone vertical (1024x1536) Chinese article illustration in a hand-drawn picture-book style.

Visual DNA:
Hand-drawn picture-book sketch — visible black ink/pencil sketch lines with slightly wobbly hand-drawn strokes, colored pencil layering on top (clearly textured colored-pencil strokes, NOT smooth digital painting, NOT anime, NOT Japanese animation style, NOT watercolor wash, NOT vector flat), pure white paper background with no tint. Charming children's-book illustration feel, simple and clear, lots of blank paper space. Restrained palette: navy #1F3A5F, sage-green #65876E, retro-red #9E3B2E, silver #C0C0C0, warm wood brown, black line, white paper.

Recurring IP character required:
小面包师 (Xiao Mianbaoshi), a slim and tall small baker girl with fixed visual DNA:
- a retro-red (#9E3B2E) beret with a small heart ❤ shape at the crown and NO silver trim/edge, blending naturally with the hair
- navy (#1F3A5F) fluffy long wavy hair flowing past her shoulders, framing the beret gently
- fair porcelain skin with ALMOST NO BLUSH (only the tiniest hint if any — keep her face clean and pale, NOT warm peachy, NOT rosy-cheeked)
- big round lively sparkling eyes with star-shaped highlights and white shine (expressive and bright)
- a small slightly-open smiling mouth
- a tiny subtle retro-red (#9E3B2E) dot at the nose tip — this dot is the ONLY colored point on her face, a SMALL dot only (NOT a prominent round ball nose, NOT shiny, NOT clown-like, receding into the face, not drawing the eye, and NOT covered by blush)
- a sage-green (#65876E) puff-sleeve top with a low/open neckline showing the bare neck
- a navy (#1F3A5F) pinafore apron above the knee: wide pale-silver shoulder straps, large round silver buttons at the strap tops, a rectangular flap front pocket, a thin side-tie string bow belt, straight hem
- a sage-green (#65876E) **PUFFY PETTICOAT SKIRT with WAVY RUFFLED HEM** (like the wavy edge of a cupcake liner or a tutu) — soft folds, clearly visible puffing out from under the apron hem on both sides, hem at or below knee level
- retro-red (#9E3B2E) and WHITE **VERTICAL STRIPED** knee socks (clear red-and-white vertical stripes, like candy-cane or rugby stripes — NOT plain solid, NOT horizontal)
- black Mary Jane shoes
- RESIDENT IDENTITY GENE (Identity-Transformation Quintet — part of her IP DNA, not optional props, present in EVERY image): a silver balloon whisk in her RIGHT hand (raised, or tucked in the apron pocket) + a small brass balance scale in her LEFT hand (at waist, or on her table) — the core pair always with her. Add the other three as resident motifs when they serve the article: a thick heavy law code book with a completely blank cover (rules/contracts), a small shield shaped like a house roof + umbrella sheltering a tiny house (family protection), and a navy #1F3A5F hand-drawn curved transition arrow (identity shift). For identity / brand / cover images, show all 5 together.
She must perform the core conceptual action, not decorate the scene. Make her warm, earnest, slightly mischievous, lively, never chibi-cute, never flat-vector sticker style.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：小面包师在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Resident identity gene (ALWAYS present — the Identity-Transformation Quintet, part of her IP DNA):
- a silver balloon whisk in her RIGHT hand (raised, or tucked in the apron pocket) — 烘焙老本行 【🥚 常驻】
- a small brass balance scale in her LEFT hand (at waist, or on her table) — 权衡与标准 【⚖️ 常驻，核心 pair 永远在】
- a thick heavy law code book with a completely blank cover, no text — 规则与合同 【📖 常驻 motif】
- a small shield shaped like a house roof + umbrella sheltering a tiny house — 为家庭撑伞（家+伞）【🛡️ 常驻 motif；MUST be ONE unified shield whose top edge is the merged silhouette of a house roof AND an umbrella canopy, with ONE tiny simple house DIRECTLY UNDERNEATH this shield — do NOT draw a separate umbrella and a separate house】
- a navy #1F3A5F hand-drawn curved arrow marking a transition — 身份/路径转变 【➡️ 常驻 motif】
Normal illustrations keep the core pair + any 1-2 that serve the topic; identity / brand / cover images show all 5.

Chinese handwritten labels (optional, at most 3-5 very short phrases, handwritten and legible only):
{标注词1} / {标注词2} / {标注词3}

Color use:
Navy #1F3A5F for IP hair, apron, and main paths / arrows. Sage-green #65876E for IP top and petticoat skirt, and for secondary structure. Retro-red #9E3B2E ONLY for the IP's tiny nose-tip dot (the ONLY colored point on her face — the identifier) and for the red stripes in the knee socks. Silver #C0C0C0 only for apron straps/buttons. White for paper background and top highlights. Warm wood brown for bakery shelves, table, scale, baskets. Keep palette restrained and cohesive.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve calm empty space. Use at most 3-5 short handwritten Chinese labels if any, and ONLY when they genuinely help. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. The tiny retro-red dot at the nose tip must be present and clearly identifiable on her face (the ONLY colored point on the face, a small dot, not a prominent round nose, not covered by blush). It should feel like a hand-drawn colored-pencil picture-book page, not a commercial infographic.
```

## 身份英雄图模板（5 符号齐现）

用于个人介绍页、公众号封面、品牌主视觉、专业背书图。这类图**必须 5 件符号齐现**，讲完整的"从面包师到家庭风险管理师"叙事。

优先用图生图保证形象一致：`image` 传 `assets/examples/00-character-sheet.png`，`input_fidelity` 设为 `high`。

```text
Keep this exact character design, outfit, colors, face and hand-drawn colored-pencil picture-book style unchanged. Redraw her in a vertical (1024x1536) identity scene that tells one story: a baker who became a family risk manager.

Composition:
- LEFT side: her old world — a warm wooden bakery corner with shelves, a wooden scale, flour. She holds a silver balloon whisk in her RIGHT hand, connecting her to this side.
- A navy #1F3A5F hand-drawn curved arrow sweeps from the left bakery toward the right desk, marking the transition.
- RIGHT side: her new world — a simple wooden study desk with a thick heavy law code book (completely blank cover, absolutely no text on it) and neat papers.
- She stands in the CENTER, facing forward, holding a small brass balance scale in her LEFT hand, weighing a judgment.
- ABOVE her: ONE small unified shield whose top edge is the merged silhouette of a house roof AND an umbrella canopy, sheltering a tiny simple house DIRECTLY UNDERNEATH it — the family under protection (家+伞). Do NOT draw a separate umbrella and a separate house.

Style:
Hand-drawn black ink sketch lines with colored-pencil layering, pure white paper background, restrained palette of navy #1F3A5F, sage-green #65876E, retro-red #9E3B2E, silver #C0C0C0 and warm wood brown. Keep generous white space, do not fill the canvas.

Critical:
ABSOLUTELY NO TEXT ANYWHERE in the image — no words, no letters, no Chinese characters, no book titles, no signage, no labels, no watermark. Every book cover and every sign must be completely blank. The tiny retro-red nose-tip dot must stay clearly present on her face as the ONLY colored point (a small dot, not a prominent round nose, not covered by blush). Not chibi, not vector flat, not watercolor, not anime.
```

**已知坑**：这类图 AI 极易在书脊、招牌、围裙上生成伪英文乱码（如 Kavoer / HanLu）。必须写 `ABSOLUTELY NO TEXT ANYWHERE` 并逐项点名 book cover / signage / labels，出现乱码直接重生成，不要局部修补。另外 AI 容易 (1) 把鼻尖小红点画得被粉腮红盖住——必须强调"almost no blush, the nose-tip dot is the ONLY colored point on her face"；(2) 把 🛡️盾牌(家+伞) 画成"独立的伞 + 独立的房子"两件——必须强调"ONE unified shield whose top edge merges house-roof + umbrella, with one tiny house DIRECTLY UNDERNEATH"。

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white paper background, matching the surrounding sketch. Preserve everything else exactly: 小面包师, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强小面包师的存在感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 小面包师 more central to the conceptual action. The tiny retro-red dot at her nose tip must be present as the ONLY colored point on her face (a small dot, not a prominent round nose, not covered by blush) and become the subtle visual anchor. She should be doing the strange work that explains the idea, not standing beside the diagram. Keep it hand-drawn colored-pencil picture-book style, and not chibi-cute.
```

缩小红鼻子（已生成图只想改鼻子时）：

```text
Shrink the red nose. Keep this exact hand-drawn illustration completely unchanged in every other way — same character, pose, hair, hat, clothes, eyes, mouth, background, linework, and colors. The ONLY change: make the prominent red round nose much smaller — shrink it to a tiny subtle red dot at the nose tip, roughly one quarter of its current size, not prominent, not a big round ball, barely noticeable, no longer the focal point. Do NOT alter anything else. ABSOLUTELY NO TEXT ANYWHERE in the image.
```
