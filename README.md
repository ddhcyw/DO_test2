# 數位奇境 Digital Odyssey

結合 AI 助手的 2D 教育 RPG 解謎遊戲，帶國小學童透過遊戲任務學習網路安全知識。
國立臺北教育大學數位科技設計學系畢業專題，參加第 30 屆大專院校資訊服務創新競賽。

▶️ Demo 影片：https://youtu.be/uuHjbg7kqwA

![遊戲畫面](Screenshots/Screenshot_20250514_180845.png)

## 遊戲特色

- **多個主題場景**：新手區、社交街、湖中怪屋、幻影巷、圖像廣場等，每個場景對應不同的網路安全主題
- **解謎與小遊戲**：找不同、線索收集、拍照蒐證等互動關卡
- **AI 小助手 MAI**：玩家卡關時可以直接發問，MAI 會給予提示、補充知識，並在任務結束後提供學習回饋

## 我負責的部分

- **AI 小助手系統**：Unity 端的對話介面與 API 呼叫（`Assets/Scripts/場景管理/AskMAI_API.cs`），後端以 Flask 串接 OpenAI GPT-4o mini
- **場景程式**：場景切換、物品欄、線索與任務管理等（`Assets/Scripts/場景管理/`）

## 技術

- Unity 2022.3.37f1（C#）
- Flask（Python）＋ OpenAI API（GPT-4o mini）
- Procreate（美術）

## 執行方式

1. 以 Unity 2022.3.37f1 開啟專案
2. 開啟 `Assets/Scenes/MainScene.unity` 並按 Play
3. 若要使用 AI 小助手，需另外啟動 Flask 後端（預設連線 `http://127.0.0.1:8000/ask`）；後端程式不在此 repo 中
