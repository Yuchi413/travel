# 我的旅行地圖

一個個人旅遊紀錄網站：在世界地圖上用圖釘標出去過的城市，點進去可以看照片與遊記。網站只有一個 `index.html`，放在 GitHub Pages 上，資料與照片存在 Supabase。

網址：`https://你的帳號.github.io/repo名稱/`

## 功能

- 世界地圖可縮放到城市層級，去過的地方用圖釘標示
- 點圖釘或列表卡片，開啟詳細面板：照片、日期、遊記
- 左側可收合的地點列表（縮圖＋內文摘要），可依**時間**或**國家**分組排序，也能用關鍵字篩選
- 「城市」與「地方」分開記錄：一個城市底下可以有多個地方（景點、餐廳等），統計會分別計算國家、城市、地方的數量
- 登入後可直接在網頁上新增、編輯、刪除地點，並上傳照片（上傳前自動壓縮）
- 新增地點可搜尋城市名稱，找不到時按搜尋框右側的 📍，直接在地圖上點選位置
- 編輯時可拖曳圖釘或點地圖來調整位置
- 響應式版面：電腦、平板、手機都能使用（手機的詳細面板從下方升起）
- 自動支援淺色與深色模式
- 訪客只能瀏覽，只有登入的帳號能修改

## 技術架構

| 部分 | 使用 |
| --- | --- |
| 前端 | 單一 `index.html`（原生 JavaScript，不需要建置） |
| 地圖 | [Leaflet](https://leafletjs.com/) 與 OpenStreetMap 圖磚 |
| 城市搜尋 | OpenStreetMap Nominatim |
| 資料庫、登入、照片儲存 | [Supabase](https://supabase.com/)（免費方案） |
| 網站託管 | GitHub Pages |

## 檔案結構

```
.
├── index.html   # 整個網站（畫面、樣式、程式）
├── trips.json   # 尚未設定 Supabase 時的唯讀示範資料
└── README.md
```

## 從頭架設

### 1. 建立 Supabase 專案

1. 到 [supabase.com](https://supabase.com/) 註冊並建立新專案。
2. 左側選 **SQL Editor**，貼上以下內容並執行：

```sql
create table places (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  country text,
  city text,
  lat double precision not null,
  lng double precision not null,
  date text,
  text text,
  photos text[] default '{}',
  created_at timestamptz default now()
);

alter table places enable row level security;
create policy "public read" on places for select using (true);
create policy "owner write" on places for all to authenticated using (true) with check (true);

insert into storage.buckets (id, name, public) values ('photos', 'photos', true);
create policy "photos public read" on storage.objects for select using (bucket_id = 'photos');
create policy "photos owner write" on storage.objects for all to authenticated
  using (bucket_id = 'photos') with check (bucket_id = 'photos');
```

3. **Authentication → Users**：按 Add user，建立你自己的帳號（Email 與密碼）。
4. **Authentication → Sign In / Providers**：關閉 **Allow new users to sign up**，避免別人自行註冊。

如果建立專案時關閉了「自動開放新資料表給 Data API」，另外執行：

```sql
grant select on places to anon;
grant all on places to authenticated;
```

### 2. 填入專案資訊

在 Supabase 的 **Project Settings → API Keys** 取得 Publishable key（`sb_publishable_` 開頭，舊專案則是 anon key），並在 Data API 頁面取得 Project URL。

打開 `index.html`，填入最上方兩個值：

```js
const SUPABASE_URL = 'https://xxxx.supabase.co';   // 結尾不要加 / 或 /rest/v1
const SUPABASE_ANON_KEY = 'sb_publishable_xxxxxxxx';
```

> **安全提醒**：Publishable／anon key 本來就設計成可以公開，寫入權限由上面的資料庫規則控管。但 `sb_secret_` 開頭的 key 與 `service_role` key 能繞過所有權限，**絕對不要**放進 `index.html` 或上傳到 GitHub。

### 3. 發布到 GitHub Pages

1. 建立 GitHub repo（免費帳號需設為 Public），把 `index.html` 上傳到根目錄。
2. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
3. 等 1～3 分鐘，網站就會出現在 Pages 頁面顯示的網址。

### 從舊版升級（資料表還沒有城市欄位）

在 Supabase 的 SQL Editor 執行一次，再更新 `index.html`：

```sql
alter table places add column city text;
update places set city = name where city is null;
```

## 日常使用

1. 打開網站，按右上角「登入」。
2. 按「＋ 新增地點」，搜尋城市後選擇；找不到就按搜尋框右側的 📍，再到地圖上點選位置。
3. 填寫名稱、國家、日期與遊記，選擇照片上傳，最後按「儲存」。
4. 要修改既有地點，點圖釘或列表卡片，再按「編輯」。

日期建議寫成 `2026-05` 或 `2026-05-03` 的格式，「依時間」排序才會正確。

## 更新網站程式

網站內容（地點、照片、遊記）都存在 Supabase，只有程式碼在 GitHub。要更新程式時：

1. 在 GitHub repo 重新上傳 `index.html`（同名檔案會直接取代），或在線上用鉛筆圖示編輯。
2. 上傳新版前，記得保留檔案裡填好的 `SUPABASE_URL` 與 `SUPABASE_ANON_KEY`。
3. 等 1～2 分鐘後，用 Ctrl+F5 強制重新整理，避免看到舊版快取。

## 注意事項與限制

- Supabase 免費方案提供約 1 GB 照片空間；照片壓縮後每張約 200～400 KB，大約可放 3000 張。
- 免費專案若連續一週沒有活動，會被自動暫停，到 Supabase 後台按 Restore 即可恢復。
- 目前設計為單一擁有者，只支援一個登入帳號。
- 城市搜尋使用 OpenStreetMap 的免費服務，適合個人少量使用，請勿大量連續查詢。
- 部分瀏覽器無法處理手機拍的 HEIC 格式照片，遇到上傳失敗時請改用 JPG。
- 地圖資料 © OpenStreetMap contributors。

## 疑難排解

| 狀況 | 可能原因與處理 |
| --- | --- |
| 地圖是灰色或出現 API KEY REQUIRED | 圖磚來源需要 key；本專案已使用不需 key 的 OpenStreetMap 圖磚，請確認用的是最新版 `index.html` |
| 顯示「讀取失敗：Invalid path」 | `SUPABASE_URL` 結尾多了 `/` 或 `/rest/v1`，只保留 `https://xxxx.supabase.co` |
| 沒有「登入」按鈕，顯示唯讀示範模式 | `SUPABASE_URL` 或 `SUPABASE_ANON_KEY` 還是空的，或引號前後有多餘空格 |
| 登入後無法儲存或上傳 | 確認 SQL 已完整執行（資料表、權限規則、`photos` 儲存桶），並確認有登入 |
| 更新後畫面沒變 | 瀏覽器快取，用 Ctrl+F5 強制重新整理 |
