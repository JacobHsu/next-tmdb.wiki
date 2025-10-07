# 測試指南 (Testing Guide)

這份文件說明如何在這個專案中編寫和執行測試。

## 📦 已安裝的測試工具

- **Jest**: 測試框架
- **React Testing Library**: React 元件測試工具
- **@testing-library/user-event**: 模擬使用者操作
- **jest-environment-jsdom**: 提供瀏覽器環境模擬

## 🚀 測試指令

```bash
# 執行所有測試
npm test

# 監聽模式（自動重新執行測試）
npm run test:watch

# 產生測試覆蓋率報告
npm run test:coverage
```

## 📝 測試檔案命名規則

- 測試檔案應該與被測試的檔案放在同一個目錄
- 命名格式：`檔案名稱.test.ts` 或 `檔案名稱.test.tsx`
- 範例：
  - `utils.ts` → `utils.test.ts`
  - `ThemeToggle.tsx` → `ThemeToggle.test.tsx`

## 📚 測試的基本結構

### 工具函數測試

```typescript
import { myFunction } from './myFile'

describe('myFunction', () => {
  test('應該要做某件事', () => {
    // 1. 準備 (Arrange): 設定測試資料
    const input = 'test input'

    // 2. 執行 (Act): 呼叫要測試的函數
    const result = myFunction(input)

    // 3. 驗證 (Assert): 檢查結果是否正確
    expect(result).toBe('expected output')
  })
})
```

### React 元件測試

```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { MyComponent } from './MyComponent'

describe('MyComponent', () => {
  test('應該要渲染元件', () => {
    // 1. 渲染元件
    render(<MyComponent />)

    // 2. 尋找元素
    const button = screen.getByRole('button')

    // 3. 驗證元素存在
    expect(button).toBeInTheDocument()
  })

  test('點擊按鈕應該觸發事件', async () => {
    const user = userEvent.setup()
    const handleClick = jest.fn()

    render(<MyComponent onClick={handleClick} />)

    const button = screen.getByRole('button')
    await user.click(button)

    expect(handleClick).toHaveBeenCalled()
  })
})
```

## 🔍 常用的 Jest 匹配器 (Matchers)

```typescript
// 相等性檢查
expect(value).toBe(expected)           // 嚴格相等 (===)
expect(value).toEqual(expected)        // 深度相等（用於物件/陣列）
expect(value).not.toBe(expected)       // 不相等

// 真假值檢查
expect(value).toBeTruthy()             // 真值
expect(value).toBeFalsy()              // 假值
expect(value).toBeNull()               // null
expect(value).toBeUndefined()          // undefined
expect(value).toBeDefined()            // 已定義

// 數字比較
expect(value).toBeGreaterThan(3)       // > 3
expect(value).toBeLessThan(5)          // < 5
expect(value).toBeGreaterThanOrEqual(3)// >= 3
expect(value).toBeLessThanOrEqual(5)   // <= 5

// 字串匹配
expect(string).toContain('substring')  // 包含子字串
expect(string).toMatch(/regex/)        // 符合正則表達式

// 陣列
expect(array).toContain(item)          // 包含某項目
expect(array).toHaveLength(3)          // 長度為 3

// 函數
expect(fn).toHaveBeenCalled()          // 函數被呼叫
expect(fn).toHaveBeenCalledWith(arg)   // 函數被特定參數呼叫
expect(fn).toHaveBeenCalledTimes(2)    // 函數被呼叫 2 次
```

## 🎯 React Testing Library 常用查詢

```typescript
// 按角色查詢（推薦）
screen.getByRole('button')
screen.getByRole('heading', { level: 1 })

// 按標籤查詢
screen.getByLabelText('Username')

// 按文字查詢
screen.getByText('Hello World')
screen.getByText(/hello/i)  // 不區分大小寫

// 按 placeholder 查詢
screen.getByPlaceholderText('Enter email')

// 按 test id 查詢（最後手段）
screen.getByTestId('custom-element')

// 查詢變體
getBy...     // 找到元素，找不到會拋出錯誤
queryBy...   // 找到元素，找不到返回 null
findBy...    // 非同步查詢，等待元素出現
```

## 🧪 測試的最佳實踐

### 1. 測試應該要獨立
每個測試都應該能夠獨立執行，不依賴其他測試的結果。

### 2. 描述要清楚
測試名稱應該清楚說明測試的內容和預期結果。

```typescript
// ✅ 好的測試名稱
test('當使用者未登入時，應該顯示登入按鈕')

// ❌ 不好的測試名稱
test('測試按鈕')
```

### 3. 測試使用者行為，而非實作細節
專注於測試使用者看到什麼和能做什麼，而非內部實作。

```typescript
// ✅ 測試使用者行為
expect(screen.getByRole('button')).toHaveTextContent('提交')

// ❌ 測試實作細節
expect(component.state.isSubmitting).toBe(false)
```

### 4. 使用 beforeEach 清理測試環境
```typescript
describe('MyComponent', () => {
  beforeEach(() => {
    // 每個測試前執行
    jest.clearAllMocks()
  })

  afterEach(() => {
    // 每個測試後執行
    // 清理工作
  })
})
```

## 📊 測試覆蓋率

執行 `npm run test:coverage` 來查看測試覆蓋率報告。

覆蓋率指標：
- **Statements**: 語句覆蓋率
- **Branches**: 分支覆蓋率（if/else）
- **Functions**: 函數覆蓋率
- **Lines**: 行數覆蓋率

建議目標：
- 關鍵業務邏輯：80%+
- 工具函數：90%+
- UI 元件：60%+

## 🔧 Mock 和 Stub

### Mock 函數
```typescript
const mockFn = jest.fn()
mockFn.mockReturnValue(42)
mockFn.mockResolvedValue(Promise.resolve('data'))
```

### Mock 模組
```typescript
jest.mock('./myModule', () => ({
  myFunction: jest.fn(() => 'mocked value')
}))
```

### Mock localStorage
```typescript
global.localStorage = {
  getItem: jest.fn(),
  setItem: jest.fn(),
  removeItem: jest.fn(),
  clear: jest.fn(),
}
```

## 🐛 常見問題

### 問題：Cannot find module 'next/image'
解決：確保 `jest.config.js` 中有正確的 moduleNameMapper 設定。

### 問題：window is not defined
解決：確保 `testEnvironment: 'jest-environment-jsdom'` 已設定。

### 問題：測試執行很慢
解決：
1. 使用 `npm run test:watch` 只執行變更的測試
2. 減少不必要的 mock
3. 避免測試實作細節

## 📖 參考資源

- [Jest 官方文件](https://jestjs.io/)
- [React Testing Library 官方文件](https://testing-library.com/react)
- [Testing Best Practices](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)

## ✅ 目前的測試檔案

- `src/lib/utils.test.ts` - 工具函數測試
- `src/components/ThemeToggle.test.tsx` - 主題切換元件測試

## 🎯 未來可以添加的測試

1. API Route 測試
2. 資料庫操作測試
3. E2E 測試（使用 Playwright 或 Cypress）
4. 整合測試
5. 視覺回歸測試
