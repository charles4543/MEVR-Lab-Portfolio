# 01 課程設計

課程資訊、教學流程、評分方式，以及 115-1（實際執行）與 116-1（規劃）的週次安排。

---

## 課程資訊

| 項目 | 內容 |
|---|---|
| 課程名稱 | 機電整合系統與虛擬實境實驗／Mechatronic System and Virtual Reality Lab |
| 開課單位 | 國立陽明交通大學 電機工程學系 |
| 課號／永久課號 | 515153／EEEC20123 |
| 學分 | 3 學分，選修實驗 |
| 先修課程 | 計算機概論與程式設計 |
| 教材 | W. Bolton, *Mechatronics: Electronic Control Systems in Mechanical and Electrical Engineering*, 7th ed., Pearson, 2018；教師與助教自編教材 |
| 首次開設 | 115 學年度第 1 學期（2026 年 9 月–12 月），每週四上課 |
| 115-1 修課生 | 12 人（電機系大三 10 人、大四 1 人、百川學士學位學程大二 1 人），2 人一組共 6 組 |
| 公開課綱 | [NYCU 課程時間表 115-1 課號 515153](https://timetable.nycu.edu.tw/?r=main/crsoutline&Acy=115&Sem=1&CrsNo=515153&lang=en-us) |

**課程目標**：培養學生將微控制器系統、VR 開發等知識轉化為實務技能的能力。

## 教學流程

每個實驗單元依循「實作先行」的四個步驟：

```
① 基礎課題試作與反思 ──► ② 講師理論講述 ──► ③ 進階課題實作 ──► ④ Unity 與 VR 自學作業
   先動手，碰到問題          針對試作時遇到的       在理解原理後          課後依官方教學
                             問題講解原理           完成進階課題          進度自學
```

## 評分方式（115-1）

| 項目 | 比例 |
|---|---|
| 隨堂實作課題 | 40% |
| 期末自由專題 | 40% |
| Unity 自學與作業 | 20% |

期末專題評分規準見 [04_assessment](../04_assessment/)。

---

## 115-1 週次（實際執行）

課程由兩類課題並行：**MCU／MPU 課堂課題**（Arduino → Raspberry Pi → MAX78000）在課堂上實作；**VR 自學課題**（Unity → VR）在課後依官方教學自學。各單元實際內容依助教編寫的教材執行，詳見 [02_unit-labs](../02_unit-labs/)。

| 週 | 日期 | MCU／MPU 課堂課題 | VR 自學課題 | 期末專題 |
|---|---|---|---|---|
| 1 | 9/10 | 課程導引、環境建置 | — | |
| 2 | 9/17 | Arduino 1：GPIO、LED、PWM | Unity Essentials（Unity HW1） | |
| 3 | 9/24 | Arduino 2：感測器與馬達、外部中斷 | Junior Programmer：Player Control | |
| 4 | 10/1 | Arduino 3：Timer 中斷、串列通訊 | Junior Programmer：Player Control（Unity HW2） | |
| 5 | 10/8 | Arduino 4：無線通訊、PID 控制 | Junior Programmer：Basic Gameplay（Unity HW3） | |
| 6 | 10/15 | Raspberry Pi 1：Linux、遠端開發、GPIO | Junior Programmer：User Interface | |
| 7 | 10/22 | Raspberry Pi 2：相機、OpenCV、AI 推論 | Junior Programmer：User Interface（Unity HW4） | |
| 8 | 10/29 | Raspberry Pi 3：與 Arduino 串列通訊、MCU+MPU 整合 | VR Development：VR Basics（VR HW1） | |
| 9 | 11/5 | MAX78000 1：MCU 原理與 MAX78000 架構 | VR Development：Events and Interactions | |
| 10 | 11/12 | MAX78000 2：AI 訓練開發環境 | VR Development：Events and Interactions（VR HW2） | 提案（Proposal） |
| 11 | 11/19 | MAX78000 3：Edge AI 與模型訓練流程 | Arduino ⇄ VR 雙向整合小專題（VR HW3） | 課堂討論 |
| 12 | 11/26 | MCU 與 VR 整合、與助教討論專題 | | 提案定稿 |
| 13 | 12/3 | 期末專題製作 | | |
| 14 | 12/10 | 期末專題製作 | | GitHub 繳交（12/14） |
| 15 | 12/17 | 期末專題發表 | | 發表、互評投票 |
| 16 | 12/24 | 預備週 | | |

---

## 116-1 週次（規劃）

依 115-1 的學生回饋與助教觀察調整，目前為規劃版本，實際週次以 116-1 公告課綱為準。

| 週 | MCU／MPU 課堂課題 | VR 自學課題 | 期末專題 |
|---|---|---|---|
| 1 | 課程導引、環境建置 | Unity 1 | 分組 |
| 2 | Arduino 1 | Unity 2 | |
| 3 | Arduino 2 | Unity 3 | |
| 4 | Arduino 3 | Unity 4 | |
| 5 | Arduino 4：**PID 控制小專題** | Unity 5 | |
| 6 | Raspberry Pi 1 | Unity 6 | |
| 7 | Raspberry Pi 2 | VR 1 | |
| 8 | Raspberry Pi 3：**MCU＋MPU 整合小專題** | VR 2 | |
| 9 | MAX78000 1 | VR 3 | 第一次提案報告 |
| 10 | MAX78000 2 | **MCU＋VR 整合小專題** | 與助教討論 |
| 11 | MAX78000 3：**AI 模型訓練小專題** | | 與助教討論、提案最終版報告 |
| 12–14 | 分組專題實作 | | |
| 15 | 期末專題發表 | | |
| 16 | 預備週 | | |

- 期末專題由自由命題改為不同領域學者出題的情境專題，見 [03_expert-scenarios](../03_expert-scenarios/)。
- VR 自學課題：115-1 學生反映自學內容前後耗時不平衡，116-1 的內容與進度可能微調，核心內容與 115-1 相同。

## 依 115-1 匿名問卷與訪談整理的三項調整（規劃）

| 115-1 觀察 | 116-1 調整 |
|---|---|
| 學生多把各單元視為獨立區塊，看不出與期末專題的關聯 | 四個單元都以小專題收尾，練習「感測 → 決策 → 通訊 → 致動」的整合 |
| 自由命題下，學生不清楚專題該做多大、多完整 | 改由領域學者提出真實情境，並提供規模範例 |
| 後段單元時數膨脹，專題製作時間被壓縮 | 分組專題實作集中為連續 3 週 |
