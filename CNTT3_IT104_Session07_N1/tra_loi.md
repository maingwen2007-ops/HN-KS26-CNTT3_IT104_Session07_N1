| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351.35 px |
| Bề rộng khung đặt lịch tính đến viền | 1011.2 px | 351.35 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1011.2 px | 370.5 px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px/30 px | 30 px/37.5 px |

- Khung đặt lịch rộng 100% mà vẫn tràn vì trình duyệt mặc định `width: 100%` cho phần nội dung ở giữa, còn phần đệm với đường viền bị cộng thêm ra ngoài nên tổng chiều rộng của khung lớn hơn 100% của `main` và bị tràn

- Vì chỉ có chữ cần phóng to theo rem để dễ đọc, còn đệm và viền giữ px để không bị phình theo cỡ chữ làm chật chỗ hoặc gây tràn màn hình