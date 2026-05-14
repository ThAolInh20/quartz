# So sánh các Framework AI Agent

> Sources: docs/ai_skills/compare.md, Unknown
> Raw: [compare](../../raw/ai-skills/2026-05-11-compare.md)

## Tổng quan

Đây là bài so sánh năm framework AI Agent phổ biến hiện nay (BMAD, GSD, OpenSpec, SpecKit, và Superpowers) dựa trên các thành phần cốt lõi (Tác nhân, Quy trình, Kỹ năng), tính năng và trường hợp sử dụng phù hợp.

## Lựa chọn Framework

- **BMAD:** Dành cho doanh nghiệp hoặc đội ngũ có nhiều bên liên quan. Đề cao tính minh bạch, lưu vết và tuân thủ quy trình chặt chẽ.
- **SpecKit:** Lựa chọn hoàn hảo khi bắt đầu một dự án mới. Hỗ trợ tạo các đặc tả (spec) cực kỳ chặt chẽ ngay từ đầu để hạn chế việc phải làm lại (rework).
- **OpenSpec:** Dành cho sự linh hoạt và nhanh chóng khi cần bảo trì, cập nhật tính năng mới trên một nền tảng code cũ.
- **GSD (Get Shit Done):** "Kẻ hủy diệt" sự phức tạp. Tốt nhất khi xử lý các tính năng lớn gồm nhiều thành phần độc lập cần chạy song song. Nhanh và ổn định.
- **Superpowers:** Dành cho sự kỷ luật tối đa. Phù hợp khi chất lượng mã nguồn là ưu tiên số một và bạn muốn áp dụng các chuẩn như TDD (Test-Driven Development).

## Bộ ba yếu tố chung

| Framework | Tác nhân (Agents) | Quy trình làm việc (Workflow) | Kỹ năng (Skills) |
| :--- | :--- | :--- | :--- |
| **BMAD** | Nhân cách chia theo vai trò (Analyst, Architect, Dev) | Chu trình linh hoạt 4 giai đoạn agile | Tích hợp sẵn |
| **GSD** | Tác nhân phụ (Researcher, Planner, Executor) | Tổ chức theo đợt phụ thuộc (Wave/Batches) | Tích hợp sẵn |
| **Superpowers** | Kỹ năng theo ngữ cảnh (gates) | Pipeline tự động (từ brainstorm → review code) | Tích hợp sẵn |
| **OpenSpec** | Nhúng trực tiếp vào lệnh CLI | Các giai đoạn có kiểm soát + checkpoint | Tích hợp sẵn |

## So sánh Câu lệnh

| Tiêu chí | BMAD | GSD | Superpowers | OpenSpec | SpecKit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tạo ngữ cảnh dự án** | `/bmad-generate-project-context` | `/gsd-map-codebase` | - | - | `/speckit.constitution` |
| **Khởi tạo dự án mới** | `/bmad-help` | `/gsd-new-project` | - | - | `/speckit.constitution` |
| **Tạo ý tưởng** | `/bmad-help`, `/bmad-brainstorming` | `/gsd-new-project` | `/brainstorming <idea>` | `/opsx:propose <idea>` | `/speckit.specify` |
| **Lập kế hoạch** | Tự động / `/create-prd` | `/gsd-plan-phase <number>` | Tự động | Tự động | `/speckit.plan` → `/speckit.tasks` |
| **Bàn luận** | `/bmad-party-mode` | `/gsd-discuss-phase <number>` | - | `/opsx:explore <idea>` | - |
| **Thực thi** | `/bmad-quick-dev` | `/gsd-execute-phase` | Tự động | `/opsx:apply` | `/speckit.implement` |
| **Lệnh bắt đầu nhanh** | `/bmad-help`, `/bmad-quick-dev` | `/gsd-do` | `/brainstorming <idea>` | - | - |

## Xem thêm
- [Phương pháp BMAD](bmad-method.md)
- [Get Shit Done](get-shit-done.md)
- [OpenSpec](openspec.md)
- [SpecKit](speckit.md)
- [Superpowers](superpowers.md)
- [Karpathy LLM Wiki](karpathy-llm-wiki.md)
