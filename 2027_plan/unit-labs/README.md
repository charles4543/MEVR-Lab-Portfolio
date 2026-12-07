# 2027 單元教材（規劃）

以 [2026 單元教材](../../2026_course/unit-labs/) 為基礎。🆕 為新增，🔄 為調整，沒有標示的部分比照 2026。各項調整理由見 [2027 規劃總覽](../#與-2026-相比的調整依-115-1-匿名問卷與訪談整理)。

> [!NOTE]
> **本學期的主要改變**：2026 年這些整合內容以一般「課題」形式出現（PID 平衡板只是加分項目），學生看不出整合的意義。2027 年四個單元都包裝成收尾小專題，**在各單元一開始就預告**將以哪個小專題總結；Raspberry Pi 與 VR 自學的小專題都以「與 Arduino 整合」收尾，讓學生在進入期末專題前，先分段練過「感測 → 決策 → 通訊 → 致動」的整合。

| 單元 | 週次 | 平台 | 收尾小專題 |
|---|---|---|---|
| [Arduino](#arduino) | 第 2–5 週 | Arduino Uno R3 | 🔄 PID 平衡板小專題（2026 為加分項目） |
| [Raspberry Pi](#raspberry-pi) | 第 6–8 週 | Raspberry Pi 4 Model B | 🔄 MCU＋MPU 整合小專題（與 Arduino 整合） |
| [ADI MAX78000](#adi-max78000) | 第 9–11 週 | MAX78000 EV Kit | 🆕 AI 模型訓練小專題 |
| [Unity／VR 自學](#unityvr-自學) | 🔄 第 1–10 週（課後） | Unity、Meta Quest 3S | 🔄 MCU＋VR 整合小專題（與 Arduino 整合，第 10 週） |

---

## Arduino

**課題範本**：[2026MEVR_Arduino_Lab_RepoTemplate](https://github.com/mirai609/2026MEVR_Arduino_Lab_RepoTemplate)

| Lab | 主題 | 課題內容 |
|---|---|---|
| 1 | GPIO、LED、PWM | 可變電阻調光、RGB LED 三輸入混色 |
| 2 | 感測器與馬達、外部中斷 | 電位器控制直流馬達、超音波感測器控制伺服馬達、比較中斷與輪詢（polling） |
| 3 | Timer 中斷、串列通訊 | 比較 Timer 中斷與 `delay()`、以 C# GUI 與 Arduino 雙向串列通訊 |
| 4 | 無線通訊、PID 控制 | 無線模組通訊、🔄 **PID 平衡板小專題**（2026 為加分項目，2027 改為單元收尾小專題） |

- **課題結構**：每個 Lab 分為 Basic Task 與 Advanced Task。
- **繳交與驗收**：以 GitHub 繳交，每個課題附 `report.md` 與示範影片。
- **鷹架撤除**：Lab 0–3 使用助教提供的範本 repo；Lab 4 學生自行建立 repo 並練習分組協作。

---

## Raspberry Pi

> 🔄 教材由 116-1 新任助教簡化回原規劃的份量（每週約 2 小時完成實作），核心內容不變。

**硬體**：Raspberry Pi 4 Model B、Camera Module 3 Wide、Arduino Uno R3、L293D 馬達驅動與小型直流馬達

每個 Lab 採相同結構：Requirements → Execution → Verification → Implementation Review → Final Demo → Questions。

| Lab | 主題 | Final Demo |
|---|---|---|
| 1 | 遠端開發（SSH、VS Code Remote）、Linux 指令、Git、Python 虛擬環境、GPIO | 按鈕控制 LED，並以 Git commit 記錄過程 |
| 2 | 相機擷取 → OpenCV 影像處理 → 影像分類，量測各階段延遲與 FPS | 依程式骨架完成物件偵測 |
| 3 | 串列通訊、自訂命令控制 Arduino | 🔄 **MCU＋MPU 整合小專題**（2026 為 Lab 3 的 Final Demo 課題）：物件偵測 → Raspberry Pi 判斷 → 串列傳送命令 → Arduino 驅動馬達 |

- **驗收方式**：Final Demo＋口頭抽問＋書面問答。
- **鷹架撤除**：完整參考程式 → 程式骨架 → 整合部分不提供參考解法。

---

## ADI MAX78000

> 🔄 教材由 116-1 新任助教簡化回原規劃的份量（每週約 2 小時完成實作），核心內容不變。

**硬體**：MAX78000 EV Kit（Arm Cortex-M4F＋CNN 加速器）、相機模組、除錯器。開發板由 Analog Devices 贊助。

| Lab | 主題 | 內容 |
|---|---|---|
| 1 | MCU 原理與 MAX78000 架構 | MCU 的組成、與 Arduino Uno 的規格比較、開發套件與接線 |
| 2 | AI 訓練開發環境 | WSL2＋Ubuntu、Python、PyTorch、GPU 加速、虛擬環境、ai8x 訓練與合成工具 |
| 3 | Edge AI 與模型訓練流程 | Training → Synthesis → Deployment、量化感知訓練、🆕 **AI 模型訓練小專題** |

---

## Unity／VR 自學

> 🔄 自學從第 1 週開始。115-1 學生反映自學內容前後耗時不平衡，各作業的內容與進度可能微調，核心內容比照 2026。

| 作業 | 課程內容 | 繳交方式 |
|---|---|---|
| Unity HW1–4 | Unity Essentials；Junior Programmer：Player Control、Basic Gameplay、User Interface | 發布為 WebGL，繳交網址 |
| VR HW1–2 | VR Development：VR Basics、Events and Interactions | 建置到 Meta Quest 3S，向教師或助教展示 |
| 🔄 MCU＋VR 整合小專題（第 10 週；2026 為 VR HW3 課題） | Arduino 感測器控制 VR 物件，VR 物件反向控制 Arduino 馬達 | 向教師或助教展示，並推送到 GitHub |
