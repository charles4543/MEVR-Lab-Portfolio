# 機電整合系統與虛擬實境實驗｜課程教材與學生成果

**Mechatronic System and Virtual Reality Lab — Course Materials and Student Showcase**

國立陽明交通大學 電機工程學系｜授課教師：洪境晨（電控工程研究所 助理教授）

> 本 Repo 整理「機電整合系統與虛擬實境實驗」2026 年首次開設的實際內容與學生成果、2027 年的課程規劃（標示與 2026 的差異與理由），以及授課教師過去於日本早稻田大學擔任 *Mechatronics Laboratory Advanced* 授課教師時的課程與學生作品。內容會隨課程進行持續更新，各次更新見 [CHANGELOG](CHANGELOG.md)。

---

## 課程簡介

| 項目 | 內容 |
|---|---|
| 開課單位 | 國立陽明交通大學 電機工程學系 |
| 學分／性質 | 3 學分，大學部選修實驗（以大三為主） |
| 首次開設 | 115 學年度第 1 學期（2026 年秋季） |
| 授課語言 | 中文 |
| 修課人數 | 115-1：12 人，2 人一組共 6 組 |

16 週課程以「實作先行」為主軸，MCU／MPU 課堂課題與 VR 自學課題並行，最後以 MCU＋VR 整合的期末專題收尾：

```
MCU／MPU   Arduino ──► Raspberry Pi ──► ADI MAX78000 ──► 期末專題
           (GPIO、感測器、   (Linux、OpenCV、     (Edge AI          (MCU/MPU
            馬達、通訊、PID)  YOLO、MCU+MPU)       模型訓練)          ＋ Unity VR)
VR 自學    Unity ──────────► VR (Meta Quest 3S) ──► Arduino ⇄ VR 雙向整合
```

## 目錄

| 資料夾 | 內容 | 狀態 |
|---|---|---|
| [2026_course](2026_course/) | **2026 課程（115-1，實際執行）**：課程資訊、教學流程、評分、週次、[單元教材](2026_course/unit-labs/)、[學生期末成果](2026_course/showcase/) | 課程（含期末專題評分）與單元初版；成果待 12/17 發表後加入 |
| [2027_plan](2027_plan/) | **2027 課程規劃（116-1）**：以 2026 為基礎，標示所有調整與理由；[單元教材](2027_plan/unit-labs/)、[領域學者情境出題](2027_plan/expert-scenarios/) | 規劃初版；出題內容建置中 |
| [2026_survey-interview](2026_survey-interview/) | 2026 期末專題回饋的問卷題目、訪談大綱與分析方式（僅放工具，不含學生回覆） | 完成 |
| [waseda_showcase](waseda_showcase/) | 早稻田大學 Mechatronics Laboratory Advanced 課程概要與兩件學生期末作品 | 作品說明與影片連結補齊中 |

## 相關 Repo

- Arduino Lab 範本：[2026MEVR_Arduino_Lab_RepoTemplate](https://github.com/mirai609/2026MEVR_Arduino_Lab_RepoTemplate)

## 版本說明

- 重要時間點的內容以 Git tag 保存，例如 `submission-2026-12-10`（教學實踐研究計畫送件時的版本）。
- 之後新增或修改的內容皆記錄於 [CHANGELOG](CHANGELOG.md)，並標註日期。

## 個資與授權

- 學生作品皆經作者同意後公開，以組別代號呈現，不揭露姓名、學號等個人資料。
- 影片以外部連結提供，不直接存放於本 Repo。
- 授權條款：待定。

## 聯絡

洪境晨｜國立陽明交通大學｜charles4543@nycu.edu.tw
