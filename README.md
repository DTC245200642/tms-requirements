# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu
| Tầng | Cách ánh xạ trên GitHub | Ghi chú / Ví dụ |
| --- | --- | --- |
| **NEED** | Milestone | Ví dụ: `NEED-01: Tự động hóa đăng ký môn` |
| **FEAT** | Label `feature` + Epic issue | Chứa task list liên kết các UC con |
| **UC** | Label `use-case` | Issue mô tả ca sử dụng / User Story |
| **SUPL** | Label `non-functional` + label `FURPS-*` | Yêu cầu phi chức năng (hiệu năng, bảo mật...) |

### Trạng thái yêu cầu (Kanban Board)
| Cột Projects | Ý nghĩa |
| --- | --- |
| Backlog | Chưa được ưu tiên cho sprint/phase hiện tại |
| In Analysis | BA đang phân tích, làm rõ, viết acceptance criteria |
| Specified | Đã có acceptance criteria, sẵn sàng cho dev |
| In Development | Developer đang code (có branch/PR liên kết) |
| In Review | QA đang test; PR đang được review |
| Done | Đã hoàn thành, đã merge, đã verify |

### Traceability
- Mỗi **UC issue** chứa task list liên kết đến **FEAT** và **NEED** tương ứng (và ngược lại, Epic `FEAT` liệt kê các `UC` con).
- Mỗi **Pull Request (PR)** phải mention ít nhất 1 issue (ví dụ: `Closes #12` hoặc `Refs #12`).

### Liên kết nhanh
- [Kanban Board](https://github.com/<OWNER>/tms-requirements/projects/1)
- [Issue Templates](https://github.com/<OWNER>/tms-requirements/issues/new/choose)
- [Traceability Matrix (Wiki)](https://github.com/<OWNER>/tms-requirements/wiki/Traceability)
