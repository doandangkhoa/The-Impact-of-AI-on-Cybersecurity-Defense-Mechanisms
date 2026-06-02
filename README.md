<div align="center">

![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Type](https://img.shields.io/badge/Type-Technical_Report-blue?style=flat-square)
![Institution](https://img.shields.io/badge/Institution-HUST-B22222?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Cybersecurity_%7C_AI-00AEEF?style=flat-square)

</div>

# Tác động của Trí tuệ nhân tạo đối với các cơ chế phòng thủ An ninh mạng

## 1. Tóm tắt (Abstract)
Sự gia tăng đột biến của các cuộc tấn công mạng khiến cơ chế phòng thủ truyền thống dựa trên dấu hiệu (signature-based) không còn đủ khả năng đáp ứng. Dự án nghiên cứu này phân tích bước đột phá của Trí tuệ nhân tạo (AI), Học máy (ML) và Học sâu (DL) trong việc xây dựng các hệ thống phòng thủ chủ động. Báo cáo tập trung đánh giá hiệu năng của các mô hình AI trong phát hiện mã độc, phân tích hành vi bất thường, tự động hóa phản hồi sự cố, đồng thời làm rõ các lỗ hổng bảo mật mà chính các mô hình AI này đang gặp phải.

---

## 2. Thông tin Nhóm nghiên cứu
*   **Đơn vị:** Trường Công nghệ Thông tin và Truyền thông - Đại học Bách Khoa Hà Nội (HUST).
*   **Giảng viên Hướng dẫn:** PGS.TS Nguyễn Khanh Văn.
*   **Nhóm tác giả (Mã lớp: 162289):**
    *   Phạm Sơn Nam (20235388)
    *   Đoàn Đăng Khoa (20235353)
    *   Nguyễn Hữu Long (20235368)
*   **Thời gian hoàn thành:** Tháng 01 năm 2026.

---

## 3. Các Mô hình AI Cốt lõi được Nghiên cứu

### A. Phát hiện và Phân loại Mã độc (CNN)
*   **Vấn đề:** Các kỹ thuật làm mờ (obfuscation) và mã độc đa hình dễ dàng qua mặt các hệ thống đối sánh dấu hiệu truyền thống.
*   **Giải pháp:** Chuyển đổi mã nhị phân của tệp tin thành ảnh xám (Grayscale image) kích thước 64x64 và sử dụng Mạng nơ-ron tích chập (CNN) để trích xuất đặc trưng kết cấu.
*   **Kết quả:** Đạt độ chính xác (Accuracy) 96.0% trên bộ dữ liệu Malimg (gồm 9339 mẫu từ 25 họ mã độc), vượt trội so với nhiều mô hình khác.

### B. Phát hiện Bất thường và Xâm nhập nội bộ (Autoencoders - UEBA)
*   **Vấn đề:** Cần một cơ chế nhận diện các cuộc tấn công Zero-day và đe dọa từ nội bộ (Insider threats) mà không cần dựa vào tập luật có sẵn.
*   **Giải pháp:** Sử dụng mô hình ANN-Autoencoder (Học không giám sát) để thiết lập đường cơ sở (baseline) hành vi bình thường, từ đó xác định bất thường dựa trên lỗi tái tạo dữ liệu (Reconstruction Error) vượt ngưỡng.
*   **Kết quả:** Khả năng nhận diện hành vi bất thường của nhân viên đạt độ chính xác lên tới 94.3% trên bộ dữ liệu CERT v4.3.

### C. Tự động hóa Phản hồi Sự cố (Reinforcement Learning - SOAR)
*   **Vấn đề:** Đội ngũ SOC đối mặt với tình trạng "mệt mỏi vì cảnh báo" (alert fatigue) khi xử lý sự cố thủ công bằng các kịch bản tĩnh.
*   **Giải pháp:** Áp dụng Deep Reinforcement Learning (DQN, PPO) để huấn luyện tác nhân (Agent) đưa ra quyết định phòng thủ (như cô lập máy chủ, chặn IP) thông qua quá trình thử-sai trong môi trường mô phỏng (VIRA).
*   **Kết quả:** Tỷ lệ ngăn chặn thành công (Win Rate) đạt 95% đối với các kịch bản leo thang đặc quyền, giảm đáng kể thời gian phục hồi (MTTR).

---

## 4. Thách thức và Giới hạn
Việc áp dụng AI vào an ninh mạng vẫn đối mặt với các rào cản lớn:
*   **Tấn công đối kháng (Adversarial Attacks):** Kẻ tấn công thao túng dữ liệu đầu vào hoặc đầu độc tập huấn luyện (Poisoning) để đánh lừa mô hình, làm sai lệch kết quả phân loại (Hộp trắng/Hộp đen).
*   **Tính minh bạch (Explainability):** Các mô hình Deep Learning thường hoạt động như một "hộp đen", gây khó khăn cho việc truy vết và điều tra, đòi hỏi sự phát triển của Explainable AI (XAI).
*   **Chất lượng Dữ liệu & Chi phí:** Dữ liệu an ninh mạng nhanh chóng bị lỗi thời và tiềm ẩn bias. Quá trình huấn luyện đòi hỏi tài nguyên tính toán và chi phí vận hành khổng lồ.

---

## 5. Tầm nhìn Tương lai
*   **Hệ thống phòng thủ tự trị:** Hướng tới các cơ chế an ninh có khả năng tự phục hồi (autonomous security systems) và phản ứng theo thời gian thực.
*   **Yếu tố con người (Human-in-the-loop):** AI không thể thay thế hoàn toàn con người. AI sẽ đóng vai trò như một "trợ lý tăng cường" (augmented assistant), giúp xử lý dữ liệu lớn, trong khi quyết định cuối cùng và trách nhiệm giám sát vẫn thuộc về các chuyên gia bảo mật.
