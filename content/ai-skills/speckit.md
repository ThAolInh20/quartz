# SpecKit

> Sources: docs/ai_skills/use-speckit.md, Unknown
> Raw: [use-speckit](../../raw/ai-skills/2026-05-11-use-speckit.md)

## Tổng quan

SpecKit là một framework AI định hướng theo đặc tả (spec-driven). Nó chuyển đổi các mô tả tính năng đơn giản thành những bản đặc tả hoàn chỉnh, có cấu trúc, kèm theo khả năng quản lý kho lưu trữ tự động. Rất lý tưởng khi bắt đầu một dự án mới yêu cầu các đặc tả chặt chẽ từ đầu để tránh phải làm lại (rework).

## Cài đặt

Clone repository và sao chép các skills cũng như workflows vào dự án của bạn:
```bash
git clone https://github.com/compnew2006/Spec-Kit-Antigravity-Skills
cp -r Spec-Kit-Antigravity-Skills/workflows/* <project-name>/.agents/workflows/
cp -r Spec-Kit-Antigravity-Skills/skills/* <project-name>/.agents/skills/
```

## Quy trình làm việc và các lệnh

Quy trình chuẩn đi từ việc thiết lập nguyên tắc (constitution) đến thực thi (implement):
1. **Thiết lập nguyên tắc (Constitution):** `/speckit.constitution` tạo ra các nguyên tắc quản trị và hướng dẫn phát triển cốt lõi cho dự án.
2. **Đặc tả tính năng (Specify):** `/speckit.specify <command>` chuyển đổi lời nhắc thành bản đặc tả hoàn chỉnh. Lệnh này hỗ trợ tự động đánh số tính năng, tạo nhánh (branch) và cấu trúc thư mục phù hợp.
3. **Lập kế hoạch (Plan):** `/speckit.plan <command>` tạo ra một kế hoạch triển khai toàn diện dựa trên bản đặc tả, bao gồm cả các hướng dẫn xác thực nhanh.
4. **Tạo nhiệm vụ (Tasks):** `/speckit.tasks <command>` phân tích kế hoạch và tạo ra danh sách `tasks.md` cụ thể để có thể thực thi.
5. **Thực thi (Implement):** `/speckit.implement <command>` tiến hành thực thi tất cả các nhiệm vụ và xây dựng tính năng theo đúng kế hoạch.

## Xem thêm
- [So sánh các Framework AI Agent](compare-ai-agent-frameworks.md)
