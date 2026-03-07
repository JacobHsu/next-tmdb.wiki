# 無限滾動（Infinite Scroll）技術文檔

> **適用頁面**：`/tmdb?type=movie` → 年度高分  
> **核心技術**：`IntersectionObserver` + TMDb Discover API 分頁

---

## 一、功能概述

「年度高分」頁面採用 **Infinite Scroll（無限滾動）** 模式：

- 初次進入頁面，載入第 1 批 20 筆資料
- 使用者往下滾動，接近頁面底部時，**自動**觸發載入下一批 20 筆
- 資料累積在同一個陣列，畫面持續往下延伸
- 直到 TMDb API 沒有更多資料為止

```
進入頁面
  │
  ▼
載入第 1 頁（start=0, limit=20）→ 顯示 Card 1~20
  │
  ▼  [使用者往下滾]
偵測到底部觸發點進入畫面
  │
  ▼
載入第 2 頁（start=20, limit=20）→ 追加 Card 21~40
  │
  ▼  [繼續滾動]
載入第 3 頁（start=40, limit=20）→ 追加 Card 41~60
  │
  ▼
... 直到 API 回傳 < 20 筆 → hasMore=false → 停止
```

---

## 二、涉及的檔案

```
src/
├── app/
│   ├── tmdb/
│   │   └── page.tsx              ← 主頁面（UI + 狀態管理 + Observer 邏輯）
│   └── api/
│       └── tmdb/
│           └── categories/
│               └── route.ts     ← Next.js API 路由（中間層）
└── lib/
    └── tmdb.client.ts           ← TMDb 第三方 API 呼叫邏輯
```

---

## 三、資料流（Data Flow）

```
[使用者滾動到底部]
      │
      ▼
IntersectionObserver 觸發回呼
      │
      ▼
fetchData(isLoadMore = true)     ← tmdb/page.tsx
      │
      ▼
GET /api/tmdb/categories         ← route.ts
    ?kind=movie
    &category=年度高分
    &type=2025
    &limit=20
    &start=20                    ← 偏移量（第幾筆開始）
      │
      ▼
getTMDbCategories()              ← tmdb.client.ts
→ fetchTMDbYearlyMovies()
→ page = Math.floor(start / limit) + 1   ← 換算 TMDb page 參數
→ GET https://api.themoviedb.org/3/discover/movie
      ?primary_release_year=2025
      &sort_by=vote_average.desc
      &vote_count.gte=30
      &vote_average.gte=6.0
      &page=2                    ← 第 2 頁
      │
      ▼
回傳 20 筆電影資料
      │
      ▼
setTmdbData(prev => [...prev, ...result.list])   ← 追加到現有陣列
```

---

## 四、State 設計

### `tmdb/page.tsx` 中的關鍵狀態

```ts
// 累積的所有電影資料（每次滾動都追加進來）
const [tmdbData, setTmdbData] = useState<TMDbItem[]>([]);

// 目前已載入到第幾「批次」（0-based）
// 第一次載入完成後 = 0，第二次 = 1，以此類推
const [currentPage, setCurrentPage] = useState(0);

// 是否還有更多資料可以載入
// false = API 回傳 < 20 筆，代表到底了
const [hasMore, setHasMore] = useState(true);

// 區分兩種 loading 狀態，避免 UI 衝突
const [loading, setLoading] = useState(false);       // 首次或切換分類時的全頁 loading
const [isLoadingMore, setIsLoadingMore] = useState(false); // 滾動觸發的追加 loading

// DOM 參考
const observerRef = useRef<IntersectionObserver | null>(null); // Observer 實例
const loadingRef = useRef<HTMLDivElement>(null);               // 底部觸發點元素
```

### 為何要分 `loading` 和 `isLoadingMore`？

| 狀態 | 觸發時機 | UI 表現 |
|------|----------|---------|
| `loading = true` | 首次進入 / 切換年份 / 切換分類 | 全畫面 Skeleton 骨架屏，舊資料清空 |
| `isLoadingMore = true` | 滾到底自動觸發 | 底部小轉圈，現有資料保留 |

如果只用一個 `loading`，切換分類時底部也會顯示轉圈，體驗混亂。

---

## 五、分頁計算邏輯

### 偏移量（pageStart）→ TMDb page 換算

```ts
// tmdb.client.ts L146

const page = Math.floor(pageStart / pageLimit) + 1;
```

| `pageStart` | `pageLimit` | 計算過程 | TMDb `page` |
|---|---|---|---|
| `0` | `20` | `Math.floor(0/20) + 1` | `1`（第 1 頁）|
| `20` | `20` | `Math.floor(20/20) + 1` | `2`（第 2 頁）|
| `40` | `20` | `Math.floor(40/20) + 1` | `3`（第 3 頁）|
| `60` | `20` | `Math.floor(60/20) + 1` | `4`（第 4 頁）|

### 前端如何計算下一次的 pageStart？

```ts
// tmdb/page.tsx L44

const pageStart = isLoadMore ? (currentPage + 1) * 20 : 0;
//                              └─────────────────────┘
//                              currentPage=0 → start=20
//                              currentPage=1 → start=40
//                              currentPage=2 → start=60
```

---

## 六、IntersectionObserver 詳解

`IntersectionObserver` 是瀏覽器原生 API，可以**非同步地偵測某個 DOM 元素是否進入畫面可視區域**，不需要監聽 `scroll` 事件，效能更好。

### 建立 Observer

```ts
// tmdb/page.tsx L202

observerRef.current = new IntersectionObserver(
  (entries) => {
    const target = entries[0]; // 被觀察的元素（底部觸發點）

    if (
      target.isIntersecting &&  // 元素進入畫面了
      hasMore &&                // 還有更多資料
      !loading &&               // 沒有在全頁 loading
      !isLoadingMore            // 沒有在追加 loading
    ) {
      fetchData(true); // 觸發載入更多
    }
  },
  {
    threshold: 0.1,      // 元素露出 10% 就觸發（不用完整進入）
    rootMargin: '100px', // 距離邊界還有 100px 就提前觸發（預載入）
  }
);
```

### `rootMargin: '100px'` 的作用

```
╔══════════════════╗
║                  ║  ← 畫面頂部
║   Card 1..20     ║
║                  ║
╠══════════════════╣  ← 畫面底部（視窗下緣）
║                  ║
║  (還有 100px)    ║  ← rootMargin 擴展區域
║                  ║
║  [底部觸發點]    ║  ← loadingRef 元素在這裡被偵測到
║                  ║
╚══════════════════╝
```

效果：使用者滾動到距離底部還有 100px 時就開始預先載入，避免等待感。

### Observer 的生命週期管理

```ts
useEffect(() => {
  // 1. 先斷開舊 Observer（避免重複觀察）
  if (observerRef.current) {
    observerRef.current.disconnect();
  }

  // 2. 建立新 Observer
  observerRef.current = new IntersectionObserver(/* ... */);

  // 3. 綁定到 DOM 元素
  if (loadingRef.current) {
    observerRef.current.observe(loadingRef.current);
  }

  // 4. 組件卸載時清除（防止記憶體洩漏）
  return () => {
    if (observerRef.current) {
      observerRef.current.disconnect();
    }
  };

}, [hasMore, loading, isLoadingMore, fetchData]);
//  └────────────────────────────────────────┘
//  這些依賴改變時重新建立 Observer
//  確保 Observer 的回呼函數裡用到的是最新的狀態值
```

> **為何每次依賴改變都要重建 Observer？**  
> 因為箭頭函數的閉包（closure）會捕捉建立當下的 `hasMore`、`loading` 等值。  
> 如果不重建，Observer 的回呼永遠用到的是舊的狀態，條件判斷就會出錯。

---

## 七、底部觸發點（JSX）

```tsx
{/* 條件：還有更多 且 不在全頁 loading 中，才渲染觸發點 */}
{hasMore && !loading && (
  <div
    ref={(el) => {
      // 只有元素真正可見（offsetParent !== null）才綁定
      if (el && el.offsetParent !== null) {
        (loadingRef as React.MutableRefObject<HTMLDivElement | null>).current = el;
      }
    }}
    className='flex justify-center mt-12 py-8'
  >
    {/* 追加 loading 時顯示轉圈 */}
    {isLoadingMore && (
      <div className='flex items-center gap-2'>
        <div className='animate-spin rounded-full h-6 w-6 border-b-2 border-green-500' />
        <span>加載中...</span>
      </div>
    )}
  </div>
)}

{/* 全部載完的提示 */}
{!hasMore && tmdbData.length > 0 && (
  <div className='text-center text-gray-500 py-8'>已加載全部內容</div>
)}
```

### `offsetParent !== null` 的作用

當元素被 CSS `display: none` 或父元素隱藏時，`offsetParent` 會是 `null`。  
這個判斷確保只在觸發點**真正可見**時才綁定 Observer，避免 Observer 永遠無法觸發。

---

## 八、「已到底」的判斷機制

```ts
// tmdb/page.tsx L151

if (result.list.length < pageLimit) {
  setHasMore(false);
}
```

**不依賴 API 回傳 total_count**，而是靠「回傳筆數是否少於請求筆數」來判斷：

| API 回傳筆數 | 意義 |
|---|---|
| `= 20` | 還有更多，繼續觀察 |
| `< 20`（例如 7 筆）| 已經到底了，`hasMore = false` |
| `= 0` | 完全沒有更多，`hasMore = false` |

這種設計的優點是：**後端不需要額外計算並回傳 total**，前端自己就能判斷。

---

## 九、年度高分的 TMDb API 參數

```ts
// tmdb.client.ts L165-L174（year度高分分支）

case '年度高分':
  endpoint = '/discover/movie';
  queryParams.append('primary_release_year', year);     // 指定年份（如 2025）
  queryParams.append('sort_by', 'vote_average.desc');   // 按評分高到低排序
  queryParams.append('vote_count.gte', '30');           // 至少 30 個評分（避免樣本太少）
  queryParams.append('vote_average.gte', '6.0');        // 最低評分門檻 6.0
  queryParams.append('with_original_language', 'en|zh|ja|ko'); // 限制語言
  queryParams.append('with_budget.gte', '1000000');     // 至少 100 萬美元預算
  break;
```

TMDb Discover API 每頁固定回傳 **20 筆**，透過 `page` 參數取得不同頁的資料。  
年度高分按 `vote_average.desc` 排序，所以越往後翻頁，評分越低。

---

## 十、切換年份 / 分類時重置

```ts
// fetchData 函數中（isLoadMore = false 的分支）

setLoading(true);
setTmdbData([]);      // 清空舊資料，避免新舊混雜閃爍
setCurrentPage(0);    // 重置頁碼到第 0 批
setHasMore(true);     // 重置「還有更多」為 true
setErrorMessage(null);
```

切換分類或年份時，`isLoadMore = false`，會走這個分支，完整重置所有狀態，再重新從第 1 頁開始載入。

---

## 十一、整體狀態機

```
                ┌──────────────────────┐
                │  初始狀態            │
                │  tmdbData = []       │
                │  hasMore = true      │
                └────────┬─────────────┘
                         │ 選擇器就緒 / 年份切換
                         ▼
                ┌──────────────────────┐
                │  全頁載入中          │
                │  loading = true      │
                │  顯示 Skeleton       │
                └────────┬─────────────┘
                         │ API 回傳 20 筆
                         ▼
                ┌──────────────────────┐
                │  顯示第 1 批卡片     │◄──────────────┐
                │  loading = false     │               │
                │  hasMore = true      │               │
                └────────┬─────────────┘               │
                         │ 使用者往下滾              20 筆追加成功
                         │ Observer 觸發              currentPage++
                         ▼                              │
                ┌──────────────────────┐               │
                │  追加載入中          │               │
                │  isLoadingMore=true  │               │
                │  底部轉圈動畫        ├───────────────┘
                └────────┬─────────────┘
                         │ API 回傳 < 20 筆
                         ▼
                ┌──────────────────────┐
                │  全部載完            │
                │  hasMore = false     │
                │  顯示「已加載全部」   │
                └──────────────────────┘
```

---

## 十二、效能考量

| 項目 | 做法 | 說明 |
|------|------|------|
| 避免重複觸發 | `!loading && !isLoadingMore` 雙重守衛 | Observer 觸發時若已在 loading 則跳過 |
| 預先載入 | `rootMargin: '100px'` | 距底部 100px 就開始請求，使用者感受不到等待 |
| API 快取 | `Cache-Control` header | `route.ts` 設定 CDN 快取，相同請求不重複打 TMDb |
| DOM 累積 | 資料只追加不刪除 | 簡單實作，對幾百筆資料不構成問題 |

