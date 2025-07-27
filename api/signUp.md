# POST /api/signUp

## 概要

新しいユーザーを登録します。

## リクエストボディ

- `email` (string, required): ユーザーのメールアドレス
- `password` (string, required): ユーザーのパスワード

## レスポンス

### 成功 (200 OK)

登録されたユーザー情報を返します。

```json
{
  "id": "cuid",
  "name": null,
  "email": "user@example.com",
  "emailVerified": null,
  "image": null,
  "createdAt": "2023-10-27T00:00:00.000Z",
  "updatedAt": "2023-10-27T00:00:00.000Z"
}
```

### 失敗

- **400 Bad Request**: メールアドレスまたはパスワードが指定されていない場合、または既にユーザーが存在する場合。
- **500 Internal Server Error**: サーバー内部でエラーが発生した場合。
