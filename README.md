# StoryVerse 4.0｜星光故事之旅

獨立 Streamlit + Gemini Planning Agent 互動小說，不需 Colab。

## 部署（全部使用瀏覽器）
1. 解壓 ZIP。進入 https://github.com/new → Repository name 填 `storyverse-4` → Public → Add README → Create repository。
2. Repo 首頁 Add file → Upload files，將 app.py、requirements.txt 上傳到根目錄；README.md 可保留或替換。按 Commit changes。
3. 開啟 https://share.streamlit.io/，用 GitHub 登入，授權存取 repo。Create app → Yup, I have an app。
4. Repository 填你的 GitHub 帳號/storyverse-4，Branch 通常 main，Main file path 填 app.py。
5. Advanced settings → Secrets，輸入（替換成真正的值，不要上傳到 GitHub）：

```toml
GEMINI_API_KEY = "你的 Gemini API Key"
GEMINI_MODEL = "gemini-3.8-flash"
```

若希望限制公開網站的 AI 額度消耗，可另設 `AI_ACCESS_CODE = "自訂展示存取碼"`，分享給老師。存取碼只是簡單展示門檻，非正式帳號系統；不設定時任何訪客可使用作者的 Gemini 額度。
6. Save → Deploy，等待套件安裝。成功後網址通常以 .streamlit.app 結尾。
7. 先玩離線試玩一次，再使用 Gemini 模式實測全部功能。用無痕視窗檢查公開連結與權限。
8. 休眠頁面可點擊喚醒。Gemini 429 表示額度限制；404 可在 Secrets 把 GEMINI_MODEL 改回帳戶已能使用的模型。免費部署不代表文字 API 無限額度。

## 設計與限制
- 原本 StoryVerse 3.0 的規劃、歷史、效果計數、難度與三種結局保留；5/6/8 回合。風險達三次先失敗，否則至少兩個線索解鎖 Secret，任務進度達門檻得 Happy，未達標為 Bad。
- 每回合顯示內建場景素材（七張 ChatGPT 生成插畫，重複或近似配圖可能發生，非即時生成）。
- Gemini 模式使用文字結構化輸出，角色設定及故事歷史會傳送給 Gemini。不要輸入私人資料。
- 離線試玩使用固定故事，不能當作 Gemini 生成的證據。
- 重新整理網頁可能清除 Session State；完成後可下載 JSON 紀錄，無資料庫。
- 期末簡報可擷取 GitHub 程式碼、AI 規劃區實際 Prompt、遊戲過程與結局畫面，展示 AI 協助處與自己的理解。
- 最終繳交需補上實際 Streamlit 公開網址、權限測試及三分鐘內 YouTube Demo。

## 本機（選用）
```bash
pip install -r requirements.txt
streamlit run app.py
```
