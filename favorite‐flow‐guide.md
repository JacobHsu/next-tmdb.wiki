# 收藏功能完整技術流程文檔

## 📚 目錄
1. [功能概述](#功能概述)
2. [完整流程圖](#完整流程圖)
3. [程式碼旅程詳解](#程式碼旅程詳解)
4. [關鍵程式碼分析](#關鍵程式碼分析)
5. [資料結構](#資料結構)
6. [狀態管理機制](#狀態管理機制)

---

## 功能概述

**使用者操作**：在首頁點擊某個影片海報的愛心圖示 → 切換到收藏夾 Tab → 看到剛才收藏的影片

**涉及的檔案**：
- `src/app/page.tsx` - 首頁主邏輯
- `src/components/VideoCard.tsx` - 影片卡片元件
- `src/lib/db.client.ts` - 客戶端資料庫操作
- `src/components/CapsuleSwitch.tsx` - Tab 切換元件

---

## 完整流程圖

[https://mermaid.live](https://mermaid.live/)  

```mermaid
sequenceDiagram
    participant User as 👤 使用者
    participant HomePage as 🏠 首頁 (page.tsx)
    participant VideoCard as 🎬 VideoCard 元件
    participant DBClient as 💾 db.client.ts
    participant LocalStorage as 📦 localStorage
    participant EventSystem as 📡 事件系統

    Note over User,EventSystem: 階段 1：收藏操作
    User->>VideoCard: 1. 點擊愛心圖示
    VideoCard->>VideoCard: 2. handleToggleFavorite() 執行
    VideoCard->>DBClient: 3. saveFavorite(source, id, data)
    DBClient->>LocalStorage: 4. 寫入 localStorage
    LocalStorage-->>DBClient: 5. 寫入成功
    DBClient->>EventSystem: 6. 觸發 'favoritesUpdated' 事件
    EventSystem-->>VideoCard: 7. 通知訂閱者
    VideoCard->>VideoCard: 8. setFavorited(true) 更新 UI

    Note over User,EventSystem: 階段 2：切換到收藏夾
    User->>HomePage: 9. 點擊「收藏夾」Tab
    HomePage->>HomePage: 10. setActiveTab('favorites')
    HomePage->>DBClient: 11. getAllFavorites()
    DBClient->>LocalStorage: 12. 讀取 localStorage
    LocalStorage-->>DBClient: 13. 返回收藏資料
    DBClient-->>HomePage: 14. 返回所有收藏
    HomePage->>HomePage: 15. updateFavoriteItems() 處理資料
    HomePage->>HomePage: 16. setFavoriteItems() 更新狀態
    HomePage->>VideoCard: 17. 渲染收藏的影片卡片
    VideoCard-->>User: 18. 顯示收藏內容 ✅
```

---

## 程式碼旅程詳解

### 🎬 **階段 1：使用者點擊愛心收藏**

#### **Step 1：使用者在首頁看到影片卡片**

📄 `src/app/page.tsx` (第 256-270 行)

```tsx
// 首頁渲染熱門電影
hotMovies.map((movie, index) => (
  <div key={index} className='min-w-[96px] w-24 sm:min-w-[180px] sm:w-44'>
    <VideoCard
      from='tmdb'              // 來源：TMDb
      title={movie.title}      // 標題：例如 "駭客任務"
      poster={movie.poster}    // 海報 URL
      tmdb_id={movie.id}       // TMDb ID: "603"
      rate={movie.rate}        // 評分：8.7
      year={movie.year}        // 年份：1999
      type='movie'             // 類型：電影
    />
  </div>
))
```

**🔍 此時的資料**：
```javascript
{
  from: 'tmdb',
  title: '駭客任務',
  poster: 'https://image.tmdb.org/t/p/w500/xxx.jpg',
  tmdb_id: '603',
  rate: '8.7',
  year: '1999',
  type: 'movie'
}
```

---

#### **Step 2：滑鼠懸浮，愛心圖示出現**

📄 `src/components/VideoCard.tsx` (第 331-351 行)

```tsx
{/* 懸浮時操作按鈕淡入 */}
<div className='absolute bottom-3 right-3 flex gap-3 opacity-0 translate-y-2
                transition-all duration-300 ease-in-out
                group-hover:opacity-100 group-hover:translate-y-0'>

  {config.showHeart && (
    <Heart
      onClick={handleToggleFavorite}  // 點擊處理函數
      size={20}
      className={`transition-all duration-300 ease-out ${
        favorited
          ? 'fill-red-600 stroke-red-600'      // 已收藏：紅色實心
          : 'fill-transparent stroke-white hover:stroke-red-400'  // 未收藏：空心
      } hover:scale-[1.1]`}
    />
  )}
</div>
```

**🎨 UI 變化**：
- 懸浮前：愛心圖示不可見 (`opacity-0`)
- 懸浮後：愛心圖示淡入 (`opacity-100`)，位置上移

---

#### **Step 3：點擊愛心，觸發收藏邏輯**

📄 `src/components/VideoCard.tsx` (第 158-202 行)

```tsx
const handleToggleFavorite = useCallback(
  async (e: React.MouseEvent) => {
    e.preventDefault();       // 防止事件冒泡
    e.stopPropagation();      // 停止傳播

    // 🔑 決定使用哪個來源和 ID
    const sourceToUse = from === 'tmdb' ? 'tmdb' : actualSource;
    const idToUse = from === 'tmdb' ? tmdb_id : actualId;

    if (!sourceToUse || !idToUse) return;

    try {
      if (favorited) {
        // 如果已收藏 → 刪除收藏
        await deleteFavorite(sourceToUse, idToUse);
        setFavorited(false);
      } else {
        // 如果未收藏 → 新增收藏
        await saveFavorite(sourceToUse, idToUse, {
          title: actualTitle,                    // "駭客任務"
          source_name: from === 'tmdb' ? 'TMDb' : (source_name || ''),
          year: actualYear || '',                // "1999"
          cover: actualPoster,                   // 海報 URL
          total_episodes: actualEpisodes ?? 1,   // 1 (電影)
          save_time: Date.now(),                 // 1704067200000
        });
        setFavorited(true);  // ❤️ 更新本地狀態為已收藏
      }
    } catch (err) {
      throw new Error('切換收藏狀態失敗');
    }
  },
  [from, actualSource, actualId, tmdb_id, actualTitle, ...]
);
```

**📊 傳遞給 saveFavorite 的資料**：
```javascript
saveFavorite('tmdb', '603', {
  title: '駭客任務',
  source_name: 'TMDb',
  year: '1999',
  cover: 'https://image.tmdb.org/t/p/w500/xxx.jpg',
  total_episodes: 1,
  save_time: 1704067200000
})
```

---

#### **Step 4：saveFavorite 將資料寫入 localStorage**

📄 `src/lib/db.client.ts` (第 851-908 行)

```typescript
/**
 * 儲存收藏
 * @param source 來源 (例如 'tmdb')
 * @param id 影片 ID (例如 '603')
 * @param favorite 收藏資料
 */
export async function saveFavorite(
  source: string,
  id: string,
  favorite: Favorite
): Promise<void> {
  // 1️⃣ 生成唯一的儲存鍵值
  const key = generateStorageKey(source, id);  // 'tmdb+603'

  // 🔀 分支 1：資料庫儲存模式（redis/d1/upstash）
  if (STORAGE_TYPE !== 'localstorage') {
    // 立即更新快取（樂觀更新）
    const cachedFavorites = cacheManager.getCachedFavorites() || {};
    cachedFavorites[key] = favorite;
    cacheManager.cacheFavorites(cachedFavorites);

    // 觸發更新事件
    window.dispatchEvent(
      new CustomEvent('favoritesUpdated', {
        detail: cachedFavorites,
      })
    );

    // 非同步同步到資料庫
    await fetch('/api/favorites', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ key, favorite }),
    });
    return;
  }

  // 🔀 分支 2：localStorage 模式（預設）
  if (typeof window === 'undefined') {
    console.warn('無法在伺服器端儲存收藏');
    return;
  }

  try {
    // 2️⃣ 獲取當前所有收藏
    const allFavorites = await getAllFavorites();

    // 3️⃣ 新增這個收藏到字典中
    allFavorites[key] = favorite;

    // 4️⃣ 寫入 localStorage
    localStorage.setItem(FAVORITES_KEY, JSON.stringify(allFavorites));

    // 5️⃣ 觸發全域事件，通知其他元件
    window.dispatchEvent(
      new CustomEvent('favoritesUpdated', {
        detail: allFavorites,
      })
    );
  } catch (err) {
    console.error('儲存收藏失敗:', err);
    throw err;
  }
}
```

**💾 localStorage 實際儲存內容**：
```json
{
  "moontv_favorites": {
    "tmdb+603": {
      "title": "駭客任務",
      "source_name": "TMDb",
      "year": "1999",
      "cover": "https://image.tmdb.org/t/p/w500/xxx.jpg",
      "total_episodes": 1,
      "save_time": 1704067200000
    },
    "tmdb+550": {
      "title": "鬥陣俱樂部",
      "source_name": "TMDb",
      ...
    }
  }
}
```

---

#### **Step 5：事件系統通知所有訂閱者**

📄 `src/lib/db.client.ts` (第 1208-1225 行)

**實際使用的是瀏覽器原生的 CustomEvent + addEventListener**

```typescript
/**
 * 訂閱資料更新事件
 *
 * 使用範例：
 * useEffect(() => {
 *   const unsubscribe = subscribeToDataUpdates('favoritesUpdated', (data) => {
 *     setFavorites(data);
 *   });
 *   return unsubscribe;
 * }, []);
 */
export function subscribeToDataUpdates<T>(
  eventType: CacheUpdateEvent,  // 'favoritesUpdated' | 'playRecordsUpdated' | ...
  callback: (data: T) => void
): () => void {
  if (typeof window === 'undefined') {
    return () => {};  // SSR 環境返回空函數
  }

  // 包裝處理函數
  const handleUpdate = (event: CustomEvent) => {
    callback(event.detail);  // 從 event.detail 取得資料
  };

  // 使用瀏覽器原生的 addEventListener
  window.addEventListener(eventType, handleUpdate as EventListener);

  // 返回取消訂閱的函數
  return () => {
    window.removeEventListener(eventType, handleUpdate as EventListener);
  };
}
```

**🔔 事件觸發方式（在 saveFavorite 中）**：
```typescript
// localStorage 模式
window.dispatchEvent(
  new CustomEvent('favoritesUpdated', {
    detail: allFavorites,  // 資料放在 detail 中
  })
);
```

**🔔 事件流**：
```
saveFavorite()
  → window.dispatchEvent(new CustomEvent('favoritesUpdated', {...}))
    → 瀏覽器事件系統分發事件
      → 所有註冊 addEventListener('favoritesUpdated') 的監聽器
        → VideoCard 的 useEffect (更新愛心狀態)
        → HomePage 的 useEffect (更新收藏列表)
```

**💡 為什麼用 CustomEvent？**
- ✅ 瀏覽器原生支援，無需額外實作
- ✅ 跨元件通訊，不需要 prop drilling
- ✅ 自動清理（removeEventListener）
- ✅ 支援 SSR（伺服器端直接返回空函數）

---

#### **Step 6：VideoCard 收到通知，更新 UI**

📄 `src/components/VideoCard.tsx` (第 126-156 行)

```tsx
// 監聽收藏狀態
useEffect(() => {
  const sourceToUse = from === 'tmdb' ? 'tmdb' : actualSource;
  const idToUse = from === 'tmdb' ? tmdb_id : actualId;

  if (!sourceToUse || !idToUse) return;

  // 1️⃣ 首次載入：獲取收藏狀態
  const fetchFavoriteStatus = async () => {
    try {
      const fav = await isFavorited(sourceToUse, idToUse);
      setFavorited(fav);  // false → true
    } catch (err) {
      throw new Error('檢查收藏狀態失敗');
    }
  };

  fetchFavoriteStatus();

  // 2️⃣ 訂閱收藏更新事件
  const storageKey = generateStorageKey(sourceToUse, idToUse);
  const unsubscribe = subscribeToDataUpdates(
    'favoritesUpdated',
    (newFavorites: Record<string, any>) => {
      // 🎯 當收藏資料更新時，檢查這個影片是否在收藏中
      const isNowFavorited = !!newFavorites[storageKey];
      setFavorited(isNowFavorited);  // 更新愛心狀態
    }
  );

  // 3️⃣ 元件卸載時取消訂閱
  return unsubscribe;
}, [from, actualSource, actualId, tmdb_id]);
```

**🎨 UI 變化**：
- 愛心圖示從空心白色 → 實心紅色 ❤️
- CSS class 變化：
  - `fill-transparent stroke-white`
  - → `fill-red-600 stroke-red-600`

---

### 🔄 **階段 2：切換到收藏夾查看**

#### **Step 7：使用者點擊「收藏夾」Tab**

📄 `src/app/page.tsx` (第 174-181 行)

```tsx
<CapsuleSwitch
  options={[
    { label: '首頁', value: 'home' },
    { label: '收藏夾', value: 'favorites' },
  ]}
  active={activeTab}  // 當前：'home'
  onChange={(value) => setActiveTab(value as 'home' | 'favorites')}
  //       ↑ 使用者點擊「收藏夾」
  //       ↓ value = 'favorites'
/>
```

**🔀 狀態變化**：
```javascript
activeTab: 'home' → 'favorites'
```

---

#### **Step 8：useEffect 監聽到 activeTab 變化**

📄 `src/app/page.tsx` (第 143-162 行)

```tsx
// 當切換到收藏夾時載入收藏資料
useEffect(() => {
  if (activeTab !== 'favorites') return;  // ✋ 只在收藏夾 Tab 執行

  const loadFavorites = async () => {
    // 1️⃣ 從 localStorage 獲取所有收藏
    const allFavorites = await getAllFavorites();

    // 2️⃣ 處理並更新收藏列表
    await updateFavoriteItems(allFavorites);
  };

  loadFavorites();

  // 3️⃣ 訂閱收藏更新事件（實時同步）
  const unsubscribe = subscribeToDataUpdates(
    'favoritesUpdated',
    (newFavorites: Record<string, any>) => {
      updateFavoriteItems(newFavorites);  // 🔄 有更新時重新載入
    }
  );

  // 4️⃣ 離開收藏夾 Tab 時取消訂閱
  return unsubscribe;
}, [activeTab]);  // 依賴：activeTab
```

**📋 執行時機**：
- 初次切換到收藏夾
- 有其他元件修改收藏（透過事件系統）

---

#### **Step 9：getAllFavorites 讀取 localStorage**

📄 `src/lib/db.client.ts` (第 790-845 行)

```typescript
/**
 * 獲取所有收藏
 * @returns 所有收藏的字典 { 'tmdb+603': {...}, 'tmdb+550': {...} }
 */
export async function getAllFavorites(): Promise<Record<string, Favorite>> {
  // 0️⃣ 伺服器端渲染階段直接返回空
  if (typeof window === 'undefined') {
    return {};
  }

  // 🔀 分支 1：資料庫儲存模式 (redis/d1/upstash)
  if (STORAGE_TYPE !== 'localstorage') {
    // 1️⃣ 優先從快取獲取資料
    const cachedData = cacheManager.getCachedFavorites();

    if (cachedData) {
      // 返回快取，同時後台非同步更新
      fetchFromApi<Record<string, Favorite>>(`/api/favorites`)
        .then((freshData) => {
          // 只有資料不同時才更新
          if (JSON.stringify(cachedData) !== JSON.stringify(freshData)) {
            cacheManager.cacheFavorites(freshData);
            // 觸發更新事件
            window.dispatchEvent(
              new CustomEvent('favoritesUpdated', { detail: freshData })
            );
          }
        })
        .catch((err) => console.warn('後台同步失敗:', err));

      return cachedData;  // 立即返回快取
    } else {
      // 快取為空，從 API 獲取並快取
      const freshData = await fetchFromApi<Record<string, Favorite>>(
        `/api/favorites`
      );
      cacheManager.cacheFavorites(freshData);
      return freshData;
    }
  }

  // 🔀 分支 2：localStorage 模式（預設）
  try {
    // 2️⃣ 從 localStorage 讀取
    const raw = localStorage.getItem(FAVORITES_KEY);  // 'moontv_favorites'

    if (!raw) return {};  // 空物件

    // 3️⃣ 解析 JSON
    const favorites = JSON.parse(raw);
    return favorites;
  } catch (error) {
    console.error('獲取收藏失敗:', error);
    return {};
  }
}
```

**🔍 關鍵說明**：

1. **cacheManager** 是 `HybridCacheManager` 的單例實例（第 306 行）
   ```typescript
   const cacheManager = HybridCacheManager.getInstance();
   ```

2. **兩種儲存模式**：
   - `STORAGE_TYPE === 'localstorage'`：直接讀寫 localStorage（預設）
   - 其他模式（redis/d1/upstash）：使用快取 + API

3. **快取策略（資料庫模式）**：
   - **優先返回快取**：使用者立即看到資料（體驗佳）
   - **後台更新**：非同步從 API 獲取最新資料
   - **只在資料變更時觸發事件**：避免無謂的重新渲染

4. **快取方法**：
   - `getCachedFavorites()`：讀取快取（第 196-208 行）
   - `cacheFavorites(data)`：寫入快取（第 213-220 行）
   - 快取會在 1 小時後自動過期

**📦 返回的資料結構**：
```javascript
{
  'tmdb+603': {
    title: '駭客任務',
    source_name: 'TMDb',
    year: '1999',
    cover: 'https://image.tmdb.org/t/p/w500/xxx.jpg',
    total_episodes: 1,
    save_time: 1704067200000
  },
  'tmdb+550': {
    title: '鬥陣俱樂部',
    source_name: 'TMDb',
    year: '1999',
    cover: 'https://image.tmdb.org/t/p/w500/yyy.jpg',
    total_episodes: 1,
    save_time: 1704067100000
  }
}
```

---

#### **Step 10：updateFavoriteItems 處理資料**

📄 `src/app/page.tsx` (第 111-140 行)

```tsx
const updateFavoriteItems = async (allFavorites: Record<string, any>) => {
  // 1️⃣ 獲取播放記錄（用於顯示目前集數）
  const allPlayRecords = await getAllPlayRecords();

  // 2️⃣ 轉換資料格式並排序
  const sorted = Object.entries(allFavorites)
    .sort(([, a], [, b]) => b.save_time - a.save_time)  // 📅 按時間排序
    .map(([key, fav]) => {
      // 3️⃣ 解析 storageKey 'tmdb+603' → source='tmdb', id='603'
      const plusIndex = key.indexOf('+');
      const source = key.slice(0, plusIndex);      // 'tmdb'
      const id = key.slice(plusIndex + 1);         // '603'

      // 4️⃣ 查找播放記錄
      const playRecord = allPlayRecords[key];
      const currentEpisode = playRecord?.index;    // 目前看到第幾集

      // 5️⃣ 組合成 FavoriteItem 格式
      return {
        id,                        // '603'
        source,                    // 'tmdb'
        title: fav.title,          // '駭客任務'
        year: fav.year,            // '1999'
        poster: fav.cover,         // 海報 URL
        episodes: fav.total_episodes,  // 1
        source_name: fav.source_name,  // 'TMDb'
        currentEpisode,            // undefined (電影沒有集數)
        search_title: fav?.search_title,
        tmdb_id: source === 'tmdb' ? id : undefined,  // '603'
      } as FavoriteItem;
    });

  // 6️⃣ 更新 React 狀態
  setFavoriteItems(sorted);
};
```

**🔄 資料轉換**：
```javascript
// 輸入格式（localStorage）
{
  'tmdb+603': { title: '駭客任務', ... }
}

// 輸出格式（React 狀態）
[
  {
    id: '603',
    source: 'tmdb',
    title: '駭客任務',
    poster: 'https://...',
    episodes: 1,
    source_name: 'TMDb',
    tmdb_id: '603',
    ...
  }
]
```

---

#### **Step 11：渲染收藏列表**

📄 `src/app/page.tsx` (第 204-219 行)

```tsx
{activeTab === 'favorites' && (
  <section className='mb-8'>
    <div className='mb-4 flex items-center justify-between'>
      <h2 className='text-xl font-bold text-gray-800 dark:text-gray-200'>
        我的收藏
      </h2>
      {favoriteItems.length > 0 && (
        <button onClick={async () => {
          await clearAllFavorites();
          setFavoriteItems([]);
        }}>
          清空
        </button>
      )}
    </div>

    {/* 網格布局 */}
    <div className='grid grid-cols-3 gap-x-2 gap-y-14 sm:gap-y-20
                    sm:grid-cols-[repeat(auto-fill,_minmax(11rem,_1fr))]'>
      {favoriteItems.map((item) => (
        <div key={item.id + item.source} className='w-full'>
          <VideoCard
            {...item}              // 展開所有屬性
            from='favorite'        // 標記來源：收藏夾
            type={item.episodes > 1 ? 'tv' : ''}  // 判斷是劇集還是電影
          />
        </div>
      ))}

      {/* 空狀態 */}
      {favoriteItems.length === 0 && (
        <div className='col-span-full text-center text-gray-500 py-8'>
          暫無收藏內容
        </div>
      )}
    </div>
  </section>
)}
```

**🎨 最終渲染結果**：
```
┌─────────────────────────────────────────┐
│  我的收藏                          [清空] │
├───────────┬───────────┬───────────┬─────┤
│ 🎬        │ 🎬        │ 🎬        │     │
│ 駭客任務   │ 鬥陣俱樂部  │ 全面啟動   │     │
│ TMDb      │ TMDb      │ TMDb      │     │
│ ❤️ ✓      │ ❤️ ✓      │ ❤️ ✓      │     │
└───────────┴───────────┴───────────┴─────┘
```

---

## 關鍵程式碼分析

### 🔑 **1. 唯一儲存鍵值生成**

```typescript
// src/lib/db.client.ts
export function generateStorageKey(source: string, id: string): string {
  return `${source}+${id}`;  // 'tmdb+603'
}
```

**為什麼用 `+` 分隔？**
- 簡單且不太可能與真實 ID 衝突
- 容易解析：`key.split('+')` 或 `key.indexOf('+')`

---

### 🔑 **2. 檢查是否已收藏**

📄 `src/lib/db.client.ts` (第 972-1020 行)

```typescript
export async function isFavorited(
  source: string,
  id: string
): Promise<boolean> {
  const key = generateStorageKey(source, id);  // 'tmdb+603'

  // 🔀 分支 1：資料庫儲存模式
  if (STORAGE_TYPE !== 'localstorage') {
    const cachedFavorites = cacheManager.getCachedFavorites();

    if (cachedFavorites) {
      // 立即返回快取結果，同時後台更新
      fetchFromApi<Record<string, Favorite>>(`/api/favorites`)
        .then((freshData) => {
          if (JSON.stringify(cachedFavorites) !== JSON.stringify(freshData)) {
            cacheManager.cacheFavorites(freshData);
            window.dispatchEvent(
              new CustomEvent('favoritesUpdated', { detail: freshData })
            );
          }
        })
        .catch((err) => console.warn('後台同步失敗:', err));

      return !!cachedFavorites[key];  // 立即返回
    } else {
      // 快取為空，從 API 獲取
      const freshData = await fetchFromApi<Record<string, Favorite>>(
        `/api/favorites`
      );
      cacheManager.cacheFavorites(freshData);
      return !!freshData[key];
    }
  }

  // 🔀 分支 2：localStorage 模式（預設）
  const allFavorites = await getAllFavorites();
  return !!allFavorites[key];  // 檢查鍵值是否存在
}
```

**⚡ 時間複雜度**：
- localStorage 模式：O(1) - 字典查找
- 資料庫模式（有快取）：O(1) - 立即返回
- 資料庫模式（無快取）：O(n) - API 請求

---

### 🔑 **3. VideoCard 的 from 屬性配置**

```typescript
// src/components/VideoCard.tsx (第 242-286 行)
const config = useMemo(() => {
  const configs = {
    playrecord: {
      showSourceName: true,
      showProgress: true,      // 顯示播放進度條
      showHeart: true,         // 顯示愛心
      showCheckCircle: true,   // 顯示刪除按鈕
    },
    favorite: {
      showSourceName: true,
      showProgress: false,     // 不顯示進度條
      showHeart: true,
      showCheckCircle: false,
    },
    search: {
      showSourceName: true,
      showHeart: !isAggregate, // 聚合結果不顯示愛心
    },
    tmdb: {
      showSourceName: false,
      showPlayButton: hasVideos === true,  // 有預告片才顯示播放按鈕
      showHeart: true,
      showTMDbLink: true,      // 顯示 TMDb 連結
      showRating: !!rate,      // 顯示評分徽章
    },
  };
  return configs[from] || configs.search;
}, [from, isAggregate, rate, hasVideos, actualSource]);
```

**不同場景的按鈕配置**：
| 場景 | 進度條 | 愛心 | 刪除 | 播放 | 評分 |
|------|--------|------|------|------|------|
| playrecord | ✅ | ✅ | ✅ | ❌ | ❌ |
| favorite | ❌ | ✅ | ❌ | ❌ | ❌ |
| search | ❌ | ✅ | ❌ | ❌ | ❌ |
| tmdb | ❌ | ✅ | ❌ | ✅ | ✅ |

---

## 資料結構

### 📦 **localStorage 資料結構**

```javascript
// Key: 'moontv_favorites'
{
  "tmdb+603": {                    // storageKey
    "title": "駭客任務",
    "source_name": "TMDb",
    "year": "1999",
    "cover": "https://...",
    "total_episodes": 1,
    "save_time": 1704067200000,    // Unix timestamp
    "search_title": "駭客任務"     // 可選
  },
  "tmdb+550": { ... },
  "douban+1292052": { ... }
}
```

---

### 📋 **TypeScript 型別定義**

```typescript
// src/lib/types.ts

// 收藏資料結構
export interface Favorite {
  source_name: string;        // 'TMDb', 'Douban' 等
  total_episodes: number;     // 總集數
  title: string;              // 標題
  year: string;               // 年份
  cover: string;              // 封面圖片 URL
  save_time: number;          // 儲存時間戳
  search_title?: string;      // 搜尋用標題（可選）
}

// 首頁收藏項目格式
type FavoriteItem = {
  id: string;                 // 影片 ID
  source: string;             // 來源
  title: string;
  poster: string;             // 海報 URL
  episodes: number;           // 集數
  source_name: string;
  currentEpisode?: number;    // 目前觀看集數
  search_title?: string;
  tmdb_id?: string;           // TMDb ID (如果是 TMDb 來源)
};
```

---

## 狀態管理機制

### 🔄 **事件驅動架構（基於瀏覽器原生 CustomEvent）**

📄 實際程式碼實作

```typescript
// ========== 發布事件（在 saveFavorite 中） ==========
// localStorage 模式
window.dispatchEvent(
  new CustomEvent('favoritesUpdated', {
    detail: allFavorites,  // 傳遞資料
  })
);

// ========== 訂閱事件（在 VideoCard/HomePage 中） ==========
// 1️⃣ 訂閱
useEffect(() => {
  const unsubscribe = subscribeToDataUpdates('favoritesUpdated', (data) => {
    console.log('收藏更新了！', data);
    setFavorited(true);
  });

  // 3️⃣ 元件卸載時取消訂閱
  return unsubscribe;
}, []);

// ========== subscribeToDataUpdates 實作 ==========
export function subscribeToDataUpdates<T>(
  eventType: CacheUpdateEvent,
  callback: (data: T) => void
): () => void {
  if (typeof window === 'undefined') return () => {};

  const handleUpdate = (event: CustomEvent) => {
    callback(event.detail);  // 取得資料並呼叫回調
  };

  window.addEventListener(eventType, handleUpdate as EventListener);

  return () => {
    window.removeEventListener(eventType, handleUpdate as EventListener);
  };
}
```

**🎯 優點**：
- ✅ **解耦**：元件之間不需要直接通訊
- ✅ **實時同步**：一處修改，多處自動更新
- ✅ **易於擴展**：新增訂閱者不影響現有程式碼
- ✅ **原生支援**：瀏覽器內建，無需額外套件
- ✅ **自動清理**：React useEffect 返回清理函數

**📡 支援的事件類型**：
```typescript
type CacheUpdateEvent =
  | 'favoritesUpdated'      // 收藏更新
  | 'playRecordsUpdated'    // 播放記錄更新
  | 'searchHistoryUpdated'  // 搜尋歷史更新
```

---

### 🎯 **React 狀態流**

```
localStorage
    ↓
getAllFavorites()
    ↓
updateFavoriteItems()
    ↓
setFavoriteItems(sorted)  ← React 狀態
    ↓
重新渲染 VideoCard
    ↓
使用者看到收藏列表
```

---

## 效能優化

### ⚡ **1. 快取機制（HybridCacheManager）**

📄 `src/lib/db.client.ts` (第 87-264 行)

```typescript
// ---- 快取管理器 ----
class HybridCacheManager {
  private static instance: HybridCacheManager;

  // 單例模式
  static getInstance(): HybridCacheManager {
    if (!HybridCacheManager.instance) {
      HybridCacheManager.instance = new HybridCacheManager();
    }
    return HybridCacheManager.instance;
  }

  /**
   * 獲取快取的收藏
   */
  getCachedFavorites(): Record<string, Favorite> | null {
    const username = this.getCurrentUsername();
    if (!username) return null;

    const userCache = this.getUserCache(username);
    const cached = userCache.favorites;

    // 檢查快取是否有效
    if (cached && this.isCacheValid(cached)) {
      return cached.data;  // 返回快取資料
    }

    return null;  // 快取無效或不存在
  }

  /**
   * 快取收藏
   */
  cacheFavorites(data: Record<string, Favorite>): void {
    const username = this.getCurrentUsername();
    if (!username) return;

    const userCache = this.getUserCache(username);
    userCache.favorites = this.createCacheData(data);  // 包裝成快取格式
    this.saveUserCache(username, userCache);  // 儲存到 localStorage
  }

  /**
   * 檢查快取是否有效
   */
  private isCacheValid<T>(cache: CacheData<T>): boolean {
    const now = Date.now();
    return (
      cache.version === CACHE_VERSION &&  // 版本正確
      now - cache.timestamp < CACHE_EXPIRE_TIME  // 未過期（1 小時）
    );
  }

  /**
   * 建立快取資料
   */
  private createCacheData<T>(data: T): CacheData<T> {
    return {
      data,
      timestamp: Date.now(),  // 當前時間戳
      version: CACHE_VERSION,  // '1.0.0'
    };
  }
}

// 建立單例
const cacheManager = HybridCacheManager.getInstance();
```

**🔑 快取儲存位置**：
```javascript
// localStorage Key: 'moontv_cache_username'
{
  "favorites": {
    "data": { "tmdb+603": {...}, "tmdb+550": {...} },
    "timestamp": 1704067200000,
    "version": "1.0.0"
  },
  "playRecords": {
    "data": { ... },
    "timestamp": 1704067300000,
    "version": "1.0.0"
  }
}
```

**⚙️ 快取策略**：

| 場景 | 行為 |
|------|------|
| **讀取收藏** | 1. 檢查快取是否有效<br>2. 有效 → 立即返回<br>3. 無效 → 從 localStorage/API 讀取 |
| **儲存收藏** | 1. 寫入 localStorage<br>2. 清除快取（資料庫模式）<br>3. 觸發更新事件 |
| **快取過期** | 1 小時後自動失效 |
| **版本檢查** | 版本不符時視為無效 |

**🚀 效能優勢**：
- ✅ **減少 I/O 操作**：避免重複讀取 localStorage
- ✅ **使用者體驗**：立即顯示資料，後台更新
- ✅ **彈性架構**：支援 localStorage、Redis、D1、Upstash

---

### ⚡ **2. useMemo 優化計算**

```tsx
const config = useMemo(() => {
  // 只在依賴變化時重新計算
  return configs[from] || configs.search;
}, [from, isAggregate, rate, hasVideos, actualSource]);
```

---

### ⚡ **3. useCallback 避免重複建立函數**

```tsx
const handleToggleFavorite = useCallback(
  async (e: React.MouseEvent) => {
    // ...
  },
  [from, actualSource, actualId, tmdb_id, ...]  // 依賴列表
);
```

---

## 常見問題排查

### ❓ **Q1：點擊收藏沒反應？**

**檢查清單**：
1. 檢查 localStorage 是否被寫入
   ```javascript
   console.log(localStorage.getItem('moontv_favorites'));
   ```
2. 檢查事件是否觸發
   ```javascript
   // 在 saveFavorite 中加入
   console.log('觸發事件:', eventType);
   ```
3. 檢查 VideoCard 是否訂閱事件
   ```javascript
   // 在 useEffect 中加入
   console.log('已訂閱收藏更新');
   ```

---

### ❓ **Q2：收藏夾看不到剛收藏的內容？**

**可能原因**：
1. 沒有切換到收藏夾 Tab
2. `activeTab !== 'favorites'` 導致 useEffect 沒執行
3. `getAllFavorites()` 讀取失敗

**除錯方法**：
```javascript
// 在 updateFavoriteItems 開頭加入
console.log('收藏資料:', allFavorites);
console.log('處理後:', sorted);
```

---

### ❓ **Q3：收藏重複出現？**

**原因**：storageKey 生成不一致

**解決**：確保使用相同的 `generateStorageKey()` 函數

```typescript
// ✅ 正確
const key = generateStorageKey('tmdb', '603');  // 'tmdb+603'

// ❌ 錯誤
const key = `${source}-${id}`;  // 'tmdb-603' (分隔符不同)
```

---

## 總結

### 🎯 **核心概念**

1. **唯一鍵值**：`source + id` 確保不重複
2. **事件驅動**：發布-訂閱模式實現實時同步
3. **狀態管理**：localStorage + React 狀態 + 快取
4. **條件渲染**：根據 `from` 屬性顯示不同按鈕

### 📊 **資料流向**

```
使用者點擊愛心
  → handleToggleFavorite()
    → saveFavorite()
      → localStorage.setItem()
      → emitDataUpdate()
        → VideoCard 更新 UI ❤️

使用者切換到收藏夾
  → setActiveTab('favorites')
    → useEffect 觸發
      → getAllFavorites()
        → updateFavoriteItems()
          → setFavoriteItems()
            → 渲染 VideoCard 列表
```

### 🚀 **擴展建議**

1. **同步到後端**：目前只存在 localStorage，可以加入 API 同步
2. **批次操作**：支援一次選擇多個收藏/刪除
3. **分類標籤**：電影、劇集、動漫分類
4. **匯出功能**：匯出收藏清單為 JSON

---

