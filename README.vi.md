# TRẦM ĐĂNG TÀI

[🇬🇧 Read in English](README.md) | **🇻🇳 Tiếng Việt**

**Analytics Engineer / Data Operations** trong ngành bán lẻ và FMCG. Mình xây hệ thống dữ liệu để báo cáo đứng lên được, chứ không chỉ làm báo cáo.

👤 **Hồ sơ và liên lạc: [tramdangtai.damhoanhien.workers.dev](https://tramdangtai.damhoanhien.workers.dev)** (kinh nghiệm, kỹ năng, chứng chỉ)

📊 **Portfolio đầy đủ: [tramdangtai.github.io/data-analyst-portfolio](https://tramdangtai.github.io/data-analyst-portfolio/)** (19 dự án, có mô tả chi tiết)

Phần lớn việc mình làm bắt đầu giống nhau: một team đang làm thủ công, làm bằng trí nhớ, hoặc phải đi hỏi đúng một người tình cờ biết. Mình đi tìm xem dữ liệu thật sự chạy đường nào, đưa nó về chỗ dùng lại được, rồi làm cho nó chạy theo lịch thay vì chạy theo yêu cầu.

Mình nhìn theo luồng dữ liệu, không nhìn theo quy trình được vẽ ra.

---

## Dự án tiêu biểu

Mỗi con số dưới đây đến từ một hệ thống mình tự xây và tự vận hành. Chỗ nào chưa đo được thì ghi rõ là chưa đo được.

| Dự án | Vấn đề đã giải | Kết quả đo được |
| --- | --- | --- |
| [lightweight-data-platform-sharepoint](https://github.com/tramdangtai/lightweight-data-platform-sharepoint) | Chuỗi 6 store không có data warehouse. Dữ liệu của team nằm trên OneDrive cá nhân, phụ thuộc local path nên không chia sẻ được. | Nền dữ liệu bốn tầng (raw, curated, aggregated, reference) trên SharePoint. Refresh báo cáo từ **hơn 45 phút xuống dưới 5 phút**. Không ai yêu cầu, tự làm. |
| [local-replenishment-system](https://github.com/tramdangtai/local-replenishment-system) | Merchandise chỉ biết store hết hàng khi store gọi báo. PO thường không đủ MOQ theo SKU và MOA theo vendor. | Hệ thống replenishment nhịp ngày cho **6 store và hơn 40 vendor**. Chạy liên tục **14 tháng**, qua **3 đời Buyer**, refresh từ hơn 30 phút xuống dưới 5 phút. |
| [stock-value-automation](https://github.com/tramdangtai/stock-value-automation) | Công ty chưa có báo cáo giá trị tồn kho nào. Giá cost, tồn kho, loại hàng, ngành hàng, vendor nằm rải rác ở nhiều file. | Xây báo cáo Stock Value **đầu tiên** của công ty. Sau khi tối ưu: **40 MB xuống dưới 16 MB**, thời gian load **hơn 15 phút xuống dưới 2 phút**. 15 tháng sau vẫn nằm trong nhóm báo cáo phải refresh trước 9h15 mỗi sáng. |
| [barcode-inventory-audit-app](https://github.com/tramdangtai/barcode-inventory-audit-app) | Barcode trên Business Central không khớp hàng thật trên kệ, và hơn 2 năm chưa kiểm kê. | App quét barcode dạng no-code. Kiểm kê thật **44.573 SKU tại 5 store**, sửa lại khoảng **200 mã barcode**. BOD duyệt triển khai toàn công ty chỉ từ một bản demo. |
| [sales-report-optimization](https://github.com/tramdangtai/sales-report-optimization) | Báo cáo bán hàng làm bằng copy-paste cộng hàm Excel cơ bản trên hàng trăm nghìn dòng. | Dựng lại thành pipeline Power Query có Parameter. Dung lượng file **hơn 150 MB xuống dưới 26 MB (giảm 83%)**. 20 tháng sau vẫn đang chạy. |
| [import-data-repository](https://github.com/tramdangtai/import-data-repository) | Dữ liệu khai báo hải quan (HS code, thuế, chất liệu, CBM, MSDS) không được lưu ở đâu cả. Mỗi lô hàng, kể cả SKU đã từng nhập, đều phải đi tìm lại từ đầu. | Kho dữ liệu nhập khẩu tập trung đầu tiên. Thời gian cung cấp thông tin cho một SKU đã từng nhập: từ **vài giờ xuống vài phút**. |
| [internal-web-data-automation](https://github.com/tramdangtai/internal-web-data-automation) | Khoảng 1.000 SKU phải mở tay từng cái trên một hệ thống web của bên thứ ba, hay sập. | Script Python và Selenium, chạy theo batch và ghi kết quả sau từng SKU. Làm tay tương đương **50 đến 83 giờ**. |
| [3pl-inventory-optimization](https://github.com/tramdangtai/3pl-inventory-optimization) | Không có chỗ nào cho biết đang tồn gì ở kho 3PL, và store nào đang cần. | Báo cáo nhịp tuần trên **14.441 SKU nhập khẩu** cho 6 store, kèm trạng thái tồn và 4 hành động cụ thể cho từng SKU. Phần chi phí tiết kiệm chưa đo được. |

Thêm: [local-data-repository](https://github.com/tramdangtai/local-data-repository) (đưa Vendor Status và Vendor Commission ra khỏi trí nhớ của một người), [collaborative-import-workflow](https://github.com/tramdangtai/collaborative-import-workflow) (hiệu suất xử lý dữ liệu nhập khẩu tăng khoảng 3 lần), [international-purchasing-report](https://github.com/tramdangtai/international-purchasing-report), [data-entry-automation](https://github.com/tramdangtai/data-entry-automation) (điền template tạo SKU, hơn 20 phút xuống dưới 2 phút, phục vụ hơn 2.900 SKU mới), [onedrive-to-sharepoint-migration](https://github.com/tramdangtai/onedrive-to-sharepoint-migration).

---

## Case study và kỹ thuật

| Repo | Trong đó có gì |
| --- | --- |
| [data-analyst-portfolio](https://tramdangtai.github.io/data-analyst-portfolio/) | Trang portfolio đầy đủ. 19 dự án có mô tả chi tiết và bài viết. Trang tĩnh chạy bằng JSON, không backend. |
| [real-world-data-problems](https://github.com/tramdangtai/real-world-data-problems) | Các bài toán Excel và Power Query lấy từ việc thật, viết theo cấu trúc Overview / Problem / Constraints / Thinking / Solution / Optimization. Có cả phần đánh đổi giữa đúng và nhanh, lọc file động theo năm tháng, lấy giá trị mới nhất theo nhóm. |
| [planogram-demo](https://github.com/tramdangtai/planogram-demo) | Sơ đồ trưng bày kệ siêu thị lưu dưới dạng dữ liệu, làm lại thành bản demo công khai với dữ liệu bịa. Chạy tại [planogram-demo](https://planogram-demo.damhoanhien.workers.dev). App gốc có 3 vai người dùng, cho phạm vi hơn 300 store thuộc 20 retailer. Nói rõ trạng thái: chưa vận hành chính thức khi mình nghỉ; 12 ngày sau đó có một bạn Trade Marketing tự mở ra dùng. |
| [powerbi_projects](https://github.com/tramdangtai/powerbi_projects) | Dashboard Power BI: phân tích khách hàng rời bỏ, phân tích đơn hàng thất bại. |
| [webscraping_projects](https://github.com/tramdangtai/webscraping_projects) | Script Python cào dữ liệu báo cáo tài chính và báo cáo điện tử. |

---

## Công cụ

**Dữ liệu:** Power Query (M), Power Pivot, DAX, Power BI, SQL, SharePoint List, Dynamics 365 Business Central
**Tự động hoá:** VBA, Python (pandas, Selenium), AppSheet
**Mô hình hoá:** star schema, thiết kế grain, dữ liệu tham chiếu thay đổi theo thời gian, phân tầng ETL

---

## Về các repo đã archive

Những repo có nhãn `Public archive` trên trang này là bài tập và bài học từ năm 2024, lúc mình đang học lập trình web. Mình vẫn để công khai vì đó là một phần con đường đi tới đây, nhưng chúng không phải là ví dụ cho công việc chuyên môn của mình. Toàn bộ phần đó nằm ở các bảng phía trên.

---

📫 tramdangtai.work@gmail.com
