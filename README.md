# AI 办公室空间技能

高级精致二维 AI 办公室：12 位 Q 版 AI 形象骨骼物理驱动，每人独立办公室，走动、表情、睡姿、设施互动齐全；聊天派活、带上下文追问、模型接入与额度数据表一应俱全。

装上这个技能，在 Muse 里说一句「建一个 AI 办公室空间」，就能按同一套规范生成同款空间。

## 截图

空间全景：

![空间全景](screenshots/space-panorama.svg)

人物近景：

![人物近景](screenshots/space-character.svg)

## 人物形象

Muse 总调度：

![Muse 总调度](screenshots/reference-muse.svg)

11 位成员：

![11 位成员](screenshots/reference-members.svg)

参考图与截图来源为用户提供，截图已裁掉手机状态栏，不含个人信息。注：走路头部自然不歪已补入建造规范，空间修复版确认后截图将更新。

## 特色

- 高级精致二维立体，动漫风格，人物、环境、建筑、界面全部顶级，不做粗糙 3D。
- 12 位成员带各 AI 图标特色：Muse 总调度 C 位，DeepSeek、通义千问、豆包、Kimi、智谱 GLM、文心一言、混元、MiniMax、OpenAI、Gemini、Claude。
- 骨骼物理驱动：走动步态、坐椅办公、开门、用咖啡机、坐沙发，物理互动与接触反馈。
- 微表情与喜怒哀乐，生气可爱小动效，眼睛真闭合；睡觉趴桌、靠椅、躺沙发，不站着睡。
- 房子大、每人独立办公室、休息区设施齐全、预留空位；拖动缩放不分离，点 AI 跳转到她跟前。
- 微信式聊天框，可收起、完整上下文、直接追问；Muse 总调度派活，后台工作，完成提醒。
- 模型接入全维度含大陆模型，免费额度优先、自动轮换；左上角数据表不溢出。
- 缓存优化：重开秒显、后台刷新、失败重试。

## 安装

把本目录放到 Muse 自定义技能目录 `~/workspace/custom-skills/ai_office_space/`，包含 `SKILL.md`、`skill.yaml`、`references/build-spec.md` 与 `screenshots/`。

## 文件

- `SKILL.md`：技能入口与建造流程。
- `skill.yaml`：技能元数据。
- `references/build-spec.md`：完整建造规范与验收门禁。
- `assets/MANIFEST.md`：资产清单与来源说明。
- `screenshots/`：空间截图与人物参考图，JPG 原图加 SVG 展示版。

## 说明

本包不含任何密钥、任务数据、聊天记录或 session。模型密钥请在各自平台注册后填入 Muse 安全存储，不要写进代码或仓库。免费额度以各平台政策为准，合规使用，不刷号、不绕过平台限制。
