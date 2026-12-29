# 陳家榮｜IT 維運與資訊安全管理作品集

**作品集網站：** https://coloplay1.github.io/portfolio/  
**GitHub：** https://github.com/coloplay1

以實際維運與資安管理需求為出發點，涵蓋多系統帳號治理、ISO/IEC 27001 導入輔助工具、機房網路監控工具與離線辦公資安工具。

## 核心能力

- **身分與系統維運**：Active Directory、Synology NAS、郵件系統整合、Ragic 關聯建模、PowerShell／SSH 唯讀盤點、差異比對與 SOP 建置
- **資安治理與合規**：ISO/IEC 27001:2022（含 Amd 1:2024）、ISO/IEC 27005 風險評鑑、SoA 連動管理、權限生命週期與職責分離
- **網路維運與安全工程**：SNMP／LLDP／NetFlow 監控與告警、無外連 CSP、CVE 弱點元件控管、Windows DPAPI 加密、離線文件個資清除、GitHub Actions CI 自動化測試

## 作品一覽

| 作品 | 重點與成果 | 連結 |
|---|---|---|
| 多系統帳號、權限與資產關聯管理系統 | 以 Ragic 建立十張關聯表單整合 AD、3 台 NAS 與郵件帳號；完成 **4 平台、500+ 帳號、900+ 群組關聯**首次全面盤點並修正 6 類異常 | [網頁版](https://coloplay1.github.io/portfolio/works/ragic.html)・[PDF](ragic-account-system.pdf) |
| 系統維護作業手冊 | AD（PowerShell）／Synology NAS（SSH）唯讀匯出、穩定識別鍵、匯入順序與抽查驗證之 7 步 SOP | [網頁版](https://coloplay1.github.io/portfolio/works/ops.html)・[PDF](ops-maintenance-manual.pdf) |
| ISMS 條款對照台 | ISO 27001 導入工具：108 實務情境、風險評鑑與 SoA 連動、兩階段稽核準備、32 份範本自動帶入 Word／Excel、無外連 CSP 與 CVE 弱點替換；含 **181 項單元測試**與 Playwright 冒煙測試 | [Demo](https://coloplay1.github.io/isms-mapper/)・[原始碼](https://github.com/coloplay1/isms-mapper)・[指南](https://coloplay1.github.io/isms-mapper/guide/) |
| RackTrace 機房線路對應圖 | 點埠追出整條實體路徑、2.5D 戰情室與故障模擬；搭配 Windows 常駐服務（DPAPI 加密、CI 實機靜默安裝驗證）支援 SNMP 自動掃描、LLDP／MAC 圖面對帳、NetFlow／風暴偵測與多通道告警 | [網頁版](https://coloplay1.github.io/netmap/)・[原始碼](https://github.com/coloplay1/netmap)・[手冊](https://coloplay1.github.io/netmap/manual.html)・[PDF](https://github.com/coloplay1/netmap/releases/download/manual-latest/RackTrace-manual.pdf) |
| FoldPDF 離線 PDF 編輯工具 | Windows 10／11 離線 PDF 編輯與批次合併桌面工具：零檔案外傳、永久塗黑與清除隱藏 XMP、多組分割與跨檔拖頁、掃描檔修正、依書籤／範圍拆分、離線繁中 OCR 與 SHA-256 更新驗證；已上架 Microsoft Store | [Microsoft Store](https://apps.microsoft.com/detail/9PKD6GRZH926)・[GitHub 下載](https://github.com/coloplay1/PDFEditor/releases/latest)・[原始碼](https://github.com/coloplay1/PDFEditor)・[線上指南](https://coloplay1.github.io/PDFEditor/)・[PDF](https://github.com/coloplay1/PDFEditor/releases/latest/download/FoldPDF-Manual-zh-TW.pdf) |
| ISMS 與帳號權限管理整合實例 | 對應 ISO/IEC 27001:2022（A.5.15～A.5.18、A.6.5、A.8.2、A.8.3），落實申請、核准、執行與覆核職責分離 | [網頁版](https://coloplay1.github.io/portfolio/works/isms.html)・[PDF](isms-account-integration.pdf) |

## 說明

作品中的人員、帳號與案件資料皆為虛構或已遮蔽，不含任何公司實際資料；ISO/IEC 27001 對應僅為設計對照，不代表已通過驗證。
