# 上游維護

## Remote

- Fork：`origin` → `https://github.com/SanHsien/agent-marketing-skills.git`
- 原作者：`upstream` → `https://github.com/coreyhaines31/marketingskills.git`
- 追蹤分支：`main`

## 檢查新提交

```powershell
git fetch upstream main
python tools\check_upstream_updates.py --strict
```

工具以 `tools/upstream_baseline.json` 的 `reviewed_through` 為起點，列出所有未審查提交。
有新提交或檢查失敗時，`--strict` 回傳非零；排程 workflow 也會因此明確失敗。

## 審查清冊

每次只做一次批次審查：

1. 讀 commit 主旨與變更檔案（open PR 必須讀 diff，禁止只憑標題結案）。
2. 判斷是否與繁中 README、Windows gate 或測試衝突。
3. 可直接同步的提交用 merge；只需要部分修正時 cherry-pick 或最小重做。
4. 跑 `pwsh -NoProfile -File tools\dev_check.ps1`。
5. 在 `docs/DECISIONS.md` 記錄採用／略過理由（須引用具體檔案與衝突點）。
6. 驗證完成後才把 baseline 推進到已審查的完整 40 字元 SHA。

Baseline 代表「已審查」，不代表「全部已合併」。

## 2026-11-25：增量清冊完成，部分採用

已審原水位之後的 236 commits、63 PR、40 issues，以及 59 個分支 head，上限 main `8fd2fcade2fd6629026e9dfe6d133b55b36968b9`、PR #1061、issue #1057。逐筆來源、理由與暫緩條件見 [`DECISIONS.md`](DECISIONS.md) 同日條目。

採用 22 組 CLI 與維護修正，產品 skill／plugin 版本維持原版，沒有整批同步到 2.14.28。本輪完整 Windows gate exit 0 後才更新 baseline；25 個 open PR 的 head／state 以 `monitored` 保存，分支以 `reviewed_branch_heads` 保存。後續工作只列 [`ROADMAP.md`](../ROADMAP.md)。

README 衝突的解法：上游新英文產品說明翻進 `README.md`，並同步 `README.en.md`。作者宣傳、贊助 CTA、個人事業連結略過。技能目錄表可同步。來源與授權 credit 留在 README 與 `NOTICE.md`。

`sync-skills.yml`、`release.yml` 與 `validate-skill.yml` 已加上 `github.repository == 'coreyhaines31/marketingskills'`。merge 上游時若這三支 workflow 被重寫，必須把閘門加回去。本 fork 的 skill 驗證走 `tools/validate_skills.py`（在 `ci.yml` / `dev_check.ps1`）。

## 2026-08-27：fork 起點

本 fork 自上游 `main` `b1aaa3619e747f4a836c61e03084c4a531de1262`
（`Merge pull request #569 from coreyhaines31/docs/partner-program-rules`）建立。此 SHA 設為第一個 `reviewed_through`。
之後的上游 commit 才需要進入審查清冊。

水位：

- PR：已看到 **#569**（`reviewed_pr_through`）
- issue：編號與 PR 共用，水位同為 **569**（`reviewed_issue_through`）
- commit baseline：`b1aaa36`（完整 SHA 見 `tools/upstream_baseline.json`）
- 下次只看編號更大的，或已評估項目是否出現新 commit／新 head

## 2026-09-11：批次審查（commit 水位推進到 `5b2c000`）

- PR：已看到 **#583**（`reviewed_pr_through`）
- issue：維持 **569**（`--strict` 實查無新項目）
- commit baseline：`5b2c000`（完整 SHA 見 `tools/upstream_baseline.json`）
- 採用：`5b2c000`（ai-seo 2.5.0，cherry-pick）
- 略過：`d4ff28a`（Converly 二次上架）、`4fbe11f`／`88de9fd`／`5cd4a7e`（Ploy 上架三部曲）——
  贊助商 CTA，維持既有政策
- 暫緩（open PR，未合併）：#572、#573、#575、#580、#581、#582、#583
- 理由見 `docs/DECISIONS.md` 2026-09-11 條目

## 2026-09-15：PR #586–#588 判讀

- PR：已看到 **#588**（`reviewed_pr_through`）
- commit 與 issue 水位不動（`--strict` 實查皆無新項目）
- 不引用：#586 Glasser 整合指南、#587 AIPM registry 徽章——第三方廠商導流，維持既有政策
- 暫緩至合併：#588 CLI 目錄補完（純文件對齊，非本 fork 可證缺陷）
- 理由見 `docs/DECISIONS.md` 2026-09-15 條目

## 2026-10-24：commit `5b2c000` → `e85f3cb`、PR #599–#895、issue #601–#856

逐檔分類同步（取上游 580、刪除 1、三方合併 21、依政策略過 8），不逐 commit 重做。逐項理由、夥伴內容的界線、`reviewed_partials` 機制與 73 筆 finding 的審閱見 [`DECISIONS.md`](DECISIONS.md) 同日條目。open PR 36 筆等合併；#857、#888、#895 為第三方整合指南，合併後依廠商導流政策判斷。

## 2026-11-10：commit `88c79f6` → `7c18794`、PR #930–#953、issue #925–#954

三方套用 59 個 commit（103 個檔案，排除 5 個本 fork 自有或依政策不收的檔案；2 檔手動解衝突）。採用 #886、#914、#925、#926、#927、#945、#950、#952、#953 與 Post Bridge 整合指南；依政策略過 #942（Livestorm 上架為 Skill Partner）；README 只同步技能目錄表。open PR：#939、#940、#941、#943、#944、#946、#947、#949 政策性不引用（特定廠商服務的整合卡片或 CLI），#951 等上游合併。issue：#948 屬實但在產品 skill 內，延後跟隨上游；#954 是上游維護者自己的 trigger eval 後續追蹤，跟隨上游。逐項理由、`reviewed_partials` 更新與 45 筆 finding 審閱見 [`DECISIONS.md`](DECISIONS.md) 同日條目。

## 2026-12-25：commit `8fd2fca` → `52e78c7`、PR #1062–#1279、issue #1058–#1268

三方套用 213 個 commit。廠商整合卡片與夥伴段落依政策不引用，open PR 等上游合併。逐項理由見 `docs/DECISIONS.md` 2026-12-25 條目。
