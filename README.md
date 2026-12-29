# Hi! <img src="https://media.giphy.com/media/l3AzYLeRN2QCfnxY1c/giphy.gif?cid=790b7611q2968v6vcdk2rjr60ee12u1w8n0epl5v8q77n9ej&ep=v1_stickers_search&rid=giphy.gif&ct=s" width="50px"> 

很高興認識你！  
我是 **Deemo**，這裡主要分享我開發的 **台股量化回測平台**、**自動化選股推播系統** 與 **多功能 Discord 機器人**，也包含過去使用 TensorFlow 和 MQL5 做的金融分析作品。歡迎有興趣的朋友交流討論！

## 我的經歷 <img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExYWVweDlqOGNwZ2UwanBsdWs3YmVlanRjYWZ6amtjcnRwMWx3dDFsdyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/WpZGFXIhPgohr6lLaG/giphy.webp" width="20px">

### **經歷摘要**

具備扎實的 Python 開發經驗，專注於台股量化交易策略研發、金融數據分析與自動化系統建置。熟悉使用 PostgreSQL 進行歷史行情與長短期對話記憶管理，並能運用 Pandas、NumPy 打造嚴謹的回測與參數窮舉優化引擎。擅長透過 FastAPI 與 Streamlit 構建高效率的 Web 服務與互動式數據平台，並具備整合 FinMind 與 yfinance 財經 API、LLM 大型語言模型、Discord 機器人及雲端部署（Render）的實戰經驗，致力於將複雜的交易邏輯轉化為穩定且全自動運行的技術解決方案。

### **技術技能**

- **程式語言**：Python, SQL, MQL5
- **數據處理與量化**：Pandas, NumPy, yfinance, FinMind API
- **數據可視化**：Matplotlib, Plotly
- **機器學習**：Keras, TensorFlow
- **Web 與自動化框架**：FastAPI, Streamlit, Flask, Discord Webhook, LINE Bot SDK
- **數據庫與環境部署**：PostgreSQL, Git, Render, `.env` 環境變數管理

---

### **專案經驗**

**全自訂多股策略競技場 (量化回測與參數窮舉平台)**  
*個人專案 | 2026年*  
- 開發一個基於 Streamlit 的互動式多股量化回測平台，支援自由組合均線、爆量、RSI、MACD 等順／逆勢條件，並即時與台股大盤（`^TWII`）進行累積報酬率走勢對抗。
- 建構嚴謹的「昨日訊號、今日計算報酬」回測與參數窮舉掃描引擎，自動計算真實勝率與期望值以找出最佳參數，同時搭配批次單次請求機制防範 Yahoo 限流封鎖。
- 整合 PostgreSQL 增量補件腳本、獨立數據稽核後台，並內建 Windows／Linux 雙平台字體防破圖配置，確保部署至 Render 雲端時圖表中文與負號完美渲染。

---

**Discord 綜合功能機器人 (AI 記憶聊天 × 量化財經 × 語音音樂)**  
*個人專案 | 2026年*  
- 開發一個基於 `discord.py` 的模組化多功能機器人，串接 OpenAI 規範端點（相容 Gemini、Ollama）與 PostgreSQL 資料庫，打造具備「長短期記憶壓縮循環機制」的 AI 聊天助理，有效解決對話 Token 膨脹問題。
- 整合 `FinMind` 財經數據與 `pandas` 技術指標演算（SMA、RSI、布林通道、外資籌碼均線交叉與融資融券變化），由 AI 自動生成台股壓力支撐與操盤策略解讀。
- 建置支援「本地快取」與「`yt-dlp` 雲端即時下載」的雙模語音播放器，搭配 FFmpeg 的 `after` 非同步回呼機制實現不間斷隨機電台功能。

---

**DC Web Trigger — 台股自動化掃描與 Discord 推播系統**  
*個人專案 | 2026年*  
- 開發一個基於 FastAPI 的常駐型 Web 觸發服務，設計多組 API 端點並結合 `BackgroundTasks` 非同步機制，避免耗時的爬蟲與運算任務造成 HTTP 請求超時。
- 採用「策略獨立資料夾」模組化架構，將盤中 5 分 K 高頻監控（分形反轉、即時爆量）、單次突破掃描與盤後法人籌碼總結獨立封裝，方便單獨測試與擴充。
- 整合 Discord Webhook 自動化通知與動態端口（`$PORT`）適配機制，成功部署於 Render 雲端平台實現全自動選股訊號推播。


## 我的 GitHub 統計數據 <img src="https://i.pinimg.com/originals/65/c4/f4/65c4f452571be1261e9c623f7da488ac.gif" width="35px"> 
<div>
  <img src="https://github-stats-extended.vercel.app/api/top-langs?username=micrighost&langs_count=10&show_icons=true&locale=zh-tw&layout=compact&theme=dark" alt="Gift's language" style="width: auto; height: auto;" />
</div>

## 我的 GitHub 訪客數據 <img src="https://media1.giphy.com/media/47rD4FjGW0KFDM1WAE/200.webp?cid=790b7611bbf43majnm2cwujqtm2d6dha6medpapxnddb7loi&ep=v1_stickers_search&rid=200.webp&ct=s" width="50px"> 
![Visitor Count](https://profileviews.blueorbitdevs.workers.dev/?username=micrighost&label=VISITORS&style=flat-square)


### 📫 如何聯絡我:
[![Instagram](https://img.shields.io/badge/Instagram-E4405F.svg?logo=instagram&logoColor=white)](https://www.instagram.com/deemo9067/profilecard)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?logo=gmail&logoColor=white)](mailto:micrighost@gmail.com)
