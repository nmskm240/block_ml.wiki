# POST /api/projects

## 概要

新しいプロジェクトを作成します。

## リクエストボディ

なし

## レスポンス

### 成功 (201 Created)

作成されたプロジェクトの情報を返します。

```json
{
  "projectId": "cuid",
  "blocklyJson": "{}",
  "files": []
}
```

### 失敗

- **400 Bad Request**: リクエストデータが無効な場合。
- **401 Unauthorized**: ユーザーが認証されていない場合。
- **500 Internal Server Error**: サーバー内部でエラーが発生した場合。
