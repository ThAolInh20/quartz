# Get Shit Done (GSD)

> Sources: docs/ai_skills/use-gsd.md, Unknown
> Raw: [use-gsd](../../raw/ai-skills/2026-05-11-use-gsd.md)

## Tổng quan

Get Shit Done (GSD) là một framework phát triển dựa trên đặc tả (spec-driven) và meta-prompting, được thiết kế để chia nhỏ các công việc phức tạp thành các giai đoạn (phases), tạo ra các lộ trình (roadmap) chi tiết và thực thi chúng một cách có hệ thống.

## Cài đặt

```bash
npx get-shit-done-cc@latest
```

## Cách sử dụng và Quy trình

- **Quét dự án (Map Codebase):** `/gsd-map-codebase` quét dự án hiện tại và tạo cái nhìn tổng quát trong `.planning/codebase`.
- **Dự án mới (New Project):** `/gsd-new-project <command>` khởi tạo một kế hoạch mới, tạo ra các tệp `PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`, và `.planning/research/`. Việc mô tả lệnh càng chi tiết hoặc đính kèm tài liệu sẽ tăng độ chính xác.
- **Thảo luận giai đoạn (Discuss Phase):** `/gsd-discuss-phase <phase-number> <idea>` cho phép thảo luận và làm rõ ý tưởng cho một giai đoạn cụ thể trước hoặc sau khi thực thi.
- **Lập kế hoạch (Plan Phase):** `/gsd-plan-phase <phase-number>` nghiên cứu cách thức triển khai, tạo các kế hoạch nhỏ theo cấu trúc XML và đối chiếu với yêu cầu.
- **Thực thi (Execute Phase):** `/gsd-execute-phase <phase-number>` tiến hành chạy các kế hoạch. Bạn có thể thêm mô tả để cụ thể hóa quá trình thực thi.
- **Thực thi công việc độc lập (Ad-hoc Tasks):** `/gsd-do <idea>` xử lý các công việc nằm ngoài lộ trình, tự động tạo kế hoạch và tiến hành thực thi ngay lập tức.

## Xem thêm
- [So sánh các Framework AI Agent](compare-ai-agent-frameworks.md)
