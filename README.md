# 我的項目

個人小工具集合。左側側邊欄可切換各項目：

| 路徑 | 項目 | 實際頁面 |
|---|---|---|
| `/` | 首頁（項目清單） | `app/(shell)/page.tsx` |
| `/todo` | 我的 Todo（收件匣 + 主清單） | `app/(embed)/embed/todo/page.tsx` |
| `/todo-classic` | 我的待辦（舊版 PWA） | `public/apps/todo-classic/`，見 [docs/todo-classic.md](docs/todo-classic.md) |
| `/priority` | 專案優先順序（可自訂類別分欄排序、跨裝置同步，不用密語） | `public/apps/priority/`，見 [docs/priority.md](docs/priority.md) |
| `/exit-checklist` | 離職 Checklist（需設定 KV 與 `APP_PASSPHRASE`） | `public/apps/exit-checklist/`，見 [docs/exit-checklist.md](docs/exit-checklist.md) |
| ↗ | 二手拍上架（外部網站，開新分頁；repo：[alicenoted/photo-ai-demo](https://github.com/alicenoted/photo-ai-demo)） | https://photo-ai-demo.vercel.app/photo |
| ↗ | 塔羅（外部網站，開新分頁） | https://alicenoted.github.io/tarot-app-advance/ |

📦 **儲藏室清空計畫**：見 [docs/declutter-plan.md](docs/declutter-plan.md)

> 這些工具原本和二手拍一起放在 [alicenoted/photo-ai-demo](https://github.com/alicenoted/photo-ai-demo)，較早的修改紀錄在那邊。

## 側邊欄與「頁面保留」

- 外層殼 `app/(shell)/Shell.tsx` 負責側邊欄；每個項目放在自己的 iframe 裡（來源見 `lib/projects.ts` 的 `embedSrc`）。
- 打開過的項目切走時只隱藏、不卸載，所以切回來時畫面與輸入都還在。重新整理或關閉視窗才會重新載入。
- 每個項目旁的 ↗ 會在新分頁開啟；外部項目點了直接開新分頁。
- 側邊欄標記：**●** 已開啟、背景保留中；**轉圈** 背景執行中（項目頁用 `reportBusy()` 回報）。滑鼠移上去可按 **✕** 關閉該頁。
- 桌機版側邊欄可按 « 收合成只剩圖示，狀態記在瀏覽器。

**新增項目**：在 `lib/projects.ts` 加一筆（站內用 `embedSrc`、外部網站用 `externalHref`），側邊欄、首頁、`/<slug>` 網址都會自動出現。
純 HTML 小工具放進 `public/apps/<名稱>/`，`embedSrc` 指向它即可；Next.js 頁面放在 `app/(embed)/embed/<名稱>/`。

## 從舊網站搬資料

兩個待辦的資料存在瀏覽器裡，綁定網址。舊網站的 `/move.html` 會開啟這裡的 `public/import.html`，把資料傳過來。
依 id 合併，重複執行不會多出重複的項目，也不會刪掉舊網站的資料。只接受來自 `https://photo-ai-demo.vercel.app` 的資料。

## 本機跑起來

```bash
npm install
```

```bash
npm run dev
```

環境變數見 `.env.example`。
