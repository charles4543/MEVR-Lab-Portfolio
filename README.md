# 機電整合系統與虛擬實境實驗｜課程教材與學生成果

**Mechatronic System and Virtual Reality Lab — Course Materials and Student Showcase**

國立陽明交通大學 電機工程學系｜授課教師：洪境晨（電控工程研究所 助理教授）

> 本 Repo 整理「機電整合系統與虛擬實境實驗」的課程設計、單元教材索引、專家情境出題、評量工具與學生期末專題成果，並收錄授課教師過去於日本早稻田大學擔任 *Mechatronics Laboratory Advanced* 授課教師時的參考資料。內容會隨課程進行持續更新，各次更新見 [CHANGELOG](CHANGELOG.md)。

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
| [01_course-design](01_course-design/) | 課程資訊、教學流程、評分方式、115-1 與 116-1 週次 | 初版 |
| [02_unit-labs](02_unit-labs/) | Arduino、Raspberry Pi、MAX78000、Unity／VR 各單元內容與驗收方式 | 初版 |
| [03_expert-scenarios](03_expert-scenarios/) | 116 學年度起由不同領域學者出題的情境專題：出題流程與出題單模板 | 建置中 |
| [04_assessment](04_assessment/) | 期末專題評分規準、課程回饋問卷與訪談大綱（僅放工具，不含學生回覆） | 建置中 |
| [05_showcase-nycu-2026](05_showcase-nycu-2026/) | 115-1 學生期末專題成果（12/17 發表後陸續加入） | 待補 |
| [06_waseda-reference](06_waseda-reference/) | 早稻田大學 Mechatronics Laboratory Advanced 課程概要與學生作品 | 建置中 |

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
