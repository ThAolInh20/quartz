# Phương pháp BMAD (BMAD Method)

> Sources: docs/ai_skills/use-BMad.md, Unknown
> Raw: [use-bmad](../../raw/ai-skills/2026-05-11-use-bmad.md)

## Tổng quan

BMAD là một framework AI Agent được chia thành nhiều giai đoạn (Analysis, Planning, Solution, Implement) tương ứng với vòng đời phát triển phần mềm, sử dụng các kỹ năng chuyên biệt cho các vai trò như Quản lý dự án (PM), Lập trình viên (Dev), và Thiết kế (Design).

## Cài đặt và Cấu hình

Cài đặt thông qua npx:
```bash
npx bmad-method install
# Hoặc
npx lyoko add bmad-code-org/BMAD-METHOD
```
Bạn có thể điều chỉnh cấu hình tại `.bmad/config.yaml` (bao gồm ngôn ngữ, tên người dùng, v.v.).

## Quy trình làm việc cốt lõi

BMAD được tổ chức thành 4 giai đoạn chính:
1. **Phân tích (Analysis):** Khám phá phạm vi vấn đề và xác thực các ý tưởng (ví dụ: `bmad-brainstorming`, `bmad-product-brief`).
2. **Lập kế hoạch (Planning):** Xác định mục tiêu cần xây dựng và đối tượng hướng đến (ví dụ: `bmad-create-prd`, `bmad-create-ux-design`).
3. **Giải pháp (Solution):** Quyết định cách xây dựng và chia nhỏ công việc (ví dụ: `bmad-create-architecture`, `bmad-create-epics-and-stories`).
4. **Thực thi (Implement):** Tiến hành phát triển phần mềm (ví dụ: `bmad-sprint-planning`, `bmad-dev-story`, `bmad-code-review`).

## Các lệnh chính

- `/bmad-generate-project-context`: Tự động tạo file `project-context.md` để thiết lập các quy tắc và cách làm việc cho các AI Agent.
- `/bmad-quick-dev <idea>`: Thực thi trực tiếp một công việc nhỏ, bỏ qua quy trình Agile đầy đủ.
- `/bmad-help <idea>`: Đóng vai trò hướng dẫn viên thông minh khi bạn không biết nên sử dụng kỹ năng nào.

## Xem thêm
- [So sánh các Framework AI Agent](compare-ai-agent-frameworks.md)
