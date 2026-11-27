# LKP 4A - REST API Express (CRUD In-Memory)

## Cara Menjalankan

    npm install
    npm run dev

Server berjalan di http://localhost:3000

## Endpoint

| Method | Endpoint | Deskripsi | Status |
|---|---|---|---|
| GET | /api/items | Ambil semua item | 200 |
| GET | /api/items/:id | Ambil item by id | 200 / 404 |
| POST | /api/items | Tambah item | 201 / 400 |
| PUT | /api/items/:id | Update item | 200 / 404 |
| DELETE | /api/items/:id | Hapus item | 200 / 404 |

## Contoh Request Body

- POST: `{ "nama": "Keyboard", "harga": 300000 }`
- PUT: `{ "harga": 7500000 }`

## Screenshot Pengujian

### GET semua
![GET all](screenshots/get-all.png)

### GET by id
![GET by id](screenshots/get-by-id.png)

### POST
![POST](screenshots/post.png)

### PUT
![PUT](screenshots/put.png)

### DELETE
![DELETE](screenshots/delete.png)

### Error 404
![Error 404](screenshots/error-404.png)

### Error 400
![Error 400](screenshots/error-400.png)