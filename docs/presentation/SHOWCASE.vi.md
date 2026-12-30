<p align="center"><img src="images/banner-vi.png" alt="Middleware vCWAF cho Traefik"></p>

# Showcase: Middleware vCWAF cho Traefik

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Middleware Traefik chặn yêu cầu bị HiTechCloud vCWAF kết luận là tấn công.

Tải về: [PowerPoint](traefik-hitechcloud-vcwaf-vi.pptx) · [PDF](traefik-hitechcloud-vcwaf-vi.pdf)

## Bảo vệ chỉ là thêm một middleware

| Trước đây | Với dự án này |
| --- | --- |
| WAF cần proxy riêng đặt cạnh Traefik | Là một middleware trong Traefik bạn đang chạy |
| Mọi website bị xử lý như nhau | Chỉ gắn vào router nào cần |
| Thêm plugin là phải dựng lại Traefik | Traefik tự tải plugin lúc khởi động |

## Middleware hoạt động thế nào

<img src="images/features-vi.png" alt="Kiểm từng yêu cầu; Trả lời chặn dạng JSON; Nhóm kết nối; Website vẫn chạy">

## Từ router đến dịch vụ

<img src="images/flow-vi.png" alt="Router → Plugin → Kết luận → Dịch vụ">

## Trong repo này

| Thành phần | Nhiệm vụ |
| --- | --- |
| hitechcloud-vcwaf.go | Middleware: thiết lập, gọi phát hiện, trả lời chặn |
| .traefik.yml | Bản khai plugin để Traefik đọc |
| vendor/ | t1k-go chép kèm, hệ thống plugin của Traefik yêu cầu |

## Cách bật

1. Cho bộ phát hiện nghe ở cổng TCP 8000
2. Khai báo plugin trong cấu hình tĩnh rồi khởi động lại Traefik
3. Tạo middleware với địa chỉ bộ phát hiện
4. Gắn vào một router và thử

```bash
# static configuration
experimental: {plugins: {hitechcloud-vcwaf: {version: v1.0.0,
  moduleName: github.com/hitechcloudvn/traefik-hitechcloud-vcwaf
}}}

# dynamic configuration
http:
  middlewares:
    waf:
      plugin:
        hitechcloud-vcwaf:
          addr: detector:8000
```

## Cần tính trước

- **Lỗi thì cho qua.** Không tới được bộ phát hiện thì yêu cầu không được kiểm nhưng vẫn đi tiếp
- **Phải khởi động lại.** Traefik chỉ nạp plugin lúc khởi động
- **Che cổng 8000.** Cổng bộ phát hiện không có đăng nhập, chỉ để trong mạng nội bộ

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](traefik-hitechcloud-vcwaf-vi.pdf)
