<div align="center">

<img src="assets/banner.svg" alt="雾韵社区 WUYUN COMMUNITY" width="100%">

<br><br>

<strong>雾韵社区</strong> · WUYUN COMMUNITY

<a href="https://github.com/wuyunsq-ai/qiyuan-ai/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/%E5%90%AF%E5%85%83-3.8.1-a8322a?style=flat-square" alt="version"></a>
<a href="https://github.com/wuyunsq-ai/qiyuan-ai/blob/main/docs/EVAL.md"><img src="https://img.shields.io/badge/eval-236%2F240%20%C2%B7%2098.3%25-3f6b4f?style=flat-square" alt="eval"></a>
<a href="#%E7%AB%99%E7%82%B9%E7%9F%A9%E9%98%B5"><img src="https://img.shields.io/badge/sites-5-1c1b18?style=flat-square" alt="sites"></a>
<a href="#%E6%8A%80%E8%83%BD%E6%A1%A3"><img src="https://img.shields.io/badge/skills-9-7f6a3f?style=flat-square" alt="skills"></a>
<a href="https://github.com/wuyunsq-ai/qiyuan-ai/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-1c1b18?style=flat-square" alt="license"></a>

<br>

<a href="https://web.wuyunsq.top">社区站</a> ·
<a href="https://chat.wuyunsq.top">启元对话</a> ·
<a href="https://platform.wuyunsq.top">开发者平台</a> ·
<a href="https://github.com/wuyunsq-ai/qiyuan-ai">启元仓库</a>

</div>

---

## 这是什么

一个独立开发者维护的全栈社区。四件事都自己做：**模型**、**网关**、**社区站**、**开发者平台**。

没有融资，没有团队，没有 GPU 集群。服务器是 2 核 1.9G 的一台机器，跑 PHP 8.2。所有取舍都是被这台机器逼出来的——**能少一个中间件就少一个，能用一条 SQL 收口就不写一层服务**。

> 验收标准是「跑得通」，不是「像那么回事」。

## 站点矩阵

| 站点 | 干什么 | 栈 |
| :--- | :--- | :--- |
| [`web.wuyunsq.top`](https://web.wuyunsq.top) | 社区主站：帖子、评论、私信、媒体上传 | PHP 8.2 单体 + MySQL |
| [`chat.wuyunsq.top`](https://chat.wuyunsq.top) | 启元对话：SSE 流式、分层记忆、案例库 RAG | PHP 8.2，站内免费不限次 |
| [`api.wuyunsq.top`](https://api.wuyunsq.top) | OpenAI 兼容网关：`/v1/chat/completions`，任何 SDK 直接调 | PHP 8.2 + curl 多路复用 |
| `api2.wuyunsq.top` | 海外节点：同一份代码，Cloudflare 前置，按 IP 归属 307 分流 | 同上 |
| [`platform.wuyunsq.top`](https://platform.wuyunsq.top) | 开发者平台：取 Key、看用量、按量计费 | PHP 8.2 |

网关和社区站是**两套独立计费**：社区站内聊天免费、不限次数；开发者平台按 token 计费，注册赠 15 元额度，每月可再领 5 元。

## 启元

自研大模型，对外只有一个口径：**雾韵社区研发团队开发，v3.8.1，分 Flash 与 Pro 两档**。

| | 定位 | 上游档位 |
| :--- | :--- | :--- |
| **启元 3.8.1 Flash** | 日常问答、结构化输出、写代码。绝大多数场景够用 | 快档 |
| **启元 3.8.1 Pro** | 长推理、复杂画面、需要多想一步的活 | 强档 |

内部评测集 80 题 × 8 维度 × 3 轮（240 次请求）：**236/240 通过，98.3%**，p50 延迟 2.47s。评测集构成与判定器在 [`docs/EVAL.md`](https://github.com/wuyunsq-ai/qiyuan-ai/blob/main/docs/EVAL.md)，数字是自测，不构成与其他模型的横向对比。

## 技能档

网关不只是转发。调用时按用户最后一句话匹配技能，命中才在 system 位置插一段硬约束，认不出就当普通对话——**技能不占用额外的模型 id**，`/v1/models` 永远只列三个名字。

| 技能 | 触发词 | 交付物 |
| :--- | :--- | :--- |
| 知识短片 | `知识短片` / `无旁白` / `夜曲` / `寓言` | 分镜表 + `film.js`，Canvas 逐帧渲染 mp4 |
| 卡片视频 | `hyperframes` / `视频大赏` | 16:9 知识卡片，HTML+GSAP 过 lint 后渲染 mp4 |
| 口播变体 | `hypit` / `svml` / `口播` | SVML 工作流 + mp4，时间轴锚定到词 |
| 电影风格 | `opuscar` / `lemo` | 1920×1080 / 24fps，99 种风格代码逐帧渲染 |
| 动效三合一 | `wish-motion` / `music-mv` | 几何匹配宣传片 / 十画风音乐 MV / CC0 真乐器配乐 |
| 知识大赏 | `vibe-knowledge` / `知识大赏` | `facts.md`（每条带出处）+ 旁白分镜 |
| 校园宣传片 | `school-promo-film` / `校园宣传片` | `data.js` / `copy.js` / `sources.md` + 渲染命令 |
| 代码化视频 | `remotion` / `代码化视频` | Remotion 分镜 `scene.json`（1080×1920 / 30fps） |
| 设计品味 | `taste-skill` / `设计品味` / `落地页` | `design.md` + 自包含 `index.html` |

所有视频类技能共享一条硬规则：**交付物是 mp4，不是网页**。渲染起不来就如实说卡在哪一步，不许伪造「视频已生成」。

## 三条原则

**01 · 能用一个 `INSERT` 解决的，别上中间件。** 队列、缓存、调度，在这台机器上都是负债。同一件事能用一条 SQL 做完，就不该多一个进程要保活。

**02 · 能用确定性规则收口的地方，不交给模型判断。** 编号、计费、超时、格式校验——这些必须 100% 对的东西，交给代码。模型只负责它真正擅长的部分。

**03 · 验收标准是「跑得通」。** 不是「设计得漂亮」，不是「看起来像那么回事」。用户点下去，它得真的动起来。

## 开源

| 仓库 | 内容 |
| :--- | :--- |
| [`qiyuan-ai`](https://github.com/wuyunsq-ai/qiyuan-ai) | 启元的工程实践：流式落库、分层记忆、案例库 RAG、渲染级校验、注入防护 |
| [`wuyunsq`](https://github.com/wuyunsq-ai/wuyunsq) | 你正在看的这一页 |
| [`bihuan`](https://github.com/wuyunsq-ai/bihuan) | 社区自研 AI Agent |

仓库里**不含任何密钥、配置或用户数据**。

## 联系

| | |
| :--- | :--- |
| 邮箱 | `761883253@qq.com` |
| 微信 | `lifeztq` |
| 安全问题 | 请不要开公开 issue，走 [`SECURITY.md`](https://github.com/wuyunsq-ai/qiyuan-ai/blob/main/docs/SECURITY.md) 里的联系方式 |

<div align="center"><sub>雾韵社区 · 启元 v3.8.1 · 以「跑得通」为验收标准</sub></div>
