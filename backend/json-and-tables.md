# JSON compared with database tables

学んだ日：2026-11-11

## Key points (EN)
- One row of a table = one JSON object `{ }`
- Several rows = a JSON array `[ ]`
- Data you would split into another table (child rows) can be **nested** inside the object

## 요점 (한국어)
- 테이블의 한 행 = JSON 객체 하나 `{ }` (열 이름이 키, 값이 값)
- 여러 행 = `[ ]` 안에 `{ }`를 나열
- 데이터베이스에서는 다른 테이블로 나누던 데이터(명세 등)를 JSON에서는 안에 중첩할 수 있다

## 要点（日本語）
- 表の1行 ＝ JSON の1つ `{ }`（列の名前がキー、値が値）
- 何行か ＝ `[ ]` の中に `{ }` を並べる
- データベースでは別の表に分けていたもの（明細など）を、JSON では中に入れ子にできる

## 例
```json
{
  "order_id": 101,
  "customer": "A",
  "items": [
    { "product": "X", "qty": 2 },
    { "product": "Y", "qty": 1 }
  ]
}
```
データベースなら「注文」の表に1行、「注文の明細」の表に2行になる。

## つまずいた点
- JSON には表の「列の決まり（型）」がない。同じキーでも値の形がそろっているかは、受け取る側で確かめる
