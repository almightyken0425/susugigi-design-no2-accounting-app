# 記帳 App 設計指令

- 本 repo 是 Module Design git。
- module id 是 `no2_accounting_app`。
- 本 repo 是設計標準仲裁端。
- 本 repo 承載 design canvas。

## 工件邊界

- Design 仲裁視覺與互動。
- Spec 仲裁資料與邏輯。
- Impl 跟隨兩側決議。
- Explorations 不影響其他層。
- 配對規則以產品註冊表為準。
- 跨層分支必須逐字一致。
- 配對 commit 使用相同內容。

## Canvas 結構

- 入口是 `project/susugigi.html`。
- Router 位於 `90_workbench/app.jsx`。
- 頂層分頁由 Router 仲裁。
- Foundations 清單以 Router 為準。
- Screens 清單以 Router 為準。
- Explorations 清單以 Router 為準。
- Components 屬於 Foundations。

## 命名規則

- remote repo 使用 `susugigi-design-no2-accounting-app`。
- 入口檔使用產品 slug `project/susugigi.html`。
- Design stage 目錄固定使用兩位數 `NN_lowercase_snake_case`。
- stage 內目錄與檔案使用 `lowercase_snake_case`。
- 有順序的工件使用 `noN_lowercase_snake_case`，序號不補零。
- React export 與瀏覽器全域識別字保留程式碼慣例。
- `AGENTS.md`、`CLAUDE.md`、`README.md` 與 `SKILL.md` 保留平台約定名稱。

## 動工路由

- 修改前使用 `product-scope`。
- Markdown 必須使用 `doc-markdown`。
- 設計工件不套用 `code-spec`。
- 預覽前遵守 launch registry。
- 不主動啟動 Metro 或 simulator。

## 指令疊加

- 子目錄只寫局部差異。
- 共通配對規則只留本層。
- 子規則不得放寬本層規則。

## 指令檔維護

- `AGENTS.md` 是規則單一真相。
- `CLAUDE.md` 僅保留相容入口。
- 不在相容入口複製規則。

## ai-company 共用入口

從獨立 Git 或 worktree 工作時，先核對 `~/Doc/ai-company/AGENTS.md`，再按需要讀取公司方法。

- 產品規劃用 `~/Doc/ai-company/.agents/skills/company-product/SKILL.md`。
- 修改前依 `~/Doc/ai-company/.agents/skills/company-impact/SKILL.md` 核對實際影響。
- 規格工作用 `~/Doc/ai-company/.agents/skills/company-spec/SKILL.md`。
- 跨層唯讀審查用 `~/Doc/ai-company/.agents/skills/company-alignment/SKILL.md`。

公司來源缺失時，繼續本 Git 可獨立完成的通用工作。列明缺口，只暫停依賴公司規則的操作。
