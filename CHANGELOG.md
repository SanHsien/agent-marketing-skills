[English](CHANGELOG.en.md) | 中文版

# 變更紀錄

格式參考 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，新的在上面。
本檔只記錄**本 fork 的維護歷史**（2026-08-27 起）；上游
[`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills)
的產品演進見其自身歷史與 [`docs/UPSTREAM.md`](docs/UPSTREAM.md) 的審查清冊。
逐筆採用／略過的理由記在 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

---

## 2026-12-25

### 同步

- **上游同步到 `52e78c7`（2.14.65；213 commit）。** 產品 skill 全面更新，`teardown.mjs` 加上 SSRF 與大小上限防護，修正 clay、exa、google-ads CLI。廠商整合卡片依政策不引用。
- CodeQL action 升到 4.39.7。

## 2026-11-10

### 同步

- **上游同步到 `7c18794`（59 commit；PR #953、issue #954）。** 103 個變更檔：98 個進來（96 乾淨套用、`.gitignore` 與 `tools/REGISTRY.md` 手動解衝突），5 個本 fork 自有或依政策不收（兩份 README 只同步技能目錄表）。內容：全部 skill 的 description 縮短並加上 500 字元／24,000 字元上限（上游 2.14.3–2.14.9）、trigger eval 腳本與提示詞集、`conversion-tracking` 兩項追蹤修正、`reverse-engineer-marketing` 新增 `jobs`／`reviews`／`adoption`／`compare`、`social` 的 ship-post、Post Bridge 整合指南。Livestorm 上架（#942）依夥伴政策略過。SkillSpector：`teardown.mjs` 與 `site-architecture/SKILL.md` 的 `reviewed_partials` 雜湊換新、移除不再降級的 `marketing-loops` 條目、45 筆 finding 逐筆審閱收錄、刪除 38 筆過期指紋。見 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

## 2026-11-05

### 變更

- 保留 `ruff>=0.16` 相容性下限，以常態 `freshness-hold` 取代過期的 `0.17.2` 暫緩；CI 仍可安裝現行版，規則或選項變更時重審。見 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

## 2026-10-24

### 變更（SkillSpector 2.12.0）

- **SkillSpector pin 改到 2.12.0（`350e638`）。** 指紋以新舊版本號對同一 finding 計算後原地換新（70 筆），識別方式改變的 15 筆依原審閱結論重算，刪除 42 筆過期條目；gate 跟上參照原因碼與二進位排除計法的變更；新增 4 筆撇號造成解析上限的已審例外。見 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

### 同步

- **上游同步到 `e85f3cb`（693 commit；PR #895、issue #856）。** 613 個變更檔：580 個取上游（含 `conversion-tracking`、`link-building` 兩個新 skill）、1 個跟著刪除、21 個本 fork 改過的做三方合併（7 支 CLI 保留輸出遮蔽並納入上游的 exit code 修正）、8 個依政策略過（AIsa、Omnia、Converly、Ploy 的夥伴內容）。產品 skill 本文裡的 ◆ 夥伴提及依「不改寫產品 skill」保留。兩份 README 同步 skill 表與安裝方式。上游新增的三支 workflow 加上 repo 閘門。見 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

### 變更

- **SkillSpector gate 新增 `reviewed_partials`。** 單一檔案碰到解析上限或引號重建無法判定時，可以人工審過後登記例外；每筆綁檔案內容雜湊，檔案一改就要重審。73 筆新 finding 逐筆審閱，全是自我指涉誤判。
- **SkillSpector pin `82bbe8b` → `fe7adc7`。** SkillSpector 09-27 再次壓平歷史，舊 pin 已無分支指向；兩版掃描器原始碼相同。

## 2026-09-17

### 變更

- **SkillSpector pin 移到 `82bbe8b`（同步上游 53 個 commit，仍 2.11.2）。** 舊 pin 在 fork 歷史壓平後只靠 Dependabot 分支撐著可及。每檔預算改用上游變數名 `SKILLSPECTOR_MAX_STATIC_ANALYSIS_SECONDS_PER_ARTIFACT`；analyzer 契約納入新版在 `--no-llm` 下列出的 3 個 semantic analyzer，且只准是 disabled；9 筆 fingerprint 因新版識別方式換雜湊，無新增 finding。見 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

## 2026-09-15（批次審查）

### 略過

- **上游 PR #586（Glasser 整合指南）與 #587（AIPM registry 徽章）不引用。** 兩筆都是第三方廠商在上游掛自己的導流入口，與 Converly／Ploy 同屬既有的廠商推廣略過政策。#588（補完 `tools/clis/README.md` 的 CLI 目錄）暫緩至上游合併。commit 與 issue 軸實查無新項目，PR 水位推到 #588。理由見 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

## 2026-09-11（批次審查）

### 同步

- **ai-seo 2.5.0（上游 commit `5b2c000`，cherry-pick）。** ChatGPT 5.6 後 listicle／comparison
  引用率下滑的 format-volatility 指引與新 reference，純產品內容與版本號更新，無 fork 檔案衝突。

### 略過

- **Converly 二次上架（`d4ff28a`）與 Ploy 上架三部曲（`4fbe11f`／`88de9fd`／`5cd4a7e`）。**
  上游付款清償後恢復贊助商揭露，但那是上游與廠商的商業關係，不是本 fork 的；維持既有的贊助商
  CTA 略過政策。7 個仍是 open 的上游 PR（#572、#573、#575、#580、#581、#582、#583）暫緩到合併
  後再審。理由見 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

## 2026-09-11

### 變更

- **SkillSpector pin 前進到 2.11.2（`75bd6f3`）。** 精確 fingerprint 依設計綁定掃描器版本，升版後全數重產：40 筆換雜湊、理由逐字保留，5 筆在 2.11.2 下已不再產生的移除。以與 CI 位元組相同的 LF 暫存驗證，50 個 skill 全數通過，突變測試仍會擋下。細節見 [`docs/DECISIONS.md`](docs/DECISIONS.md)。

### 修復

- **本機 gate 在 CRLF checkout 上永遠假紅。** 早於 `.gitattributes` 的 checkout 把文字檔留成 CRLF，而精確 fingerprint 雜湊檔案內容，所以 baseline 裡的 finding 在本機全被報成新的。自我掃描改掃 `tools/stage_scan_input.py` 產生的暫存：取 git 看得到的檔案（已追蹤加尚未提交、不含 gitignore），index 為 LF 的文字檔還原成 LF，binary、`eol=crlf` 與未追蹤檔逐位元組複製。在 466 個 CRLF 檔的本機 checkout 上 50 個 skill 全數通過。

## 2026-08-27（覆核）

### 修復

- **Windows CI checkout。** 上游 `CLAUDE.md` 是 git symlink；在 `core.symlinks=false` 的 Windows 上被存成「以檔案正文為 target」的 `120000` blob，runner 回 `Filename too long`。改存一般檔，並加測試擋住再出現 symlink。
- **相對連結逃出工作樹。** `check_links.py` 現在拒絕解析到 repo 根目錄以外的路徑。
- **Issue／PR 導流。** `ISSUE_TEMPLATE/config.yml` 改連本 fork 的 `CONTRIBUTING.md`，並保留上游產品貢獻連結。skill request 與產品 skill PR 模板標明不要開到這個 fork。
- **上游 validate-skill workflow。** `validate-skill.yml` 加上與 `sync-skills.yml`／`release.yml` 相同的官方 repo 閘門。

### 新增

- **`REVIEW.md`。** 第一次專案覆核快照。

## 2026-08-27

### 新增

- **`fork` Windows-first 維護骨架。** `AGENTS.md`、`CLAUDE.md`、`FORK.md`、`NOTICE.md`、
  `CONTRIBUTING.md`、`SECURITY.md`、`CODE_OF_CONDUCT.md`、`docs/`、`tools/` 維護腳本、
  `tests/`、`.github/` 的 CI／CodeQL／Dependabot／上游檢查／相依新鮮度。
  CI 跑 Ubuntu 3.9–3.14 與 Windows 3.14：pytest、ruff（E9+F）、`validate_skills.py`、
  `node --check`、相對連結檢查。
- **公開入口只留繁中與英文。** `README.md` 改繁中主檔、`README.en.md` 為英文鏡像。
  來源與授權 credit 保留，作者宣傳與贊助 CTA 不轉載。

### 變更

- `sync-skills.yml` 與 `release.yml` 加上只在上游官方 repo 執行的閘門，避免覆寫繁中 README
  或在本 fork 自動發產品 release。
