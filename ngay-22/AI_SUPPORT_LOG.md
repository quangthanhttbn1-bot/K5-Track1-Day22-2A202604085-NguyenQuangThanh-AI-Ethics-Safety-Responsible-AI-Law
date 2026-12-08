# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Snapshot ngành Y tế (mục 2) | Claude (Claude Code) soạn nháp 4 dòng đánh giá dựa trên hướng dẫn Bước 2 | Chọn ngành, đọc lại từng dòng | Đối chiếu với gợi ý slide (trang 29, 34, 35, 36, 48); chạy `kiem_nop_bai.py` |
| Case 1 · NEDA Tessa | Claude gợi ý case, mở và đọc nguồn gốc (2 bài NPR, Vice, AI Incident Database #545), soạn nháp Brief Case và Harm Map | Đọc lại nguồn, kiểm từng con số | Mỗi con số ở mục 5 đối chiếu với câu trong bài NPR/Vice; bỏ các con số chỉ thấy trong bản tóm tắt của AIID mà chưa mở được bài gốc (Guardian, CNN, Wired, bài nghiên cứu trên Wiley không truy cập được); trường 8–10 ghi "Chưa đủ dữ liệu" vì nguồn không có số |
| Case 2 · Epic Sepsis Model | Claude gợi ý case, lấy tóm tắt nghiên cứu JAMA Internal Medicine qua Europe PMC (trang JAMA và PubMed chặn truy cập tự động), đọc bài STAT News, soạn nháp Brief Case và Harm Map | Đọc lại tóm tắt nghiên cứu và bài STAT, kiểm từng con số | Mỗi con số ở mục 5 khớp với câu trong tóm tắt [1] hoặc bài STAT [2]; không dùng phản hồi của Epic vì phần đó nằm sau paywall; Severity ghi "Chưa đủ dữ liệu" vì nghiên cứu không đo tử vong; con số "240 ca/tháng" ghi rõ là tự tính |
