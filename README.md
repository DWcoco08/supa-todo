# Todo App - Supabase + Deno

Ứng dụng Todo đơn giản để demo CRUD với Supabase và Deno Edge Functions.

## Kiến trúc & Data Flow

```
┌─────────────────┐     HTTP Request      ┌────────────────────────┐
│   Frontend      │ ───────────────────>  │   Edge Function        │
│  (index.html)   │                       │  (Deno Runtime)        │
│                 │  <─────────────────── │  - CORS Handler        │
└─────────────────┘     JSON Response     │  - Validation          │
                                          │  - Business Logic      │
                                          └────────────────────────┘
                                                      │
                                                      │ Supabase JS Client
                                                      │ (SERVICE_ROLE_KEY)
                                                      ↓
                                          ┌────────────────────────┐
                                          │   PostgreSQL Database  │
                                          │   Table: todos         │
                                          │   - id (SERIAL PK)     │
                                          │   - task (TEXT)        │
                                          │   - is_complete (BOOL) │
                                          │   - inserted_at (TS)   │
                                          └────────────────────────┘
```

### Luồng xử lý CRUD:

**CREATE (Tạo todo)**

```
1. Frontend → POST /create-todo với {task: "Buy groceries"}
2. Edge Function → Validate input
3. Edge Function → supabase.from("todos").insert([data])
4. PostgreSQL → INSERT INTO todos ... RETURNING *
5. Edge Function → Response {todo: {...}}
6. Frontend → Hiển thị todo mới
```

**READ (Lấy todos)**

```
1. Frontend → GET /get-todos
2. Edge Function → supabase.from("todos").select("*").order(...)
3. PostgreSQL → SELECT * FROM todos ORDER BY inserted_at DESC
4. Edge Function → Response {todos: [...]}
5. Frontend → Render danh sách
```

**UPDATE (Cập nhật todo)**

```
1. Frontend → PUT /update-todo với {id: 1, is_complete: true}
2. Edge Function → Validate id
3. Edge Function → supabase.from("todos").update(data).eq("id", 1)
4. PostgreSQL → UPDATE todos SET ... WHERE id = 1 RETURNING *
5. Edge Function → Response {todo: {...}}
6. Frontend → Refresh danh sách
```

**DELETE (Xóa todo)**

```
1. Frontend → DELETE /delete-todo với {id: 1}
2. Edge Function → Validate id
3. Edge Function → supabase.from("todos").delete().eq("id", 1)
4. PostgreSQL → DELETE FROM todos WHERE id = 1 RETURNING *
5. Edge Function → Response {message: "...", todo: {...}}
6. Frontend → Refresh danh sách
```

## Cấu trúc Database

Table `todos`:

- `id`: SERIAL PRIMARY KEY
- `task`: TEXT NOT NULL
- `is_complete`: BOOLEAN DEFAULT FALSE
- `inserted_at`: TIMESTAMP WITH TIME ZONE

## Test Local (Không cần link project)

### 1. Start Supabase local

```bash
cd supa-todo
supabase start
```

### 2. Serve functions local

```bash
supabase functions serve
```

Sau khi start, bạn sẽ có:

- **Local API URL**: http://127.0.0.1:54321
- **Local ANON_KEY**: (hiển thị trong output của `supabase status`)
- **Studio URL**: http://127.0.0.1:54323 (để quản lý database)

## Deploy lên Production (Cần link project)

### 1. Link với Supabase project

```bash
supabase link --project-ref YOUR_PROJECT_REF
```

### 2. Deploy functions

```bash
supabase functions deploy get-todos
supabase functions deploy create-todo
supabase functions deploy update-todo
supabase functions deploy delete-todo
```

### 3. Lấy thông tin production

Từ Supabase dashboard (Settings > API):

- **SUPABASE_URL**: https://YOUR_PROJECT_REF.supabase.co
- **ANON_KEY**: anon public key

## API Endpoints

### 1. GET - Lấy tất cả todos

**Local:**

```bash
curl -i --location --request GET 'http://127.0.0.1:54321/functions/v1/get-todos' \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6ImFub24iLCJleHAiOjE5ODM4MTI5OTZ9.CRXP1A7WOeoJeXxjNni43kdQwgnWNReilDMblYTn_I0'
```

**Production:**

```bash
curl -i --location --request GET 'https://YOUR_PROJECT_REF.supabase.co/functions/v1/get-todos' \
  --header 'Authorization: Bearer YOUR_ANON_KEY'
```

**Response:**

```json
{
  "todos": [
    {
      "id": 1,
      "task": "Buy groceries",
      "is_complete": false,
      "inserted_at": "2025-09-30T08:00:00.000Z"
    }
  ]
}
```

### 2. POST - Tạo todo mới

**Local:**

```bash
curl -i --location --request POST 'http://127.0.0.1:54321/functions/v1/create-todo' \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6ImFub24iLCJleHAiOjE5ODM4MTI5OTZ9.CRXP1A7WOeoJeXxjNni43kdQwgnWNReilDMblYTn_I0' \
  --header 'Content-Type: application/json' \
  --data '{"task":"Buy groceries","is_complete":false}'
```

**Production:**

```bash
curl -i --location --request POST 'https://YOUR_PROJECT_REF.supabase.co/functions/v1/create-todo' \
  --header 'Authorization: Bearer YOUR_ANON_KEY' \
  --header 'Content-Type: application/json' \
  --data '{"task":"Buy groceries","is_complete":false}'
```

**Response:**

```json
{
  "todo": {
    "id": 1,
    "task": "Buy groceries",
    "is_complete": false,
    "inserted_at": "2025-09-30T08:00:00.000Z"
  }
}
```

### 3. PUT - Cập nhật todo

**Local:**

```bash
curl -i --location --request PUT 'http://127.0.0.1:54321/functions/v1/update-todo' \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6ImFub24iLCJleHAiOjE5ODM4MTI5OTZ9.CRXP1A7WOeoJeXxjNni43kdQwgnWNReilDMblYTn_I0' \
  --header 'Content-Type: application/json' \
  --data '{"id":1,"task":"Buy groceries and cook dinner","is_complete":true}'
```

**Production:**

```bash
curl -i --location --request PUT 'https://YOUR_PROJECT_REF.supabase.co/functions/v1/update-todo' \
  --header 'Authorization: Bearer YOUR_ANON_KEY' \
  --header 'Content-Type: application/json' \
  --data '{"id":1,"task":"Buy groceries and cook dinner","is_complete":true}'
```

**Response:**

```json
{
  "todo": {
    "id": 1,
    "task": "Buy groceries and cook dinner",
    "is_complete": true,
    "inserted_at": "2025-09-30T08:00:00.000Z"
  }
}
```

### 4. DELETE - Xóa todo

**Local:**

```bash
curl -i --location --request DELETE 'http://127.0.0.1:54321/functions/v1/delete-todo' \
  --header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6ImFub24iLCJleHAiOjE5ODM4MTI5OTZ9.CRXP1A7WOeoJeXxjNni43kdQwgnWNReilDMblYTn_I0' \
  --header 'Content-Type: application/json' \
  --data '{"id":1}'
```

**Production:**

```bash
curl -i --location --request DELETE 'https://YOUR_PROJECT_REF.supabase.co/functions/v1/delete-todo' \
  --header 'Authorization: Bearer YOUR_ANON_KEY' \
  --header 'Content-Type: application/json' \
  --data '{"id":1}'
```

**Response:**

```json
{
  "message": "Todo deleted successfully",
  "todo": {
    "id": 1,
    "task": "Buy groceries and cook dinner",
    "is_complete": true,
    "inserted_at": "2025-09-30T08:00:00.000Z"
  }
}
```

## Các lệnh hữu ích

```bash
# Xem logs của function
supabase functions logs get-todos

# Deploy một function cụ thể
supabase functions deploy create-todo

# List tất cả functions
supabase functions list

# Delete một function
supabase functions delete function-name
```

## Frontend Demo

Mở file `index.html` trong browser để test với giao diện đồ họa:

- ✅ Tự động load danh sách todos
- ✅ Thêm todo mới
- ✅ Đánh dấu hoàn thành/chưa xong
- ✅ Xóa todo
- ✅ Loading states & error handling
- ✅ CORS đã được cấu hình

## Tắt JWT Verification (Optional)

Để test nhanh không cần Authorization header:

```bash
# Deploy với flag --no-verify-jwt
supabase functions deploy --no-verify-jwt

# Hoặc sửa trong config.toml
[functions.create-todo]
verify_jwt = false
```

## Notes

- **Edge Functions**: Chạy trên Deno runtime, serverless
- **SERVICE_ROLE_KEY**: Admin key để bypass RLS trong functions
- **CORS**: Đã thêm headers để gọi từ browser
- **Cold Start**: Lần đầu gọi API có thể mất 2-5s
- **Database**: Tạo trực tiếp trên Supabase SQL Editor

## Tech Stack

- **Backend**: Supabase Edge Functions (Deno/TypeScript)
- **Database**: PostgreSQL (Supabase hosted)
- **Frontend**: Vanilla HTML/CSS/JavaScript
- **API Client**: Supabase JS Client v2
