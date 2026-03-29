## API一覧

| Method | URL | 説明 |
|------|-----|-----|
| GET | /api/tasks/ | タスク一覧 |
| POST | /api/tasks/ | タスク作成 |
| GET | /api/tasks/{id}/ | タスク詳細 |
| PUT | /api/tasks/{id}/ | タスク更新 |
| DELETE | /api/tasks/{id}/ | タスク削除 |

---

## 認証

```text
Authorization: Bearer <access_token>