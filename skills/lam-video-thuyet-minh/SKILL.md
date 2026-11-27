---
name: lam-video-thuyet-minh
description: Làm trọn một video thuyết minh tiếng Việt từ phim hoạt hình / phim ngắn Trung Quốc trên Douyin, Bilibili — chọn đề có số liệu, dò xem kênh Việt nào làm chưa, xin phép tác giả, tải video, tách tiếng, nghe chữ Trung, dịch, đọc giọng CapCut, làm mờ chữ Trung, thêm nhạc nền, dựng ra mp4 kèm phụ đề vàng và bìa. Dùng khi người dùng muốn làm kênh review / thuyết minh phim Trung Quốc, đưa một link Douyin / Bilibili và muốn ra video tiếng Việt, hoặc hỏi «làm video thuyết minh», «lồng tiếng phim Trung», «mạn kịch thuyết minh».
---
# Làm video thuyết minh phim Trung Quốc

Việc chia làm hai nửa. **Bạn** (trợ lý) gọi HG Trend: tìm đề, lấy link tải, đọc giọng, làm nhạc; bạn tự dịch lời, viết tiêu đề, chọn bìa. **Máy của
người dùng** chạy bộ mã công khai `phim-thuyet-minh` (tách tiếng, nghe chữ, làm mờ, dựng) — không cần khoá nào. Bước nào cần bạn thì máy ghi một
**phiếu** `CAN_*.json` trong thư mục tập rồi dừng với mã thoát 3: đọc phiếu, làm đúng việc ghi trong đó, rồi chạy lại đúng bước đó.

Dùng kết nối `hgtrend`: `tim_cong_cu` (tìm công cụ, 0 token) · `xem_cong_cu` (tham số và giá, 0 token) · `chay_cong_cu` (chạy thật, trừ token). Công cụ nào chưa ghi tham số ở dưới thì `xem_cong_cu` trước; đừng đoán tên tham số.

## Chuẩn bị máy (một lần)

```
git clone https://github.com/hgtrend/phim-thuyet-minh && cd phim-thuyet-minh
python3 -m pip install -r requirements.txt      # cần Python 3.10+ và ffmpeg (macOS: brew install ffmpeg · Ubuntu: sudo apt install ffmpeg)
python3 -m ptm trang-thai --tap T01_thu         # chạy được là xong
```

Các tập nằm ở `./tap/<tên tập>/` (đổi bằng biến `PTM_GOC`). Tên tập chỉ dùng chữ không dấu, số, `_`, `-` (vd `T01_van_chi_lac`). Xem tập đang ở
bước nào, còn phiếu nào chờ: `python3 -m ptm trang-thai --tap <tên tập>`. Máy chạy chậm nhất ở bước tách tiếng (không có card đồ hoạ: khoảng
2–3 lần độ dài video) — báo người dùng trước.

## Giá một tập (ước, để báo trước)

| Việc | Món | Giá |
|---|---|---|
| Lấy link tải một video | «Lấy link tải video Douyin, Bilibili» `hgtaivid` | ~5–11 token |
| Đọc lời một tập 5 phút (khoảng 1.500–2.500 ký tự) | «Đọc lời bằng giọng CapCut» `hggiong` | ~30–90 token mỗi lượt (30 token / 2.000 ký tự) |
| Nhạc nền, mỗi bài 30 giây | «Làm nhạc nền không lời» `hgnhac` | ~208–832 token mỗi lượt (mỗi bài ~208 token) |
| Tìm đề (bảng hot, tìm theo từ khoá) | kỹ năng de-tai-tu-trung-quoc | xem kỹ năng đó |

Nhạc là phần đắt nhất: người dùng có nhạc riêng (đã có quyền dùng) thì dùng nhạc của họ. **Rẻ thì chạy luôn, nói giá ngay đầu câu trả lời.** Cộng token mọi lượt của yêu cầu theo mức cao của khoảng giá. Tổng không quá 200 token: gọi `chay_cong_cu` luôn, không cần hỏi; **dòng đầu của câu trả lời** nói đã chạy gì và lượt này tốn bao nhiêu. Tổng trên 200 token: **chưa chạy** — nêu số lượt, tổng token và **chờ đồng ý**.

## 1. Chọn đề — bốn thước

Người dùng chưa có phim thì cùng chọn. Chấm mỗi bộ phim ứng viên theo **bốn thước** rồi bày bảng, để **người dùng chọn**:

1. **Bên Trung đang lên không** — tìm theo từ tiếng Trung (vd «动态漫» hoạt hình động, «漫剧» mạn kịch, «短剧» phim ngắn, «古风动漫» cổ trang) bằng
   `hgerlg6i` (Douyin) / `hgaut3zn` (Bilibili); bảng hot `hgdyxi33`, `hg34h5nz`. Đọc lượt thích / lượt xem, ngày đăng, số tập, đã ra hết chưa
   (cách đọc kết quả: kỹ năng de-tai-tu-trung-quoc).
2. **Người Việt có xem thể loại này không** — lượt xem gần đây của các kênh Việt cùng thể loại (kỹ năng de-tai-youtube: tìm «thuyết minh hoạt
   hình trung quốc», «review phim hoạt hình», đọc mức xem thường của kênh).
3. **Đã có kênh Việt làm bộ này chưa** — máy dò: `python3 -m ptm do-trung --tap <tập> --ket-qua lay_link.json --bien-the "<tên Hán-Việt>|<tên dịch nghĩa>"`
   (bạn dịch tên bộ: Hán-Việt + nghĩa). Ra 🔴 ĐỎ = có rồi, bỏ; 🟡 VÀNG = mở các link trong phiếu `00_do_trung/PHIEU_DO_TRUNG.md` xem.
4. **Xin phép được không** — tác giả có cách liên hệ không (`tac_gia` của món lấy link: `link_kenh`, `gioi_thieu_kenh`); Bilibili ghi người
   đăng chỉ «đăng lại» (`nguoi_dang_tu_lam` = false) thì tác giả gốc là người khác, khó xin hơn.

Bảng: tên bộ (tiếng Trung + nghĩa) · thước 1 (con số) · thước 2 (con số) · thước 3 (xanh / vàng / đỏ) · thước 4 (có / khó). Nói bạn nghiêng về
bộ nào, vì con số nào; không quyết thay.

## 2. Lấy video + dò trùng + xin phép

```
chay_cong_cu(ma="hgtaivid", tham_so={"link": "<link Douyin / Bilibili>"})
```

Lưu **nguyên kết quả** vào tệp (vd `lay_link.json`) rồi chạy, theo thứ tự:

```
python3 -m ptm do-trung --tap <tập> --ket-qua lay_link.json --bien-the "<tên Việt 1>|<tên Việt 2>" --kenh-minh "<kênh của người dùng>"
python3 -m ptm nhan --tap <tập> --ket-qua lay_link.json
python3 -m ptm xin-phep --tap <tập> --kenh "<kênh của người dùng>" --ten-ban "<tên người dùng>"
```

Link tải hết hạn sau vài giờ: lấy link rồi chạy «nhan» ngay. Video nhiều phần trên Bilibili: thêm `"phan": N` ở món lấy link.

**Xin phép tác giả — nhắc, không chặn.** Máy soạn thư tiếng Trung + bản tiếng Việt ở `00_xin_phep/THU.md` kèm chỗ liên hệ. Nói người dùng
**tự gửi** (nhắn tin trên Douyin / Bilibili, hoặc email nếu tác giả ghi); bạn không tự gửi. Gửi xong ghi lại: `python3 -m ptm xin-phep --tap <tập>
--trang-thai da_gui` · tác giả đồng ý: `--trang-thai dong_y --bang-chung <ảnh chụp>`. Chưa có đồng ý thì nhắc một lần trước khi đăng: kênh có thể
bị báo vi phạm bản quyền; quyết định là của người dùng.

## 3. Tách tiếng, nghe chữ, dịch

```
python3 -m ptm tach-tieng --tap <tập>
python3 -m ptm nghe --tap <tập>          # dừng với phiếu 03_dich/CAN_DICH.json
```

Phiếu dịch ghi luật dịch và tệp phải điền (`03_dich/cau.tsv`, cột 4 «vi»). Dịch **từng câu**, giữ nguyên số dòng và mốc giờ: lời thuyết minh tự
nhiên, đúng độ dài phiếu cho phép (số từ ≈ số giây × 5), tên người / địa danh đọc Hán-Việt và **giữ một cách gọi suốt bộ**, không để sót chữ Hán.
Bộ nhiều tập: ghi bảng tên + xưng hô vào tệp (vd `tap/bo/<ten_bo>.md`) rồi chạy `nghe --bo <tệp>` các tập sau. Điền xong chạy lại «nghe».

## 4. Đọc giọng

```
python3 -m ptm giong --tap <tập>         # dừng với phiếu 04_giong/CAN_DOC.json (các lô, mỗi lô ≤ 60 câu, ≤ 6.000 ký tự)
```

Với **từng lô** trong phiếu: `chay_cong_cu(ma="hggiong", tham_so={"cau": [<đúng các câu của lô, đúng thứ tự>], "giong": "nu-de-thuong"})`, lưu
kết quả vào tệp rồi `python3 -m ptm giong --tap <tập> --nhan <tệp kết quả> --lo <số lô>`. Kết quả có `chua_xong`: gọi lại `hggiong` với
`{"ma_viec": [...]}` (0 token), nhận như trên. Có `hong` / `cau_nguon_khong_nhan`: chạy lại `giong`, máy ra phiếu mới chỉ gồm các câu còn thiếu. Đủ tệp thì chạy lại `giong`.
Phiếu `04_giong/CAN_RUT_GON.json`: các câu đọc dài hơn khe — viết lại **ngắn hơn** trong `cau.tsv` (dưới số từ phiếu ghi, giữ ý), chạy lại `giong`
(máy chỉ đưa các câu đã sửa đi đọc lại). Giọng CapCut hay đọc sai số, chữ viết tắt: viết thành chữ («2tr» → «hai triệu»).

## 5. Làm mờ chữ Trung, nhạc, dựng

```
python3 -m ptm mo-chu --tap <tập>
python3 -m ptm nhac --tap <tập>          # phiếu 06_nhac/CAN_NHAC.json nếu thiếu nhạc cho một không khí
python3 -m ptm dung --tap <tập>
python3 -m ptm kiem --tap <tập>
```

Nhạc: phiếu ghi mỗi không khí cần một lời tả tiếng Anh. Hỏi người dùng: dùng nhạc riêng (chép tệp vào `06_nhac/kho/<không khí>_01.mp3`), hay làm
bằng `hgnhac` (`{"mo_ta": "<lời tả trong phiếu>", "so_bai": 1}`, tải `bai[].link` về đúng tên phiếu ghi — nêu giá trước), hay bỏ nhạc
(`nhac --khong-nhac`). Có nhạc rồi chạy lại `nhac --giu-cue`. Xong «dung» ra `07_out/<tập>_final.mp4` + 3 khung kiểm `07_out/khung_kiem/`: **mở xem** 3 khung (chữ Trung đã mờ, phụ đề
đọc được). «kiem» ra `07_out/KIEM.md`: mục đỏ thì sửa đúng bước rồi chạy lại từ bước đó.

## 6. Tiêu đề, bìa

```
python3 -m ptm bia --tap <tập>           # phiếu 08_dang/CAN_TIEU_DE.json + 6 khung ứng viên ở 08_dang/bia_ungvien/
```

Mở xem 6 khung, chọn khung rõ mặt, nhiều màu, không chữ Trung. Làm đúng luật trong phiếu (tên phim tiếng Việt, 3 ý ngắn 4–8 từ người lạ đọc là
hiểu, mô tả có dòng ghi tác giả gốc + link video gốc, 8 thẻ, chữ bìa, số khung chọn), ghi vào `08_dang/de_xuat.json` như phiếu dặn, rồi chạy lại
`python3 -m ptm bia --tap <tập>` (muốn đổi: `--chon <số khung> --chu "<dòng 1>|<dòng 2>" --tieu-de <1–3>`). Mở xem `08_dang/bia_final.png`
(video dọc: bìa ngang giữ trọn khung bên phải, chữ bên trái; máy làm thêm `08_dang/bia_doc.png` 1080×1920 cho Shorts — mở xem cả hai).
Đăng lên YouTube là việc của người dùng; nhắc lại trạng thái xin phép (`python3 -m ptm xin-phep --tap <tập> --xem`).

- Kết quả chỉ có `loi`, không có `ket_qua`: chưa trừ token. Sai tên tham số hay dạng giá trị thì sửa và gọi lại **đúng lượt đó** một lần; thiếu thông tin của người dùng, hết token, nguồn bận thì dừng và báo.
- Có `ket_qua` là **đã trừ token**, kể cả khi thiếu phần. Phần nằm trong `phan_tam_thieu`: nói «lần này không lấy được». Danh sách rỗng mà không nằm trong `phan_tam_thieu`: nói «không thấy trong phần đã lấy». Không nói thành «không có».
- Mọi lượt chạy thêm sau khi đã có kết quả (chạy lại, đổi từ khoá, đổi công cụ, thêm phần tuỳ chọn): nêu giá và **chờ đồng ý**.

## Trả lời người dùng

Sau mỗi chặng (chọn đề · có video gốc · có lời dịch · có giọng · có video thành phẩm): nói đã xong gì, tốn bao nhiêu token, việc kế tiếp. Phiếu cần
người dùng quyết (gửi thư xin phép, chọn nhạc, chọn tiêu đề) thì hỏi đúng một câu. Không hứa lượt xem, không nói «đăng là an toàn bản quyền».
