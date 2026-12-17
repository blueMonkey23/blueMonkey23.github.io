# Nguồn nội dung portfolio

Nội dung trang được đối chiếu từ mã nguồn và lịch sử commit công khai, không lấy các tuyên bố trong README hồ sơ `blueMonkey23/blueMonkey23` làm nguồn.

Rà soát lại ngày 17/12/2026. Các kho mã fork và repository chỉ chứa mẫu/bài tập không được tính là dự án tiêu biểu.

- OpenCity / DX-OS (dự án nhóm):
  - Core: https://github.com/HouHackathon-CHP/dxos-core ; các commit của `blueMonkey23` về runtime BPMN (`15369bf4`), audit/Parquet (`f9319231`) và quản trị người dùng theo tenant (`b2e6fd3c`). Các tệp liên quan: `workflow/app/bpmn.py`, `data/app/analytics.py`, `data/app/identity_admin/`.
  - Backend: https://github.com/HouHackathon-CHP/opencity-backend ; commit `72b8b4ad` tích hợp quy trình báo cáo và mô phỏng giao thông, các tệp `app/api/routes/traffic_simulation.py`, `app/repositories/traffic_simulation.py`.
  - Frontend: https://github.com/HouHackathon-CHP/opencity-frontend ; commit `0016e0aa` thêm giao diện gói quy trình và mô phỏng giao thông, commit `96b31362` thêm quản trị người dùng theo tenant. Các tệp `src/pages/PackagesPage.tsx`, `src/pages/TrafficSimulationPage.tsx`, `src/components/tenant-admin/TenantUsersPanel.tsx`.
  - AI service: https://github.com/HouHackathon-CHP/opencity-ai ; commit `26a0eced` bổ sung API công bố khả năng phân loại tư vấn (`app/api/routes/capabilities.py`). Portfolio không nhận là đã huấn luyện mô hình AI.

- GreenMap Backend: https://github.com/HouHackathon-CQP/GreenMap-Backend ; lịch sử commit của blueMonkey23: https://github.com/HouHackathon-CQP/GreenMap-Backend/commits?author=blueMonkey23 . Trang ghi rõ đây là dự án nhóm.
- Circle K Microservices Demo: https://github.com/blueMonkey23/QuanLyBanHangCircleK ; `gateway/`, `services/`, `ui/src/App.jsx`, `db/v2/`.
- CultureLinkVN: https://github.com/blueMonkey23/CultureLinkVN ; `index.html`, `app.js`, `scripts/`, `data/`.
- Task & Progress API: https://github.com/blueMonkey23/BaoCaoLaravel ; `routes/api.php`, `app/Http/Controllers/Api/`.
- Quản lý nhân khẩu: https://github.com/blueMonkey23/QuanLyNhanKhau1 ; các Windows Forms trong thư mục dự án.
- AI Photo Restoration: https://github.com/blueMonkey23/Aiphotorestorationapp ; `src/app/App.tsx` thể hiện UI, không có pipeline xử lý ảnh trong repository. Trang chỉ gọi là nguyên mẫu giao diện.

Các hình trong thẻ dự án là minh họa bằng HTML/CSS, không phải ảnh chụp ứng dụng.
