# 藍星十帖・Cy可樂老師傳

一座酷似台灣的星球「藍星」，一位會舉重、懂佛學、家傳神秘學、用 Mac mini 建 lifeOS 的老師——
以及一場關於二手 Mac mini 的現代傳缽。

31 篇全數由 AI 語言模型共筆生成，人類擔任世界觀設計與編輯。

## 作品內容

- **主線十帖**：10 篇連環短篇，從雨城的木魚與開機聲，到暴雨夜的傳缽
- **外傳二十一帖**：21 篇番外，雜貨店老闆娘、店貓、客運司機、藍鵝自己的自述，咖啡烘焙帖與雲端搬家帖
- **封面插圖**：水彩風，每篇一張，另有系列橫幅
- **3D 世界**：主線十帖各有一個可環繞探索的立體場景，藏著四十段記憶等待點亮

## 線上閱讀

- 小說總覽：https://tboydar.github.io/cycola-novel/
- 3D 世界：https://tboydar.github.io/cycola-novel/worlds/

## 本地預覽

本專案輸出為純靜態網站；閱讀不需要帳號或 API key。本地預覽只需要 Python 3 內建的 `http.server`，不需安裝 npm 或 pip 套件。因 3D 世界使用 JavaScript modules，建議透過本地 HTTP 伺服器開啟，不要直接用 `file://` 開啟 HTML。

```bash
python3 -m http.server --bind 127.0.0.1 8000 --directory docs
```

然後開啟：

- 小說總覽：`http://127.0.0.1:8000/`
- 3D 世界：`http://127.0.0.1:8000/worlds/`

## 專案結構

```text
藍星十帖/
├── 00-世界觀與寫作規範.md   # 世界觀、角色與寫作規範
├── prompts/                 # 主線十帖的單行種子卡與大綱（10 篇）
├── stories/                 # 主線正文 Markdown（10 篇）
└── stories-o/               # 外傳正文 Markdown（21 篇）

docs/                        # GitHub Pages 發佈目錄
├── index.html               # 閱讀總覽
├── s01.html … s10.html      # 主線閱讀頁
├── o01.html … o21.html      # 外傳閱讀頁
├── images/                  # 封面與系列橫幅（32 個影像檔）
├── worlds/                  # 3D 世界入口、引擎與本地化 three.js
├── REPORT.md                # 隨站發佈的結案報告副本
└── WORKLOG.md               # 隨站發佈的工作日誌副本

build_docs.py                # 初期建站腳本（歷史留存）
patch_site.py                # 3D 世界入口遷移補丁（歷史留存）
REPORT.md                    # 結案報告
WORKLOG.md                   # 工作日誌
ACCEPTANCE-INDEPENDENT.md    # 獨立驗收報告
```

## 建置與維護注意

`docs/` 是目前發佈成品。`build_docs.py` 與 `patch_site.py` 是製作過程留下的輔助腳本，內容仍反映當時版本：前者寫死 `v20261018.1` 且只處理外傳 01–20，後者是 `v20261019.2` 的 3D 入口補丁。直接重跑 `build_docs.py` 會覆寫現行 `docs/`；若要重建網站，請先同步腳本中的篇數範圍、版號與現行頁面結構。

## 常見問題

### 需要安裝套件或設定環境變數嗎？

一般閱讀不需要。`docs/` 已是可直接發佈的靜態檔；3D 世界使用的 three.js 已放在 `docs/worlds/vendor/`。

### 3D 世界的進度存在哪裡？

存在瀏覽器的 `localStorage`（鍵名 `lansing-worlds-v1`）。清除瀏覽器資料會重置進度。

## 文件與版本

版本 v20261019.4　|　[工作日誌](WORKLOG.md)　|　[結案報告](REPORT.md)　|　[獨立驗收報告](ACCEPTANCE-INDEPENDENT.md)
