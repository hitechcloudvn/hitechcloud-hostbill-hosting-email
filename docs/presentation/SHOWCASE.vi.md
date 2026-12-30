<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Hosting & Email cho HostBill"></p>

# Showcase: HiTechCloud Hosting & Email cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Bán và quản lý Hosting & Email của HiTechCloud ngay trong HostBill.

Tải về: [PowerPoint](hitechcloud-hostbill-hosting-email-vi.pptx) · [PDF](hitechcloud-hostbill-hosting-email-vi.pdf)

## Web hosting và hộp thư trên cùng một hoá đơn

| Trước đây | Với dự án này |
| --- | --- |
| Gói hosting và hộp thư phải mở bằng tay ở cổng thứ hai | Create tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại Create chỉ trả hoá đơn còn mở |
| Khách không xem được gói dịch vụ đứng sau hoá đơn | Cấu hình lọc thư và chi tiết gói nằm ở trang dịch vụ |

## Module HostBill làm được gì

<img src="images/features-vi.png" alt="Đặt đơn tự động; Lọc thư; Chi tiết gói; Gia hạn; Tạm ngưng rõ ràng; Thao tác được bảo vệ">

## Từ hoá đơn đã trả đến hosting và email

<img src="images/flow-vi.png" alt="Kích hoạt tài khoản → Gửi đơn → Trả bằng số dư → Gói đã chạy">

## Các tệp và plugin cần có

| Thành phần | Nhiệm vụ |
| --- | --- |
| class.hitechcloud_hostingemail.php | Module Hosting: các hàm vòng đời và option sản phẩm |
| lib/HostingEmailGroup.php | Thao tác và từ khoá nhận sản phẩm của nhóm này |
| user/ + templates/clientarea/ | Controller và giao diện của widget HiTechCloud ở trang dịch vụ |
| hitechcloud-hostbill-core | Plugin bắt buộc: thông tin đăng nhập, HTTP client, nhập sản phẩm, đồng bộ cron, nhật ký API |

## Cài lên HostBill

1. Cài và cấu hình hitechcloud-hostbill-core
2. Giải nén vào thư mục gốc HostBill, kích hoạt hitechcloud_hostingemail
3. Thêm App connection rồi bấm Test connection
4. Nhập sản phẩm của nhóm này từ plugin lõi

```bash
unzip hitechcloud-hostbill-hosting-email-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_hostingemail
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Cần kiểm tra trước khi bán

- **Bắt buộc có plugin lõi.** Cài hitechcloud-hostbill-core trước: HostBill chạy PHP 8.1 đến 8.4
- **Terminate là yêu cầu huỷ.** Yêu cầu huỷ được gửi đi, cuối kỳ hoặc ngay, và được báo là đã gửi yêu cầu
- **Chưa có đặt lại hosting.** Thao tác đặt lại tài khoản hosting dành cho quản trị chưa có trong HostBill ở bản v0.1.0
- **API không có tạm ngưng.** Dịch vụ HiTechCloud vẫn chạy và vẫn tính tiền cho bạn, kể cả khi HostBill báo đã tạm ngưng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-hostbill-hosting-email-vi.pdf)
