# 2026 單元教材（115-1 實際執行）

各單元的學習內容、驗收方式與鷹架設計。內容依實際上課使用的教材（授課教師與助教自行編寫）整理；本頁只放摘要，原始投影片不公開。116-1 的調整見 [2027 單元教材](../../2027_plan/unit-labs/)。

| 單元 | 週次（115-1） | 平台 | 重點 |
|---|---|---|---|
| [Arduino](#arduino) | 第 2–5 週 | Arduino Uno R3 | GPIO、PWM、感測器、馬達、中斷、UART、無線通訊、PID |
| [Raspberry Pi](#raspberry-pi) | 第 6–8 週 | Raspberry Pi 4 Model B | Linux、遠端開發、Git、OpenCV、AI 推論、MCU＋MPU 整合 |
| [ADI MAX78000](#adi-max78000) | 第 9–11 週 | MAX78000 EV Kit | MCU 架構、Edge AI、模型訓練到部署的流程 |
| [Unity／VR 自學](#unityvr-自學) | 第 2–11 週（課後） | Unity、Meta Quest 3S | Unity 基礎、VR 互動、Arduino ⇄ VR 雙向整合 |

---

## Arduino

**課題範本**：[2026MEVR_Arduino_Lab_RepoTemplate](https://github.com/mirai609/2026MEVR_Arduino_Lab_RepoTemplate)

| Lab | 主題 | 課題內容 |
|---|---|---|
| 1 | GPIO、LED、PWM | 可變電阻調光、RGB LED 三輸入混色 |
| 2 | 感測器與馬達、外部中斷 | 電位器控制直流馬達、超音波感測器控制伺服馬達、比較中斷與輪詢（polling） |
| 3 | Timer 中斷、串列通訊 | 比較 Timer 中斷與 `delay()`、以 C# GUI 與 Arduino 雙向串列通訊 |
| 4 | 無線通訊、PID 控制 | 無線模組通訊、PID 控制；PID 平衡板為加分項目 |

- **課題結構**：每個 Lab 分為 Basic Task 與 Advanced Task，先完成基礎課題再挑戰進階課題。
- **繳交與驗收**：以 GitHub 繳交，每個課題附 `report.md` 與示範影片。
- **鷹架撤除**：Lab 0–3 使用助教提供的範本 repo；Lab 4 刻意讓學生自行建立 repo 並練習分組協作。
- **延伸講義**：另有兩講延伸講義，附錄影供課後複習。

---

## Raspberry Pi

**硬體**：Raspberry Pi 4 Model B（助教預先燒錄課程用系統映像檔）、Camera Module 3 Wide、Arduino Uno R3、L293D 馬達驅動與小型直流馬達

每個 Lab 採相同結構：

```
Requirements ──► Execution ──► Verification ──► Implementation Review ──► Final Demo ──► Questions
  需求說明          依步驟執行     對照參考輸出       閱讀並理解參考實作        獨立完成展示      口頭／書面問答
```

| Lab | 日期（115-1） | 主題 | Final Demo |
|---|---|---|---|
| 1 | 10/15 | 遠端開發（SSH、VS Code Remote）、Linux 指令、Git、Python 虛擬環境（uv）、GPIO | 按鈕控制 LED，並以 Git commit 記錄過程 |
| 2 | 10/22 | 相機擷取 → OpenCV 影像處理 → MobileNetV2 影像分類，量測各階段延遲與 FPS | 依程式骨架（8 個 TODO）完成 YOLO11n 物件偵測 |
| 3 | 10/29 | pySerial 雙向通訊、自訂命令控制 Arduino | YOLO11n 偵測 → Raspberry Pi 判斷 → USB 串列傳送命令 → Arduino 解析 → 驅動馬達，驗收 4 種情境 |

- **驗收方式**：Final Demo＋口頭抽問＋書面問答，Lab 3 另需展示 Git 歷程。
- **鷹架撤除**：Lab 1、Lab 2 前段提供完整參考程式 → Lab 2 Final Demo 只給程式骨架 → Lab 3 的 Arduino 端解析與整合不提供參考解法。
- **工程判斷**：Lab 2 要求學生依實測的延遲與 FPS，判斷系統能否滿足應用需求。

---

## ADI MAX78000

**硬體**：MAX78000 EV Kit（Arm Cortex-M4F 100 MHz＋CNN 加速器，Flash 512 KB、SRAM 128 KB）、相機模組、MAX32625PICO 除錯器。開發板由 Analog Devices 贊助。

| Lab | 主題 | 內容 |
|---|---|---|
| 1 | MCU 原理與 MAX78000 架構 | MCU 的組成（CPU、記憶體、周邊、時脈、電源管理）、與 Arduino Uno 的規格比較、開發套件與接線 |
| 2 | AI 訓練開發環境 | WSL2＋Ubuntu 22.04、Python、PyTorch、CUDA GPU 加速、pyenv 與 venv 虛擬環境、ai8x-training／ai8x-synthesis 工具 |
| 3 | Edge AI 與模型訓練流程 | Edge AI 與 Cloud AI 比較、Training → Synthesis → Deployment 開發流程、量化感知訓練（QAT）、YAML 模型設定、以 ai85cdnet 進行貓狗影像分類 |

輔助教材：AI 訓練環境架設說明、MAXIM SDK（Eclipse）開發教學、貓狗分類模型訓練實作（CPU 版與 GPU 版）。

---

## Unity／VR 自學

課後依 [Unity Learn](https://learn.unity.com/) 官方課程自學，每份作業另有加分挑戰（Bonus challenge）。

| 作業 | 課程內容 | 繳交方式 |
|---|---|---|
| Unity HW1 | Unity Essentials：Editor 基礎 | 發布為 WebGL，繳交網址 |
| Unity HW2 | Junior Programmer Mission 1：Player Control | 發布為 WebGL，繳交網址 |
| Unity HW3 | Junior Programmer Mission 2：Basic Gameplay | 發布為 WebGL，繳交網址 |
| Unity HW4 | Junior Programmer Mission 5：User Interface | 發布為 WebGL，繳交網址 |
| VR HW1 | VR Development Mission 1：VR Basics（移動、抓取、Socket） | 建置到 Meta Quest 3S，向教師或助教展示 |
| VR HW2 | VR Development Mission 2：Events and Interactions（音效與觸覺回饋、互動事件、UI） | 建置到 Meta Quest 3S，向教師或助教展示 |
| VR HW3 | **Arduino ⇄ VR 雙向整合小專題**：Arduino 感測器控制 VR 物件，VR 物件反向控制 Arduino 馬達 | 向教師或助教展示，並推送到 GitHub |

VR HW3 是 MCU／MPU 課堂課題與 VR 自學課題的銜接點，也是期末 MCU＋VR 專題的前導練習。
