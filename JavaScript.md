# JavaScriptの書き方メモ

***

## 文字列の結合

文字列テンプレートリテラルを使用

```js
const variable = 'fuga';
console.log(`hoge:${variable}`);  // hoge:fuga
```

## 分割代入

対応するプロパティがない場合、デフォルト値を設定できる

```js
const { a, b, c = 3 } = { a: 1 };
console.log(a, b, c);  // 1 undefined 3
```

残余プロパティはオブジェクトにまとまる

```js
const { a, b, ...rest } = { a: 0, b: 1, x: 10, y: 20 };
console.log(a, b, rest);  // 0 1 { x: 10, y: 20 }
```

## オブジェクトのコピー

`Object.assign()`を使用

プロパティにオブジェクトがあると、そのオブジェクトは参照渡しになるので注意

```js
const srcObj = { value: 'hoge' };
const destObj = Object.assign({}, srcObj);
console.log(destObj);  // { value: 'hoge' }
```

スプレッド構文を使用

```js
const srcObj = { value: 'hoge' };
const destObj = { ...srcObj };
console.log(destObj);  // { value: 'hoge' }
```

JSONのAPIを使用

Dateオブジェクト、function、undefined等はコピーできないので注意

```js
const srcObj = { value: 'hoge' };
const destObj = JSON.parse(JSON.stringify(srcObj));
console.log(destObj);  // { value: 'hoge' }
```

## クラス

`class`を使用

```js
class User extends Parent {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    get profile() {
        return `名前:${name} 年齢:${age}`;
    }
}
```

TypeScriptで列挙型クラスを実装

```ts
export class Color {
    private static objectList = new Array<Color>();

    public static readonly BLUE = new Color('blue', '0,139,247');
    public static readonly GREEN = new Color('green', '43,199,137');

    private constructor(
        public readonly name: string,
        public readonly rgb: string,
    ) {
        Color.objectList.push(this);
    }

    static get values() {
        return this.objectList;
    }

    static fromName(name: string) {
        return this.objectList.find(object => object.name === name);
    }

    equals(other: Color) {
        return this.name === other.name;
    }
}
```

## 関数

アロー関数を使用

```js
const getTriangle = (base, height) => {
    return base * height / 2;
};
console.log(getTriangle(4,3)); // 6
```

一文の場合、{}、returnを省略

```js
const items = [5, 2, 7, 8, 3, 1, 6, 8, 4];
const result = items.filter(item => item < 5); // 5よりも小さい数値だけを抽出
console.log(result); // [2, 3, 1, 4]
```

## 非同期処理

`async`/`await`を使用

```js
const fetchData = async (url) => {
    console.log('start');
    await new Promise(resolve => setTimeout(resolve, 1000)); // 1秒待つ
    console.log('end');
};
```

## ループ

`for ... of`を使用

```js
const iterable = [10, 20, 30];

for (const value of iterable) {
    console.log(value);
}
```

`forEach`を使用

```js
var iterable = [10, 20, 30];

iterable.forEach((value) => {
    console.log(value);
});
```

## 辞書・ハッシュ

`Map`を使用

```js
const map = new Map([
    ["key1", "value1"],
    ["key2", "value2"],
]);

for (const [key, value] of map) {
    console.log(`${key} : ${value}`);
}
```
