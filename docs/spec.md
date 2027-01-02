# 足球战术板 App 规格

2026年12月31日 · @Joe Huang

## 概述

一款给业余球队和教练用的足球战术板 App：支持 5、7、8、11 人制球场，可一键套用经典战术，每个账号管理自己的球队和球员档案，再把球员拖上场排阵。界面原型见 [足球战术板](https://claude.ai/artifact/PoQdW86b5xx72Uu2jBb2hJ)。

定位：第一阶段服务业余球队，资料全部存在本机；长期目标是让职业球队教练也能用。职业队的球员监测已有成熟系统（如 Teamworks AMS、Catapult），本 App 对职业队的价值在战术板、对手档案和比赛检讨；球员状态只做轻量版，并提供 CSV 导入导出对接现有系统，不与它们正面竞争。

**v1 目标**

- 在手机和电脑上快速排阵、画跑位与传球路线
- 内置常用阵型与经典战术模板，可套用后再修改
- 账号下管理多支球队、球员档案（位置、类型、身体条件）
- 保存、复制、分享战术方案

**v1 不做**

- 比赛视频分析与数据统计（属于独立专案，另见视频分析系统规格）
- AI 战术助手（自动排阵、站位建议）：移到后期，v1 到 v5 不做
- 多人实时协作编辑同一块战术板
- 动画回放（逐帧演示跑位），列入 v2

## 版本分期：免费版与付费版

分两个阶段走。先用不连数据库的免费版验证「战术板本身好不好用」，验证过了再开数据库做付费版。

| | 免费版（POC，现在这版） | 付费版（之后） |
| --- | --- | --- |
| 存储 | 浏览器本地，无账号、无服务器 | 账号 + 云端数据库，多装置同步 |
| 战术板 | 完整：4 种赛制、阵型、24 个经典战术模板、跑位 / 传球 / 盘带 / 圆圈 / 区域 / 画笔、弧线、线条颜色、撤销重做、缩放 | 同左，另加动画回放 |
| 场上对手 | 有：可显示/隐藏一队对方球员，方便画逼抢与防守站位 | 同左 |
| 球员 | 只有号码和姓名，可拖替补换人 | 完整档案：位置细分、惯用脚、身高体重、能力评分、备注 |
| 球队 | 单一队伍（我方 + 场上对手） | 多支球队、队徽、主客场球衣 |
| 对手档案 | 无 | 对手建档、常用站位、重点球员、交手战绩、赛前简报 |
| 比赛记录 | 无 | 比赛资料、关键事件、检讨页、球员统计 |
| 球员状态 | 无 | 定期测量、状态问卷、可用状态、趋势图 |
| 资料迁移 | JSON 备份导出导入 | 登录后把本机资料上传到账号 |

免费版的取舍逻辑：**球员档案、对手档案、比赛记录、球员状态这四个模块的价值全部来自「资料累积」，没有数据库就没有意义**，所以干脆全部留到付费版。免费版只保留不依赖资料累积的部分——把阵型排出来、把跑位画出来。

数据模型上，免费版的球员对象仍然保留 `pos`、`note` 等字段的位置（值为空），付费版打开编辑界面即可，不需要迁移。

## 用户与使用情境

主要用户是球队管理者（教练、队长），每个账号可建立和管理自己的球队。

| 角色 | 能做什么 |
| --- | --- |
| 球队管理者 | 建立球队、登记球员、编辑阵型与战术、分享方案 |
| 球员（v2） | 受邀加入球队，查看战术与自己的站位 |
| 访客 | 不登录也能用战术板，方案只存在本机 |

典型流程：

1. 注册登录，建立球队（名称、队徽、球衣颜色、常用赛制）
2. 登记球员：姓名、背号、位置、球员类型，可选填身体数据
3. 新建战术方案：选赛制和阵型，或套用经典战术模板
4. 从名单把球员拖到场上位置，画跑位和传球线
5. 保存方案，赛前分享给队员

## 功能需求

共七个模块：战术板、战术模板、球队与球员、对手档案、比赛记录、账号、球员状态记录。

### 1. 战术板

- 赛制：5 人制（20×40 m，五人制罚球区弧线）、7 人制（36×55 m）、8 人制（45×65 m）、11 人制（68×105 m），球场标线按比例绘制
- 每种赛制提供常用阵型，选阵型后球员自动就位
- 拖动球员与足球；可显示或隐藏对手
- 画线工具：跑位线（实线箭头）、传球线（虚线箭头）、盘带线（波浪箭头）、圆圈、区域标示；点线条可删除，拖中段可弯成弧线，颜色可选
- 线条端点与足球锚定在球员身上：记住球员编号和相对他的偏移，改阵型或拖动球员时跟着走；画在空位上的端点（例如传中落点、倒三角回传的起点）保持自由，不吸附
- 撤销、重做、清除（线条与画笔一起清掉）、重置站位；当前画面自动保存在本机。画笔：随手画临时标记来讨论怎么进攻，不保存。我的战术：把排好的阵型和路线存成「战术一」「战术二」……，可改名、载入、覆盖、删除、设为最爱并只看最爱
- 一个方案可有多个「画面」（例如 进攻定位球、防守站位），v2 可串成动画

### 2. 经典战术模板

套用后会设定阵型、球员站位、足球位置和示意箭头，用户可再修改。模板按当前赛制筛选，选 7 人制就只看到 7 人制的模板，套用后不会跳回 11 人制。v1 内置 11 人制模板如下，5 / 7 / 8 人制各 3 个（每类一个）已在原型中实现。

| 分类 | 模板 | 英文术语 | 阵型 | 要点 |
| --- | --- | --- | --- | --- |
| 组织推进 | 4-4-2 平行站位 | Flat 4-4-2 | 4-4-2 | 两条四人线保持紧凑，攻守平衡 |
| 组织推进 | 后场组织出球 | Playing out from the back | 4-3-3 | 中卫拉开、后腰回撤，短传吸引逼抢后推进 |
| 组织推进 | 长传冲吊 | Route One | 4-4-2 | 长传找高大中锋争第一点，其他人抢第二落点 |
| 组织推进 | 内收边后卫 | Inverted full-back | 4-3-3 | 边后卫持球时内收到后腰位置，中路多一人 |
| 组织推进 | 中路渗透 | Short passing & through ball | 4-2-3-1 | 后腰找前腰，前腰直塞中锋身后 |
| 进攻手段 | 两翼齐飞 | Wing play & crosses | 4-4-2 | 边前卫沿边线推进后传中，双前锋包抄 |
| 进攻手段 | 边后卫前插 | Overlapping full-back | 4-3-3 | 边锋内切，边后卫从身后套上传中 |
| 进攻手段 | 倒三角回传 | Cut-back | 4-3-3 | 边锋突破到底线，贴地回传给后插上的队友 |
| 进攻手段 | 第三人跑动 | Third-man run | 4-3-3 | A 传 B 吸引防守，C 前插接 B 的一脆出球 |
| 进攻手段 | 强侧超载 | Overload to isolate | 4-3-3 | 一侧堆人吸引防守，转移给弱侧边锋单打 |
| 进攻手段 | 伪九号 | False nine | 4-3-3 | 中锋回撤带走中卫，两翼斜插身后 |
| 防守转换 | 高位逼抢 | High press / Counter-press | 4-3-3 | 防线压上封堵出球，丢球后 5 秒内就地反抢 |
| 防守转换 | 压迫陷阱 | Pressing trap | 4-3-3 | 放空对方边后卫，球一到就包夹 |
| 防守转换 | 低位防守 | Low block | 4-4-2 | 全队退到禁区前沿，两条线收窄 |
| 防守转换 | 防守反击 | Counter-attack | 4-4-2 | 整体后撤，断球后直塞身后 |

后续可补：盒型中场（Box midfield，3-2-4-1）、剩余防守（Rest defence）、战术犯规位置提示，以及肩部（Half-spaces）、防守高度等半透明区域标示。

用户可把自己的方案另存为「我的模板」。

### 3. 球队与球员

> 本节整节属于**付费版**。免费版的名单只有号码和姓名，以及拖替补上场换人。

- 一个账号可建立多支球队：名称、队徽、主客场球衣颜色、常用赛制
- 球员档案：
  - 必填：姓名、背号
  - 位置：门将 / 后卫 / 中场 / 前锋，可再细分（中卫、边后卫、后腰、前腰、边锋、中锋）
  - 备注：教练自由填写球员特点与适合的打法（例如 速度快适合打身后、左脚传中好）。固定的「球员类型」标签暂不做，主流足球数据也没有这项记录
  - 惯用脚：左 / 右 / 双脚
  - 可选：身高、体重、能力评分（速度、力量、技术、传球、射门、防守，1–5 分）
- 名单页可按位置、类型筛选；把球员从名单拖到战术板上。换人支持两种操作：拖号码到场上球员或名单里另一行；或先点一个号码再点另一个
- 场上球员圆点显示背号，下方显示姓名，悬停或长按可看备注

### 4. 对手档案

> 本节属于**付费版**。免费版场上仍可显示一队对手球员（用来画逼抢和防守站位），但不做对手建档。

- 可建立多支对手球队（例如 对手 A、B、C），与自己的球队分开管理
- 记录对手的常用阵型与站位：直接保存成战术板方案，标注「主场常用」「领先时」「落后时」等情境
- 重点球员：姓名、背号、位置、类型、特点备注（例如 左脚任意球强、速度快爱打身后），可标星
- 对手页汇总：与该队的历史战绩、他们的进球者、我方针对性方案
- 赛前一键调出：对手常用站位 + 重点球员 + 上次交手记录

### 5. 比赛记录

> 本节属于**付费版**。

比赛只记关键事件，不追踪每一脚出球，赛后容易填完、方便检讨。

- 比赛基本资料：日期、对手、赛制、主客场、比分、首发阵型（连结战术板方案）、出场名单
- 事件类型：进球、助攻、射门、关键进攻（例如 突破制造机会）、重大失误（例如 回传失误导致失球）、失球、黄牌 / 红牌、换人
- 每个事件记：时间（分钟）、球员、类型、备注；进球可连结助攻者
- 对手的进球也要记进球者，自动累计进该对手的重点球员
- 球员统计：出场次数、进球、助攻、重大失误，可按赛季或对手筛选
- 检讨页：按时间轴显示单场事件，旁边可附一张战术板画面说明失球或进球过程
- 录入方式：赛后在手机上逐条填写；v1.1 提供比赛中的快速记录模式（大按钮：进球 / 助攻 / 失误）

### 6. 账号与分享（后期阶段）

- 邮箱或手机号注册，支持 Google / Apple 登录
- 未登录也能使用战术板，资料存在本机，登录后可上传
- 方案可生成只读分享链接；v2 支持邀请球员加入球队查看

### 7. 球员状态记录

> 本节属于**付费版**。

职业球队用专门的运动员管理系统追踪状态，例如 [Teamworks AMS](https://explore.teamworks.com/ams-for-pro-soccer) 集中记录健康问卷、训练负荷（含 GPS）、伤病与康复进度；[Catapult](https://www.catapult.com/?p=3051) 用穿戴设备记录冲刺距离、最高速度、高速跑动次数，并为每名球员建立基准值，用于选人和伤后复出判断。业余球队没有 GPS 设备，本 App 做手动录入的轻量版；职业队继续用自己的监测系统，本 App 通过 CSV 导入关键指标（可用状态、疲劳度），只用来辅助选人。

- 定期测量（每次训练或每周）：日期、体重、30 米冲刺时间、最高速度、立定跳远或纵跳，项目可由教练自定义
- 状态问卷（球员自评 1–5 分）：疲劳、肌肉酸痛、睡眠、心情；v2 由球员在自己的账号填写
- 可用状态：可上场 / 有伤 / 观察中 / 请假，附伤病备注与预计复出日期
- 趋势图：每项数据随时间的折线，与该球员自己的平均值对比，明显下降时标黄提醒
- 选人时：名单上每位球员旁显示状态颜色，有伤者默认不能拖上场
- v2 可接入运动手环或手机 GPS 数据

```sql
CREATE TABLE player_measurements (
  id UUID PRIMARY KEY,
  player_id UUID REFERENCES players(id),
  measured_on DATE NOT NULL,
  metric TEXT NOT NULL,        -- weight_kg / sprint_30m_s / top_speed_kmh / fatigue / soreness / sleep / mood ...
  value REAL NOT NULL,
  note TEXT
);

CREATE TABLE player_availability (
  id UUID PRIMARY KEY,
  player_id UUID REFERENCES players(id),
  status TEXT CHECK (status IN ('available','injured','doubtful','absent')),
  since DATE, expected_return DATE, note TEXT
);
```

## UI 主题与界面结构

主题定为「草坪战术白板」：球场本身就是画面主角，绿色条纹草坪 + 白色标线，周围是简洁的浅色（夜间为深墨绿）面板。可交互原型见 [足球战术板](https://claude.ai/artifact/PoQdW86b5xx72Uu2jBb2hJ)。

| 元素 | 规格 |
| --- | --- |
| 草坪 | 两种绿色条纹 #33924B / #2B8140，外框深绿 #1B5428 |
| 页面底色 | 日间 #EEF2EA，夜间 #0E1611 |
| 主色（按钮选中） | 草绿 #1F7A37（夜间 #3FAE5C） |
| 线条 | 跑位：白色实线箭头；传球：黄色 #FFD23F 虚线箭头 |
| 球员 | 球衣色圆点 + 白边 + 背号；门将用黄色或青色区分 |
| 字体 | 中文 Noto Sans SC；背号与数字 Barlow Condensed |
| 触控 | 按钮与可点区域至少 44 px，球员可直接用手指拖动 |

主要页面（手机底部导航，电脑左侧导航）：

1. **战术板**：三栏布局。左侧设置栏（赛制、战术模板、阵型、球衣颜色）可收起，手机上是从左滑出的抽屉；中间是球场和三层工具条（第一层：设置、名单；第二层：移动、跑位、传球、盘带、圆圈、区域、画笔，画线的都带该线型的图示；第三层：撤销、重做、清除）。「清除」一键清掉线条与画笔标记；右侧球员名单（分首发和替补）同样点开才显示，不和球场挤在一起。按住号码拖到场上球员身上即可换人，手机上可先点号码再点场上球员
2. **我的球队**：球队资料、球员名单卡片（背号、位置、备注、当前状态）
3. **对手**：对手列表 → 对手详情（常用站位缩图、重点球员、交手战绩）
4. **比赛**：比赛列表 → 单场记录（比分、事件时间轴、检讨备注）
5. **统计**：球员进球、助攻、失误排行，可按赛季或对手筛选

## 数据模型与 API

第一阶段不做账号和服务器，资料全部存在本机（浏览器 IndexedDB），并提供 JSON 备份导出、导入。下面的表结构先用于本机存储，上线时再搬到 PostgreSQL + REST API（FastAPI 或 Go），战术板画面以 JSON 存储，球员和比赛事件用关系表，方便统计。自己的球队和对手球队共用 teams 表，用 `kind` 区分。

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY, email TEXT UNIQUE, name TEXT, created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE teams (
  id UUID PRIMARY KEY,
  owner_id UUID REFERENCES users(id),
  kind TEXT CHECK (kind IN ('own','opponent')),
  name TEXT NOT NULL, badge_url TEXT,
  home_color TEXT, away_color TEXT,
  default_format SMALLINT CHECK (default_format IN (5,7,8,11)),
  notes TEXT
);

CREATE TABLE players (
  id UUID PRIMARY KEY,
  team_id UUID REFERENCES teams(id),
  name TEXT NOT NULL, jersey_no SMALLINT,
  position TEXT CHECK (position IN ('GK','DF','MF','FW')),
  detail_position TEXT,        -- CB / LB / DM / ST ...
  -- 球员特点写在 notes，由教练自由填写
  foot TEXT CHECK (foot IN ('L','R','B')),
  height_cm SMALLINT, weight_kg SMALLINT,
  ratings JSONB,               -- {"speed":4,"strength":3,...}
  is_key BOOLEAN DEFAULT false, -- 对手重点球员
  notes TEXT, active BOOLEAN DEFAULT true
);

CREATE TABLE tactics (
  id UUID PRIMARY KEY,
  team_id UUID REFERENCES teams(id),
  name TEXT NOT NULL,
  format SMALLINT, formation TEXT,
  context TEXT,                -- 主场常用 / 领先时 / 落后时
  frames JSONB NOT NULL,       -- [{players:[{player_id,x,y}], ball:{x,y}, lines:[...]}]
  is_template BOOLEAN DEFAULT false,
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE matches (
  id UUID PRIMARY KEY,
  team_id UUID REFERENCES teams(id),
  opponent_id UUID REFERENCES teams(id),
  played_on DATE, format SMALLINT, venue TEXT CHECK (venue IN ('home','away','neutral')),
  goals_for SMALLINT, goals_against SMALLINT,
  tactic_id UUID REFERENCES tactics(id),
  review_notes TEXT
);

CREATE TABLE match_lineups (
  match_id UUID REFERENCES matches(id), player_id UUID REFERENCES players(id),
  starter BOOLEAN, minutes SMALLINT,
  PRIMARY KEY (match_id, player_id)
);

CREATE TABLE match_events (
  id UUID PRIMARY KEY,
  match_id UUID REFERENCES matches(id),
  minute SMALLINT,
  type TEXT CHECK (type IN ('goal','assist','shot','key_attack','major_error','conceded','yellow','red','sub')),
  player_id UUID REFERENCES players(id),     -- 可为对手球员
  related_event_id UUID REFERENCES match_events(id),  -- 助攻指向进球
  tactic_frame JSONB,          -- 可选：附一张战术板画面说明过程
  note TEXT
);
```

主要 API（Base `/api/v1`）：

| 资源 | 接口 |
| --- | --- |
| 球队 | `GET/POST /teams?kind=own\|opponent`，`GET/PATCH/DELETE /teams/{id}` |
| 球员 | `GET/POST /teams/{id}/players`，`PATCH/DELETE /players/{id}` |
| 战术方案 | `GET/POST /teams/{id}/tactics`，`GET/PATCH /tactics/{id}`，`POST /tactics/{id}/share` |
| 模板 | `GET /templates?format=11`（系统内置 + 我的模板） |
| 比赛 | `GET/POST /teams/{id}/matches`，`GET/PATCH /matches/{id}` |
| 比赛事件 | `POST /matches/{id}/events`，`PATCH/DELETE /events/{id}` |
| 统计 | `GET /teams/{id}/stats/players?season=2026&opponent_id=…` |
| 对手简报 | `GET /teams/{id}/brief`（常用站位 + 重点球员 + 交手记录） |

## 平台选择

建议先做 PWA（可安装到手机主屏幕的网页应用），一套代码同时支持 iPhone、Android、平板和电脑。战术板以拖拽和画图为主，网页技术完全够用，原型已证明可行。需要上架应用商店时，再用 Capacitor 把同一套网页包成 iOS / Android App。

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| PWA 网页应用（建议） | 一套代码跨所有系统；发链接就能用；更新不用审核 | iPhone 上推送通知等功能较受限 |
| PWA + Capacitor 打包 | 沿用网页代码，可上架应用商店 | 多一层打包与上架维护 |
| 原生或 Flutter App | 手感与性能最好 | 开发量大，网页版要另做 |

## 数据格式对齐

比赛事件与坐标对齐 StatsBomb 开放数据的格式，日后导入英超等外部数据、或导出给分析工具时不必转换。

- 事件类型对照：进球 → Shot（outcome = Goal）；射门 → Shot；助攻 → Pass 的 goal\_assist 标记；重大失误 → Error / Miscontrol / Dispossessed；黄红牌 → Foul Committed 或 Bad Behaviour 的 card 字段；换人 → Substitution
- 坐标：App 内部存 0–1 的相对坐标，导出时换算成 StatsBomb 的 120 × 80 球场坐标
- 球员位置名称沿用 StatsBomb 的位置表（Goalkeeper、Right Back、Center Forward 等），界面显示中文
- 比赛事件表增加 `period`（上下半场、加时）和 `second` 字段，与外部数据一致

## 扩展方向

### 外部比赛数据（例如 英超）

有免费方案可以先试，正式产品若要阵容、事件等细节就需付费。

| 来源 | 免费内容 | 付费 |
| --- | --- | --- |
| [football-data.org](https://www.thestatsapi.com/blog/football-data-org-free-tier-limits-2026) | 12 个赛事（含英超），赛程、比分、积分榜，每分钟 10 次请求，比分有延迟 | 阵容、换人、红黄牌、比赛统计需付费 |
| [API-Football](https://www.api-football.com/pricing) | 每天 100 次请求，所有赛事，可用赛季有限 | Pro 每月 16 美元（每天 7,500 次），未含税 |
| [StatsBomb 开放数据](https://github.com/statsbomb/open-data) | 指定赛事的完整事件、阵容和部分 360 数据（JSON） | 免费供研究使用，需注明来源；商用条款要看其 LICENSE |

建议：v2 先接 API-Football 免费方案，显示英超赛程与比分；StatsBomb 开放数据用来做「经典比赛战术」示范。

### AI 战术助手（暂不做，属于另一专案）

以下只作日后参考，不在 M1–M6 范围内。市面已有类似功能：[SoccerBoard Tactics AI](https://mwm.ai/apps/soccerboard-tactics-ai/6762029244) 可按「高位逼抢」等描述自动排阵并说明原因，也能对现有站位给出最多三条调整建议；[AI Soccer Assistant](https://apps.apple.com/app/id6756741971) 提供战术板、阵型分析与问答，Pro 每月 4.99 美元。

我们的做法：后端把球队名单（位置、类型、能力评分）、对手档案和用户的要求整理成 JSON，调用大模型 API，模型返回阵型、每位球员坐标、跑位线和文字说明，直接画在战术板上。

- API Key：先由用户在设置里填入自己的 Key（例如 Claude API），费用由用户自付；之后可改为平台统一提供、按次数收费
- 功能：「帮我排阵」「针对对手 A 怎么打」「检查我的站位」「赛后根据事件记录给出检讨建议」
- 输出格式固定为 JSON Schema，保证能还原成战术板画面

## 竞品对照：SoccerBoard Tactics AI

[SoccerBoard Tactics AI](https://mwm.ai/apps/soccerboard-tactics-ai/6762029244) 是最接近的 iPhone / iPad 战术板（一次性付费、数据只存本机）。它在画图工具和 AI 上较强；本 App 的差异在对手档案、比赛记录、替补换人和球员状态，这些它都没有。

| 功能 | SoccerBoard | 本 App 现状 | 建议 |
| --- | --- | --- | --- |
| AI 自动排阵（按「高位逼抢」等描述） | 有 | 无 | 暂不做，属于另一专案 |
| AI 检查站位，最多 3 条调整建议，一键套用 | 有 | 无 | 暂不做，属于另一专案 |
| 规则提示：阵型宽度、线间距离、边路人数优势 | 有 | 无 | v1.1 加入，纯规则计算不需要 AI |
| 弧线、圆圈、区域、自定义颜色 | 有 | 全部都有，免费版即可用 | 完成 |
| 撤销 / 重做 | 有 | 已有撤销与重做 | 完成 |
| 双指缩放 | 有 | 已有，含「复位视角」 | 完成 |
| 3D 视角、转播视角 | 有 | 无 | 暂不做 |
| 用自己球场照片当底图 | 有 | 无 | v2 可选 |
| 方案库（缩略图、备注、时间） | 有 | 已有缩略图、名称、时间、最爱 | 完成 |
| 赛制 | 11 / 7 / 五人制 | 5 / 7 / 8 / 11 | 已多出 8 人制 |
| 离线使用 | 有 | 已是 PWA，可安装、离线可用 | 登录后云端同步留到 M6 |
| 多语言 | 5 种（含中文） | 中文 + English | 完成，免费版即有 |
| 对手档案、比赛记录、替补拖拽换人、球员状态 | 无 | 有或规划中 | 本 App 的主要差异 |

## 里程碑与待决问题

先做不需要账号的战术板，再逐步加上球队、对手和比赛记录。

1. **M1 战术板 = 免费版（POC）**：四种赛制、阵型、经典战术模板（11 人制 15 个，5/7/8 人制各 3 个）、画线与画笔、号码与姓名名单、首发与替补换人、场上对手显示、我的战术（保存、最爱、缩略图）、撤销与重做、双指缩放、PWA 安装与离线、JSON 备份导出导入 —— **原型已完成，已部署到 https://joecreeper27.github.io/formation-corner/ ，待实地验证**

   以下 M2–M6 属于**付费版**，等免费版验证过再开工：
2. **M2 球队与球员（2 周）**：多支球队、球员档案与备注、本机 IndexedDB 存储、JSON 备份导入导出
3. **M3 对手档案（2 周）**：对手球队、常用站位方案、重点球员、赛前简报
4. **M4 比赛记录（3 周）**：比赛资料、关键事件录入、检讨页、球员统计
5. **M5 球员状态（2 周）**：定期测量、状态问卷、可用状态、趋势图、CSV 导入
6. **M6 上线（后期阶段）**：账号登录、云端数据库与同步、分享链接、邀请球员、外部赛程数据

已确定：

- 身高、体重设为可选字段
- 能力评分采用 1–5 分
- 平台先做 PWA 网页应用，需要上架时再用 Capacitor 打包
- 第一阶段资料存在本机，账号、数据库、共享放到后期
- 球员类型标签先不做，改用教练自由填写的备注
- 画线支持跑位（实线箭头）、传球（虚线箭头）、盘带（波浪箭头）、圆圈、区域标示；线条可拖中段弯成弧线，颜色可选
- 圆圈画在球员身上会绑定该球员，球员移动时整个圆跟着走；圆圈与区域的填充不挡点击，底下的球员照样能拖
- 画笔标记只作临时讨论，不保存
- 界面与战术模板说明支持中文 / English 切换，首次按浏览器语言判断，之后记住选择
- AI 战术助手与比赛影片分析属于另外的专案，不列入本 App 的 M1–M6
- 先把原型拿去给球队实际试用，验证之后再做数据层（IndexedDB + 版本迁移）与后端正规化
- 分成免费版与付费版两阶段：免费版不连数据库，球员只有号码和姓名，不做对手档案、比赛记录、球员状态；这四个模块全部依赖资料累积，一起留到付费版
- 场上对手保留在免费版：画高位逼抢、低位防守这类战术必须看得到对方站位
- 免费版用 GitHub Pages 部署（Deploy from a branch → main，App 文件放在 repo 根目录），直接发链接给球队试用

待决问题：

- 免费版与付费版的分界要不要再往前挪？例如把「单一球队的球员档案」也放进免费版，让教练能先把名单建起来
- 付费版怎么收费：一次性买断、订阅，还是按球队数量？
- 对手档案是否只有自己看得到，还是同一联赛的用户可以共享？
- 战术模板要不要附文字说明和教学（例如每个位置的跑位要点）？
- 外部比赛数据是否要商用？商用就需要付费方案并确认授权

## 来源

- [football-data.org 免费方案限制（2026）](https://www.thestatsapi.com/blog/football-data-org-free-tier-limits-2026)
- [API-Football 价格](https://www.api-football.com/pricing)
- [StatsBomb 开放数据](https://github.com/statsbomb/open-data)
- [SoccerBoard Tactics AI](https://mwm.ai/apps/soccerboard-tactics-ai/6762029244)
- [AI Soccer Assistant（App Store）](https://apps.apple.com/app/id6756741971)
- [Teamworks AMS for Pro Soccer](https://explore.teamworks.com/ams-for-pro-soccer)
- [Catapult：How To Use Athlete Monitoring](https://www.catapult.com/?p=3051)
