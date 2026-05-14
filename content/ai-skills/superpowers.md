# Superpowers

> Sources: docs/ai_skills/use-superpowers.md, Unknown
> Raw: [use-superpowers](../../raw/ai-skills/2026-05-11-use-superpowers.md)

## Tổng quan

Superpowers là một framework AI tập trung vào kỷ luật và chất lượng mã nguồn (ví dụ: TDD - Test-Driven Development). Nó sử dụng một quy trình với các lệnh đơn giản bao gồm: lên ý tưởng (brainstorming), lập kế hoạch và thực thi.

## Cài đặt

Bạn cần thực hiện cài đặt thủ công bằng cách clone repository và chép các file vào dự án:
```bash
git clone https://github.com/obra/superpowers.git
cp -r superpowers/skills/* <project-name>/.agents/skills/
cp -r superpowers/commands/* <project-name>/.agents/workflows/
cp -r superpowers/hooks/* <project-name>/.agents/
```

## Cách sử dụng

1. **Lên ý tưởng (Storming):** Bắt đầu với `/brainstorming <idea>` để xây dựng một ý tưởng chi tiết và rõ ràng.
2. **Review:** Đọc và duyệt lại các thông số do AI tạo ra trong thư mục `superpowers/specs`.
3. **Lên kế hoạch và Thực thi:** Sau khi hoàn tất phần spec, bạn báo cho AI bắt đầu thực thi. Lúc này hệ thống sẽ tạo các kế hoạch trong thư mục `superpowers/plans` và tiến hành code dựa trên chúng.

## Xem thêm
- [So sánh các Framework AI Agent](compare-ai-agent-frameworks.md)
