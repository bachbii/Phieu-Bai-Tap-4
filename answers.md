# Bài làm PBT_04 — CSS Layout
**Họ tên:** Lê Duy Bách  
**Môn:** Web Development

---

## PHẦN A — ĐỌC HIỂU

### Câu A1 — 5 Loại Positioning

| Position | Vẫn chiếm chỗ trong flow? | Tham chiếu vị trí | Cuộn theo trang? | Use case |
|----------|---------------------------|-------------------|------------------|----------|
| `static` | Có | Không có tham chiếu (flow bình thường) | Có | Mặc định, không cần dùng gì đặc biệt |
| `relative` | Có | Chính nó (vị trí gốc của nó) | Có | Dịch chuyển nhẹ so với vị trí gốc, thường để làm "anchor" cho absolute con |
| `absolute` | Không | Nearest positioned ancestor | Có | Badge, tooltip, dropdown menu, popup |
| `fixed` | Không | Viewport (cửa sổ trình duyệt) | Không (luôn cố định) | Header dính, nút scroll-to-top, chat widget |
| `sticky` | Có | Gốc là flow bình thường, "dính" khi đến ngưỡng | Có (cho đến khi dính) | Sidebar dính, table header dính khi scroll |

**Câu hỏi thêm — Nearest positioned ancestor là gì?**

Khi dùng `position: absolute`, element sẽ tìm element cha gần nhất có `position` khác `static` (tức là `relative`, `absolute`, `fixed`, hoặc `sticky`). Element đó gọi là "nearest positioned ancestor".

- Nếu không có parent nào được đặt position → element sẽ tham chiếu `<body>` (thực chất là viewport ban đầu)
- Nếu có parent nào đó có `position: relative` → element absolute sẽ tham chiếu theo góc trái trên của parent đó

Ví dụ thực tế: Khi làm badge "HOT" trên card sản phẩm, mình set `position: relative` cho `.card` và `position: absolute` cho `.badge`. Lúc đó badge sẽ đặt theo góc của card, không phải theo trang.

---

### Câu A2 — Flexbox vs Grid: Dự đoán Layout

**Trường hợp 1:** `display: flex` + `flex: 1` cho 4 items
```
[  Item 1  ][  Item 2  ][  Item 3  ][  Item 4  ]
```
→ 4 items xếp ngang, chiều rộng đều nhau (mỗi cái chiếm 25% container). `flex: 1` có nghĩa là `flex-grow: 1`, các item sẽ chia đều phần còn lại.

**Trường hợp 2:** `flex-wrap: wrap` + `width: 45%` + `margin: 2.5%`
```
[  Item 1 (45%)  ] [  Item 2 (45%)  ]
[  Item 3 (45%)  ] [  Item 4 (45%)  ]
[  Item 5 (45%)  ] [  Item 6 (45%)  ]
```
→ Mỗi item rộng 45% + margin 2 bên 2.5% = tổng 50% → 1 hàng chứa 2 item. 6 items → 3 hàng, mỗi hàng 2 cột.

**Trường hợp 3:** `justify-content: space-between` + `align-items: center` + 3 items
```
[Item 1]          [Item 2]          [Item 3]
   ^--- dính trái    ^--- giữa         ^--- dính phải
```
→ 3 items: item đầu dính trái, item cuối dính phải, item giữa ở chính giữa. Tất cả được căn dọc vào giữa chiều cao container.

**Trường hợp 4:** Grid `200px 1fr 200px` + 3 items
```
[200px cố định] [phần còn lại] [200px cố định]
```
→ Cột 1 và 3 luôn 200px, cột 2 lấy phần còn lại (flexible). Đây là layout header/footer với sidebar kinh điển.

**Trường hợp 5:** Grid `repeat(3, 1fr)` + 7 items
```
[Item 1] [Item 2] [Item 3]
[Item 4] [Item 5] [Item 6]
[Item 7] [      ] [      ]
```
→ 7 items chia vào lưới 3 cột: hàng 1 có 3, hàng 2 có 3, hàng 3 chỉ có item 7 ở cột đầu tiên. 2 ô còn lại của hàng 3 trống.

---

## PHẦN C — SUY LUẬN

### Câu C1 — Flexbox vs Grid: Khi nào dùng gì?

**1. Navigation bar ngang (logo + menu + buttons)**
→ Dùng **Flexbox**

Navigation là 1 chiều (ngang), Flexbox rất phù hợp. Chỉ cần `display: flex; justify-content: space-between; align-items: center` là xong. Grid thì dư, vì không cần kiểm soát 2 trục độc lập.

**2. Lưới ảnh Instagram (3 cột đều nhau, số ảnh không biết trước)**
→ Dùng **Grid**

Lưới 2D với số item động là thế mạnh của Grid. `grid-template-columns: repeat(3, 1fr)` + `auto-fill` là đủ. Flexbox có thể làm nhưng phải tính toán width thủ công hơn.

**3. Layout blog: main content + sidebar**
→ Dùng **Grid**

Đây là layout 2 vùng rõ ràng trên cùng 1 hàng. Grid với `grid-template-columns: 1fr 300px` là lý tưởng nhất, rõ ràng, dễ responsive.

**4. Footer với 4 cột thông tin**
→ Có thể dùng **cả hai**, nhưng Grid tiện hơn

Nếu 4 cột đều nhau: `grid-template-columns: repeat(4, 1fr)`. Nếu cần align items trong mỗi cột (title + list links): dùng Flexbox column bên trong từng cột. Tức là Grid cho layout tổng, Flexbox cho bên trong mỗi cell.

**5. Card sản phẩm (ảnh trên, text giữa, nút dưới — nút luôn dính đáy)**
→ Dùng **Flexbox** (column direction)

Đây là layout 1 chiều (dọc). Dùng `display: flex; flex-direction: column` cho card, rồi `margin-top: auto` cho nút "Mua". Kỹ thuật này rất hay — auto margin sẽ đẩy nút xuống đáy dù content bên trên dài ngắn khác nhau.

---

### Câu C2 — Debug Flexbox

**Lỗi 1: Cards không đều chiều cao — nút "Mua" bị nhảy**

Nguyên nhân: `.card` không có flex direction column, nên `margin-top: auto` không hoạt động. Ngoài ra thiếu `height: 100%` hoặc `align-items: stretch`.

```css
/* Sửa: */
.card-container { display: flex; flex-wrap: wrap; align-items: stretch; }
.card { 
    width: 30%; 
    margin: 1.5%; 
    display: flex;          /* thêm */
    flex-direction: column; /* thêm */
}
.card img { width: 100%; }
.card h3 { font-size: 18px; }
.card .btn { 
    padding: 10px;
    margin-top: auto; /* thêm — đẩy nút xuống đáy */
}
```

**Lỗi 2: Items không nằm giữa cả ngang lẫn dọc**

Nguyên nhân: `display: flex` tạo ra flex container nhưng không có `justify-content` và `align-items`. Mặc định cả hai là `flex-start` nên item dính góc trái trên.

```css
/* Sửa: */
.hero {
    height: 100vh;
    display: flex;
    justify-content: center; /* thêm — căn giữa ngang */
    align-items: center;     /* thêm — căn giữa dọc */
}
.hero-content {
    text-align: center;
}
```

**Lỗi 3: Sidebar bị co lại khi content quá dài**

Nguyên nhân: Khi dùng Flexbox, mặc định `flex-shrink: 1` cho phép các item thu nhỏ. Sidebar không có `flex-shrink: 0` nên nó bị co theo content.

```css
/* Sửa: */
.layout { display: flex; }
.sidebar { 
    width: 250px; 
    flex-shrink: 0; /* thêm — không cho sidebar thu nhỏ */
}
.content { flex: 1; }
```
