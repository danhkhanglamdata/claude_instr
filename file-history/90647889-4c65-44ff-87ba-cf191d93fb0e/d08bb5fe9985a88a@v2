---
name: Session Summary
description: Tổng hợp sau mỗi buổi làm việc — append, không xóa
type: discussion
originSessionId: 90647889-4c65-44ff-87ba-cf191d93fb0e
---
## 2026-04-21 — Buổi 1: Setup + Code Review

### Diễn ra
- Khởi tạo git repo, chạy dev server tại localhost:3000
- Chạy 2 agent deep review: Structure & Architecture + Design & Tokens
- Review kết quả: Architecture 4.5/10, Design 4/10

### Phát hiện chính

**Architecture:**
- C1: auth.api.ts dùng setTimeout fake, không HTTP real
- C2: EventNew.tsx dùng setTimeout fake cho create
- C3: EventPublic.tsx import mock trực tiếp, không qua React Query
- C6: Zustand lưu server data (mockEvents) → violates architecture
- C10: Không FeatureSlot nào được implement
- Files >200 LOC: EventDetail (1282), EventNew (669), EventPublic (583), Landing (543)

**Design:**
- C1: index.css @theme overrides tailwind.config.js với giá trị khác
- C2: Button dùng rounded-button (12px), không phải 999px pill
- C3: Input height 48px, spec yêu cầu 50px
- C4: Dùng Loader2 spinners thay vì Skeleton
- Stone colors (stone-*) dùng thay vì gray-*

### Giải thích Mock Data
- Mock data **đúng** khi dùng MSW interceptor
- Component **phải** gọi React Query hook → hook gọi service → MSW intercept
- **Sai** khi: Component import mock trực tiếp, bỏ qua hook, không qua service

### Action tiếp theo (chờ user xác nhận)
- Hỏi user muốn fix architecture trước hay design trước

---

### Checklist cho buổi sau
- [ ] Đọc memory này trước khi bắt đầu
- [ ] Append summary Buổi 2 vào đây