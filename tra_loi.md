
| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
| ---------------------------- | ----- |
| Bề rộng tính đến viền | 320px |
| Bề rộng vùng nội dung | 273.6px |
| Lề trái, lề phải | 27.2px mỗi bên |
| Chiều cao tính đến viền | 175.6px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn | 400px  |

Câu 1. Nếu bỏ quy tắc box-sizing, thẻ rộng 367px vì mặc định content-box chỉ tính chiều rộng vùng nội dung, phần đệm và viền được cộng thêm vào chiều rộng của thẻ.
320 + 20 + 20 + 6 + 1 = 367px.

Câu 2. Vì đơn vị rem phụ thuộc vào cỡ chữ của phần tử gốc html. Khi chuyển sang Cỡ chữ Lớn, 1rem bằng 20px nên chiều rộng của thẻ là 20 × 20 = 400px, lớn hơn khung nhìn 390px nên thẻ bị tràn ngang.