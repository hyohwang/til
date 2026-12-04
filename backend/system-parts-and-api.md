# Three parts of a system, and what an API is

学んだ日：2026-11-10

## Key points (EN)
- A system has three parts: **UI** (what users see), **processing**, and **storage**.
- The visible side is the **frontend**. The invisible side (processing + storage) is the **backend**. Both run on a **server**, which is a machine.
- An **API** is the agreed format of "orders and replies" between parts.
  - Request: destination (URL), purpose (GET / POST), content (JSON)
  - Response: status code + JSON

## 요점 (한국어)
- 시스템은 **화면·처리·저장** 세 부분으로 나뉜다
- 보이는 쪽이 **프런트엔드**, 보이지 않는 쪽(처리와 저장)이 **백엔드**. 둘 다 기계인 **서버** 위에서 동작한다
- **API**는 부분들 사이의 "주문서와 응답"에 대한 약속이다
  - 요청: 목적지(URL), 용건(GET / POST), 내용(JSON)
  - 응답: 상태 코드와 JSON
- 비유: 화면=홀, 처리=주방, 저장=냉장고. API는 홀과 주방 사이의 주문서

## 要点（日本語）
- システムは **画面・処理・保存** の3つの部品に分かれる
- 見える側が **フロントエンド**、見えない側（処理と保存）が **バックエンド**。どちらも **サーバー**（機械）の上で動く
- **API** は、部品どうしの「注文票と返事」の約束
  - 注文票（リクエスト）：宛先（URL）・用件（GET／POST）・内容（JSON）
  - 返事（レスポンス）：状態コードと JSON
- たとえ：画面＝客席、処理＝厨房、保存＝冷蔵庫。API は客席と厨房の間の注文票

## つまずいた点
- 「処理＝サーバー」と覚えていたが、不正確だった。サーバーは機械で、処理も保存もその上で動く

## 参考
- 次に学ぶこと：JSON の1つと、データベースの表の1行を並べて見る
