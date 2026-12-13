# 《咒术对决》v65 开发进度与 Codex 接手交接文档

> 最后更新：2026-12-13  
> 线上地址：`https://yiyayoh.github.io/jjk-duel/`  
> 本地研发根目录 D:\Codex\2026-12-12\https-github-com-yiyayoh-jjk-duel

---

## 开发日志 · 2026-12-13 · 接手先读

- 已重做五条悟、宿傩、乙骨忧太、虎杖 Modulo、夏油杰、生前甚尔、真人、日车宽见（higuruma）。下一位待定。仓库 work/release 是发布副本，源码在本地 work/v65/source。旧目录只用于历史证据和 game-browser.mjs。先核对远端差异，别覆盖手机降级修复。
- 真人常态与遍杀即灵体共两套模型。存活且血量降至 35% 时每局自动觉醒一次，持续 10 秒。模型室切换仅供预览。六张成稿为两张立绘、K 无为转变、U 多重魂·拨体、I 自闭圆顿裹、X 觉醒。L 改造人单独程序分镜，不能套用 U。脸部 U.mark 13。回归脚本在 work/v65 的 ma-art.ps1、ma-check.mjs、ma-mirror.mjs。
- 新增美术规则优先于下文旧例。每张先查原作话数、动画集数和对应画面，附可核对的来源，区分原作和玩法改编。先定常服，再逐张做技能。给绘图会话直接提供对应参考图并说明各图用途，确认图片确实传入。不能访问原会话时明确说明，交付可转发指令。
- 参考图优先。每张提示词只写一个镜头，简短说明保留什么、改什么。保留原作表情、动作、角度、光色和手绘线条。避免堆叠画风标签、负面词、坐标和固定三段式构图。按画面内容去重并匹配技能，逐张实测游戏裁切，展示实际截图。
- 日车模型、技能演出与庭审分别在 higuruma.js、higuruma-fx.js、court.js，脸部标记 14。已接入立绘和 K/L/U/I 四张切镜。游戏改编加入格挡和打断取证、答辩、举证及复核。保留虎杖剧情两审和甚尔免疫。回归记录见 work/v65/hg-check-v2。触屏已模拟，真机待测。
- 乙骨忧太（yuta）二次全面优化已完成：补齐造型室 3:4 常服原画立绘（`assets/yuta/showcase-keyart.webp`），替换「O · 完全显现」为漫画第 178 话仙台结界举戒新切镜（`assets/yuta/manifest-cutin.webp`）并精校银戒中心光环与横向光闪，精修 `yuta.js` 3D 脸部黑眼圈/深蓝瞳孔/分缝黑碎发及 `core.js` 淡紫咒力边缘高光（`U.mark = 8`）。

## 一、当前版本与产物快照

| 项目 | 路径 / 链接 | SHA-256 / 说明 |
|---|---|---|
| **v64 稳定基线（只读严禁改动）** | `work/v64/candidate/index.html`<br>`outputs/v64-play-flow-2026-11-08/index.html` | `5ce1e7eaaa8e8d9b4cd0d6fbf7e674a2f499087c1455f4e5beacb40c2c5c9fb4`（763 项回归证据：`work/v64/delivery-evidence.json`） |
| **v65 当前发布版（已同步推送）** | `work/v65/candidate/index.html`<br>`work/v65/source/candidate/index.html`<br>仓库 `index.html` | `bd67235ca92dfe1ea1bf6ea27cf5fd0e814e5261f86ca6ff1ff91675c61d4b53`（乙骨忧太立绘补齐 + 仙台举戒完全显现切镜 + 3D 脸发精修，保留 3a80202 手机 WebGL 降级修复） |

---

## 二、已完成角色（8 / 18）

### 1. 五条悟（`gojo`）— 完全体已完成
- **3D 建模**：`work/v65/source/teacher.js`（`core.js` `U.mark = 4/5` 双行贴图：戴眼罩 / 摘眼罩）。
- **专属机制 `<O>` 六眼解放**（2P `<6>` / 触屏「解放」键）：
  - 主动 `<O>`：清空当前咒力，触发 `gojoUnmaskActive`（开场黑布斜向扯落擦除转场 + 冰蓝辉光）。
  - 半血被动（`<= 50%` 体力）：保留咒力 + `0.35s` 无敌帧，触发 `gojoUnmaskPassive`（暗红危机边晕被冰蓝六眼十字星芒击碎）。
  - 解放加成：咒力上限 `150 → 200`、回气 `×1.65`、伤害 `+25%`、3D 模型实时摘眼罩。
- **4/4 原画 WebP**（`assets/gojo/`）：`showcase-keyart.webp`、`void-cutin.webp`、`purple-cutin.webp`、`unmask-cutin.webp`。

### 2. 两面宿傩（`sukuna` / `sukunaH`）— 完全体已完成
- **双形态 3D 建模**：`work/v65/source/sukuna.js`（`core.js` `U.mark = 6/7` 单行贴图）：
  - **一形态 `sukuna`**：涉谷篇虎杖受肉白和服（后掠粉红刺发 + 黑色后颈底剪与鬓角、四眼、额头/鼻梁/双颊/双环腕纹、深 V 交领敞胸露锁骨咒纹、黑腰带、月白和服与袴裤）。
  - **二形态 `sukunaH`**：第 238 话平安时代非人四手魔神真身（裸露强壮四臂肌肉上身、右脸苍白骨质异变面甲与四只猩红竖瞳、粉红后掠刺发、3D 立体龇牙吐舌腹部巨口、全身粗黑咒纹、炭黑腰带与宽松素白袴裤；待机下臂自然外展不遮腹口，世界斩施法时下两手胸前结阎魔天印、上手前伸定向）。
  - `#modelRoom` 造型鉴赏室支持宿傩「虎杖受肉 / 平安真身」360° 切换 +「原画立绘」切换。
- **专属机制 `<O>` 完全受肉 + 技能全面升级**：
  - 主动 `<O>`（2P `<6>` / 触屏「受肉」键）：清空当前咒力，触发 `sukunaHeianActive`（开场黑灰受肉外壳撕裂破壳转场 + 白金暗红雷光，与五条悟蓝白神性觉醒形成视觉对立）。
  - 半血被动（`<= 50%` 体力，万战剧情关除外）：保留当前咒力 + `0.35s` 无敌帧，触发 `sukunaHeianPassive`。
  - 受肉加成：咒力上限 `200 → 240`、回气 `×1.45`、全招式伤害 `+20%`。
  - 受肉技能升级：`K` → **强化解**（双道高速网格斩）、`L` → **强化捌**（广域密集交叉斩网）、`U` → **世界斩**（80 咒力 / 12 秒冷却；结印 → 腹嘴咏唱「龙鳞·反发·成双之流星」→ 第三只手定向三阶段前摇，可被打断与跳跃/冲刺闪避；黑白空间断层预警线对齐 `1.16s` 出手帧，劈出黑白反色锯齿空间断层 + 错位畸变，无视格挡并直接贯穿五条悟无下限）。
- **5/5 原画 WebP**（`assets/sukuna/`）：
  1. `showcase-keyart.webp`（`768×1024`，`#modelRoom` 原画立绘）
  2. `fuga-cutin.webp`（`1024×576`，`U · 竈·开` 及领域结束 `kamado` 复用）
  3. `shrine-cutin.webp`（`1024×576`，`I · 伏魔御厨子` 宗教恐怖感）
  4. `heian-cutin.webp`（`1024×576`，`O · 完全受肉` 主/被动双套动效）
  5. `wslash-cutin.webp`（`1024×576`，`U · 世界斩` 起手黑白瞬切刀线 + 裂口银白电离裂纹）

---

## 三、待升级角色规划表（10 / 18）

| # | key | 角色名 | U（大招） | I（领域 / 核心爆发） | 特殊形态 / 备注 |
|---|---|---|---|---|---|
| 5 | `yuji` | 虎杖悠仁 | 全力一拳 | 集中 | 涉谷/常规体术黑闪代表 |
| 6 | `megumi` | 伏黑惠 | 满象 | 嵌合暗翳庭 | 十种影法术 |
| 8 | `mahoraga` | 魔虚罗 | 远斩 | （无领域） | 适应法阵 |
| 10 | `kenjaku` | 羂索 | 涡 | 胎藏遍野 | 缝合线特写 |
| 12 | `jogo` | 漏瑚 | 极之番·隕 | 盖棺铁围山 | 火焰/火山特效 |
| 13 | `yorozu` | 万 | 真球 | 三重疾苦 | 虫铠 + 构筑术式 |
| 15 | `kashimo` | 鹿紫云一 | 雷击 | 幻兽琥珀 | 电磁爆发形态 |
| 16 | `yuki` | 九十九由基 | 星之怒 | 黑洞 | 虚拟质量 |
| 17 | `choso` | 胀相 | 血星磊 | 赤鳞跃动·载 | 赤血操术 |
| 18 | `dabura` | 达布拉 | 光速 | 暗与光的异界 | 原创/拓展角色 |

---

## 四、Codex 接手必守红线与工程规范

### 1. 目录与文件铁律
- **绝对禁止改动**：`work/v64/` 目录、`outputs/` 历史发布目录、以及用户真实浏览器存档。
- **v65 自包含源码位置**：`work/v65/source/`（`base.html`、`core.js`、`head.js`、`tailor.js`、`teacher.js`、`sukuna.js`、`pose.js`、`studio.html/css/js`、`ui.cjs`、`build.cjs`、`assets/<char>/*.webp`）。
- **双份图片同步**：新增原画 WebP 必须**双份写入** `work/v65/source/assets/<char>/` 和 `work/v65/assets/<char>/`（`quality=90~92, method=6`；16:9 切镜 `1024×576`，3:4 立绘 `768×1024`）。
- **双份产物同步**：编译产出 `work/v65/source/candidate/index.html` 后，**必须覆盖同步**到 `work/v65/candidate/index.html`。
- **仓库保持洁净**：除用户明确要求维护的交接文档外，不要把临时脚本、预览截图、测试目录提交进 `yiyayoh/jjk-duel`；**未经用户明确同意不推送 GitHub**。

### 2. 美术与切镜制作铁律（路线 B + C 混合架构）
1. **先查官方设定再开工**：改任何角色 3D 模型或写 GPT 出图提示词前，务必核对原著漫画/动画的准确服装、发型、手印与经典名场面分镜，严禁凭空编造平淡微笑或通用模板。
2. **斜切条构图安全区**：
   - 左侧原画可视区为向右上倾斜的宽条：`x ∈ [0, 959]`，上边 `y_top: 320 → 260`，下边 `y_bot: 680 → 620`（高 `360px`，可视宽高比约 `2.4:1～2.5:1`）；右侧为斜白分割线 + 黑底毛笔大字招式名（已校准居中 `tx = 1248`）。
   - 横图铺满，无文字、水印、UI、黑边。纵向 22%～78% 仅用于检查裁切。按原镜头决定人物位置，逐图调整游戏取景。
3. **每名角色原画配置**：
   - 常规角色 3 张：`#modelRoom` 立绘（3:4）+ `U` 大招切镜（16:9）+ `I` 领域/爆发切镜（16:9）。
   - 双形态角色（如五条悟、宿傩、真人等）：额外配 `<O>` 变身切镜（16:9，支持主动/半血被动差异化动效）及替换大招独立切镜。

### 3. 代码防坑指南
- **`build.cjs` 模板字符串防坑**：`build.cjs` 注入代码位于 JS 模板字符串 `` `...` `` 内，**严禁在内部写未转义的反引号 `` ` ``**，字符串拼接一律用 `'...' + expr`。
- **`core.js` 脸部贴图 `U.mark` 编号**：
  - 当前已占用：`4/5` = 五条悟戴/摘眼罩（双行贴图）、`6` = 宿傩一形态（单行贴图）、`7` = 平安真身（单行贴图）。
  - **切勿破坏 `(mark==4.||mark==5.)` 的双行 UV 判定**；新角色若要独立高精脸部贴图，请从 `8` 顺延编号。
- **`build.cjs` 模块拼接顺序**：`['core','head','tailor','teacher','sukuna', ...新角色模块, 'pose']`。
- **动效必须尊重 `RM`（减弱动态模式）**：震屏、缩放冲击、高频微震在 `RM === true` 时需降级为静态平滑展示。

### 4. 编译、无头验证与发布标准流程（Windows PowerShell 5.1）
- **编译并同步产物**：
  ```powershell
  Push-Location 'work\v65\source'; node build.cjs; $ec = $LASTEXITCODE; Pop-Location; if ($ec -ne 0) { exit $ec }; Copy-Item 'work\v65\source\candidate\index.html' 'work\v65\candidate\index.html' -Force
  ```
- **无头浏览器验收**：
  - 统一通过工作区根目录 `work/game-browser.mjs` 驱动无头 Chrome（传环境变量 `JJK_SOURCE` 指向 `work/v65/candidate/index.html` 与临时 `JJK_TEST_RUN`）。
  - 冻结 `window.__noRaf = true` 手动截帧时，**必须调用 `draw(G.time)`**（不可无参 `draw()`，否则时间 `t` 为 `undefined` 导致渐变 `NaN`）。
  - 每次改 3D 模型或接新原画切镜后，必须**亲自审看截出的 PNG**（存入 `work/v65/preview/`），确认无 Z-fighting、无穿模、无脸/手裁切、无文字贴边；跑完必须删除临时 `work/<JJK_TEST_RUN>` 目录。
- **GitHub Pages 发布前核验**：
  1. 确认 `work/v65/candidate/index.html` 不包含 `window.__T` 与 `__noRaf` 测试注入；
  2. 推送后查询 `https://api.github.com/repos/yiyayoh/jjk-duel/actions/runs?per_page=3` 等待 `pages build and deployment` 变为 `completed / success`；
  3. 拉取 `https://yiyayoh.github.io/jjk-duel/` 与防缓存 `?v=65-<7位sha>` 校验线上 SHA-256 与本地完全一致，并跑无头静音烟雾测试确认 0 未捕获异常。
