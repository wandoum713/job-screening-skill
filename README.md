# 投中啦skill·找工作投简历 一投即中

投中啦 JobSniper

投中啦（job-screening）· 理想工作「筛」出来——求职找工作筛岗投递工具，帮求职者搜岗、筛岗、投递、查反馈一站式完成。适合找工作、求职、跳槽、转岗、GAP期、观望机会的人群。核心能力：①多关键词搜岗：多平台多关键词搜岗，逐条核实在招岗位与HR活跃度（杜绝失效岗）；②精细筛岗：按能力匹配JD（拒绝僵硬筛岗），城市、薪资、学历、行业等硬条件严格过滤；③投递反馈：生成个人定制HTML岗位追踪页面，可标记投递状态、增量更新；④反馈分析：根据反馈分析投递策略，挖掘目标企业阶段目标，调整简历更新及投递思路；⑤拒岗冷却：被拒三周内不重复推荐；⑥一岗一用打招呼用语：每个岗位按JD定制打招呼，不群发同一句。触发词：帮我筛岗投递。当用户提到找工作、求职、找岗位、投简历、跳槽、转岗、失业、岗位追踪、投递反馈，或提到BOSS直聘、猎聘、前程无忧51job、智联招聘、国聘、拉勾、脉脉时使用。

> ⭐ If this saves you time, please star it — it helps more job seekers find this skill.

## English

### What it is

An AI-agent skill that turns repetitive job screening into a standard, repeatable process. You upload your resume once, the agent checks job posts against your criteria — authenticity, hard requirements, capability match — and hands back one shortlist you can actually apply to. Every job on the list carries a single verdict: **Apply / Watch / Skip**.

### The problem it solves

Screening jobs by hand eats hours: hundreds of posts to read, many of them fake, zombie, or reserve listings that were never really hiring; many more that fail on degree, years of experience, level, or salary before you even get to the match. This skill encodes the whole workflow — what to check, in what order, what counts as a hard fail — so the agent does the repetitive checking and you only make the decisions.

### See it in action

Example run: **42 posts screened, 3 passed**.

**[👉 Live demo: 42 screened, 3 passed](https://wandoum713.github.io/job-screening-skill/)**

![Demo preview](./preview.png)

Example conditions: Project Manager / Shanghai · Suzhou / salary floor 20K / exclusions: fill in your own, or leave blank / rest-day preference: two-day weekend or single rest day (optional).

### Install

```bash
npx skills add https://github.com/wandoum713/job-screening-skill
# or
npx skills add https://gitee.com/wandoum713/job-screening-skill
```

Or share the `SKILL.md` link with any AI agent that supports skills and ask it to install it. If the agent does not support skill installation, paste the full text of `SKILL.md` into the chat — it works the same way.

### How to use

1. **Upload your latest resume** — this is the only required input.
2. **Confirm your targets** — target role, city, salary floor, directions to exclude, rest-day preference (two-day weekend / single rest day). Anything you skip is inferred from your resume first, then confirmed with you.
3. **Say "help me screen jobs"** — the agent opens your own browser, you log in yourself, and screening runs on the standard six-step process below.

The skill never touches captchas and never bypasses login. It does not decide for you — whether to apply, and to which job, is always your call.

### How it screens — six steps

1. **Read the resume** — confirm targets, hard requirements, and exclusions; keywords are assigned per industry.
2. **Verify authenticity** — only posts from the last 30 days. Judged by publish date plus HR activity (platform-specific rules): HR inactive for 30+ days means a fake or zombie post — excluded.
3. **Hard-requirement filter** — degree, years of specific-industry experience, and level. A stated "X years of [specific industry] experience" is a hard gate; "preferred" is a gap to flag, not a blocker.
4. **Match capabilities** — first normalize titles by duties: a title is only an entry point, so group synonyms by resume capability and count a hit as the same function only when its JD contains at least 3 of the function's core actions; then check each JD requirement line by line against resume evidence; matches, gaps, and risks written out.
5. **Output the shortlist** — only passing jobs, each with match / gaps / risks, rest-day pattern, and a 1–2 sentence note on the employer's **real business direction** (inferred from its hiring page, recent new roles, and public business updates; "no clear signal" when there is none — never fabricated). Verdicts only: Apply / Watch / Skip.
6. **Pre-apply check** — confirm the page is still live and HR is still active before applying.

Two standing rules: a company that rejects you puts its similar roles on a **3-week cooldown** (judged by JD similarity, not just company or title), and application feedback is checked **every day** on every platform — not only when there is a new message.

### What it won't do

- Fabricate job posts. If nothing is found, it says so — no padding.
- Touch captchas or bypass login.
- Decide for you. Apply or not, and to which job, is your decision.

### Scope

Built for the **Chinese job market** — Liepin, BOSS Zhipin, 51job, Zhilian (Zhaopin), Guopin (state-owned-enterprise recruiting), Lagou, and Maimai (referral/network) — and Chinese-language JDs. The screening rules in `SKILL.md` are written in Chinese. The workflow logic transfers to other markets, but the platform-specific authenticity checks are China-specific.

### Version

- **v1.3.3** — English name set to JobSniper (display_name_en); WorkBuddy display fields merged into the standard package. Content otherwise identical to v1.3.2. Installed users: re-download or re-run install to update.
- **v1.3.2** — Social-recruitment only: removed the campus/internship mode added in v1.3.0 (triage question, campus rules file, campus/intern tracking states and cohort check deleted); description triggers no longer name campus/internship terms. Installed users: re-download or re-run install to update.
- **v1.3.1** — Confusion fixes: the track-triage question is asked in exactly one place; tracking-page status dropdowns are filtered per row track (social/campus/intern); campus-only fields render only on campus rows; cohort eligibility is an executable graduation-window check (pass / mismatch blocked / unverified held). Installed users: re-download or re-run install to update.
- **v1.3.0** — Seven-platform rules: added Zhilian, Guopin, Lagou and Maimai search/screen/apply/feedback differences (`references/平台规则.md`) — Zhilian is resume-apply type with publisher-activity checks and 投递成功/被查看/有意向/邀面试/不合适 states; Guopin is official-entry online-application type judged by announcement, deadline and per-company application caps, silence is not rejection; Lagou is internet-vertical resume-apply; Maimai is referral/network type, not a standard apply platform. Trigger sentence now names all seven platforms. Campus/internship mode added in the same release (`references/校招规则.md`): cohort/deadline/volunteer/referral tracking, cohort mismatch blocked. Installed users: re-download or re-run install to update.
- **v1.2.6** — Description now ends with an explicit trigger sentence (job-search / resume / BOSS Zhipin / Liepin / 51job mentions) so marketplace search and installed agents match real user phrasing, not only the coined trigger phrase. Fixed name, positioning, six capabilities and trigger phrase unchanged.
- **v1.2.5** — HTML tracking page now ships as a bundled single-file template (`references/tracking-template.html`): agents only fill in one `JOBS` data line instead of rewriting the page; status persists in localStorage with export/import backup. Added fallback paths for chat-only agents (e.g. Doubao/Coze, Wenxin, Tongyi) that cannot open a browser or write files — output the filled HTML as a code block to save as `.html`, or degrade to a Markdown table and say so; never pretend to have searched/applied/generated. Copy-paste install now requires the `references/` files too.

- **v1.1.2** — Title normalization by duties: the same work can carry different titles across platforms, and the same title can mean different work at different companies — so the skill now normalizes by the JD's core duty actions before judging (a hit counts as the same function only when its JD contains at least 3 of the function's core actions), deduplicates across platforms by company plus duty similarity, and reads the platform function field before the title on 51job and Zhilian. Includes four verified example groups (data analysis, brand PR, content operations, government relations) to copy the pattern from and replace with your own.
- **v1.1.1** — Display name only. Content is identical to v1.1.0.
- **v1.1.0** — Screening criteria split out of `SKILL.md` into `references/` (change the criteria in one file); added `slug` / `version` / `displayName`; triggers written into the description; MIT license added. Criteria content unchanged from v1.0.2.
- **v1.0.2** — Every passing job gets a 1–2 sentence "real business direction" note, inferred from the hiring page, recent new roles, and public business updates; "no clear signal" when there is none — never fabricated.
- **v1.0.1** — Earlier single-file version: the whole skill in one `SKILL.md`, no slug or version.

### Links

- GitHub: <https://github.com/wandoum713/job-screening-skill>
- Gitee: <https://gitee.com/wandoum713/job-screening-skill>
- SkillHub: <https://skillhub.cn/skills/indiv-wandoum713/job-screening>

MIT License, Copyright (c) 2026 wandoum713.

---

## 中文

> ⭐ 如果它帮你省了时间，请点个 Star，让更多找工作的人找到它。

# 投中啦skill·找工作投简历 一投即中

把筛岗变成标准流程，重复工作交给 AI Agent。

## 👀 先看跑完的样子

**[👉 点开看展示页：初筛 42 个，通过 3 个](https://wandoum713.github.io/job-screening-skill/)**

![展示页预览](./preview.png)

示例条件：项目经理 / 上海 · 苏州 / 薪资下限 20K / 明确不要：（使用者自己填，没有就不填）/ 休假偏好 双休 / 单休（可选）

## 安装

```bash
npx skills add https://gitee.com/wandoum713/job-screening-skill
# 或
npx skills add https://github.com/wandoum713/job-screening-skill
```

## 使用步骤

1. **复制 Skill** — 把这份 Skill 的全文复制下来。
2. **上传最新版简历** — 把简历粘进同一个对话框，一起发送。这是唯一必填的输入。
3. **可选输入** — 目标岗位、城市、薪资下限、明确不要的方向、休假偏好（双休 / 单休）。填了按你的来；不填，先从简历反推，再逐项跟你确认。
4. **固定输出** — 每次跑完，交出的都是同一份筛选清单，每条都标明休假制度（双休 / 单休 / 未注明），结论只有三种：可投递 / 观望 / 不要。

## 执行步骤：它怎么筛

六步走完，才出一份清单。先定标准，再判真假，过不了硬门槛的直接排除，最后才谈匹配。

1. **解读简历** — 先确认目标岗位、城市、薪资和休假偏好，再判断能力、经验与硬性标准，定下排除项，关键词按行业分配。
2. **判真假：活跃度判断** — 按照对应平台发布特点判真假。
3. **硬门槛排除** — 学历、年限、职责定位过不了硬门槛的，直接排除；写「优先」的只算短板。
4. **能力匹配** — 先按职责归一岗位名，再把 JD 逐条对上简历证据，写清匹配、短板和风险。
5. **输出清单** — 只报通过的岗位，结论只用可投递 / 观望 / 不要，每条标明休假制度：双休 / 单休 / 未注明；每条再加 1–2 句“企业真实方向”，依据招聘页方向、近期新岗类型和公开业务动态推断业务重心，无明确信号写“暂无明确信号”，不编造。
6. **投递前核验** — 投递前再确认页面还开着、HR 还活跃。

另有两条常驻规则：被一家公司拒了，同类岗位进 3 周冷却期（按岗位职责相似度判，不只看公司名或岗位名）；投递反馈每天查一次，每个平台都要看，不只看新消息。

## 不做什么

- 不编造岗位。没找到就写没找到，不凑数。
- 不碰验证码。不绕登录。
- 不替人做决定。投不投、投哪个，由我决定。

## 怎么用

1. 复制 Skill，粘贴进任意 AI 对话框，并发送简历。
2. 确认目标岗位、城市、薪资和休假偏好（双休 / 单休）。
3. 即可开始筛选。

## 看效果

- [筛选效果展示](./展示页.html) — 按示例条件跑出来的一份清单长这样（初筛 42 个，通过 3 个）。
- [完整说明页（带样式）](./说明页.html)
- [SKILL.md 全文](./SKILL.md) — 复制后粘贴进任意 AI 对话框。

## 版本

- **1.3.3** — 英文名定为 JobSniper（display_name_en）；WorkBuddy 展示四字段并入通用包统一，不再出专用包。内容与 1.3.2 一致。已安装用户重新下载或重跑安装命令更新。
- **1.3.2** — 只留社招：移除 v1.3.0 加入的校招/实习模式（删分流问句、校招规则文件、追踪页校招/实习状态词与届别校验），简介去掉应届生人群与校招/春招/实习/网申截止触发词。已安装用户重新下载或重跑安装命令更新。
- **1.3.1** — 防混乱修订：分流问句全包只写一处；追踪页状态下拉按行 track 过滤；校招字段仅校招行显示；届别改可执行校验（通过/不符拦截/待核实不投）。已安装用户重新下载或重跑安装命令更新。
- **1.3.0** — 七平台规则：新增智联招聘、国聘、拉勾、脉脉的搜/筛/投/查差异（`references/平台规则.md`）。智联投简历型，看发布者活跃与回复标识，状态投递成功/被查看/有意向/邀面试/不合适；国聘网申型，先判官方入口与报名截止、每企限投，无消息不算被拒；拉勾互联网垂直投简历型；脉脉人脉内推型，不是标准投递平台，内推消息经确认再发、不群发。简介触发句同步七平台。同版补校招/实习模式（`references/校招规则.md`）：校招必问毕业年月与三方/社保状态，目标企业清单×官网校招页核验，截止/志愿/内推码进追踪页（无码明说走官网），届别不符直接拦截。已安装用户重新下载或重跑安装命令更新。
- **1.2.6** — 简介尾部追加触发句：当用户提到找工作、求职、找岗位、投简历、跳槽、转岗、失业、岗位追踪、投递反馈、校招、春招、实习、网申截止，或提到BOSS直聘、猎聘、前程无忧51job时使用。让站内搜索与已安装 Agent 按用户真实说法匹配，不只认生造触发词；名称、定位、六项能力、触发词不变。
- **1.2.5** — HTML 追踪页改为包内单文件模板（`references/tracking-template.html`）：Agent 只填一行 `JOBS` 数据，不再现写页面；状态存 localStorage，关掉重开还在，可导出/导入备份。补不能开浏览器/不能写文件的对话型 Agent（豆包/扣子、文心、通义等）降级路径：输出填好数据的 HTML 代码块存为 .html 打开，再不行降级 Markdown 表格并明说，不假装已搜已投已生成。复制全文安装须连 references 一并贴。

- **1.1.2** — 新增按职责归一岗位名：同一份工作在不同平台可能挂不同标题，同一个标题在不同公司也可能指不同工作；现在先按 JD 里的核心职责动作归一再判断，JD 至少命中 3 个核心动作才算同一职能，跨平台按公司 + 职责相似度去重，51JOB/智联先看职能字段再看标题。附四组已实测的归一示例（数据分析、品牌公关、内容运营、政府关系），照着样子换成自己的组就能用。
- **1.1.1** — 仅改显示名，内容与 1.1.0 一致。
- **1.1.0** — 判据从 `SKILL.md` 拆进 `references/`，补齐 `slug` / `version` / `displayName`，把触发词写进 `description`，加上 MIT 许可。判据内容跟 1.0.2 一字未改，只换了摆放方式。
- **1.0.2** — 每条通过的岗加 1–2 句“企业真实方向”，依据招聘页方向、近期新岗类型和公开业务动态推断业务重心；无明确信号写“暂无明确信号”，不编造。
- **1.0.1** — SkillHub 上的旧版，单文件 `SKILL.md` 全文塞在一个文件里，没有 slug 和 version。

## 仓库

- GitHub：<https://github.com/wandoum713/job-screening-skill>
- Gitee：<https://gitee.com/wandoum713/job-screening-skill>
- SkillHub：<https://skillhub.cn/skills/indiv-wandoum713/job-screening>

MIT License，Copyright (c) 2026 wandoum713。

---

本页示例统一使用：项目经理 / 上海·苏州 / 薪资下限 20K / 明确不要：（使用者自己填，没有就不填）。
