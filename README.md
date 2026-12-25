# Ryan 的筆記

這是 [https://mechanic-ryan.github.io/](https://mechanic-ryan.github.io/) 的原始檔，用 GitHub Pages 內建的 Jekyll 和 [Just the Docs](https://just-the-docs.com/) 主題產生，有側邊欄導覽和全站搜尋。

## 資料夾結構

- `index.md`：首頁
- `tech/`：技術文件（`tech/index.md` 是這個分類的首頁）
- `notes/`：心得整理（`notes/index.md` 是這個分類的首頁）
- `_config.yml`：網站設定（標題、語言、主題）

## 如何新增一篇文章

在對應的資料夾放一個 `.md` 檔，檔案開頭加上 front matter（兩行 `---` 之間的設定），推送到 `main` 分支後，GitHub Pages 會自動重新產生網站，大約一兩分鐘後就能看到。

技術文件範例（`tech/my-note.md`）：

```markdown
---
title: 文章標題
layout: default
parent: 技術文件
---

# 文章標題

內文用 Markdown 撰寫。
```

心得整理範例（`notes/my-thought.md`）：

```markdown
---
title: 文章標題
layout: default
parent: 心得整理
---

# 文章標題

內文用 Markdown 撰寫。
```

- `title`：顯示在側邊欄和瀏覽器分頁的名稱。
- `parent`：決定文章歸在哪個分類，技術文件填 `技術文件`，心得整理填 `心得整理`。
- 想調整同一分類裡的順序，可以加上 `nav_order: 2` 這類數字。

檔名建議用英文、數字和連字號，網址會是 `/tech/my-note/` 這樣的形式。

## 刪除範例頁面

`tech/example.md` 和 `notes/example.md` 是範例，不需要時直接刪除即可。
