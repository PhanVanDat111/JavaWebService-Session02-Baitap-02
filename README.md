# BT2 - Gui du lieu khach hang: POST hay PUT

## Phan 1 - Phan tich logic

`POST` dung de tao tai nguyen moi. Moi lan gui `POST` co the tao ra mot ban ghi moi, nen ve ban chat `POST` khong idempotent.

`PUT` dung de cap nhat hoac thay the mot tai nguyen cu the tai URL da biet, vi du `/api/customers/1`. Neu gui lap lai cung mot request `PUT` voi cung body, trang thai cuoi cung cua tai nguyen van giong nhau, nen `PUT` co tinh idempotent.

Code ban dau dung mot endpoint `POST` cho ca tao moi va cap nhat. Khi request co `id` nhung khong tim thay customer, code lai them customer vao danh sach va tra `201 Created`. Cach nay lam thao tac "cap nhat" co the bien thanh "tao moi", gay trung lap du lieu khi nguoi dung bam nhanh, gui lai request, hoac client gui sai `id`.

## Phan 2 - Thuc thi

Da tach API:

- `POST /api/customers`: tao moi customer, tra `201 Created`
- `PUT /api/customers/{id}`: chi cap nhat customer ton tai, tra `200 OK`
- Neu `PUT` khong tim thay `id`, tra `404 Not Found`
- `GET /api/customers/{id}`: lay customer theo id

Vi du kiem thu:

```bash
curl -X POST http://localhost:8080/api/customers ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"Nguyen Van A\",\"email\":\"a@example.com\"}"
```

```bash
curl -X PUT http://localhost:8080/api/customers/1 ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"Nguyen Van A Updated\",\"email\":\"a.updated@example.com\"}"
```
