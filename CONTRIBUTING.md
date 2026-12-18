# 贡献指南 / Contributing

感谢你愿意改进这份合集。欢迎提交 Pull Request 或 Issue。

## 收录标准

- 官方资源优先：官方认证页、Exam guide、官方免费学习平台、官方练习题、官方预约页。
- 第三方资源须是公开、合法、对考生有实际帮助的学习材料，并且说明与官方考纲的关系。
- 每个厂商小节中，同一机构（包括维护方的考证匠）的条目最多 2–3 条，避免喧宾夺主。

## 不收录

- dumps、真题、泄露题库、盗版课程或任何违反考试保密协议的资源。
- 承诺通过、给出通过率或保过的内容。
- 具体考试费用和题量（易过时），请直接链接官方页面。

## 格式

- 每条一行：`- [名称](URL) - 一句中文说明。`；英文版 README.en.md 使用英文说明，结构保持一致。
- 说明保持客观简洁，不使用营销用语。
- 修改任一语言版本时，请同步修改另一版本。
- 如涉及考试退役或改版，请附官方公告链接。

## 提交前检查

- 每个链接（跟随跳转后）应返回 HTTP 200，例如：`curl -sL -o /dev/null -w '%{http_code}' <URL>`。
- 第三方站点的链接应确认内容与描述一致，而不是仅仅可打开。
- 不要提交含个人信息、账号或密钥的内容。

## 过时或失效链接

发现失效、已退役的考试或描述有误，请开 Issue 或直接提交修正，并附官方来源。

---

## English summary

- Official resources come first; third-party items must be public, legitimate study material.
- No dumps, real exam questions, leaked banks or pirated content; no pass-rate or pass-guarantee claims; no specific exam fees or question counts (link to official pages instead).
- Format: `- [Name](URL) - One-line description.` Keep README.md and README.en.md in sync.
- Every link must resolve to HTTP 200 after redirects before you submit.
- Keep at most 2-3 entries from any single non-vendor source per section.
- By contributing you agree to release your contribution under CC0 1.0.
