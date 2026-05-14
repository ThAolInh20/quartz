# OpenSpec

> Sources: docs/ai_skills/use-openspec.md, Unknown
> Raw: [use-openspec](../../raw/ai-skills/2026-05-11-use-openspec.md)

## Tổng quan

OpenSpec là một framework AI Agent tập trung vào một quy trình linh hoạt và đơn giản gồm: khám phá, đề xuất, áp dụng và lưu trữ thay đổi. Nó rất hiệu quả cho việc cập nhật nhanh các cơ sở mã (codebase) cũ hàng ngày.

## Cài đặt

```bash
npm install -g @fission-ai/openspec@latest
openspec init
```
Trong quá trình khởi tạo, nếu chọn công cụ như Antigravity, hệ thống sẽ thêm các skills (`openspec-apply-change`, `openspec-archive-change`, `openspec-explore`, `openspec-propose`) và workflows tương ứng vào dự án.

## Các lệnh trong quy trình làm việc

- **Khám phá (Explore):** `/opsx:explore <idea>` được sử dụng để thảo luận mà không can thiệp vào mã nguồn. Bước này giúp làm rõ vấn đề trước khi tiến hành đề xuất thay đổi.
- **Đề xuất (Propose):** `/opsx:propose <idea>` tạo ra các tệp cần thiết như `proposal.md`, `design.md`, `specs/<name>/spec.md` và `tasks.md`. Nên dùng lệnh explore trước khi đề xuất.
- **Thực thi (Apply):** `/opsx:apply` bắt đầu thực thi các nhiệm vụ được liệt kê trong `tasks.md` một cách tuần tự.
- **Lưu trữ (Archive):** `/opsx:archive` đánh dấu tính năng đã hoàn thành và lưu trữ nó, giúp duy trì lịch sử thay đổi của hệ thống.

## Xem thêm
- [So sánh các Framework AI Agent](compare-ai-agent-frameworks.md)
