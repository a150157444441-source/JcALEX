# 技能总图（2026-12-15 用户定：蒸馏=整合合并、分类各个技能）

> 盘点范围：`custom-skills/` 全部 22 个技能。原则：一个核心只留一处权威原文，其他技能只引用不复制；用户定版标准不删不改（声音锁死活力版、人物成功公式、杨保保 OS V9.4-RC 候选标准原文）。改前备份在 本地备份（不随包公开）。

## 一、分类总表

| 类 | 主技能（权威） | 协作技能 | 管什么 |
|---|---|---|---|
| 1 导演表演 | director_acting | muse_video_preproduction、motion_design | 运镜/演技/打斗/分镜颗粒度；18家创作者蒸馏核心与169技巧可选库的判断层 |
| 2 画布工作流 | infinite_canvas | muse_productivity_playbook | 开始分析→挑元素→摆画布→报价确认→生成→拼接→保存下载；通用不绑行业 |
| 3 人物/主体锁定 | whitemodel_injection（人物成功公式）+ locked_subject_video_director（产品/主体锁定卡） | avatar_standard_video、muse_productivity_playbook（三参考图） | 人物零畸变、产品与原图无区别；主体是固定资产、镜头是变量 |
| 4 视频生成 | muse_video_prompt（Muse内置生成） | animated_short_film、muse_ugc_video、remotion_video、avatar_standard_video | 分段生成/拼接/抽帧；代码动画走 remotion；真人UGC走 ugc |
| 5 声音方言 | dialect_voice（语感体系）+ 定版配方 VOICE-PRESET.md（音色权威） | voice_clone_tts（克隆工具） | 配音主线锁死活力版；豆包只作方言/多角色备选 |
| 6 保险内容 | yangbaobao_content_os | isometric_anatomy_explainer、motion_design、remotion_video | 杨保保研究/分镜/整页/质检；正式标准只在此处，协作技能只管图解/动效/信息层 |
| 7 空间交付 | ai_office_space（3D工作空间）+ infinite_canvas（画布空间） | interactive_space_delivery_gate | 空间建造标准；通用、保险仅示例 |
| 8 质检门禁 | visual_asset_delivery_gate（图文视频）+ interactive_space_delivery_gate（交互空间） | learnmuse_verify（技能/记忆独立验证） | 生成与验收分离、逐字逐元素、无损回归；样张未过不批量 |
| 9 渠道与侦察 | muse-wechat-ilink（微信接入） | muse_skill_scout（技能侦察，只报不装） | 微信桥运维；开源技能发现须用户批准才装 |

## 二、调用顺序（按任务）

- **漫剧/短剧**：director_acting 蒸馏核心定调 → muse_video_preproduction 分镜表 → whitemodel_injection 人物锁定 → infinite_canvas 摆画布挑技巧 → muse_video_prompt 生成 → dialect_voice/定版声音 → visual_asset_delivery_gate 验收。黄金样品先行（muse_productivity_playbook），未判定不批量。
- **产品广告**：locked_subject_video_director 锁定卡 → director_acting 运镜 → infinite_canvas 分析报价 → 生成 → visual_asset_delivery_gate。
- **口播讲解（用户人物）**：avatar_standard_video + whitemodel_injection → 定版声音 → remotion_video 信息层（需要时）→ visual_asset_delivery_gate。
- **保险图文/视频**：yangbaobao_content_os 先核 version.json+00号 → 按模块路由 → isometric/motion/remotion 只作协作层 → visual_asset_delivery_gate；人物与专业信息以 OS 为准，协作技能不得覆盖。
- **空间/小工具**：ai_office_space 或 infinite_canvas 建造 → interactive_space_delivery_gate 手机+桌面实测 → 才交付。
- **新技能引入**：muse_skill_scout 只报告 → 用户批准 → learnmuse_verify 独立验证 → 才安装。微信问题走 muse-wechat-ilink，不与内容技能混。

## 三、蒸馏统一核心（只留一处，其他引用）

1. **成片公式**（director_acting 蒸馏核心为权威）：成片质量 = 前期定调 × 资产一致性 × 分镜颗粒度 × 单镜可控性 × 声音时间轴 − 抽卡。8条核心、决策顺序、冲突裁决、默认最优组合都在该节；infinite_canvas 只留摘要引用。
2. **人物成功公式**（whitemodel_injection 为权威）：原图首帧强锚定 + 半身白底固定镜头 + 单动作闭环 + 提示词只写动作 + 元素特写 + 双候选挑最佳 + 剪辑砍废帧 + 逐元素验收。2026-12-15 前此公式全文复制在 11 个技能，现合并为引用（见下）。
3. **主体锁定**（locked_subject_video_director 为权威）：锁定卡逐项写死结构/比例/颜色/材质/画风/标识，段间靠可视状态接续，失败只重做失败段。
4. **声音锁死**（`本地定版声音配方文件（不随包公开）` 为权威）：活力版不换参考不换参数；dialect_voice 管语感文案，voice_clone_tts 只是克隆工具、不得换音色。各技能只留一行引用。
5. **质检门禁**（visual_asset_delivery_gate / interactive_space_delivery_gate 为权威）：锁定清单、生成验收分离、逐字逐元素、手机缩览、无损回归。其他技能的自检只写本领域独有项，通用门禁引用此处。
6. **黄金样品**（muse_productivity_playbook 为权威）：样品定调判定后才批量；三参考图分工是资产锚定的执行法，与 whitemodel 公式互补不重复——三图管「锁什么」，成功公式管「怎么生成验收」。
7. **开始分析≠开始生成**（infinite_canvas 为权威）：分析挑元素过程可见，生成另行报价确认；技巧默认正常、推荐最优可改选。

## 四、2026-12-15 已合并的重复

- **成功模式标准全文块**：原复制在 animated_short_film、avatar_standard_video、isometric_anatomy_explainer、locked_subject_video_director、motion_design、muse_productivity_playbook、muse_video_preproduction、muse_video_prompt、remotion_video、visual_asset_delivery_gate 共10处（每处约17行）。已替换为一行公式+引用 whitemodel_injection。yangbaobao_content_os 尾部同块已于 2026-12-15 经用户批准改引用 whitemodel_injection（正式标准正文 references/standards/ 不变）。
- **分类引用头**：22 个技能顶部各加一行「分类/主协作/总图引用」，不再靠 description 猜关系。
- 声音锁死各处本就是一行引用配方文件，保留不合并（引用即正确形态）。

## 五、还剩的冲突/待用户判定

1. ✅ 已处理（2026-12-15 用户批准）：OS 尾部成功模式块改引用 whitemodel_injection，正式标准正文不变。
2. ✅ 已处理：抽单一人物卡 `CHARACTER-CARD.md`，avatar/whitemodel/OS 三处统一引用；吊坠统一为红橙环形（修正 avatar 旧写水滴）。分工不变：OS管保险页、avatar管口播长视频、whitemodel管动作生成。
3. muse_video_preproduction 与 director_acting 分镜字段重叠：现裁决=director 管颗粒度与运镜判断，preproduction 管策划包产出格式；字段以 director 蒸馏核心六要素为准。
4. ✅ 已处理：muse_ugc_video 删除 muse2api 自动分支（SKILL/0-setup/6-video），生视频只走手动/Muse内置；用户只研究不装账号。
5. learnmuse_verify、muse_skill_scout 为系统学习类，与内容技能无冲突；scout 报告后安装必须用户批准。
6. ✅ 已处理：画布 references/dialect-voice.md 已由 dialect_voice 权威版同步（公开副本去个人称呼与本地总图头）；以后更新 dialect_voice 须同步副本再上传。

## 六、维护规则

- 新学技巧：先蒸馏进 director_acting 核心判断，再进169可选库；不许只罗列。
- 改核心只改权威处，引用处自动跟随；发现新复制块即合并为引用。
- 每次合并前备份到 `_backup-<日期>-<事由>/`。
- 上传仓库前脱敏：无密钥、无任务数据、无聊天记录；截图须当前实际版。
