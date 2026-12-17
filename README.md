# Zelda Mark — Camera Đóng Dấu Thời Gian Mạng, GPS & Xác Thực SHA-256

Ứng dụng thuộc hệ sinh thái **ZELDA PHONE** (`vn.zeldaphone.mark`).

- **Phiên bản mới nhất:** `1.2.2` (mã build `5`, dung lượng `3,8 MB`)
- **Tải cài đặt trực tiếp:** [Zelda-Mark.apk](Zelda-Mark.apk)

### Điểm mới trong bản 1.2.2
- Sửa dứt điểm lỗi vừa mở ứng dụng không tự bật bảng hỏi quyền Máy ảnh trên một số điện thoại Android (phải ra Cài đặt cấp thủ công)
- Đợi cửa sổ ứng dụng hiển thị hoàn tất trên Main UI Thread mới bật hộp thoại hỏi quyền Camera, kèm tự động thử lại nếu hệ thống hủy sớm lúc chuyển cảnh
- Nếu máy từng bấm "Không hỏi lại", chạm "Cấp quyền Máy ảnh" sẽ dẫn thẳng tới trang Quyền ứng dụng và tự mở ống kính ngay khi quay lại

> Ứng dụng tự kiểm tra `version.json` tại kho này và tải bản cập nhật trực tiếp dưới nền.
