# PUT /api/projects/{id}

## 概要

指定されたIDのプロジェクトを更新します。

## URLパラメータ

- `id` (string, required): プロジェクトID

## リクエストボディ (FormData)

- `blocklyJson` (string, required): BlocklyワークスペースのJSONデータ
- `files` (File[], optional): プロジェクトに関連付けられたファイル

## レスポンス

### 成功 (200 OK)

空のJSONオブジェクトを返します。

```json
{}
```

### 失敗

- **401 Unauthorized**: ユーザーが認証されていない場合。
- **500 Internal Server Error**: サーバー内部でエラーが発生した場合。
