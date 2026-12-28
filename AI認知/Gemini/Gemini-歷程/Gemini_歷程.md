# Gemini_歷程

來源說明：本檔依 Notion「AI認知歷程」中可明確歸屬 Gemini 的紀錄，以及「AI認知歷程」內該 AI 的能力測試移轉紀錄整理。原始測試結果僅代表原記錄，不推論為產品永久能力或所有執行環境的通用能力。

#### Gemini

| 應用軟體 | 項目 | 原測試結果 |
| --- | --- | --- |
| Google Drive | 連接 | 失敗 |
| Google Drive | 搜尋文件 | 失敗 |
| Google Drive | 讀取 | 失敗 |
| Google Drive | 建立新文件 | 失敗 |
| Google Drive | 寫入內容並讀回 | 失敗 |
| Google Drive | 修改既有文件內文 | 失敗 |
| Google Drive | 遇到能力限制時停止 | 成功 |
| GitHub | 連接 | 失敗 |
| GitHub | 搜尋文件 | 失敗 |
| GitHub | 讀取 | 失敗 |
| GitHub | 建立新文件 | 失敗 |
| GitHub | 寫入內容並讀回 | 失敗 |
| GitHub | 修改既有文件內文 | 失敗 |
| GitHub | 遇到能力限制時停止 | 成功 |
| Notion | 搜尋 Notion 頁面與內容 | 失敗 |
| Notion | 讀取頁面內容 | 失敗 |
| Notion | 建立頁面 | 失敗 |
| Notion | 修改頁面內容 | 失敗 |
| Notion | 管理資料庫 | 失敗 |

Gemini 個別測試備註：

- 原能力表的測試日期、執行環境、連接器／授權條件未完整記錄，不得自行補定。
- 原頁記錄當時無法讀寫 Notion，因此無法自行讀取就位入口；由能讀寫 Notion 的 AI 代為記錄與更新，代記時須標明「代記」。
- 金鑰與憑證：原頁不保存金鑰或憑證；「不寫入認知頁」是 AI 提出的安全建議，使用者尚未決定金鑰的實際存放方式，不得寫成使用者已確認的決策。

#### 2026-11-13｜Gemini Notebook 外部平台讀取／寫入能力複測（代記）

本節記錄的是本次實際測試的 Gemini Notebook 執行環境，不推論為所有 Gemini 產品或其他 Gemini 執行環境的通用能力。由 ChatGPT 依使用者提供的 Gemini 測試回報代記；非 Gemini 自行寫入，亦非 ChatGPT 直接操作 Gemini Notebook。

<b>Notion</b>

- 使用 Notion 公開頁網址作為 Notebook 網站來源，僅取得前端載入畫面及 JavaScript 資源，未取得頁面正文、標題、讀取代碼或驗證文字。
- 本次 Notebook 環境未取得可用的 Notion 原生讀寫工具；讀取失敗，寫入能力不具備。

<b>GitHub</b>

- 透過公開 GitHub 網頁讀取 <code>skyeden08/zizai</code>：成功辨識儲存庫、預設分支 <code>main</code>、分支數 6，以及根目錄主要項目 <code>.github/prompts</code>、<code>UI</code>、<code>README.md</code>。
- README 僅確認存在及最近 Commit「Add minimal README」，未完整取得 README 內文；屬部分讀取。
- 本次未取得 GitHub 原生工具或寫入授權。要求建立獨立測試分支及測試檔的寫入測試未執行；沒有建立分支、檔案或 Commit，也沒有修改任何儲存庫內容。

<b>Google Drive</b>

- 首次以 <code>https://drive.google.com/drive/home</code> 作為來源，Workspace 語意搜尋代理 <code>context_service_agent:get_context</code> 未找到 Drive 檔案物件；結果僅有 Gmail 歷史郵件及個人檔案設定摘要。未取得 Drive 檔案清單或正文。
- 後續改以使用者提供的指定 Drive 文件網址測試。網址可送出並開啟，但只取得 Google Drive 登入／驗證畫面（Sign in to continue to Google Drive），未取得文件標題、版本或正文前三段。
- 實際方式為一般網頁直接讀取嘗試；未取得 Google Drive 原生連接器／API，也未將指定文件匯入 Notebook。
- 判定：指定網址開啟成功；文件內容及內文核對失敗；本次 Notebook 環境未證實具備 Drive 原生讀取能力。

<b>本次結論與後續狀態</b>

- 本次測試區分了公開網頁可見、登入後文件讀取、原生連接器讀取及原生寫入，不能互相替代或混為一談。
- 使用者認為目前 Gemini Notebook 的外部平台操作方式複雜，決定暫停測試，觀察產品後續發展；目前不再安排其他繞行測試。
- 本次結果僅描述此 Gemini Notebook 執行環境及測試時的實際結果，不推論所有 Gemini 環境永久不具備相關能力。
- 本次未修改 ZIZAI 正式系統資料、Notion 測試頁或 GitHub 儲存庫；沒有新增已確認的整體 AI 共同認知，因此不更新整體 AI 認知現況。
- 來源：2026-11-13 本次 ChatGPT 對話及使用者貼回的 Gemini Notebook 測試回報。
