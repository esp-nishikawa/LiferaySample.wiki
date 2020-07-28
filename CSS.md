# CSSの書き方メモ

***

## flexbox

デフォルト値

```css
.flex-container {
  display: flex;
  flex-direction: row; /* 横に並べる（デフォルト） */
  flex-wrap: nowrap; /* 一行に並べる（デフォルト） */
  justify-content: flex-start; /* 左揃え（デフォルト） */
  align-items: stretch; /* 最大高さに広げる（デフォルト） */
  align-content: stretch; /* 最大高さに広げる（デフォルト） */
}
.flex-item {
  flex-grow: 0; /* 伸張しない（デフォルト） */
  flex-shrink: 1; /* 親要素の幅が狭くなった場合、収縮する（デフォルト） */
  flex-basis: auto; /* 内容に合わせて自動的に指定（デフォルト） */
}
```

子要素の並ぶ向き（flex-direction）

```css
.flex-container {
  display: flex;
  flex-direction: row; /* 横に並べる（デフォルト） */
  flex-direction: column; /* 縦に並べる */
}
```

子要素の折り返し（flex-wrap）

```css
.flex-container {
  display: flex;
  flex-wrap: nowrap; /* 一行に並べる（デフォルト） */
  flex-wrap: wrap; /* 複数行に並べる */
}
```

水平方向の配置（justify-content）

```css
.flex-container {
  display: flex;
  justify-content: flex-start; /* 左揃え（デフォルト） */
  justify-content: flex-end; /* 右揃え */
  justify-content: center; /* 中央揃え */
  justify-content: space-between; /* 均等に間隔をあけて配置 */
  justify-content: space-around; /* 均等に間隔をあけて配置（両端も間隔をあける） */
}
```

垂直方向の配置（align-items）

```css
.flex-container {
  display: flex;
  align-items: stretch; /* 最大高さに広げる（デフォルト） */
  align-items: flex-start; /* 上揃え */
  align-items: flex-end; /* 下揃え */
  align-items: center; /* 中央揃え */
}
```

行の配置（align-content）

```css
.flex-container {
  display: flex;
  flex-wrap: wrap; /* 複数行に並べる */
  align-content: stretch; /* 最大高さに広げる（デフォルト） */
  align-content: flex-start; /* 上揃え */
  align-content: flex-end; /* 下揃え */
  align-content: center; /* 中央揃え */
  align-content: space-between; /* 均等に間隔をあけて配置 */
  align-content: space-around; /* 均等に間隔をあけて配置（両端も間隔をあける） */
}
```

子要素の伸びる比率（flex-grow）

```css
.flex-item {
  flex-grow: 0; /* 伸張しない（デフォルト） */
  flex-grow: 1; /* 余白がある場合、伸張する */
  flex-grow: 2; /* 数値が大きい要素ほど良く伸びる */
}
```

子要素の縮む比率（flex-shrink）

```css
.flex-item {
  flex-shrink: 1; /* 親要素の幅が狭くなった場合、収縮する（デフォルト） */
  flex-shrink: 0; /* 収縮しない */
  flex-shrink: 2; /* 数値が大きい要素ほど良く縮む */
}
```

子要素の初期幅（flex-basis）

```css
.flex-item {
  flex-basis: auto; /* 内容に合わせて自動的に指定（デフォルト） */
  flex-basis: 100px; /* 数値で指定 */
  flex-basis: 50%; /* 割合で指定 */
}
```
