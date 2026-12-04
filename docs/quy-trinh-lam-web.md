# Quy trình làm một website chuyên nghiệp, từng bước

Quy trình gồm 10 giai đoạn. Mỗi giai đoạn có việc cần làm và kết quả cần có trước khi sang bước tiếp theo.

## Giai đoạn 1: Xác định mục tiêu (1-2 ngày)
Trả lời được 5 câu hỏi trước khi làm bất cứ thứ gì:
1. **Web này để làm gì?** Giới thiệu, bán hàng, giáo dục, lưu giữ tư liệu hay cộng đồng.
2. **Ai dùng?** Tuổi, thiết bị (phần lớn là điện thoại), trình độ công nghệ.
3. **Họ đến để làm gì?** Một hành động chính, ví dụ đọc, liên hệ, mua hay đăng ký.
4. **Thành công là gì?** Một con số cụ thể, ví dụ 500 lượt xem mỗi tháng hay 20 đơn mỗi tháng.
5. **Ngân sách và thời gian** có bao nhiêu.

**Kết quả:** một đoạn "tuyên bố dự án" dài 3-5 câu.

## Giai đoạn 2: Nghiên cứu và tìm ý tưởng (2-4 ngày)
- **Đối thủ và web tham khảo:** chọn 5-10 web cùng chủ đề. Ghi lại điểm mạnh, điểm yếu, cấu trúc menu, màu sắc và cách kể chuyện.
- **Người dùng:** hỏi trực tiếp 5-10 người thuộc nhóm đối tượng. Họ muốn tìm gì và đang gặp khó khăn gì ở các web hiện có.
- **Từ khóa:** dùng Google Trends, gợi ý tìm kiếm của Google và Google Search Console để biết người ta gõ gì.
- **Ý tưởng:** viết nhanh 20-30 ý (brainstorm), rồi chọn 1 điểm khác biệt. Đây là lý do người ta chọn web của bạn thay vì web khác.
- **Nguồn cảm hứng thiết kế:** Pinterest, Behance, Awwwards, Dribbble. Lập một bảng ảnh (moodboard).

**Kết quả:** bảng so sánh đối thủ, chân dung người dùng, và một câu "điểm khác biệt".

## Giai đoạn 3: Lên kế hoạch nội dung (3-7 ngày)
Nội dung quyết định chất lượng web, nên làm trước khi thiết kế.
- **Liệt kê nội dung cần có** và nguồn của từng thứ: tự viết, thu thập, phỏng vấn, mua, hay lấy từ nguồn mở.
- **Kiểm tra bản quyền:** ảnh, nhạc, văn bản, số liệu phải có nguồn và giấy phép rõ ràng. Ghi nguồn lại.
- **Viết nội dung thật,** không dùng chữ giả "Lorem ipsum". Mỗi trang có 1 thông điệp chính. Câu chữ ngắn, rõ, đúng giọng của đối tượng.
- **Chuẩn bị ảnh và video:** ảnh gốc chất lượng cao, ghi chú mô tả ngắn cho mỗi ảnh (dùng cho người khiếm thị và SEO).
- **Lịch cập nhật:** ai cập nhật, bao lâu một lần. Web không cập nhật sẽ chết dần.

**Kết quả:** bảng nội dung (trang nào, nội dung gì, nguồn nào, đã xong chưa).

## Giai đoạn 4: Cấu trúc thông tin (1-2 ngày)
- **Sơ đồ trang (sitemap):** vẽ cây trang, thường 5-7 mục menu chính là đủ.
- **Luồng người dùng:** từ trang đầu, người dùng cần mấy lần bấm để hoàn thành mục tiêu chính. Càng ít càng tốt.
- **Quy tắc đặt tên:** menu dùng từ người dùng quen thuộc, không dùng từ nội bộ.

**Kết quả:** sơ đồ trang và luồng người dùng chính.

## Giai đoạn 5: Thiết kế (1-3 tuần)
1. **Wireframe:** phác khung bằng giấy hoặc Figma, chỉ có ô và chữ, chưa có màu. Làm cho điện thoại trước, rồi mở rộng ra máy tính.
2. **Hệ thống thiết kế:**
   - Bảng màu: 1 màu chính, 1 màu nhấn, các màu trung tính. Chữ và nền phải đủ độ tương phản (tỷ lệ tối thiểu 4.5:1).
   - Phông chữ: tối đa 2 loại, hỗ trợ tiếng Việt đầy đủ. Cỡ chữ thân bài không nhỏ hơn 16px.
   - Khoảng cách, nút bấm, thẻ, biểu mẫu thống nhất.
3. **Mockup:** áp màu, ảnh, chữ thật vào wireframe.
4. **Kiểm tra với người thật:** cho 3-5 người xem bản thiết kế và giao việc cụ thể ("tìm giờ mở cửa"). Quan sát chỗ họ lúng túng, chưa cần hỏi ý kiến.

**Kết quả:** mockup đã được duyệt cho các trang chính.

## Giai đoạn 6: Chọn công nghệ và hạ tầng (1-2 ngày)
| Loại web | Gợi ý |
|---|---|
| Web tĩnh (giới thiệu, tư liệu, portfolio) | HTML/CSS/JS thuần hoặc Astro, host miễn phí trên GitHub Pages hay Cloudflare Pages |
| Blog, web doanh nghiệp nhỏ, người quản trị không biết code | WordPress hoặc một hệ quản trị nội dung (CMS) |
| Bán hàng | Shopify, WooCommerce |
| Ứng dụng có tài khoản, dữ liệu | Next.js + cơ sở dữ liệu |

Cũng cần quyết định:
- **Tên miền:** ngắn, dễ gõ, dễ nhớ (khoảng 250-400 nghìn đồng mỗi năm với .com hoặc .vn).
- **Hosting:** ưu tiên có HTTPS, sao lưu và CDN.
- **Email theo tên miền** nếu là web doanh nghiệp.

**Kết quả:** quyết định công nghệ, tên miền và nơi host.

## Giai đoạn 7: Xây dựng (2-8 tuần, tùy quy mô)
- **Dùng Git ngay từ đầu,** commit nhỏ và thường xuyên, mô tả rõ ràng. Không đưa mật khẩu và API key vào repo (đặt trong biến môi trường hoặc `.env`).
- **Xây từng phần:** khung chung (đầu trang, chân trang, menu) rồi từng trang, rồi tính năng động.
- **Responsive:** kiểm tra từ 360px đến màn hình lớn.
- **Hiệu năng:** nén ảnh (WebP/AVIF), tải ảnh theo yêu cầu (lazy-load), hạn chế thư viện nặng. Mục tiêu Core Web Vitals: LCP dưới 2,5 giây.
- **Khả năng tiếp cận:** thẻ HTML đúng nghĩa, `alt` cho ảnh, điều hướng bằng bàn phím được, nhãn rõ cho biểu mẫu.
- **Dữ liệu nhạy cảm:** chức năng gọi API (như trợ lý AI) nên đi qua máy chủ trung gian để giấu key, giới hạn tần suất và chỉ cho phép đúng tên miền của web.

**Kết quả:** bản chạy thử (staging) đầy đủ tính năng.

## Giai đoạn 8: SEO cơ bản (làm song song giai đoạn 7)
- Mỗi trang có tiêu đề (`<title>`) và mô tả (`meta description`) riêng, đúng từ khóa.
- Một thẻ `<h1>` mỗi trang, các tiêu đề con theo thứ tự.
- Địa chỉ trang (URL) ngắn, có nghĩa, không dấu.
- Ảnh xem trước khi chia sẻ (Open Graph) cho Facebook, Zalo.
- Tệp `sitemap.xml` và `robots.txt`.
- Đăng ký **Google Search Console** và gửi sitemap.

## Giai đoạn 9: Kiểm thử và ra mắt (1-2 tuần)
**Danh sách kiểm tra trước khi ra mắt:**
- [ ] Mọi liên kết và nút hoạt động, không có lỗi trong console.
- [ ] Chạy được trên Chrome, Safari, Firefox, Edge, điện thoại Android và iPhone.
- [ ] Đo bằng Lighthouse hoặc PageSpeed Insights, ưu tiên sửa lỗi nặng nhất trước.
- [ ] Biểu mẫu gửi được và có thông báo khi lỗi.
- [ ] Có trang chính sách riêng tư nếu thu thập dữ liệu người dùng.
- [ ] Có trang 404 thân thiện, có favicon.
- [ ] Ảnh và nội dung không vi phạm bản quyền.
- [ ] Có bản sao lưu.

**Ra mắt:** trỏ tên miền, bật HTTPS, kiểm tra lần cuối trên bản thật, rồi công bố qua mạng xã hội, email và cộng đồng liên quan.

## Giai đoạn 10: Vận hành và cải thiện (liên tục)
- **Đo lường:** Google Analytics hoặc Plausible, xem trang nào được xem nhiều, người dùng rời đi ở đâu.
- **Cập nhật nội dung** đều đặn theo lịch ở giai đoạn 3.
- **Bảo trì:** cập nhật phụ thuộc và plugin, theo dõi lỗi, gia hạn tên miền.
- **Cải thiện theo dữ liệu:** mỗi tháng chọn 1-2 vấn đề lớn nhất để sửa, không sửa tràn lan.

## Những sai lầm hay gặp
1. Bắt tay vào code trước khi có nội dung.
2. Làm cho máy tính trước, điện thoại sau.
3. Quá nhiều chức năng ở bản đầu. Nên ra mắt bản nhỏ rồi mở rộng.
4. Dùng ảnh và nội dung tải về không rõ nguồn gốc.
5. Để lộ API key hay mật khẩu trong mã nguồn công khai.
6. Quên bảo trì sau khi ra mắt.
