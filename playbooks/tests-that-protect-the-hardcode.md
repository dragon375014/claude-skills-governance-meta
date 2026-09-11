# Playbook：測試在保護硬編，而不是保護真相

> **一句話**：當一個常數同時是「模組的預設值」和「測試的期望值」，那條測試就不再是防線 ——
> 它變成那個常數的**保護傘**。真值在別處漂走，測試永遠全綠。

**出身**：CS 2026-09-11。一條 trace test 把 `determineMembershipLevel(10000) === 'vip'`
釘成契約，而那個 `10000` 來自模組內一份硬編的 `DEFAULT_TIER_CONFIG`。
**線上真值是 5000。** 測試綠了兩個月，而 POS 與會員中心的其中一條路徑
（沒傳 config 的那條）一直用 10000 在判等級。

---

## 1. 這個形狀長什麼樣

```js
// 模組
const DEFAULT_CONFIG = { vip: { threshold: 10000 } }
export function determineLevel(spent, config = null) {
  const c = config?.tiers ? config : DEFAULT_CONFIG      // ← 沒傳就用預設
  return spent >= c.vip.threshold ? 'vip' : 'customer'
}

// 測試
it('10000 → vip', () => {
  expect(determineLevel(10000)).toBe('vip')              // ← 沒傳 config
})
```

這條測試**實際上斷言的是**：「`DEFAULT_CONFIG.vip.threshold` 還是 10000」。
它跟真實世界的門檻是多少，**完全沒有關係**。

它還會主動抵抗修正：有人把硬編改成正確的 5000 → 測試紅 → 「啊測試壞了，改回去」。

---

## 2. 三個辨識訊號

| 訊號 | 為什麼是警訊 |
|---|---|
| **測試呼叫時省略了設定參數** | 它在測預設值，不是測邏輯 |
| **期望值是一個「圓」數字**（10000 / 0.8 / 200） | 圓數字通常是人訂的預設，真值通常長得不一樣 |
| **測試名稱裡有「預設」「default」「fallback」** | 直說了它在釘預設值。CS 那一段的 describe 逐字是「**預設 threshold 契約**」 |

⇒ 最快的自檢：**把模組裡那個常數改成別的數字，測試會不會紅？**
會紅 → 它釘的是常數，不是邏輯。

---

## 3. 修法（三步，缺一不可）

### ① 讓函式**不准猜**

預設值不是修好就沒事 —— 它會再漂一次。拿掉它：

```js
export function getResolvedConfig(config) {
  const t = readFrom(config)
  if (!isComplete(t)) return null       // ⬅ 「我不知道」，不是「我猜是 10000」
  return t
}
```

**「讀不到設定」與「設定是 X」是兩件事。** 把前者渲染成後者，就是
`failed_query_degrades_to_wrong_answer` 那一族。

### ② 兜底要用**真的 SSOT**，不是一組數字

CS 的解法：算不出等級時回最低級，而呼叫端本來就取
`MAX(算出來的, DB 存的 member_level)` ⇒ 自然落回 **DB 自己維護的那個值**。
**用另一個真相兜底，不要用發明的數字兜底。**

### ③ 測試改成傳一份 fixture，而且 fixture 用**第三組數字**

```js
const TIER_CONFIG = { flat_tiers: [ /* vip 8000, vvip 18000, svip 40000 */ ] }
```

挑數字的規則：

- **不等於線上真值**（5000/15000/50000）→ 否則有人把真值寫死進模組，測試照樣綠
- **不等於剛移除的舊硬編**（10000/20000/50000）→ 否則舊常數長回來也照樣綠
- 用第三組（8000/18000/40000）⇒ **只有「真的從 fixture 讀」才會過**

再補兩條斷言，把契約寫死：

```js
it('沒有設定就不准猜', () => {
  expect(determineLevel(999999, null)).toBe('customer')   // 「算不出來」
})
it('線上真值不得被寫死回來', () => {
  expect(determineLevel(5000, TIER_CONFIG)).toBe('customer')  // 5000 是線上的 vip 門檻
})
```

第二條是這整套的關鍵：**它在測「模組有沒有偷偷認得線上的數字」。**

---

## 4. 為什麼這條值得單獨寫成 playbook

它跟一般的「測試寫得不好」不同，有三個性質讓它特別能活：

1. **它會全綠很久。** 沒有任何訊號，直到有人跨過那個錯的門檻。
2. **它會抵抗修正。** 改對反而變紅，於是被改回去。
3. **它看起來像是好測試。** 邊界值、`it.each`、覆蓋率漂亮 —— 只是釘錯了對象。

⇒ 這是 CLAUDE.md Rule 34-b **軸 B**（「自律層分辨得出自己驗錯了對象嗎」）的教科書實例：
測試看的不是最終承重的那個東西，而是**上一層**（模組的預設值）。

---

## 5. 一分鐘自檢清單

對任何釘著數字的測試問這四句：

1. 這個期望值，**在真實世界裡由誰決定**？（DB 設定？環境變數？人訂的？）
2. 那個決定者**變了**的時候，這條測試會紅嗎？
3. 這條測試用的數字，**跟 production 現在的值一樣嗎**？（一樣 → 它分不出寫死與讀對）
4. 把模組裡對應的常數改掉，這條測試會紅嗎？（會 → 它釘的是常數）

**第 3 題最常被略過，而它是最會咬人的那一題。**

---

關聯：CLAUDE.md Rule 34-b 軸 B｜memory `acceptance_check_must_start_red`、
`failed_query_degrades_to_wrong_answer`｜playbook `ssot-consolidation.md`
