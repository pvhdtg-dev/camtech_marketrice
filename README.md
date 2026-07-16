# CAMTECH Website

Website giới thiệu sản phẩm và dịch vụ của **CÔNG TY TNHH CAMTECH** - Nhà phân phối chính thức dây cáp điện, thiết bị công nghiệp và khí nén.

## 🌐 Thông tin website

- **Domain:** [marketprice.vn](https://marketprice.vn)
- **Loại:** Static Website (Không database)
- **Hosting:** GitHub Pages

## 🏢 Thông tin công ty

| Thông tin | Chi tiết |
|-----------|----------|
| **Tên công ty** | CÔNG TY TNHH CAMTECH |
| **Mã số thuế** | 0316629972 |
| **Địa chỉ** | Số 13 Đường số 4, Cityland Park Hills, Phường Gò Vấp, TP Hồ Chí Minh, Việt Nam |
| **Email** | sales01@camtech.vn |
| **Người liên hệ** | Mr. Zac |

## 📦 Danh mục sản phẩm

### 1. Cáp Điện
- **Cáp Robot** - Kuramo, Taiyo, DyDen
- **Cáp Truyền Thông FA** - CC-Link, DeviceNet, Profibus, Profinet, EtherCAT
- **Cáp Chịu Nhiệt** - Fukuden, Ninomiya (150~800°C)
- **Cáp Cao Su & Tàu Biển** - Mitsuboshi, Sumitomo
- **Cáp Dân Dụng & Công Nghiệp** - CADI-SUN, Wonderful, Myungbo, Nippon Seisen

### 2. Thiết Bị Khí Nén
- **SFC** (Ấn Độ) - Xi lanh, van điều khiển, ống PU, ống Nylon PA12
- **Chanto** - Phụ kiện khí nén

### 3. Thiết Bị Công Nghiệp
- Đầu cos, phụ kiện cáp (Nichifu, Molex, NT)
- Ethernet Switch EtherWAN
- Thiết bị mạng công nghiệp

### 4. Máy In Nhãn
- **Brother PT-P950NW** - Đại lý phân phối chính thức

## 🏷️ Thương hiệu đối tác

### 🇯🇵 Nhật Bản
Kuramo, Taiyo, Mitsuboshi, Onamba, Ninomiya, DyDen, Sumitomo, Fukuden, Omron, Brother, Yukita, Nippon Seisen, SWCC, Fuji Electric Wire, Shinko, Nagaoka, Nissei, JMACS, Kansai Tsushin Densen

### 🇰🇷 Hàn Quốc
Myungbo Cable

### 🇨🇳 Trung Quốc
Topllen, KDK

### 🇻🇳 Việt Nam
CADI-SUN, Wonderful, Sunwon, SFC

## 🚀 Triển khai lên GitHub Pages

### Bước 1: Tạo repository mới
```bash
# Tạo repository trên GitHub với tên: marketprice.vn
# Hoặc tên bất kỳ, sau đó cấu hình custom domain
```

### Bước 2: Clone và push code
```bash
# Clone repository
git clone https://github.com/username/marketprice.vn.git
cd marketprice.vn

# Copy toàn bộ file từ thư mục này vào repository
# Sau đó push lên GitHub
git add .
git commit -m "Initial commit: CAMTECH website"
git push origin main
```

### Bước 3: Cấu hình GitHub Pages
1. Vào **Settings** → **Pages** trong repository
2. Chọn **Source**: Deploy from a branch
3. Chọn **Branch**: main / root
4. Click **Save**

### Bước 4: Cấu hình Custom Domain
1. Trong **Settings** → **Pages** → **Custom domain**
2. Nhập: `marketprice.vn`
3. Click **Save**
4. Thêm DNS records tại nhà cung cấp tên miền:
   - Type A: `@` → `185.199.108.153`
   - Type A: `@` → `185.199.109.153`
   - Type A: `@` → `185.199.110.153`
   - Type A: `@` → `185.199.111.153`
   - Hoặc CNAME: `www` → `username.github.io`

## 🛠️ Công nghệ sử dụng

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, Animations
- **Vanilla JavaScript** - Không framework, tối ưu performance
- **Font Awesome** - Icons
- **Google Fonts** - Be Vietnam Pro, Inter
- **GitHub Pages** - Hosting miễn phí

## ✨ Tính năng

- ✅ Responsive design (Mobile, Tablet, Desktop)
- ✅ Smooth scrolling navigation
- ✅ Product filtering
- ✅ Animated counters
- ✅ Typewriter effect
- ✅ Scroll animations (Intersection Observer)
- ✅ Particle background (Canvas)
- ✅ Contact form with validation
- ✅ Toast notifications
- ✅ Back to top button
- ✅ SEO optimized
- ✅ Fast loading (no database)
- ✅ Accessible (ARIA labels, keyboard navigation)
- ✅ Print styles

## 📁 Cấu trúc thư mục

```
camtech-website/
├── index.html              # Trang chính (single page)
├── README.md               # Hướng dẫn
├── .nojekyll               # Tắt Jekyll processing (tùy chọn)
└── assets/
    ├── css/
    │   └── style.css       # Styles chính
    ├── js/
    │   └── main.js         # JavaScript chính
    └── images/             # Thư mục hình ảnh (nếu cần)
```

## 📝 Lưu ý khi triển khai

1. **Form liên hệ**: Vì là static site, form sử dụng JavaScript để hiển thị thông báo. Để gửi email thực tế, bạn có thể:
   - Sử dụng **Formspree** (miễn phí): Thay `action` trong form thành `https://formspree.io/f/YOUR_FORM_ID`
   - Sử dụng **Google Forms** + iframe
   - Sử dụng **EmailJS** service
   - Sử dụng **Netlify Forms** (nếu deploy trên Netlify)

2. **Google Maps**: Đã embed sẵn iframe. Nên thay thế bằng link Google Maps chính xác của công ty.

3. **Hình ảnh sản phẩm**: Hiện tại sử dụng icon Font Awesome. Có thể thay bằng hình ảnh thực tế bằng cách thêm `img` tag vào `product-image`.

4. **SEO**: Đã tối ưu meta tags. Nên thêm:
   - `sitemap.xml`
   - `robots.txt`
   - Google Analytics / Google Tag Manager

## 📄 License

© 2024 CÔNG TY TNHH CAMTECH. All rights reserved.

---

**Liên hệ:** sales01@camtech.vn | **MST:** 0316629972
