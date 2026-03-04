# GPU Service – Hướng dẫn chạy

Service chạy trên Google Colab (GPU), expose ra ngoài qua ngrok để backend của SEP_PROJECT có thể gọi vào.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14J3DYPa2w47aHBVA36SIGZ8vXI8mpegt)

---

## Yêu cầu

- Tài khoản Google (để dùng Colab)
- Tài khoản [ngrok](https://ngrok.com/) (miễn phí)
- Tài khoản [HuggingFace](https://huggingface.co/) *(chỉ cần nếu muốn push model sau finetuning)*

---

## Bước 1 – Lấy Ngrok Authtoken

1. Đăng nhập vào [ngrok.com](https://ngrok.com/)
2. Vào mục **Your Authtoken** và copy token

---

## Bước 2 – Mở notebook trên Colab

Nhấn badge **Open in Colab** ở trên, hoặc mở link:  
`https://colab.research.google.com/drive/14J3DYPa2w47aHBVA36SIGZ8vXI8mpegt`

> ⚠️ **Đổi Runtime sang GPU trước khi chạy:**  
> `Runtime > Change runtime type > T4 GPU`

---

## Bước 3 – Điền Ngrok Token

Có 2 cách:

**Cách A – Điền trực tiếp vào code (nhanh):**  
Kéo xuống cell thứ 3, tìm dòng sau và thay token của bạn vào:
```python
NGROK_AUTH_TOKEN = 'your_token_here'
```

**Cách B – Dùng Colab Secrets (khuyến nghị):**  
Nhấn biểu tượng 🔑 ở sidebar trái → **Thêm giá trị bí mật mới**:
- Tên: `NGROK_AUTH_TOKEN`
- Giá trị: token vừa copy

---

## Bước 4 – Chạy notebook

Chạy lần lượt các cell từ trên xuống.  
Ở **cell cuối cùng**, copy `NGROK PUBLIC URL` hiện ra trong phần output.

---

## Bước 5 – Kết nối với Backend

Mở file `.env` trong folder `backend` của **SEP_PROJECT**, paste URL vừa copy vào:
```
GPU_SERVICE_URL=https://xxxx-xx-xx-xx-xx.ngrok-free.app
```
> Không để dấu nháy. URL thay đổi mỗi lần khởi động lại Colab.

Sau đó chạy backend và frontend như bình thường.

---

## (Tùy chọn) Push model lên HuggingFace sau finetuning

### Tạo model repo trên HuggingFace
1. Đăng nhập → nhấn Avatar → **New Model**
2. Đặt tên theo quy tắc: `{base_model}-{người_thực_hiện}-{version}` (chữ thường)  
   Ví dụ: `gpt-oss-20b-duandd-v1`
3. Nhấn **Create model**

### Tạo Access Token
1. Vào **Settings → Access Tokens → Create new token**
2. Chọn quyền **Write**, nhấn tạo rồi **Copy**

### Thêm HF_TOKEN vào Colab Secrets
Nhấn biểu tượng 🔑 ở Colab → **Thêm giá trị bí mật mới**:
- Tên: `HF_TOKEN`
- Giá trị: token HuggingFace vừa copy

Sau khi finetuning xong, model sẽ tự động được push lên repo HuggingFace tương ứng.
