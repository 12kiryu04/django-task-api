## 動作確認（Windows / PowerShell）

### 文字コード設定

```powershell
chcp 65001
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
```

### トークン取得

```powershell
$body = @{
    username = "your_username"
    password = "your_password"
} | ConvertTo-Json

$response = Invoke-RestMethod `
  -Uri "http://127.0.0.1:8000/api/token/" `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

### accessトークンを変数に格納

```powershell
$token = $response.access
```

### 認証ヘッダー作成

```powershell
$headers = @{
    Authorization = "Bearer $token"
}
```

### タスク一覧取得

```powershell
Invoke-RestMethod `
  -Uri "http://127.0.0.1:8000/api/tasks/" `
  -Headers $headers
```

### タスク作成

```powershell
$headers = @{
    Authorization = "Bearer $token"
    "Content-Type" = "application/json"
}

$body = @{
    title = "新しいタスク"
    description = "PowerShellから作成"
    status = "TODO"
} | ConvertTo-Json

Invoke-RestMethod `
  -Uri "http://127.0.0.1:8000/api/tasks/" `
  -Method Post `
  -Headers $headers `
  -Body $body
```

### タスク更新

```powershell
$body = @{
    title = "更新タスク"
    description = "PowerShellから更新"
    status = "DOING"
} | ConvertTo-Json

Invoke-RestMethod `
  -Uri "http://127.0.0.1:8000/api/tasks/2/" `
  -Method Put `
  -Headers $headers `
  -Body $body
```

### タスク削除

```powershell
Invoke-RestMethod `
  -Uri "http://127.0.0.1:8000/api/tasks/2/" `
  -Method Delete `
  -Headers $headers
```