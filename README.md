# rpo-skills

給 PO（Product Owner，產品負責人）使用的 AI 技能集合，將問題探索、需求整理、優先排序與交付協作中的常用做法，整理成可重複使用的 Agent Skills。

每個技能聚焦一個工作情境，可以依需要個別安裝。首頁以繁體中文整理，各技能保留原始語言，適合與 AI 一起釐清問題、整理資訊、做出決策並推進產品工作。

## AI 與 Product Owner 協作練習指南

[線上閱讀指南](https://weagileio.github.io/rpo-skills/) · [HTML 原始檔](guide/index.html)

指南從安裝全部 Skill、寫下問題初稿開始，再透過九項技能練習整理客群、目標、產品待辦項目與驗收標準，支援複製提示詞、記錄進度與列印。

網頁原始檔位於 `guide/index.html`。GitHub Pages 的發布來源設為 **GitHub Actions**；只有發布 GitHub Release 時，才會執行 `Deploy guide to GitHub Pages`，部署該 Release 標籤對應的 `guide/` 內容。一般推送至 `main`、僅推送標籤或儲存 Release 草稿皆不會觸發部署。

## 已收錄技能

目前收錄 **13 個技能**，後續可持續擴充。

| 技能 | 識別名稱 | 適用情境 | 主要產出 |
|---|---|---|---|
| [RPO（技能導航）](skills/rpo/SKILL.md) | `rpo` | 不知道該用哪個技能，或一個產品任務可能對應多個技能 | 選出合適技能與理由；需要時接續執行 |
| [RPO-探索問題](skills/rpo-explore-problems/README.md) | `rpo-explore-problems` | 想法還很模糊、不確定問題出在哪，或需要先釐清真正要解決什麼 | 問題定義、事實與假設、待確認事項、下一步驗證方向 |
| [RPO-Problem Discovery](skills/rpo-problem-discovery/SKILL.md) | `rpo-problem-discovery` | 整理初始產品定位或精實畫布中的問題與現有替代方案 | 可貼入畫布的問題與現有替代方案、關鍵假設及待驗證事項 |
| [RPO-Market Segments（市場分群）](skills/rpo-market-segments/SKILL.md) | `rpo-market-segments` | 探索潛在市場、辨識目標客群，或評估產品適合服務哪些人 | 3–5 個客群的人口／企業特徵、JTBD、痛點、產品適配與競爭分析 |
| [RPO-MVP（最小可行產品）](skills/rpo-mvp/SKILL.md) | `rpo-mvp` | 準備推出第一個產品，或需要縮小產品範圍 | 單一核心功能、最簡實作方式、短期交付範圍、初始定價與回饋蒐集方式 |
| [RPO-價值主張](skills/rpo-value-proposition/SKILL.md) | `rpo-value-proposition` | 釐清產品定位、目標顧客需求與替代方案的差異 | 七行價值主張及必要的假設與待驗證事項 |
| [RPO-產品目標](skills/rpo-product-goals/SKILL.md) | `rpo-product-goals` | 制定或檢視可衡量的產品目標 | 以 What、Why、KPI、ROI、Done by 整理的候選目標 |
| [RPO-同步產品脈絡](skills/rpo-sync-stp/SKILL.md) | `rpo-sync-stp` | 將目前對話中的價值主張、產品目標與市場客群整理至專案背景 | `RPO-CONTEXT.md` 中有狀態與來源的產品脈絡 |
| [RPO-PBI 模板](skills/rpo-pbi-template/SKILL.md) | `rpo-pbi-template` | 將需求整理為產品待辦項目與故事 | User Story、Job Story 或 System Story，以及驗收標準 |
| [RPO-需求釐清與分析](skills/rpo-requirement-refinement/SKILL.md) | `rpo-requirement-refinement` | 需求有歧義、需要確認問題與目標，或評估可行方向 | 確認後的需求理解、分析、建議方向與待驗證事項 |
| [RPO-需求拆解](skills/rpo-split/SKILL.md) | `rpo-split` | 將需求、功能或 Epic 拆成可逐步交付的工作項目 | Backlog 拆解、驗收條件、依賴與交付建議 |
| [RPO-需求排序](skills/rpo-priority/SKILL.md) | `rpo-priority` | 依產品價值與目標排序需求或 Product Backlog | 具體排序、理由、取捨及待驗證假設 |
| [RPO-Acceptance Criteria](skills/rpo-acceptance-criteria/SKILL.md) | `rpo-acceptance-criteria` | 撰寫、補充或檢視需求的驗收標準 | 以 Given–When–Then 表達的可驗證情境 |

## PO 工作情境與擴充方向

以下是技能集合的擴充方向；目前已提供的技能以「已收錄技能」表格為準。

| 工作情境 | 可加入的技能方向 |
|---|---|
| 問題探索與產品發現 | 問題釐清、訪談準備、使用者回饋整理、機會辨識 |
| 市場研究與客群理解 | 市場分群、客群輪廓、競品分析、市場規模評估 |
| 需求與範圍管理 | 需求拆解、User Story、驗收條件、PRD、範圍取捨 |
| 價值判斷與優先排序 | 價值評估、假設排序、Backlog 整理、產品路線圖 |
| 團隊協作與交付 | Sprint 準備、依賴整理、利害關係人溝通、交付風險盤點 |
| 驗收與成效追蹤 | 測試情境、成果驗收、指標定義、實驗設計與回顧 |
| 持續改善 | Retrospective、流程問題整理、產品決策紀錄 |

## 安裝

選擇需要的技能，將 `skills/<技能識別名稱>/` 整個目錄複製到使用工具的技能目錄。保留目錄內的 `SKILL.md`、`agents/` 與其他附帶資源。

若要用 `rpo` 自動挑選並接續執行技能，請一併安裝它可能選用的技能；未安裝的技能只能推薦，無法直接執行。

### Codex 專案技能

以「探索問題」為例，在下載的儲存庫根目錄執行以下指令，並將 `/path/to/your-project` 換成你的專案路徑：

```bash
mkdir -p /path/to/your-project/.agents/skills
cp -R skills/rpo-explore-problems /path/to/your-project/.agents/skills/
```

若要安裝其他技能，將上述來源目錄換成「已收錄技能」表格中對應的 `skills/<技能識別名稱>`。

安裝後，技能檔案應位於：

```text
你的專案/.agents/skills/rpo-explore-problems/SKILL.md
```

### Claude Code 專案技能

將選定的技能目錄放到使用專案的 `.claude/skills/`。例如：

```text
你的專案/.claude/skills/rpo-explore-problems/SKILL.md
```

## 專案基本設定

除 `rpo-sync-stp` 外，各技能開始工作時會讀取**目前工作專案根目錄**的 `RPO-CONTEXT.md`，作為共用背景；這個位置是使用技能的專案，而不是技能的安裝目錄。沒有該檔案或無法讀取時，技能仍會依原流程執行。當次使用者指示優先；重要資訊若互相衝突，技能會指出並釐清。

可在使用技能的專案根目錄建立 `RPO-CONTEXT.md`，例如：

```markdown
# 專案基本設定

- 產品與目標：協助小型團隊管理產品需求。
- 目標使用者：小型團隊的產品負責人。
- 現況與已知問題：需求分散在多個工具；影響程度待驗證。
- 常用術語：PBI 指產品待辦項目。
- 輸出偏好：繁體中文，精簡條列。
```

內容可依專案調整，並標示假設及待驗證資訊；避免放入密碼、API 金鑰等機密。技能只會取用與當次任務相關的內容。`rpo-sync-stp` 則會讀取並更新此檔中的價值主張、產品目標與市場客群；如果檔案含有其他內容，會先詢問如何處理，避免刪除資料。新增讀取專案背景的技能時，應在其 `SKILL.md` 加入相同的讀取規則，讓單獨安裝時仍可使用。

## 使用

不知道該選哪個技能時，可描述目前情境並請 `rpo` 判斷；若同時提出工作目標，它會在選出可用技能後接續處理：

```text
$rpo 我有個新產品想法，但還不確定該先釐清問題、驗證需求，還是做 MVP。請幫我選合適的技能並開始。
```

「探索問題」安裝後可以直接描述工作情境，或指定要使用的技能。例如：

> 用探索問題幫我釐清：使用者常說流程很麻煩，但我還不知道真正卡在哪裡。

也可以在 Codex 中使用技能識別名稱：

```text
$rpo-explore-problems 先幫我想清楚要解決什麼，再討論做法。
```

RPO-Problem Discovery 適合將模糊的產品構想整理成定位或精實畫布初稿。提供目標使用者、工作情境、遇到的困難及目前做法；資訊不足時，技能會分輪釐清，並區分已知資訊與待驗證假設。撰寫前預設會請你確認摘要，也可以明確授權依現有資訊和合理假設先產出：

```text
$rpo-problem-discovery 我想為小型團隊設計產品需求管理工具。請依目前資訊整理精實畫布的問題與現有替代方案，標示待驗證假設。
```

Market Segments 可用來探索產品的潛在客群。提供產品描述，並附上已有的訪談、研究或客戶資料：

```text
$rpo-market-segments 我們正在設計一款協助小型團隊管理產品需求的工具。請辨識 3–5 個潛在客群，分析各自的 JTBD、痛點與產品適配程度，並標示需要驗證的假設。
```

MVP 技能協助將已準備交付的構想縮小到一件核心工作，先考慮手動或現有工具，再決定需要產品化的部分：

```text
$rpo-mvp 我們想推出協助小型團隊整理需求的第一版產品。請幫我縮小範圍，找出最快能交付並收集回饋的做法。
```

價值主張技能協助釐清產品、目標顧客及替代方案，再撰寫七行定位。預設會在撰寫前確認摘要；也可明確要求跳過確認並標示假設：

```text
$rpo-value-proposition 為協助小型團隊管理產品需求的工具撰寫價值主張，請先幫我釐清目標顧客與替代方案。
```

其他技能可依工作階段使用，例如：

```text
$rpo-product-goals 根據目前產品背景，提出可衡量的候選產品目標。
$rpo-sync-stp 將這段對話中的價值主張、產品目標與市場客群同步到專案背景。
$rpo-pbi-template 將這項需求整理成適合的故事與驗收標準。
$rpo-requirement-refinement 先幫我釐清這項需求的問題、目標與限制，確認後再提出建議。
$rpo-split 將這個功能拆成可逐步交付的 backlog 項目。
$rpo-priority 根據產品價值與目標，協助排序這些 backlog 項目。
$rpo-acceptance-criteria 為這個 user story 撰寫可驗證的驗收標準。
```

`rpo-requirement-refinement` 在提出具體建議前會請使用者確認需求理解與評估依據；`rpo-priority` 在產出最終排序前會確認價值聲明與產品目標。`rpo-pbi-template` 的確認流程及其他技能的詳細使用方式，請參考各自的技能說明。

個別技能的流程與範例，請參考該技能目錄內的說明。

## 儲存庫結構

```text
rpo-skills/
├── README.md
└── skills/
    ├── rpo-acceptance-criteria/SKILL.md
    ├── rpo-explore-problems/           # 含 README 與 agents
    ├── rpo-problem-discovery/SKILL.md
    ├── rpo-market-segments/            # 含 LICENSE
    ├── rpo-mvp/SKILL.md
    ├── rpo-pbi-template/SKILL.md
    ├── rpo-priority/SKILL.md
    ├── rpo-product-goals/SKILL.md
    ├── rpo-requirement-refinement/SKILL.md
    ├── rpo/SKILL.md
    ├── rpo-split/SKILL.md
    ├── rpo-sync-stp/SKILL.md
    └── rpo-value-proposition/SKILL.md
```

每個技能目錄皆包含 `SKILL.md`。

## 新增技能

1. 在 `skills/` 下建立獨立目錄，以 `rpo-` 開頭，使用小寫英文與連字號命名。
2. 撰寫 `SKILL.md`，包含 `name`、`description`，以及適用情境、工作流程和預期產出。
3. 視需要加入 `agents/openai.yaml`、範例、參考資料或工具腳本。
4. 以實際工作情境確認技能能正確觸發、提問與產出，再將它加入上方「已收錄技能」表格。

技能應清楚區分事實、推論與假設，保留使用者的決策權，並在資訊不足時說明仍需確認的事項。

## 來源與致謝

「探索問題」改編自 [grill-boss 繁體中文原始版本](https://github.com/WeAgileio/rpo-skill/tree/b65446a97d55e95e2ad2dcd91bcb40d235ee43c3)，原始方法來自 [onlyLT/grill-boss](https://github.com/onlyLT/grill-boss)。此版本將情境延伸為通用問題探索，保留分輪提問、事實查證與假設清單等做法。

「Market Segments」來自 Paweł Huryn 的 [PM Skills Marketplace](https://github.com/phuryn/pm-skills/tree/main/pm-market-research/skills/market-segments)，收錄本專案已安裝的 `pm-market-research` 2.1.0 版本，保留原始英文內容與參考連結。該技能採用 MIT 授權，授權與著作權聲明見 [skills/rpo-market-segments/LICENSE](skills/rpo-market-segments/LICENSE)。

「MVP」收錄自 Sahil Lavingia 的 [skills/mvp](https://github.com/slavingia/skills/blob/main/skills/mvp/SKILL.md)，保留原始英文內容，並加入本專案共用的 `RPO-CONTEXT.md` 讀取規則。

「RPO」的技能選擇流程參考 [laoyeye](https://github.com/LearnPrompt/laoyeye/blob/main/skills/laoyeye/SKILL.md)，並依本專案的技能與啟動規則重新設計。

「需求釐清與分析」的評估維度參考 Paweł Huryn 的 [prioritize-features skill](https://github.com/phuryn/pm-skills/blob/main/pm-product-discovery/skills/prioritize-features/SKILL.md)，並依本專案需求確認與釐清流程改寫。

「價值主張」依 Geoffrey A. Moore 的定位方法整理，七行格式及參考資料見 [技能說明](skills/rpo-value-proposition/SKILL.md)。

## Release Notes

### v0.3.2 — 2026-12-10

- 簡化專案安裝與問題初稿範本，從市場客群到驗收標準提供可分別複製的提示詞與授信範例。
- 授信練習加入七行電梯簡報、五點產品目標與需求功能清單。第 03～07 階段新增同步提醒，完成檢查共 38 項。

### v0.3.1 — 2026-12-09

- 指南改為安裝全部 13 個 Skill，再依序完成九項 PO 與 AI 協作練習，從問題探索到驗收標準。
- 線上版與下載版同步更新繁體中文提示詞、授信案例與製作者連結。線上版可逐項記錄 33 個完成檢查。

### v0.3.0 — 2026-12-08

- 破壞性變更：已移除 rpo-handoff。升級時，請從既有提示詞與工作流程中移除 $rpo-handoff 呼叫。
- 技能總數由 14 個調整為 13 個，包含 $rpo 導航與 12 個可推薦的技能。README 清單與導航已同步更新。

### v0.2.0 — 2026-12-08

- 破壞性變更：技能改用 rpo- 前綴，導航仍使用 $rpo。升級時請依 README 清單安裝新版技能，並更新提示詞中的舊名稱，例如將 $initial-problem-discovery 改為 $rpo-problem-discovery，將 $ac 改為 $rpo-acceptance-criteria。
- 技能清單調整為 14 個，包含導航 $rpo 與 13 個可推薦的技能。已移除 brainstorm-experiments-new。
- GitHub Pages 練習指南與兩份下載版指南改為繁體中文，並同步更新 Codex 和 Claude Code 的安裝路徑、呼叫範例與練習提示詞。

### v0.1.0 — 2026-11-18

- 指南的「安装到当前工作文件夹」提示詞改為安裝倉庫中的全部 Skill，並保留安裝路徑確認、完整資源保留與安裝後讀取檢查要求。
