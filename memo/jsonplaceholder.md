# JSONPlaceholder API メモ

テスト・プロトタイピング用の無料フェイク REST API。
実際にはデータは更新されない（レスポンスだけ返ってくる）。

ベース URL: `https://jsonplaceholder.typicode.com`

---

## リソース一覧

| リソース    | 件数   |
| ----------- | ------ |
| /posts      | 100件  |
| /comments   | 500件  |
| /albums     | 100件  |
| /photos     | 5000件 |
| /todos      | 200件  |
| /users      | 10件   |

---

## エンドポイント

### 一覧取得

```
GET /posts
```

### 単一取得

```
GET /posts/1
```

### 作成

```
POST /posts
Content-Type: application/json

{
  "title": "foo",
  "body": "bar",
  "userId": 1
}
```

レスポンス（201）:

```json
{
  "id": 101,
  "title": "foo",
  "body": "bar",
  "userId": 1
}
```

### 完全更新

```
PUT /posts/1
Content-Type: application/json

{
  "id": 1,
  "title": "foo",
  "body": "bar",
  "userId": 1
}
```

### 部分更新

```
PATCH /posts/1
Content-Type: application/json

{
  "title": "foo"
}
```

### 削除

```
DELETE /posts/1
```

---

## フィルタリング

クエリパラメータで絞り込み可能。

```
GET /posts?userId=1
GET /comments?postId=1
```

---

## ネストされたリソース

```
GET /posts/1/comments
GET /albums/1/photos
GET /users/1/albums
GET /users/1/todos
GET /users/1/posts
```

---

## 使用例（fetch）

```js
// 一覧取得
const res = await fetch('https://jsonplaceholder.typicode.com/posts');
const posts = await res.json();

// 単一取得
const res = await fetch('https://jsonplaceholder.typicode.com/posts/1');
const post = await res.json();

// 作成
const res = await fetch('https://jsonplaceholder.typicode.com/posts', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: 'foo', body: 'bar', userId: 1 }),
});
const newPost = await res.json();
```
