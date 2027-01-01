# 字帖 luyện viết

Trang tạo phiếu luyện viết chữ Hán để in khổ A4: https://hvthinh2512-art.github.io/zi-tie/

- Nhập chữ hoặc tải file Excel từ vựng (cột Bài, Loại, Chữ Hán, Pinyin…), chọn Bài.
- Ô 田字格, 米字格, 回宫格 hoặc ô vuông; hàng thứ tự nét, chữ mẫu, chữ mờ để tô.
- Pinyin (theo file hoặc tự điền) và âm Hán Việt, sửa được từng chữ.
- In trực tiếp hoặc tải PDF. File Excel chỉ được đọc trong trình duyệt, không gửi đi đâu.

## Nguồn dữ liệu

- Thứ tự nét: [hanzi-writer-data](https://github.com/chanind/hanzi-writer-data) (Make Me a Hanzi), giấy phép Arphic Public License, xem `ARPHICPL.TXT`. Thư mục `data/s*.json` chỉ giữ phần `strokes`.
- Âm Hán Việt (`data/hv.json`): đầu mục Hán Việt tự điển của Thiều Chửu, bổ sung bảng phiên âm cộng đồng, lấy từ [chinese-hanviet-cognates](https://github.com/ryanphung/chinese-hanviet-cognates).
- Thư viện: pinyin-pro, SheetJS, jsPDF; font dự phòng LXGW WenKai.
