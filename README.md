# science-fair-report-workflow（update-shared-drive-document）v1.0.0

**科展作品書逐章整合、定稿檢核與 Google Drive 原共編檔更新 Skill**

協助在科展作品書修改後逐章整合與檢查完整性；研究完成時以學生觀點統整全文、核對最新 APA 與當屆 30 頁上限等篇幅排版規定（補充說明採原生紅字），並在授權下更新 Google Drive 原共編檔，完整保留學生權限、連結並讀回驗證。

## 核心特色
- **雙模式支援**：「研究進行中」保留可編輯紀錄表與實驗設計；「研究完成定稿」統一以學生觀點統整全文
- **全書一致性檢查**：建立「研究目的 → 子實驗 → 器材 → 方法 → 示意圖 → 紀錄表 → 結果 → 討論結論」對照
- **30 頁上限實測工具**：內附 `scripts/check_report_pages.py` 依實際輸出 PDF 逐頁驗證
- **原檔安全替換**：以原檔 ID 與 SHA-256 驗證，透過 `scripts/replace-docx-in-place.ps1` 保留連結與既有協作者權限

## 目錄結構
```text
science-fair-report-workflow/
├── SKILL.md
├── README.md
├── VERSION
├── agents/
│   └── openai.yaml
├── references/
│   ├── science-fair-review.md
│   └── student-finalization.md
└── scripts/
    ├── check_report_pages.py
    ├── replace-docx-in-place.ps1
    ├── test_check_report_pages.py
    └── test-replace-docx-in-place.ps1
```

## 快速使用
對 Agent 說：
```text
使用 update-shared-drive-document 檢查這份科展作品書各章完整性，確認後更新回 Google Drive 原共編檔。
```
