# JumpServer PAM | Quản lý truy cập đặc quyền

[English](README.md) | **Tiếng Việt**

Mô hình thực nghiệm đưa mọi phiên quản trị máy chủ về một cổng kiểm soát duy nhất. Người dùng đăng nhập **JumpServer CE 5.2.1** bằng MFA, chỉ vào được máy mình được cấp quyền, không nhìn thấy mật khẩu máy chủ, và mọi thao tác đều được ghi lại, chuyển về **Wazuh** để cảnh báo.

![Sơ đồ mạng](architecture/topology.png)

## Kết quả chính

- **Một đường vào duy nhất:** SSH/RDP thẳng tới tài sản từ máy quản trị và từ Kali đều bị chặn, còn phiên qua JumpServer vẫn hoạt động ([chi tiết](anti-bypass/README.md)).
- **Xác thực mạnh:** MFA bật cho cả năm người dùng, nhập sai OTP bị từ chối và có nhật ký ([chi tiết](deployment/README.md)); `ops.linux` chỉ đăng nhập được từ một địa chỉ tin cậy ([chi tiết](login-acl/README.md)).
- **Đặc quyền tối thiểu:** tách tài khoản vận hành và quản trị; quyền quản trị chỉ có trong khung thời gian được cấp, hết hạn thì phiên bị đóng ([chi tiết](authorization/README.md)).
- **Kiểm soát phiên:** chặn lệnh cấm, theo dõi trực tiếp, phát lại phiên SSH và RDP ([chi tiết](session-controls/README.md)); SFTP chỉ cho tải tệp lên ([chi tiết](file-transfer/README.md)).
- **Phát hiện vi phạm:** tự viết decoder và rule Wazuh cho đăng nhập sai, dò mật khẩu, lệnh bị chặn, thay đổi phân quyền ([chi tiết](siem-integration/README.md)).
- **Sao lưu:** sao lưu cơ sở dữ liệu, kiểm tra tệp và ghi mã SHA-256, kèm quy trình khôi phục ([chi tiết](backup-recovery/README.md)).

## Xem nhanh

1. [Trang tiếng Anh](README.md#two-minute-tour): năm ảnh cho thấy hệ thống trước và sau khi triển khai.
2. [Bảng kiểm chứng](validation/README.md): kết quả của từng chức năng, kèm liên kết tới bằng chứng.
3. [Tệp cấu hình](config/README.md): tường lửa, rsyslog, decoder và rule Wazuh.

## Phạm vi

Đây là môi trường lab với hai tài sản và một máy chủ PAM. Diễn tập khôi phục, dự phòng nhiều máy, tích hợp LDAP/AD, luồng phê duyệt và tự động đổi mật khẩu chưa triển khai, xem [lộ trình](validation/roadmap.md). Tài liệu chi tiết trong từng phần viết bằng tiếng Anh.
