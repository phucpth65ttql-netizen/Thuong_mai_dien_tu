KHOA CÔNG NGHỆ THÔNG TIN











BÁO CÁO GIỮA KỲ
ĐỀ TÀI:
XÂY DỰNG WEBSITE CỬA HÀNG BÁN PHỤ KIỆN VÀ THỨC ĂN CHO THÚ CƯNG
Giảng viên hướng dẫn:	Nguyễn Thị Hương Lý
Lớp:	64.CNTT-3
DANH SÁCH THÀNH VIÊN NHÓM 12

STT	Họ và tên	MSSV
1	Phạm Trần Hoàng Phúc	65132750
2	Phan Võ Minh Hậu	63130408
3	Lê Thành Chân	64130170

Khánh Hòa, ngày 2  tháng 11 năm 2025


Mục lục
KHOA CÔNG NGHỆ THÔNG TIN	1
CHƯƠNG 1: GIỚI THIỆU TỔNG QUAN	4
1.1.	Giới thiệu:	4
1.1.1.	Lý do chọn đề tài:	4
1.1.2.	Mục tiêu của đề tài:	4
1.2.	Công cụ sử dụng:	4
1.2.1.	Wordpress:	4
1.2.2.	PowerDesigner:	5
1.2.3.	MySQL:	5
1.3.	Mô tả bài toán:	6
1.3.1.	Mục tiêu bài toán:	6
1.3.2.	Phạm vi bài toán:	6
1.4.	Sơ đồ nghiệp vụ:	6
CHƯƠNG 2: PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG	7
I.	Cơ sở lí thuyết	7
II.	Phân tích yêu cầu	7
1.	Yêu cầu chức năng	7
2.	Yêu cầu phi chức năng	8
3.	Đối tượng sử dụng hệ thống	9
4.	Phạm vi hoạt động của hệ thống	9
5.	Lợi ích mang lại	9
III.	Mô hình nghiệp vụ	9
1.	Sơ đồ phân rã chức năng (BFD)	9
2.	Sơ đồ luồng dữ liệu	11
3.	Sơ đồ ERD	19
4.	Thiết kế cơ sở dữ liệu	22




Danh mục BẢNG
Table 1: Yêu cầu phi chức năng	8
Table 2: Đối tượng sử dụng	9
Table 3: Users (Người dùng)	23
Table 4: Product (Sản Phẩm)	23
Table 5: Categories (Danh mục sản phẩm)	24
Table 6: Orders (Thông tin các đơn hàng)	24
Table 7: Order_items (Chi tiết đơn hàng)	25
Table 8: cart (Giỏ hàng)	25
Table 9: payments (Thanh toán)	25
Table 10: Disscounts (Mã giảm giá)	26
Table 11: Reviews (Đánh giá)	26
Danh mục HÌNH
Hình 1: Sơ đồ phân rã chức năng (BFD)	10
Hình 2: Sơ đồ DFD mức ngữ cảnh	12
Hình 3: Sơ đồ DFD mức 0	13
Hình 4: Sơ đồ DFD mức 1 – Quản lí tài khoản	14
Hình 5: Sơ đồ DFD mức 1 – Quản lí sản phẩm	16
Hình 6: Sơ đồ DFD mức 1: Quản lí đơn hàng và thanh toán	17
Hình 7: Sơ đồ DFD mức 1: Quản lí đánh giá và báo cáo	18
Hình 8: Sơ đồ ERD mức quan niệm	19
Hình 9: Sơ đồ ERD mức logical	21
Hình 10: Sơ đồ ERD mức vật lý	22



CHƯƠNG 1: GIỚI THIỆU TỔNG QUAN
1.1.Giới thiệu:
1.1.1.Lý do chọn đề tài:
Với niềm yêu thích lập trình web và mong muốn được thực hành, củng cố kiến thức chuyên môn, nhóm lựa chọn đề tài “Xây dựng website bán dụng cụ và thức ăn cho thú cưng bằng ngôn ngữ PHP”. Đây là một đề tài mang tính thực tiễn cao, giúp nhóm áp dụng các kiến thức đã học về thiết kế, lập trình web và phát triển hệ thống thương mại điện tử. Mục tiêu là xây dựng một website có quy mô trung bình đến lớn, vận hành ổn định và có các chức năng cơ bản phục vụ hoạt động mua bán trực tuyến.
1.1.2.Mục tiêu của đề tài:
Hiện nay, nhu cầu chăm sóc thú cưng ngày càng tăng, kéo theo sự phát triển mạnh mẽ của thị trường sản phẩm dành cho thú cưng. Việc xây dựng một website thương mại điện tử chuyên cung cấp dụng cụ và thức ăn cho thú cưng không chỉ giúp khách hàng dễ dàng mua sắm mà còn giúp các cửa hàng mở rộng phạm vi kinh doanh. Bên cạnh đó, việc thực hiện đề tài còn giúp sinh viên:
 	- Củng cố các kiến thức lập trình website, tìm hiểu sâu hơn về ngôn ngữ PHP.
	- Phân tích thiết kế và cài đặt được một website quy mô lớn.
	- Xây dựng một trang web có các chức năng cơ sau: Giỏ hàng, thanh toán, quản trị,.....

1.2.Công cụ sử dụng:
1.2.1.Wordpress:
WordPress là một phần mềm nguồn mở dùng để tạo và quản lý nội dung website. Nó hoạt động như một hệ thống quản lý nội dung (CMS) cho phép người dùng tạo, chỉnh sửa, đăng và quản lý các bài viết, trang web một cách đơn giản thông qua giao diện trực quan. Điểm mạnh chính của WordPress là nguồn mã nguồn mở miễn phí, cho phép bất kỳ ai cũng có thể sử dụng, chỉnh sửa và phát triển. Nó cũng có hệ sinh thái plugin và giao diện (theme) phong phú, tùy biến dễ dàng theo nhu cầu. Cộng đồng người dùng và nhà phát triển rất lớn, luôn cập nhật các tính năng mới.
Hiện nay, WordPress chiếm khoảng 43% tổng số website trên toàn thế giới, trở thành một trong những CMS phổ biến và lâu đời nhất. Nó được sử dụng rộng rãi bởi cá nhân lẫn doanh nghiệp để tạo ra các loại website như blog, trang tin tức, diễn đàn, website giáo dục, thương mại điện tử và nhiều hơn nữa.
1.2.2.PowerDesigner:
PowerDesigner DataArchitect là công cụ mô hình hóa dữ liệu hàng đầu trong ngành. Nó cung cấp phương pháp tiếp cận dựa trên mô hình để hỗ trợ và liên kết hoạt động kinh doanh và CNTT. PowerDesigner cho phép doanh nghiệp dễ dàng hình dung, phân tích và thao tác siêu dữ liệu hơn để xây dựng kiến ​​trúc thông tin doanh nghiệp hiệu quả.
PowerDesigner kết hợp độc đáo nhiều kỹ thuật mô hình hóa dữ liệu (mô hình hóa khái niệm, logic và vật lý truyền thống với trí tuệ kinh doanh độc đáo và mô hình hóa chuyển động dữ liệu) để kết hợp phân tích kinh doanh với các giải pháp thiết kế cơ sở dữ liệu chính thức. PowerDesigner tương thích với hơn 60 hệ thống quản lý cơ sở dữ liệu quan hệ.
1.2.3.MySQL:
MySQL là hệ quản trị cơ sở dữ liệu quan hệ, sử dụng để lưu trữ:
-Thông tin tài khoản khách hàng
-Danh sách sản phẩm
-Đơn hàng và thanh toán
-Đánh giá sản phẩm
Hệ thống truy vấn nhanh và phù hợp với website thương mại điện tử.


1.3.Mô tả bài toán:
1.3.1.Mục tiêu bài toán:
Hệ thống website được xây dựng nhằm cung cấp nền tảng trực tuyến giúp người dùng có thể:
- Dễ dàng xem, tìm kiếm, thêm vào giỏ hàng và thanh toán các sản phẩm cho thú cưng.
- Cho phép người dùng đăng ký, đăng nhập, đánh giá sản phẩm.
- Quản trị viên (Admin) có thể quản lý sản phẩm, người dùng, hóa đơn và voucher.
1.3.2.Phạm vi bài toán:
Người dùng thường có thể thao tác trên giao diện khách: xem, tìm kiếm, mua hàng, thanh toán. Admin thực hiện quản lý toàn bộ dữ liệu trong hệ thống: thêm/sửa/xóa sản phẩm, duyệt hóa đơn, tạo mã giảm giá. Dữ liệu lưu trữ trong cơ sở dữ liệu MySQL, được thiết kế gồm các bảng chính: Users, Products, Orders, Order_Items, Payments, Reviews, Vouchers…
1.4.Sơ đồ nghiệp vụ:























CHƯƠNG 2: PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG
I.Cơ sở lí thuyết
Hệ thống thương mại điện tử
-Thương mại điện tử là hình thức kinh doanh trực tuyến cho phép khách hàng tìm kiếm sản phẩm, đặt hàng và thanh toán thông qua Internet.
-Website bán hàng giúp doanh nghiệp:
+ Tiếp cận khách hàng rộng hơn
+ Quản lý đơn hàng hiệu quả
+ Tăng trải nghiệm mua sắm thuận tiện 24/7
-Hệ thống trong đề tài hỗ trợ: quản lý tài khoản, sản phẩm, đơn hàng – thanh toán, đánh giá & báo cáo.
II.Phân tích yêu cầu
Dựa trên khảo sát hoạt động kinh doanh tại cửa hàng bán dụng cụ và thức ăn thú cưng, hệ thống website thương mại điện tử cần được xây dựng nhằm hỗ trợ khách hàng dễ dàng mua sắm trực tuyến, đồng thời giúp quản trị viên kiểm soát sản phẩm, đơn hàng và đánh giá một cách thống nhất. Sau đây là các yêu cầu cụ thể của hệ thống:
1.Yêu cầu chức năng
Hệ thống gồm 4 chức năng chính:
a.Quản lý tài khoản
-Khách hàng có thể đăng ký và đăng nhập tài khoản.
-Cập nhật và xem thông tin cá nhân.
-Xem lịch sử mua hàng đã thực hiện.
-Admin có quyền quản lý danh sách tài khoản người dùng (khóa/mở tài khoản).
b.Quản lý sản phẩm
-Hiển thị danh sách sản phẩm theo danh mục (đồ ăn, phụ kiện, chăm sóc,…).
-Tìm kiếm sản phẩm theo tên, loại, mức giá.
-Admin có thể:
+ Thêm sản phẩm mới.
+ Chỉnh sửa thông tin sản phẩm
+ Xóa hoặc ẩn sản phẩm ngừng kinh doanh.
c.Quản lý đơn hàng & thanh toán:
-Khách hàng thêm sản phẩm vào giỏ hàng, cập nhật số lượng hoặc xóa sản phẩm.
-Áp dụng mã giảm giá (nếu có).
-Hỗ trợ nhiều hình thức thanh toán: COD hoặc thanh toán online.
-Lưu trữ và cập nhật trạng thái đơn hàng (đang xử lý/đang giao/hoàn tất/hủy).
-Admin có thể theo dõi và xác nhận đơn hàng.
d.Quản lý đánh giá và báo cáo
-Khách hàng có thể đánh giá sản phẩm đã mua.
-Hiển thị đánh giá từ người dùng khác.
-Admin có thể xóa đánh giá không phù hợp.
-Hệ thống thống kê doanh thu theo thời gian, số lượng đơn hàng và sản phẩm bán chạy → hỗ trợ báo cáo quản trị.
2.Yêu cầu phi chức năng
Table 1: Yêu cầu phi chức năng
Nhóm yêu cầu	Mô tả
Hiệu năng	Hệ thống xử lý nhanh, hiển thị sản phẩm realtime, đáp ứng ≥ 100 người dùng truy cập đồng thời.
Bảo mật	Mã hóa mật khẩu, phân quyền rõ ràng giữa Admin và Khách hàng.
Tính khả dụng	Giao diện thân thiện, hỗ trợ người dùng dễ thao tác trên mọi thiết bị (mobile-first).
Tính mở rộng	Có thể bổ sung thêm chức năng như blog chăm sóc thú cưng, chatbot tư vấn,…
Độ tin cậy	Lưu trữ và khôi phục dữ liệu tránh mất mát khi giao dịch.
Tính toàn vẹn dữ liệu	Đảm bảo dữ liệu sản phẩm – đơn hàng – đánh giá luôn đồng nhất trong cơ sở dữ liệu
3.Đối tượng sử dụng hệ thống
Table 2: Đối tượng sử dụng
Đối tượng	Vai trò
Khách hàng	Mua hàng, thanh toán, đánh giá sản phẩm
Quản trị viên (Admin)	Quản trị sản phẩm, khách hàng, đơn hàng và báo cáo thống kê
Ngân hàng 	Xác thực và xử lý giao dịch thanh toán trực tuyến
4.Phạm vi hoạt động của hệ thống
- Hệ thống phục vụ kinh doanh trực tuyến, không phụ thuộc địa điểm.
- Dữ liệu tập trung trên máy chủ, admin chỉnh sửa qua giao diện web quản trị.

5.Lợi ích mang lại
-Tự động hóa quy trình bán hàng → giảm thời gian quản lý thủ công.
- Mở rộng khả năng tiếp cận khách hàng → gia tăng doanh thu.
- Theo dõi và báo cáo nhanh → hỗ trợ ra quyết định kinh doanh chính xác.
- Tạo trải nghiệm mua sắm hiện đại và chuyên nghiệp cho người nuôi thú cưng.

III.Mô hình nghiệp vụ
1.Sơ đồ phân rã chức năng (BFD)

Hình 1: Sơ đồ phân rã chức năng (BFD)
Mô tả sơ đồ phân rã chức năng hệ thống Olivia Pet
Như trình bày trên sơ đồ phân rã chức năng (Hình 1), có thể thấy hệ thống Olivia Pet gồm 4 chức năng chính: Quản lý tài khoản, Quản lý sản phẩm, Quản lý đơn hàng, Quản lý đánh giá và báo cáo
1.1.Quản lý tài khoản
Chức năng này cho phép người dùng thao tác với tài khoản trong hệ thống, bao gồm:
-Đăng nhập hệ thống: Người dùng nhập thông tin đăng nhập để truy cập vào hệ thống
-Đăng ký tài khoản: Người dùng mới có thể tạo tài khoản với thông tin cá nhân cần thiết.
-Xem và cập nhật thông tin cá nhân: Cho phép người dùng chỉnh sửa các thông tin như họ tên, địa chỉ, số điện thoại, email, ...
-Xem lịch sử mua hàng: Người dùng có thể xem lại danh sách các đơn hàng đã thực hiện.
1.2.Quản lý sản phẩm
Chức năng này hỗ trợ admin trong việc quản lý danh mục và thông tin sản phẩm, bao gồm:
-Xem sản phẩm: Hiển thị danh sách sản phẩm hiện có.
-Thêm sản phẩm: Cho phép thêm sản phẩm mới vào hệ thống.
-Sửa sản phẩm: Cập nhật thông tin sản phẩm (giá, mô tả, hình ảnh,...).
-Xóa sản phẩm: Loại bỏ sản phẩm không còn kinh doanh.
-Tìm kiếm sản phẩm: Hỗ trợ tìm kiếm nhanh theo tên, danh mục hoặc từ khóa.
1.3.Quản lý đơn hàng và thanh toán:
Chức năng này chịu trách nhiệm theo dõi và xử lý các đơn đặt hàng của khách hàng, bao gồm:
-Quản lý giỏ hàng: Người dùng thêm, sửa hoặc xóa sản phẩm trong giỏ hàng trước khi thanh toán.
-Quản lý thanh toán: Hệ thống hỗ trợ các phương thức thanh toán (tiền mặt, chuyển khoản, ví điện tử...).
-Quản lý hóa đơn: Lưu trữ và hiển thị chi tiết hóa đơn của từng đơn hàng.
-Quản lý voucher: Áp dụng hoặc quản lý các mã giảm giá trong quá trình thanh toán.
1.4.Quản lý đánh giá và báo cáo
Chức năng này hỗ trợ việc thu thập phản hồi của khách hàng và tổng hợp báo cáo, gồm:
-Viết đánh giá: Khách hàng sau khi mua hàng có thể để lại nhận xét, đánh giá sản phẩm.
-Xem đánh giá: Hiển thị các đánh giá của khách hàng khác.
-Xóa đánh giá (Admin): Quản trị viên có thể xóa các đánh giá không phù hợp.
-Báo cáo doanh thu: Tổng hợp dữ liệu bán hàng, hiển thị doanh thu theo thời gian hoặc sản phẩm.
2.Sơ đồ luồng dữ liệu
a.Mức ngữ cảnh

Hình 2: Sơ đồ DFD mức ngữ cảnh

Giải thích sơ đồ DFD mức ngữ cảnh

Sơ đồ DFD mức ngữ cảnh cho ta cái nhìn tổng quan về hệ thống thông qua một tiến trình duy nhất là “Hệ thống Olivia Pet” cùng với ba tác nhân chính là Khách hàng, Admin và Ngân hàng.
-Khách hàng sẽ thực hiện các thao tác như đăng ký tài khoản, đăng nhập, xem – tìm kiếm – đánh giá sản phẩm và đặt hàng. Khi khách hàng tiến hành thanh toán, hệ thống sẽ gửi yêu cầu thanh toán đến ngân hàng và nhận lại kết quả giao dịch. Sau khi xử lý, hệ thống sẽ phản hồi lại cho khách hàng thông tin xác nhận đăng ký, xác nhận đăng nhập, thông tin sản phẩm, và kết quả thanh toán.
-Ngân hàng đóng vai trò trung gian xác thực giao dịch thanh toán. Hệ thống gửi yêu cầu thanh toán đến ngân hàng và nhận về kết quả thanh toán (thành công hoặc thất bại) để phản hồi lại cho khách hàng.
-Admin là người quản trị hệ thống, có nhiệm vụ cập nhật sản phẩm, quản lý người dùng, quản lý báo cáo và xem phản hồi từ người dùng. Đồng thời, Admin cũng có thể cập nhật thông tin hệ thống để đảm bảo dữ liệu luôn được duy trì chính xác và đầy đủ.
Như vậy, sơ đồ DFD mức ngữ cảnh thể hiện mối quan hệ giữa các tác nhân bên ngoài với Hệ thống Olivia Pet, giúp ta hiểu rõ cách hệ thống xử lý, trao đổi và quản lý thông tin trong quá trình bán phụ kiện và thức ăn cho thú cưng.
b.Mức 0:

Hình 3: Sơ đồ DFD mức 0


Giải thích sơ đồ DFD mức 0 hệ thống Olivia Pet:
Sơ đồ DFD mức 0 được phân rã từ sơ đồ ngữ cảnh của hệ thống Olivia Pet, nhằm mô tả chi tiết hơn các chức năng chính và luồng dữ liệu giữa các thành phần. Sơ đồ gồm 4 tiến trình, 3 tác nhân bên ngoài và 1 kho dữ liệu hệ thống như sau:
Các tác nhân bên ngoài:
-Khách hàng: Người sử dụng hệ thống để đăng ký/đăng nhập tài khoản, tìm kiếm sản phẩm, đặt hàng và thanh toán.
-Admin: Quản trị viên có quyền cập nhật sản phẩm, xem báo cáo và phản hồi của người dùng.
-Ngân hàng: Hệ thống trung gian hỗ trợ quá trình thanh toán trực tuyến.
Các tiến trình chính:
(1.1) Quản lý tài khoản:
-Tiếp nhận yêu cầu đăng ký hoặc đăng nhập từ khách hàng, kiểm tra thông tin tài khoản trong kho dữ liệu hệ thống và gửi lại xác nhận đăng nhập thành công hoặc thất bại.
-Ngoài ra, tiến trình này còn cung cấp thông tin tài khoản cho admin khi cần.
(1.2) Quản lý sản phẩm:
-Tiếp nhận yêu cầu tìm kiếm hoặc xem thông tin sản phẩm từ khách hàng. Tiến trình truy xuất dữ liệu sản phẩm từ kho dữ liệu hệ thống để hiển thị cho người dùng.
-Đồng thời, admin có thể gửi thông tin cập nhật sản phẩm mới hoặc chỉnh sửa sản phẩm đến tiến trình này để lưu lại vào kho dữ liệu.
(1.3) Quản lý đơn hàng và thanh toán:
-Khi khách hàng đặt hàng, tiến trình này ghi nhận thông tin đơn hàng và gửi yêu cầu thanh toán đến ngân hàng. Sau khi nhận kết quả phản hồi từ ngân hàng, tiến trình sẽ cập nhật trạng thái đơn hàng và lưu vào kho dữ liệu hệ thống, đồng thời thông báo lại cho khách hàng.
(1.4) Quản lý phản hồi & báo cáo:
-Thu thập phản hồi từ khách hàng về sản phẩm hoặc dịch vụ, lưu vào kho dữ liệu hệ thống, đồng thời tổng hợp dữ liệu để tạo báo cáo gửi đến admin.
-Admin có thể dựa vào các báo cáo và phản hồi này để cải thiện hoạt động và cập nhật sản phẩm.
Kho dữ liệu hệ thống (Data Store):
-Kho này lưu trữ toàn bộ thông tin quan trọng của hệ thống như: dữ liệu tài khoản khách hàng, thông tin sản phẩm, đơn hàng, kết quả thanh toán, phản hồi và báo cáo.
-Các tiến trình có thể ghi và đọc dữ liệu từ kho này để đảm bảo tính nhất quán của thông tin trong hệ thống.
c.Mức 1: Quản lí tài khoản

Hình 4: Sơ đồ DFD mức 1 – Quản lí tài khoản

Giải thích sơ đồ DFD mức 1 – Chức năng Quản lý tài khoản:
Sơ đồ DFD mức 1 được phân rã từ chức năng Quản lý tài khoản ở sơ đồ mức 0. Mục đích nhằm mô tả chi tiết hơn cách hệ thống xử lý các yêu cầu liên quan đến tài khoản của khách hàng. Sơ đồ gồm có 4 tiến trình, 1 tác nhân ngoài và 1 kho dữ liệu.
Các tác nhân và kho dữ liệu trong hệ thống:
-Khách hàng: người sử dụng hệ thống
-Kho thông tin tài khoản: nơi lưu trữ toàn bộ thông tin tài khoản, hồ sơ cá nhân và lịch sử mua hàng
Luồng xử lý chính:
Đăng nhập hệ thống (1.1.1):
-Khách hàng gửi thông tin đăng nhập đến hệ thống.
-Tiến trình sẽ truy xuất dữ liệu từ kho thông tin tài khoản → kiểm tra hợp lệ.
-Sau đó, hệ thống trả kết quả đăng nhập (thành công/thất bại) cho khách hàng.
Đăng ký tài khoản (1.1.2)
-Khách hàng cung cấp thông tin đăng ký cho tiến trình đăng ký.
-Nếu hợp lệ → thông tin sẽ được lưu tài khoản mới vào kho dữ liệu.
-Hệ thống gửi lại kết quả đăng ký để khách hàng xác nhận.
Xem & cập nhật thông tin cá nhân (1.1.3)
-Khách hàng gửi yêu cầu cập nhật thông tin cá nhân.
-Tiến trình truy xuất và chỉnh sửa hồ sơ trong kho thông tin → sau đó gửi lại kết quả cập nhật cho khách hàng.
Xem lịch sử mua hàng (1.1.4):
-Khách hàng yêu cầu xem lịch sử → tiến trình truy vấn lịch sử từ kho dữ liệu.
-Kết quả lịch sử mua hàng sẽ được hiển thị cho khách hàng xem.
d.Mức 1: Quản lí sản phẩm:

Hình 5: Sơ đồ DFD mức 1 – Quản lí sản phẩm
Giải thích sơ đồ DFD mức 1 – Chức năng Quản lý sản phẩm:
Sơ đồ DFD mức 1 được phân rã từ chức năng Quản lý sản phẩm ở mức 0.
Mục đích của sơ đồ là mô tả chi tiết hơn quá trình quản lý và cập nhật thông tin sản phẩm trong hệ thống.
Sơ đồ gồm có 5 tiến trình con, 2 tác nhân bên ngoài (Khách hàng và Admin), cùng 1 kho dữ liệu là Kho sản phẩm.
Cụ thể như sau:
Tiến trình 1.2.1 – Xem sản phẩm:
-Khách hàng và Admin đều có thể gửi yêu cầu xem sản phẩm.
-Hệ thống sẽ truy xuất dữ liệu từ Kho sản phẩm và trả về thông tin sản phẩm tương ứng cho người dùng.
Tiến trình 1.2.2 – Thêm sản phẩm:
-Admin nhập thông tin sản phẩm mới để thêm vào hệ thống.
-Hệ thống kiểm tra, sau đó lưu sản phẩm mới vào Kho sản phẩm.
-Kết quả thêm được phản hồi lại cho Admin.
Tiến trình 1.2.3 – Sửa sản phẩm:
-Admin thực hiện thao tác chỉnh sửa thông tin sản phẩm khi cần cập nhật.
-Sau khi hệ thống xử lý, Kho sản phẩm được cập nhật lại với thông tin mới.
-Kết quả sửa được phản hồi cho Admin.
Tiến trình 1.2.4 – Xóa sản phẩm:
-Admin gửi yêu cầu xóa sản phẩm.
-Hệ thống sẽ xóa dữ liệu sản phẩm tương ứng trong Kho sản phẩm và gửi kết quả xóa về cho Admin.
Tiến trình 1.2.5 – Tìm kiếm sản phẩm:
-Cả Khách hàng và Admin đều có thể gửi yêu cầu tìm kiếm sản phẩm.
-Hệ thống sẽ truy vấn dữ liệu từ Kho sản phẩm, sau đó trả về kết quả tìm kiếm phù hợp.
Nhờ vào sự liên kết giữa các tiến trình này, hệ thống đảm bảo rằng quá trình quản lý sản phẩm được thực hiện đầy đủ: từ xem – tìm kiếm – thêm – sửa – xóa, dữ liệu luôn được đồng bộ và lưu trữ tập trung trong Kho sản phẩm.

e.Mức 1: Quản lí đơn hàng và thanh toán

Hình 6: Sơ đồ DFD mức 1: Quản lí đơn hàng và thanh toán

Giải thích sơ đồ DFD mức 1 – Quản lý đơn hàng và thanh toán:
Sơ đồ DFD mức 1 được phân rã từ chức năng “Quản lý đơn hàng và thanh toán” ở mức 0.
Mục đích của sơ đồ là mô tả chi tiết các bước xử lý khi khách hàng thực hiện thao tác giỏ hàng, sử dụng voucher và tiến hành thanh toán.
Sơ đồ gồm có 4 tiến trình (1.3.1 đến 1.3.4), 2 tác nhân ngoài (Khách hàng và Ngân hàng) cùng 3 kho dữ liệu (Kho giỏ hàng, Kho hóa đơn, Kho voucher).
Cụ thể:
-Khách hàng sẽ gửi thông tin sản phẩm hoặc thao tác giỏ hàng đến chức năng 1.3.1 – Quản lý giỏ hàng.
Tiến trình này sẽ hiển thị giỏ hàng hiện tại cho khách hàng đồng thời cập nhật hoặc lưu giỏ hàng vào Kho giỏ hàng.
-Khi khách hàng tiến hành thanh toán, thông tin thanh toán (đơn hàng, voucher) được chuyển đến 1.3.2 – Quản lý thanh toán.
Tại đây, hệ thống kiểm tra mã voucher và xác nhận giao dịch với Ngân hàng.
Ngân hàng phản hồi kết quả xác nhận giao dịch, hệ thống sẽ xử lý và gửi lại thông báo thanh toán thành công hoặc hóa đơn cho khách hàng.
-Sau khi thanh toán được xác nhận, 1.3.3 – Quản lý hóa đơn sẽ lưu thông tin hóa đơn vào Kho hóa đơn và truyền thông tin đơn hàng hợp lệ đến các tiến trình liên quan.
-Đồng thời, tiến trình 1.3.4 – Quản lý voucher sẽ cập nhật trạng thái của voucher sau khi được sử dụng, dữ liệu được ghi nhận vào Kho voucher để tránh trùng lặp hoặc sử dụng lại.
f.Mức 1: Quản lí đánh giá và báo cáo

Hình 7: Sơ đồ DFD mức 1: Quản lí đánh giá và báo cáo


Giải thích sơ đồ DFD mức 1 (chức năng Quản lý đánh giá và báo cáo) 
Sơ đồ DFD mức 1 được phân rã từ chức năng Quản lý đánh giá và báo cáo ở mức 0.
Sơ đồ gồm có 1 tác nhân (Admin) và 2 kho dữ liệu là Kho đánh giá và Kho doanh thu.
Mục đích của sơ đồ là mô tả chi tiết các bước xử lý và dòng dữ liệu trong quá trình quản lý, xem xét, và báo cáo đánh giá của hệ thống.

1.4.1 Viết đánh giá
Admin nhập nội dung đánh giá mới vào hệ thống. Dữ liệu này sau đó được lưu trữ vào Kho đánh giá để cập nhật danh sách đánh giá phục vụ cho các chức năng khác.

1.4.2 Xem đánh giá
Admin có thể yêu cầu xem lại các đánh giá đã lưu, hệ thống sẽ truy xuất danh sách và nội dung đánh giá từ Kho đánh giá và hiển thị cho người quản trị.

1.4.3 Xóa đánh giá
Khi có nhu cầu xóa các đánh giá không còn hợp lệ, Admin gửi yêu cầu xóa, hệ thống sẽ xóa dữ liệu tương ứng trong Kho đánh giá để đảm bảo dữ liệu luôn chính xác và cập nhật.

1.4.4 Báo cáo doanh thu
Admin thực hiện yêu cầu báo cáo doanh thu, hệ thống sẽ lấy dữ liệu đánh giá từ Kho đánh giá và dữ liệu doanh thu từ Kho doanh thu, sau đó tổng hợp và xuất báo cáo doanh thu tổng hợp phục vụ cho công tác quản lý, đánh giá hoạt động của hệ thống.

Tổng thể, sơ đồ mô tả quá trình Admin quản lý toàn bộ vòng đời của dữ liệu đánh giá – từ việc tạo, xem, xóa cho đến khai thác dữ liệu để lập báo cáo. Các luồng dữ liệu giúp đảm bảo thông tin luôn được cập nhật, lưu trữ và sử dụng hợp lý trong hệ thống.

3.Sơ đồ ERD
a.Mức quan niệm


Hình 8: Sơ đồ ERD mức quan niệm

Phân tích sơ đồ ERD – Quan niệm:
- (Người dùng - Giỏ hàng): Một người dùng có nhiều giỏ hàng, 1 giỏ hàng thuộc về 1 người dùng.
- (Người dùng - Đơn hàng): 1 người dùng có nhiều đơn hàng, 1 đơn hàng thuộc về 1 người dùng.
- (Người dùng - Đánh giá): 1 người dùng có thể viết nhiều đánh giá, 1 đánh giá thuộc về 1 người dùng. 
- (Danh mục - Sản phẩm): 1 danh mục có nhiều sản phẩm, 1 sản phẩm thuộc về 1 danh mục.
- (Sản phẩm - Đánh giá): 1 sản phẩm có nhiều đánh giá, 1 đánh giá thuộc về 1 sản phẩm.
- (Sản phẩm - Giỏ hàng): 1 sản phẩm có thể nằm trong nhiều giỏ hàng, 1 giỏ hàng có thể có nhiều sản phẩm. 
- (Sản phẩm - Chi tiết đơn hàng): 1 sản phẩm có thể xuất hiện trong nhiều đơn, 1 đơn có thề có nhiều sản phẩm.
- (Đơn hàng - Chi tiết đơn hàng): 1 đơn hàng có nhiều dòng chi tiết, 1 dòng chi tiết thuộc về 1 đơn hàng.
- (Đơn hàng - Thanh toán): 1 đơn hàng có 1 thanh toán, 1 thanh toán thuộc về 1 đơn hàng. 
- (Giảm giá - Đơn hàng): 1 giảm giá có thể áp dụng cho nhiều đơn hàng, 1 đơn hàng có thể áp nhiều mã giảm giá.

b.Mức logical


Hình 9: Sơ đồ ERD mức logical

c.Mức vật lý

Hình 10: Sơ đồ ERD mức vật lý

4.Thiết kế cơ sở dữ liệu
4.1.Thiết kế cơ sở dữ liệu vật lý
Các thực thể:
-Users (Người dùng): UserID (PK), UserName, Password, Email, PhoneNumber, Address, Role (customer/admin/staff), Status (active/inactive), CreatedAt
-Products (Sản phẩm): ProductID (PK), Name, Description, Price, CategoryID (FK → Categories), StockQuantity, Weight, Dimensions, IsFeatured, CreatedAt,  UpdatedAt, ImageUrl
-Categories (Danh mục sản phẩm): CategoryID (PK), CategoryName, ParentCategoryID (FK → Categories), Description, ImageUrl
-Cart (Giỏ hàng): CartID (PK), UserID (FK → Users), ProductID (FK → Products), Quantity, CreatedAt
-Orders (Đơn hàng): OrderID (PK), UserID (FK → Users), OrderDate, TotalAmount, Status, ShippingAddress, PaymentMethod, PaymentStatus, DeliveryDate
-Order_Items (Chi tiết đơn hàng): OrderItemID (PK), OrderID (FK → Orders), ProductID (FK → Products), Quantity, Price, Discount, TotalPrice
-Payments (Thanh toán): PaymentID (PK), OrderID (FK → Orders), PaymentMethod, PaymentDate, PaymentStatus
-Discounts (Mã giảm giá): DiscountID (PK), Code, DiscountType, Value, MinOrderValue, MaxDiscount, StartDate, EndDate, IsActive, OrderID (FK → Orders)
-Reviews (Đánh giá sản phẩm): ReviewID (PK), ProductID (FK → Products), UserID (FK → Users), Rating, Comment, CreatedAt.
Từ các thực thể trên, tiến hành xây dựng các bảng dữ liệu:

-Bảng Users (người dùng): Mỗi thực thể tương ứng với 1 User.

Table 3: Users (Người dùng)
Các thuộc tính	Ý Nghĩa	Kiểu dữ liệu	Độ dài	Ghi chú
UserID	Mã người dùng	Varchar	255	Khóa chính
UserName	Họ và tên	Varchar	50	
Password	Mật khẩu	Varchar	255	
Email	Email	Varchar	100	
phoneNumber	Số điện thoại	Varchar	15	
Address	Địa chỉ	Text		
Role	Phân loại người dùng	Enum(‘customer’,’admin’,’staff’)		
Status		Enum(‘active’,’inactive’)		
createdAt	Ngày đăng kí	Datetime		
-Bảng product (Sản phẩm): Mỗi thực thể tương ứng với 1 sản phẩm
Table 4: Product (Sản Phẩm)
Các thuộc tính	Ý nghĩa	Kiểu dữ liệu	Độ dài	Ghi Chú
ProductID	Mã sản phẩm	Varchar	20	Khóa chính
Name	Tên sản phẩm	Varchar	100	
Description	Mô tả sản phẩm	Text		
Price	Giá bán	Decimal (10,2)		
CategoryID	ID danh mục sản phẩm	Varchar	20	Khóa ngoại
StockQuanity	Số lượng tồn kho	Int	11	
Weight	Trọng lượng sản phẩm	Decimal (10,2)		
Dimensions	Kích thước sản phẩm	Varchar	50	
Isfeatured	Phân loại sản phẩm có nổi bật hay không	Tinyint	1	
CreatedAt	Ngày tạo sản phẩm	Datetime		
UpdateAt	Ngày cập nhật sản phẩm	Datetime		
ImageUrl	Hình ảnh sản phẩm	Varchar	255	

-Bảng Categories (Danh mục sản phẩm): Mỗi thực thể tương ứng với 1 danh mục sản phẩm
Các thuộc tính	Ý nghĩa	Kiểu dữ liệu	Độ dài	Ghi chú
CategoryID	Mã loại sản phẩm	Varchar	20	Khóa chính
CategoryName	Tên loại sản phẩm	Varchar	50	
ParentCategoryID		Varchar	20	
Description	Tên các danh mục sản phẩm	Text		
ImageUrl	Ảnh sản phẩm	Varchar	255	
Table 5: Categories (Danh mục sản phẩm)
-Bảng Orders (Thông tin các đơn hàng): Mỗi thực thể tương ứng với 1 thông tin đơn hàng
Các thuộc tính	Ý nghĩa	Kiểu dữ liệu	Độ dài	Ghi chú
OrderID	Mã đơn hàng	Varchar	20	Khóa chính
UserID	Mã người dùng	Varchar	55	Khóa ngoại
OrderDate	Ngày đặt hàng	Datetime		
TotalAmount	Tổng giá trị đơn hàng	Decimal (10,2)		
Status	Trạng thái đơn hàng	Enum(‘pending’,’complete’,’canceled’)		
ShippingAddress	Địa chỉ giao hàng	Text		
PaymentMethod	Phương thức thanh toán	Enum(‘cash’,’credit_card’,’paypal’)		
PaymentStatus	Trạng thái thanh toán	Enum(‘pending’,’paid’,failed’)		
DeliveryDate	Ngày giao hàng dự kiến	Datetime		
Table 6: Orders (Thông tin các đơn hàng)
-Bảng Order_items (Chi tiết đơn hàng): Mỗi thực thể tương ứng với 1 chi tiết đơn hàng
Các thuộc tính	Ý nghĩa	Kiểu dữ liệu	Độ dài	Ghi chú
OrderitemID	Mã chi tiết đơn hàng	Varchar	20	Khóa chính
OrderID	Mã đơn hàng	Varchar	20	Khóa ngoại
ProductID	Mã sản phẩm	Varchar	20	Khóa ngoại
Quantity	Số lượng sản phẩm	Int (11)		
Price	Giá sản phẩm tại thời điểm mua	Decimal (10,2)		
Disscount	Giảm giá	Decimal (10,2)		
TotalPrice	Tổng giá trị sau giảm giá	Decimal (10,2)		
Table 7: Order_items (Chi tiết đơn hàng)
-Bảng cart (Giỏ hàng): Mỗi thực thể tương ứng với 1 giỏ hàng của từng người
Các thuộc tính	Ý nghĩa	Kiểu dữ liệu	Độ dài	Ghi chú
CartID	Mã giỏ hàng	Int (11)		Khóa chính
UserID	Mã người dùng	Varchar	255	Khóa ngoại
ProductID	Mã sản phẩm	Varchar	20	Khóa Ngoại
Quantity	Số lượng sản phẩm	Int (11)		
CreatedAt	Ngày thêm vào giỏ hàng	Datetime		
Table 8: cart (Giỏ hàng)
-Bảng payments (Thanh toán): Mỗi thực thể tương ứng với 1 lần thanh toán
Các thuộc tính	Ý nghĩa	Kiểu dữ liệu	Độ dài	Ghi chú
PaymentID	Mã thanh toán	Int (11)		Khóa chính
OrderID	Mã đơn hàng	Varchar	20	Khóa ngoại
PaymentMethod	Phương thức thanh toán	Enum(‘cash’,’credit_cart’,’paypal’)		
PaymentDate	Ngày thanh toán	Datetime		
PaymentStatus	Trạng thái thanh toán	Enum(‘pending’,’completed’,‘failed’)		
Table 9: payments (Thanh toán)
-Bảng Disscounts ( Mã giảm giá): Mỗi thực thể tương ứng với 1 mã giảm giá
Các thuộc tính	Ý nghĩa	Kiểu dữ liệu	Độ dài	Ghi chú
DiscountID	ID mã giảm giá	Int (11)		Khóa chính
Code	Mã giảm giá	Varchar		
DiscountType	Loại giảm giá (percentage hoặc fixed)	Enum(‘percentage’,’fixed’)		
Value	Giá trị giảm giá(giảm giá cố định hoặc phần trăm)	Decimal (10,2)		
MinOrderValue	Giá trị tối thiểu để áp dụng giảm giá	Decimal (10,2)		
MaxDiscount	Mức giảm giá tối đa	Decimal (10,2)		
StartDate	Ngày bắt đầu áp dụng	Datetime		
EndDate	Ngày kết thúc áp dụng	Datetime		
IsActive	Trạng thái kích hoạt giảm giá	Tinyint (1)		
OrderID	Mã đơn hàng(Nếu giảm giá cho đơn hàng cụ thể)	Varchar	20	Khóa ngoại
Table 10: Disscounts (Mã giảm giá)
-Bảng Reviews (Đánh giá): Mỗi thực thể tương ứng với 1 bài review
Các thuộc tính	Ý nghĩa	Kiểu dữ liệu	Độ dài	Ghi chú
ReviewID	Mã đánh giá	Varchar	20	Khóa chính
ProductID	Mã sản phẩm	Varchar	20	Khóa ngoại
UserID	Mã người dùng	Varchar	255	Khóa ngoại
Rating	Đánh giá	Int (11)		
Comment	Bình luận của khách hàng	Text		
CreatAt	Thời gian đánh giá	Datetime		
Table 11: Reviews (Đánh giá)

























