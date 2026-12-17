MANGAVERSE 3.0 PREMIUM — QUẢN LÝ CỬA HÀNG BÁN TRUYỆN VÀ VẬT PHẨM
========================================================================
C# / ASP.NET Core MVC / .NET 10 / XML. Bài tập lớn môn Công nghệ XML.
Không cần SQL Server, database engine, npm hay API bên ngoài để chạy.

CÁCH MỞ VÀ CHẠY
1. Giải nén ZIP vào thư mục MỚI. Không ghi đè project 2.0.
2. Mở MangaVerse.sln bằng Visual Studio có workload ASP.NET and web development
   và .NET 10 SDK. Chọn MangaVerse làm startup project nếu cần.
3. View > Terminal: dotnet restore, dotnet build (nếu chưa khôi phục project).
4. Nhấn Ctrl+F5 hoặc chạy dotnet run.
   Địa chỉ mặc định: http://localhost:5066 (dùng URL thực tế trong Terminal).
5. Lần đầu chạy: tự tạo 2 tài khoản demo, 5 đơn hàng demo và 2 mã khuyến mãi.
   Dữ liệu tạo ra tại App_Data/MangaVerse.xml.
6. Nếu chạy nhầm project hoặc lỗi port, đóng ứng dụng cũ rồi chạy project mới.
   Nếu thiếu SDK, cài .NET 10 SDK; không đổi TargetFramework tùy tiện.

TÀI KHOẢN DEMO
Admin: admin@mangaverse.vn / Admin@123
User:  user@mangaverse.vn / User@123
Mật khẩu băm bằng PasswordHasher. Tài khoản mẫu không dùng triển khai công khai.
Admin và User có khu vực chức năng và quyền truy cập riêng.

ĐIỂM NÂNG CẤP 3.0 PREMIUM
- Giao diện navy / coral / ivory, banner tương tác 3 bộ sưu tập, responsive,
  thẻ sản phẩm có ảnh, tìm kiếm cả tên/tác giả/thương hiệu, lọc, phân trang.
- 30 sản phẩm: manga, truyện chữ/light novel, vật phẩm anime. 30 ảnh sản phẩm riêng
  được lưu cục bộ trong wwwroot/images/products, nguồn tại NGUON_ANH.md.
- User: đăng ký, đăng nhập, yêu thích, giỏ hàng, mã ưu đãi, COD mô phỏng,
  lịch sử đơn, hủy đơn chờ duyệt, thông báo, hóa đơn đơn đã giao, đánh giá
  sau khi mua hàng, cập nhật hồ sơ.
- Admin: quản lý sản phẩm, danh mục, NCC, tồn kho, upload ảnh, khách hàng,
  nhập kho (mỗi phiếu một mặt hàng), khuyến mãi, duyệt/giao/hủy đơn,
  khóa/mở khóa khách hàng, ẩn/hiện đánh giá, báo cáo doanh thu theo kỳ,
  top 10 sản phẩm theo số lượng đã bán, sao lưu/khôi phục XML.
- Báo cáo doanh thu: chỉ đơn đã giao, ngày giao theo UTC+7; đơn DEMO cũ
  không có ngày giao dùng ngày tạo. Doanh thu gồm phí giao mô phỏng;
  báo cáo có tách tiền hàng sau giảm và phí giao.
- Hóa đơn: XSLT chuyển XML của đơn đã giao thành HTML để in hoặc lưu PDF
  qua trình duyệt. Không phải hóa đơn điện tử hợp pháp.

THỬ LUỒNG DEMO
1. Đăng nhập User, thêm 4 cuốn One Piece tập 1 (25.000đ/cuốn) vào giỏ.
2. Áp dụng MANGA10: đơn 100.000đ, giảm 10.000đ, phí giao 25.000đ, tổng 115.000đ.
3. Đặt hàng, đăng xuất, đăng nhập Admin: Quản lý đơn hàng -> Đã duyệt ->
   Đang giao -> Đã giao.
4. In hóa đơn, xem Thống kê doanh thu; đăng nhập User để nhận thông báo,
   đánh giá sản phẩm đã nhận.
5. Admin -> Nhập kho -> chọn NCC đúng của sản phẩm, nhập số lượng và giá.
   Lưu phiếu; kiểm tra tồn kho tăng trong trang Sản phẩm và file XML.
6. Admin -> Khuyến mãi -> thêm/sửa/bật/tắt mã, ngày hiệu lực, mức giảm.
   MANGA10: giảm 10%, đơn >=100.000đ, tối đa 50.000đ.
   VERSE15: giảm 15%, đơn >=300.000đ, tối đa 100.000đ.
   Ngày hiệu lực demo tự tạo theo lần khởi động đầu tiên, kéo dài 90 ngày.
7. Phí giao mặc định 25.000đ, miễn phí với tiền hàng trước giảm >=300.000đ.
8. Admin -> XML -> xuất XML sản phẩm, xem báo cáo HTML, kiểm tra XPath/XSD.
9. Admin -> Sao lưu XML -> tạo bản sao, tải về, khôi phục bản sao trên máy.
   Khôi phục thay toàn bộ dữ liệu XML; tự sao lưu trước khi thực hiện.

CÔNG NGHỆ XML
- MangaVerse.xml: DanhMuc, NhaCungCap, SanPham, TaiKhoan, GioHang, DonHang,
  YeuThich, KhuyenMai, PhieuNhap, DanhGia, ThongBao.
- LINQ to XML (XDocument/XElement): đọc dữ liệu và CRUD nghiệp vụ.
- XSD (MangaVerse.xsd): kiểm tra cấu trúc và kiểu dữ liệu trước khi lưu.
- XPath: truy vấn sản phẩm tồn kho <= 10.
- XSLT: BaoCao.xslt (danh mục hàng), HoaDon.xslt (hóa đơn).
- XmlSerializer: chuyển đối tượng C# sang XML khi xuất danh sách sản phẩm.
- Đồng bộ XML: lock trong một tiến trình, ghi tệp tạm rồi thay thế file.
- Sao lưu XML chỉ gồm dữ liệu XML; cần sao lưu thêm thư mục ảnh khi di chuyển.
  Không chia sẻ bản sao chứa thông tin khách hàng và hash mật khẩu.

LƯU Ý
- Project độc lập; dữ liệu tự nhập ở bản cũ không tự chuyển sang. Sao lưu
  phiên bản cũ trước, không chép đè XML nếu không đối chiếu schema và ảnh.
- Giá, tồn kho, NCC, mã ưu đãi và giao dịch là dữ liệu học tập mô phỏng.
- Ảnh lấy từ trang bán lẻ/nhà xuất bản, tham khảo học tập; xác minh quyền ảnh
  trước khi dùng triển khai thương mại. Không có thanh toán hoặc giao hàng thật.
- Chỉ là demo local cho bài tập; chưa harden bảo mật cho Internet hoặc nhiều
  server cùng lúc. Không dùng tài khoản/mật khẩu mặc định ngoài môi trường demo.
- Xem KIEM_THU.txt để biết phạm vi đã thử.
