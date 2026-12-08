# CÓ GÌ MỚI — DATA REPORT

> **App đọc file này** để hiện mục *"Có gì mới"* trong hộp thoại cập nhật (`_doc_co_gi_moi` trong `server.py`).
> Nó đọc **đúng bản file nằm ở tag của bản mới** trên GitHub, nên **phải sửa file này TRƯỚC lần push phát hành**.
>
> Luật viết (Đại Ca chốt 26/09/2026):
> - **Chỉ ghi TÍNH NĂNG** người dùng thấy được khi làm việc (màn hình mới, báo cáo mới, nút mới, lỗi họ từng gặp đã sửa).
> - Thay đổi phía **hệ thống / code / cách thông báo cập nhật** ⇒ **KHÔNG kể chi tiết**, gộp thành đúng MỘT dòng
>   `- Cập nhật hệ thống`. Bản chỉ có loại này thì mục đó chỉ có dòng ấy.
> - Mỗi bản một mục `## vX.Y.Z`, **mới nhất ở trên**. Số bản phải khớp `version.txt` của lần phát hành đó.
> - Mỗi dòng bắt đầu bằng `- ` là **một thay đổi**. Viết cho **nhân viên** đọc: nói cái họ thấy, không nói tên hàm/biến.
>   Mở đầu bằng **tên màn hình / báo cáo** (vd *"Nhật ký chung: …"*), nói **việc họ làm được**. ⛔ Đừng dùng chữ kiểu
>   *"thật / giả"*, *"để trống thật"*, *".xlsx thật"* — người đọc không hiểu (Đại Ca nhắc 28/09/2026).
> - ⚠️ App đọc file này **tại tag** của bản mới ⇒ phát hành rồi mới sửa câu thì **phải ra bản kế tiếp** mới có tác dụng.
> - Tối đa ~5 dòng mỗi bản. App gộp mọi bản người dùng nhảy qua, **bỏ dòng trùng** (nên "Cập nhật hệ thống" chỉ hiện
>   một lần), hiện tối đa 8 dòng, dư thì ghi "… và N thay đổi khác".
> - Dòng không bắt đầu bằng `- ` (như khối ghi chú này) app bỏ qua.

## v2.1.19
- Xuất Excel: bấm là hiện ngay hộp tiến trình (Lấy số liệu → Dựng bảng → Ghi file Excel) kèm đồng hồ, không còn phải chờ mà không biết có đang xuất hay không
- Nhập xuất tồn nhà hàng (BC016) và Nhập xuất tồn hao hụt (BC020): xuất Excel ngay sau khi Xem nhanh hơn hẳn — dùng lại số vừa xem, không phải tính lại
- Nhập xuất tồn nhà hàng: cột Đầu kỳ không còn bị kéo rộng bất thường

## v2.1.18
- Nhập xuất tồn hao hụt (giá trị) — BC020 mới: báo cáo theo đúng mẫu 5.7.1 của iPOS — nhập, xuất, tồn phần mềm, tồn thực tế và bồi thường hao hụt từng mặt hàng theo kho
- Nhập xuất tồn hao hụt: lọc theo Kho, Nhóm hàng, Hàng hoá, Nhóm công việc, Công việc, Loại hàng; gom theo Kho hoặc Kho → Loại hàng; ô "Hao hụt cho phép (%)" mặc định 2%
- Báo cáo tài chính: ô chọn báo cáo dời lên hàng tab trên cùng, hàng điều kiện rộng chỗ hơn

## v2.1.17
- Nhập xuất tồn nhà hàng (BC016): thêm cột Tồn phần mềm, Tồn thực tế, Chênh lệch hao hụt, Hao hụt cho phép, Bồi thường — tính như báo cáo 5.7.1 của iPOS
- Nhập xuất tồn nhà hàng: ô "Hao hụt cho phép (%)" trong Bộ lọc nâng cao, mặc định 2%
- Nhập xuất tồn nhà hàng: mã hàng gõ khác chữ hoa / chữ thường không còn bị tách thành 2 dòng

## v2.1.16
- Báo cáo bán hàng (Doanh thu nguyên) — BC019 mới: tiền hàng từng đơn vị chia theo từng nguồn đơn (GrabFood, ShopeeFood…), mỗi nguồn một cột
- Báo cáo bán hàng (Doanh thu nguyên): chọn thêm cột Doanh thu, Chiết khấu, Tổng tiền… bằng nút Cấu hình cột; nút Gồm / Bỏ kho tổng
- Danh sách báo cáo: thẻ BC018, BC019 có dòng "Cách tính" cho biết số liệu lấy theo công thức nào

## v2.1.15
- Doanh thu thuần theo chi nhánh (BC018): thêm nút Tháng / Ngày — chọn Ngày để xem mỗi ngày một cột (tối đa 2 tháng)

## v2.1.14
- Báo cáo tài chính: ô "Loại trừ đơn vị" trong Bộ lọc nâng cao — chọn các đơn vị muốn bỏ ra, khỏi phải tick từng đơn vị còn lại
- Nhập xuất tồn (BC016) và Báo cáo bán hàng (BC017): ô "Loại trừ kho" — bỏ ra các kho không muốn xem / xuất
- Báo cáo tài chính: nút "Chọn tất cả" ở mọi ô lọc chọn nhiều

## v2.1.13
- Bán hàng theo nguồn đơn (BC015): lọc theo Nguồn đơn — chọn một hay nhiều nguồn (GrabFood, ShopeeFood…), có mục "Không có nguồn đơn"
- Bán hàng theo nguồn đơn (BC015): không còn cộng phiếu xuất điều chuyển nội bộ vào số bán hàng
- Nhập xuất tồn nhà hàng (BC016): lọc theo Kho và theo Hàng hoá

## v2.1.12
- Báo cáo tài chính: thêm báo cáo BC018 Doanh thu thuần theo chi nhánh — từng chi nhánh theo tháng, cộng theo khu vực, xuất Excel được
- BC018: lọc theo Khu vực, và chọn "Bỏ bán nội bộ" để xem riêng doanh thu bán ra ngoài
- Ô Thời gian (mọi báo cáo và danh sách chứng từ): chọn được từ tháng đến tháng — bấm tháng đầu rồi tháng cuối, xem 1 tháng thì bấm 2 lần vào tháng đó; hai khung lịch bấm qua lại riêng từng khung

## v2.1.11
- Đối chiếu điều chuyển: xuất Excel nhanh hơn hẳn (1 tuần từ khoảng 4 phút còn khoảng 10 giây)

## v2.1.10
- Danh sách chứng từ: nút Cấu hình cột có thêm nhóm "Cột thêm" — tick để hiện cột lấy thêm từ iPOS (Ghi chú, Số lượng, Nguồn đơn, Sản phẩm, Nhóm hàng, Nhà cung cấp…), mặc định ẩn
- Xuất Excel danh sách chứng từ có luôn các cột thêm đang hiện

## v2.1.9
- Trang chủ: thêm khối Thao tác nhanh — ghim màn hình, báo cáo hay dùng để bấm mở ngay
- Tìm màn hình: bấm Ctrl+F (hoặc ô Tìm màn hình trên cùng) rồi gõ tên hoặc mã báo cáo để mở nhanh, gõ không dấu được
- Báo cáo tài chính (quản trị): ô Đơn vị lọc nhanh theo tài khoản quản lý, tick chọn tất cả một lần

## v2.1.8
- Bảng cân đối phát sinh: số dư đầu kỳ và cuối kỳ nằm đúng bên Nợ hoặc Có theo kiểu số dư khai trong danh mục tài khoản

## v2.1.7
- Nhập xuất tồn nhà hàng: cột Xuất kho công cụ dụng cụ đứng ngay cạnh cột Xuất hủy

## v2.1.6
- Cột trái: Điểm sử dụng và Phân quyền gộp vào nhóm Hệ thống ở cuối cột
- Trang chủ: thêm ô tổng hợp hạn bảo trì điểm sử dụng, bấm vào ô để mở danh sách đã lọc sẵn

## v2.1.5
- Điểm sử dụng: thêm bộ lọc theo hạn bảo trì — Hết hạn · Dưới 30 ngày · Hơn 30 ngày · Chưa điền hạn
- Điểm sử dụng: điểm hết hạn hôm nay hiện chữ đỏ, cột "Còn" không còn bị cắt chữ

## v2.1.4
- Thêm danh sách điểm sử dụng
- Cập nhật hệ thống

## v2.1.3
- Thêm danh sách điểm sử dụng
- Cập nhật hệ thống

## v2.1.2
- Các màn danh sách chứng từ: cột ghim sát lề phải nay nằm sát mép bảng khi cuộn ngang tới cuối, không còn hở một khe nhỏ

## v2.1.1
- Báo cáo TC: thêm BC017 Báo cáo bán hàng — xem theo đơn vị, theo ngày hoặc theo nguồn đơn, từng dòng hàng hoặc chỉ dòng tổng, để đối chiếu doanh thu
- Sổ nhật ký chung, Sổ chi tiết tài khoản, Sổ tiền mặt & ngân hàng, Bán hàng theo nguồn đơn, Nhập xuất tồn: nút Cấu hình cột để thêm / bớt cột, xuất Excel đúng các cột đang hiện
- Các màn danh sách chứng từ: ghim cột bất kỳ sát lề trái hoặc phải, cuộn ngang cột đó vẫn đứng yên
- Các màn danh sách chứng từ: bấm đúp mép phải tiêu đề cột để cột vừa khít nội dung, hoặc bấm "Vừa khít tất cả cột"
- Sổ tiền mặt & ngân hàng: bấm sang trang một lần là chuyển, không phải bấm hai lần

## v2.1.0
- Mở ứng dụng nhanh hơn hẳn, không cần Internet để tải giao diện — không còn màn trắng chờ 7–13 giây
- Nhật ký chung: bấm Hủy xuất hiện hộp hỏi giữa màn; trong lúc hỏi việc xuất tạm dừng, chọn Không là xuất tiếp
- Nút Tải lại: kiểm lại quyền và nạp lại giao diện, không tự lọc số liệu; quyền vừa bị đổi thì tự đăng xuất để đăng nhập lại
- Cột bên trái: mỗi danh sách chứng từ có biểu tượng riêng, dễ nhận ra
- Màn đăng nhập: số phiên bản hiện nổi màu xanh, dễ nhìn; không còn bật khung Google Dịch ở góc màn hình
- Cập nhật hệ thống

## v2.0.9
- Mở ứng dụng nhanh hơn hẳn, không cần Internet để tải giao diện — không còn màn trắng chờ 7–13 giây
- Nhật ký chung: bấm Hủy xuất hiện hộp hỏi giữa màn; trong lúc hỏi việc xuất tạm dừng, chọn Không là xuất tiếp
- Nút Tải lại: kiểm lại quyền và nạp lại giao diện, không tự lọc số liệu; quyền vừa bị đổi thì tự đăng xuất để đăng nhập lại
- Cột bên trái: mỗi danh sách chứng từ có biểu tượng riêng, dễ nhận ra
- Màn đăng nhập: số phiên bản hiện nổi màu xanh, dễ nhìn; không còn bật khung Google Dịch ở góc màn hình
- Cập nhật hệ thống

## v2.0.8
- Nhật ký chung: bấm Hủy xuất là dừng ngay, thư mục xuất không còn thoáng hiện file đang làm dở
- Xuất Excel: nếu file cùng tên đang mở trong Excel, app báo rõ cần đóng file đó rồi xuất lại

## v2.0.7
- Nhật ký chung: hộp xuất Excel hiện số dòng đã ghi, tốc độ, thời gian đã chạy và thời gian còn lại
- Nhật ký chung: có nút Hủy xuất để dừng giữa chừng, không để lại file dở

## v2.0.6
- Nhật ký chung: xuất Excel có đồng hồ đếm ngược thời gian còn lại, thanh tiến trình chạy đúng phần trăm công việc
- Sửa lỗi thỉnh thoảng bị đăng xuất giữa chừng khi nhiều người mở app cùng lúc

## v2.0.5
- Màn đăng nhập mới: chia rõ 2 phần Máy chủ SQL và Tài khoản ứng dụng, chữ tiếng Việt hết
- Màn đăng nhập: bấm hình con mắt để xem lại mật khẩu vừa gõ
- Màn đăng nhập: các ô để trống sạch, không còn chữ mờ ví dụ dễ tưởng là đã điền sẵn

## v2.0.4
- Báo cáo tài chính: file Excel xuất ra giữ đúng mẫu đang xem — tiêu đề cột canh giữa, cột Chỉ tiêu canh trái

## v2.0.3
- Nhật ký chung: file Excel chi tiết có thêm 2 cột Mã mục chi phí và Tên mục chi phí
- Nhật ký chung: lọc ô trống ở cột Công việc, Tên đối tượng trong file Excel nay ra đủ dòng

## v2.0.2
- Sửa lỗi nhân viên không xuất được Excel ở Báo cáo tài chính (báo "Route chưa khai báo quyền")
- Ô lọc Đơn vị chỉ hiện các đơn vị bạn được xem
- Bỏ trống tài khoản ứng dụng khi đăng nhập thì báo ngay, không phải chờ
- Bị đăng xuất giữa chừng (đổi mật khẩu, bị khoá, đổi quyền) thì màn đăng nhập nói rõ lý do

## v2.0.1
- Cập nhật hệ thống

## v2.0.0
- Giao diện mới DATA REPORT: cột phân hệ bên trái, trang chủ, thanh lọc mới cho 9 màn danh sách
- Báo cáo tài chính xuất Excel (.xlsx) giống hệt mẫu đang xem: tiêu đề cột canh giữa, cột Chỉ tiêu canh trái, chữ cỡ 11
- Bảng danh sách: ẩn/hiện và kéo giãn cột; Excel xuất đúng các cột đang hiện
- Sửa ô Số chứng từ của Sổ tiền mặt & ngân hàng: gõ từng chữ bị lọc ra 0 dòng
- Sửa bảng chỉ hiện khoảng 87 dòng rồi trắng khi đổi qua lại giữa các màn
