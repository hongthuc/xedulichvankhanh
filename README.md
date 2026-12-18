<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>Xe Dịch Vụ Du Lịch Vân Khánh - Thuê Xe Tự Lái &amp; Có Tài Xế Đà Nẵng</title>
  <meta name="description" content="Xe Dịch Vụ Du Lịch Vân Khánh (xedulichvankhanh.com) - Chuyên cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng, Hội An, Bà Nà Hills, Huế. Hotline: 0984.144.244.">

  <!-- Thẻ Meta Thumbnail (Open Graph & Twitter) sử dụng ảnh Logo trang web khi gửi link -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://xedulichvankhanh.com/">
  <meta property="og:site_name" content="Xe Dịch Vụ Du Lịch Vân Khánh">
  <meta property="og:title" content="Xe Dịch Vụ Du Lịch Vân Khánh | xedulichvankhanh.com">
  <meta property="og:description" content="Dịch vụ cho thuê xe tự lái, xe điện VinFast, xe có tài xế uy tín tại Tiên Phước - Đà Nẵng. Hotline: 0984.144.244.">
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1OrrvuAX375Kka1NfBT1LmFTGYXMwMVQr&sz=w1000">
  <meta property="og:image:width" content="1000">
  <meta property="og:image:height" content="1000">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Xe Dịch Vụ Du Lịch Vân Khánh | xedulichvankhanh.com">
  <meta name="twitter:description" content="Thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe du lịch có tài xế uy tín tại Đà Nẵng.">
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1OrrvuAX375Kka1NfBT1LmFTGYXMwMVQr&sz=w1000">
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1OrrvuAX375Kka1NfBT1LmFTGYXMwMVQr&sz=w256">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font chữ Inter chuẩn hiện đại & dễ đọc chuẩn Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <script>
    // Cấu hình màu chủ đạo đồng bộ theo tone màu logo thương hiệu Du Lịch Vân Khánh (Xanh Dương Đậm & Vàng Cam Nổi Bật)
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0c4a82',    // Xanh dương đậm chủ đạo chuẩn du lịch
              dark: '#08335b',       // Xanh đậm cho thanh menu / hover
              light: '#e8f2fc',      // Nền xanh nhạt nhấn nhẹ
              accent: '#e68a00',     // Vàng cam nổi bật đồng bộ logo
              accentDark: '#c97600',
              sale: '#d32f2f',       // Đỏ giá khuyến mãi chuẩn Flatsome
            }
          }
        }
      }
    }
  </script>

  <style>
    /* ==========================================================================
       CSS CHUẨN FLATSOME & CHỐNG TRÀN VIỀN TUYỆT ĐỐI (MOBILE + DESKTOP)
       ========================================================================== */
    :root {
      --fl-primary: #0c4a82;
      --fl-primary-dark: #08335b;
      --fl-accent: #e68a00;
      --fl-sale: #d32f2f;
      --fl-text: #222222;
      --fl-muted: #666666;
      --fl-border: #e5e7eb;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
    }

    body {
      font-family: 'Inter', sans-serif;
      color: var(--fl-text);
      background-color: #f8fafc;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng đúng 98% kích thước màn hình, căn giữa chuẩn */
    .fl-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .fl-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Thanh menu danh mục 1 hàng trên máy tính - chữ gọn, không bao giờ xuống dòng */
    .fl-nav-list {
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: nowrap;
      gap: 2px;
      margin: 0;
      padding: 0;
      list-style: none;
    }

    .fl-nav-item {
      position: relative;
      flex-shrink: 0;
    }

    .fl-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap;
      font-size: 12.5px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.01em;
      color: #ffffff;
      padding: 11px 10px;
      transition: background-color 0.2s ease, color 0.2s ease;
      border-radius: 6px;
    }

    @media (min-width: 1280px) {
      .fl-nav-link {
        font-size: 13px;
        padding: 11px 14px;
      }
    }

    .fl-nav-link:hover,
    .fl-nav-link.active {
      background-color: rgba(255, 255, 255, 0.14);
      color: #ffd166;
    }

    /* Menu thả xuống (Dropdown) chuẩn Flatsome */
    .fl-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 245px;
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 3px solid var(--fl-accent);
      border-radius: 0 0 10px 10px;
      box-shadow: 0 12px 28px rgba(8, 51, 91, 0.15);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .fl-nav-item:hover .fl-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .fl-dropdown a {
      display: block;
      padding: 8px 14px;
      font-size: 13px;
      font-weight: 500;
      color: #1f2937;
      white-space: nowrap;
      transition: all 0.15s ease;
    }

    .fl-dropdown a:hover {
      background-color: #f0f6fc;
      color: var(--fl-primary);
      padding-left: 18px;
    }

    /* ==========================================================================
       BANNER SLIDER CHUẨN KÍCH THƯỚC:
       - Máy tính: tỷ lệ 1920 x 1000 px (1.92 : 1)
       - Điện thoại: tỷ lệ 300 x 250 px (1.2 : 1)
       - Chữ luôn nằm gọn bên trong và cách xa viền banner, không thiếu chữ
       ========================================================================== */
    .fl-banner-shell {
      position: relative;
      width: 100%;
      overflow: hidden;
      border-radius: 12px;
      background-color: #08335b;
      /* Điện thoại: chuẩn tỷ lệ 300 x 250 px */
      aspect-ratio: 300 / 250;
      box-shadow: 0 8px 24px rgba(8, 51, 91, 0.12);
    }

    @media (min-width: 768px) {
      .fl-banner-shell {
        /* Máy tính & Tablet ngang: chuẩn tỷ lệ 1920 x 1000 px */
        aspect-ratio: 1920 / 1000;
        max-height: 760px;
      }
    }

    .fl-banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .fl-banner-slide {
      position: relative;
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      overflow: hidden;
    }

    /* Khoảng đệm an toàn để chữ cách xa 4 viền banner trên cả điện thoại 300x250 và máy tính 1920x1000 */
    .fl-banner-safe-content {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 26px 32px;
      z-index: 10;
    }

    @media (min-width: 768px) {
      .fl-banner-safe-content {
        padding: 6% 9%;
      }
    }

    /* ==========================================================================
       THẺ SẢN PHẨM CHUẨN FLATSOME (WOOCOMMERCE STYLE)
       ========================================================================== */
    .fl-section-heading {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e5e7eb;
      margin-bottom: 16px;
      padding-bottom: 8px;
      gap: 8px;
    }

    .fl-section-title {
      position: relative;
      font-size: 15px;
      font-weight: 700;
      color: var(--fl-primary);
      text-transform: uppercase;
      margin: 0;
      line-height: 1.3;
    }

    @media (min-width: 768px) {
      .fl-section-title {
        font-size: 18px;
      }
    }

    .fl-section-title::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 68px;
      height: 2.5px;
      background-color: var(--fl-accent);
      border-radius: 2px;
    }

    .fl-product-card {
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
    }

    .fl-product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(12, 74, 130, 0.11);
      border-color: #bdd6ee;
    }

    .fl-product-img-box {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: #f1f5f9;
      overflow: hidden;
    }

    .fl-product-img-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.4s ease;
      display: block;
    }

    .fl-product-card:hover .fl-product-img-box img {
      transform: scale(1.05);
    }

    /* Nhãn % giảm giá góc trái bên trên chuẩn Flatsome */
    .fl-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      background-color: var(--fl-sale);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      padding: 5px 7px;
      border-radius: 9999px;
      box-shadow: 0 2px 6px rgba(211, 47, 47, 0.35);
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, tuyệt đối không bị cắt chữ hay tràn khung */
    .fl-product-name {
      font-size: 12.5px;
      font-weight: 600;
      color: #1f2937;
      line-height: 1.4;
      margin: 0 0 6px 0;
      word-break: break-word;
      overflow-wrap: anywhere;
    }

    @media (min-width: 768px) {
      .fl-product-name {
        font-size: 13.5px;
      }
    }

    /* Nút liên hệ nổi bên phải (Zalo, Facebook, Hotline) */
    .fl-floating-contact {
      position: fixed;
      right: 12px;
      bottom: 18px;
      z-index: 70;
      display: flex;
      flex-direction: column;
      gap: 10px;
      align-items: flex-end;
    }

    .fl-contact-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      height: 44px;
      padding: 0 12px;
      border-radius: 9999px;
      color: #ffffff;
      font-weight: 600;
      font-size: 13px;
      text-decoration: none;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.22);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .fl-contact-btn:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.28);
    }

    @media (max-width: 639px) {
      .fl-floating-contact {
        right: 10px;
        bottom: 14px;
        gap: 8px;
      }
      .fl-contact-btn {
        width: 44px;
        height: 44px;
        padding: 0;
        justify-content: center;
      }
      .fl-contact-btn .btn-label {
        display: none;
      }
    }

    @keyframes pulseHotline {
      0% { box-shadow: 0 0 0 0 rgba(211, 47, 47, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(211, 47, 47, 0); }
      100% { box-shadow: 0 0 0 0 rgba(211, 47, 47, 0); }
    }

    .fl-hotline-pulse {
      animation: pulseHotline 2s infinite;
    }

    /* Ẩn thanh cuộn phụ cho thanh danh mục nhanh trên điện thoại */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-slate-50 text-slate-800">

  <!-- ========================================================================
       HEADER CHUẨN FLATSOME (2 HÀNG):
       - Hàng trên: Logo gọn nhỏ | Thanh tìm kiếm | Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Danh mục 1 hàng gọn đẹp trên máy tính & menu mở rộng trên mobile
       ======================================================================== -->
  <header id="top-header" class="sticky top-0 z-50 bg-white shadow-sm">
    <!-- HÀNG 1: LOGO GỌN NHỎ + TÌM KIẾM + GIỎ HÀNG -->
    <div class="border-b border-slate-100">
      <div class="fl-container py-2 md:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0">
          <button type="button" id="mobile-menu-open" aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light transition">
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" onclick="resetFilter()" class="flex items-center gap-2 group">
            <!-- Logo từ Google Drive chỉnh gọn nhỏ -->
            <img
              src="https://drive.google.com/thumbnail?id=1OrrvuAX375Kka1NfBT1LmFTGYXMwMVQr&sz=w400"
              onerror="this.onerror=null; this.src='https://lh3.googleusercontent.com/d/1OrrvuAX375Kka1NfBT1LmFTGYXMwMVQr=w400';"
              alt="Logo Xe Dịch Vụ Du Lịch Vân Khánh"
              class="h-9 sm:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded-md"
            >
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-xs md:text-sm font-extrabold text-brand-primary tracking-tight uppercase">Vân Khánh Travel</span>
              <span class="text-[11px] font-medium text-brand-accent">xedulichvankhanh.com</span>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm ở hàng trên -->
        <div class="flex-1 max-w-xl relative">
          <form id="search-form" onsubmit="handleSearchSubmit(event)" class="flex items-center w-full">
            <input
              type="text"
              id="search-input"
              oninput="handleLiveSearch(this.value)"
              placeholder="Tìm xe: Vios, CX5, Carnival, VinFast VF5..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-200 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
            >
            <button type="submit" aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary text-white hover:bg-brand-dark flex items-center justify-center transition">
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
          <!-- Kết quả gợi ý tìm kiếm nhanh -->
          <div id="search-results-dropdown"
            class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto divide-y divide-slate-100">
          </div>
        </div>

        <!-- Nút Giỏ hàng / Danh sách xe đặt ở hàng trên -->
        <div class="flex items-center shrink-0">
          <button type="button" onclick="openCartDrawer()" aria-label="Giỏ đặt xe"
            class="relative inline-flex items-center gap-2 h-9 sm:h-10 px-3 sm:px-4 rounded-full border border-brand-primary/25 bg-brand-light/70 text-brand-primary hover:bg-brand-primary hover:text-white transition font-semibold text-xs sm:text-sm">
            <i class="fa-solid fa-cart-shopping text-sm"></i>
            <span class="hidden md:inline">Giỏ đặt xe</span>
            <span id="cart-count-badge"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold rounded-full bg-brand-accent text-white">0</span>
          </button>
        </div>
      </div>
    </div>

    <!-- HÀNG 2: THANH DANH MỤC (MÁY TÍNH: 1 HÀNG GỌN KHÔNG XUỐNG DÒNG) -->
    <nav class="hidden lg:block bg-brand-primary">
      <div class="fl-container">
        <ul class="fl-nav-list">
          <li class="fl-nav-item">
            <a href="#trang-chu" onclick="resetFilter()" class="fl-nav-link">Trang chủ</a>
          </li>
          <li class="fl-nav-item">
            <a href="#gioi-thieu" class="fl-nav-link">Giới thiệu</a>
          </li>
          <!-- Thuê xe tự lái -->
          <li class="fl-nav-item">
            <a href="#thue-xe-tu-lai" onclick="filterByGroup('tu-lai')" class="fl-nav-link">
              Thuê xe tự lái <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </a>
            <div class="fl-dropdown">
              <a href="#xe-4-cho" onclick="scrollToSection('xe-4-cho')">Thuê xe 4 chỗ tự lái</a>
              <a href="#xe-5-cho" onclick="scrollToSection('xe-5-cho')">Thuê xe 5 chỗ tự lái</a>
              <a href="#xe-7-cho" onclick="scrollToSection('xe-7-cho')">Thuê xe 7 chỗ tự lái</a>
              <a href="#xe-dien-vinfast" onclick="scrollToSection('xe-dien-vinfast')">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
              <a href="#xe-so-san-tu-dong" onclick="scrollToSection('xe-so-san-tu-dong')">Thuê xe số sàn / Số tự động</a>
            </div>
          </li>
          <!-- Thuê xe có tài xế -->
          <li class="fl-nav-item">
            <a href="#thue-xe-co-tai" onclick="scrollToSection('thue-xe-co-tai')" class="fl-nav-link">
              Thuê xe có tài xế <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </a>
            <div class="fl-dropdown">
              <a href="#thue-xe-co-tai" onclick="highlightItem('co-tai-4')">Thuê xe 4 chỗ có tài</a>
              <a href="#thue-xe-co-tai" onclick="highlightItem('co-tai-7')">Thuê xe 7 chỗ có tài</a>
              <a href="#thue-xe-co-tai" onclick="highlightItem('co-tai-16')">Thuê xe 16 chỗ</a>
              <a href="#thue-xe-co-tai" onclick="highlightItem('co-tai-29')">Thuê xe 29 chỗ</a>
              <a href="#thue-xe-co-tai" onclick="highlightItem('co-tai-limo')">Thuê xe Limousine cao cấp</a>
            </div>
          </li>
          <!-- Dịch vụ & Tuyến điểm -->
          <li class="fl-nav-item">
            <a href="#dich-vu-tuyen-diem" onclick="scrollToSection('dich-vu-tuyen-diem')" class="fl-nav-link">
              Dịch vụ &amp; Tuyến điểm <i class="fa-solid fa-chevron-down text-[10px]"></i>
            </a>
            <div class="fl-dropdown">
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-san-bay')">Đưa đón sân bay Đà Nẵng</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-hoi-an')">Thuê xe đi Hội An – Cù Lao Chàm</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-ba-na')">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-hue')">Thuê xe đi Huế – Lăng Cô</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-cuoi-hoi')">Thuê xe cưới hỏi / Sự kiện</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-theo-thang')">Thuê xe theo tháng</a>
            </div>
          </li>
          <li class="fl-nav-item">
            <a href="#bang-gia" class="fl-nav-link">Bảng giá</a>
          </li>
          <li class="fl-nav-item">
            <a href="#tin-tuc" class="fl-nav-link">Tin tức</a>
          </li>
          <li class="fl-nav-item">
            <a href="#lien-he" class="fl-nav-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (VUỐT NGANG GỌN ĐẸP, KHÔNG TRÀN VIỀN) -->
    <div class="lg:hidden bg-brand-primary text-white">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2">
        <a href="#xe-4-cho" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Xe 4 chỗ</a>
        <a href="#xe-5-cho" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Xe 5 chỗ</a>
        <a href="#xe-7-cho" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Xe 7 chỗ</a>
        <a href="#xe-dien-vinfast" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Xe điện VinFast</a>
        <a href="#xe-so-san-tu-dong" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Số sàn / Tự động</a>
        <a href="#thue-xe-co-tai" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Có tài xế</a>
        <a href="#dich-vu-tuyen-diem" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Tuyến điểm</a>
        <a href="#bang-gia" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Bảng giá</a>
        <a href="#tin-tuc" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Tin tức</a>
        <a href="#lien-he" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded-full bg-white/15 hover:bg-brand-accent whitespace-nowrap">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ========================================================================
       MENU ĐIỆN THOẠI (FLATSOME OFF-CANVAS DRAWER)
       ======================================================================== -->
  <div id="mobile-drawer-overlay" onclick="closeMobileMenu()"
    class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
  <aside id="mobile-drawer"
    class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[320px] bg-white z-50 -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
      <div class="flex items-center gap-2">
        <img src="https://drive.google.com/thumbnail?id=1OrrvuAX375Kka1NfBT1LmFTGYXMwMVQr&sz=w200"
          alt="Logo Vân Khánh" class="h-8 w-auto bg-white rounded p-0.5 object-contain">
        <span class="font-bold text-sm uppercase">Danh mục xe</span>
      </div>
      <button type="button" onclick="closeMobileMenu()" aria-label="Đóng menu"
        class="w-8 h-8 rounded-lg bg-white/15 flex items-center justify-center hover:bg-white/25">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto py-2 divide-y divide-slate-100 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Trang chủ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Giới thiệu</a>

      <!-- Nhóm Thuê xe tự lái -->
      <div>
        <button type="button" onclick="toggleMobileSubmenu('sub-tu-lai', this)"
          class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Thuê xe tự lái</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
        </button>
        <div id="sub-tu-lai" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1 text-[13px]">
          <a href="#xe-4-cho" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe 4 chỗ tự lái</a>
          <a href="#xe-5-cho" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe 5 chỗ tự lái</a>
          <a href="#xe-7-cho" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe 7 chỗ tự lái</a>
          <a href="#xe-dien-vinfast" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe điện (VinFast)</a>
          <a href="#xe-so-san-tu-dong" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Nhóm Thuê xe có tài xế -->
      <div>
        <button type="button" onclick="toggleMobileSubmenu('sub-co-tai', this)"
          class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Thuê xe có tài xế</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
        </button>
        <div id="sub-co-tai" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1 text-[13px]">
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe 4 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe 7 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe 16 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe 29 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Nhóm Dịch vụ & Tuyến điểm -->
      <div>
        <button type="button" onclick="toggleMobileSubmenu('sub-dich-vu', this)"
          class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
        </button>
        <div id="sub-dich-vu" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1 text-[13px]">
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Đưa đón sân bay Đà Nẵng</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe đi Huế – Lăng Cô</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-brand-primary">Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Bảng giá</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Liên hệ</a>
    </div>

    <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
      <div class="font-bold text-brand-primary">Xe Dịch Vụ Du Lịch Vân Khánh</div>
      <div><i class="fa-solid fa-location-dot text-brand-accent mr-1"></i> 05 Trần Quý Cáp, Tiên Phước, Đà Nẵng</div>
      <div><i class="fa-solid fa-phone text-brand-accent mr-1"></i> 0984.144.244</div>
    </div>
  </aside>

  <!-- ========================================================================
       NỘI DUNG CHÍNH TRANG CHỦ (CẤU TRÚC ĐƠN GIẢN CHUẨN UX BUILDER FLATSOME)
       ======================================================================== -->
  <main id="trang-chu" class="pb-12">

    <!-- SECTION 1: 2 BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC / 300x250 MOBILE) -->
    <section class="pt-3 pb-5 md:pt-4 md:pb-7">
      <div class="fl-container">
        <div class="fl-banner-shell" id="hero-banner-slider">
          <div class="fl-banner-track" id="banner-track">

            <!-- BANNER 1: THUÊ XE TỰ LÁI & CÓ TÀI XẾ ĐỜI MỚI -->
            <div class="fl-banner-slide">
              <img
                src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1920"
                onerror="this.onerror=null; this.src='https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1600';"
                alt="Xe Dịch Vụ Du Lịch Vân Khánh - Thuê xe tự lái và có tài xế Đà Nẵng"
                class="w-full h-full object-cover object-center"
              >
              <!-- Lớp phủ tối tạo độ tương phản nổi bật cho chữ -->
              <div class="absolute inset-0 bg-gradient-to-r from-[#062442]/92 via-[#062442]/70 to-[#062442]/30"></div>

              <!-- Nội dung chữ cách xa viền banner, không thiếu chữ trên mobile 300x250 lẫn PC 1920x1000 -->
              <div class="fl-banner-safe-content">
                <div class="max-w-2xl space-y-2 md:space-y-4">
                  <p class="text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wider text-amber-300 drop-shadow">
                    XE DỊCH VỤ DU LỊCH VÂN KHÁNH
                  </p>
                  <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight drop-shadow-md">
                    CHO THUÊ XE TỰ LÁI &amp; CÓ TÀI XẾ ĐỜI MỚI
                  </h1>
                  <p class="text-[11px] sm:text-sm md:text-lg text-slate-100 leading-snug md:leading-relaxed max-w-xl">
                    Đa dạng xe 4 - 5 - 7 - 16 - 29 chỗ &amp; Limousine tại Tiên Phước, Đà Nẵng. Thủ tục nhanh, giao xe tận nơi 24/7.
                  </p>
                  <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 md:gap-3">
                    <a href="#bao-gia-form"
                      class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-lg transition">
                      <span>Nhận báo giá ngay</span>
                      <i class="fa-solid fa-arrow-right text-[10px]"></i>
                    </a>
                    <a href="tel:0984144244"
                      class="inline-flex items-center gap-1.5 px-3 py-2 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-xs md:text-sm backdrop-blur-sm transition">
                      <i class="fa-solid fa-phone text-[11px]"></i>
                      <span>0984.144.244</span>
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2: XE ĐIỆN VINFAST & TUYẾN DU LỊCH MIỀN TRUNG -->
            <div class="fl-banner-slide">
              <img
                src="https://drive.google.com/thumbnail?id=1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM&sz=w1920"
                onerror="this.onerror=null; this.src='https://lh3.googleusercontent.com/d/1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM=w1600';"
                alt="Thuê xe điện VinFast và Tour Đà Nẵng - Hội An - Bà Nà Hills - Huế"
                class="w-full h-full object-cover object-center"
              >
              <div class="absolute inset-0 bg-gradient-to-r from-[#072b4d]/92 via-[#072b4d]/72 to-[#072b4d]/30"></div>

              <div class="fl-banner-safe-content">
                <div class="max-w-2xl space-y-2 md:space-y-4">
                  <p class="text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wider text-amber-300 drop-shadow">
                    TRẢI NGHIỆM XANH &amp; HÀNH TRÌNH TRỌN VẸN
                  </p>
                  <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight drop-shadow-md">
                    XE ĐIỆN VINFAST &amp; ĐƯA ĐÓN SÂN BAY ĐÀ NẴNG
                  </h2>
                  <p class="text-[11px] sm:text-sm md:text-lg text-slate-100 leading-snug md:leading-relaxed max-w-xl">
                    VinFast VF5, VF6, VF7 êm ái tiết kiệm. Chuyên tuyến Hội An, Bà Nà Hills, Núi Thần Tài, Huế – Lăng Cô giá tốt.
                  </p>
                  <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 md:gap-3">
                    <a href="#xe-dien-vinfast"
                      class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-lg transition">
                      <span>Xem xe điện VinFast</span>
                      <i class="fa-solid fa-bolt text-[10px]"></i>
                    </a>
                    <a href="#dich-vu-tuyen-diem"
                      class="inline-flex items-center gap-1.5 px-3 py-2 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-xs md:text-sm backdrop-blur-sm transition">
                      <span>Tuyến du lịch</span>
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển trái / phải cho Banner -->
          <button type="button" onclick="prevBanner()" aria-label="Banner trước"
            class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-accent text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
          </button>
          <button type="button" onclick="nextBanner()" aria-label="Banner tiếp theo"
            class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-accent text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
          </button>

          <!-- Chấm tròn điều hướng Banner -->
          <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToBanner(0)" class="banner-dot w-5 h-2 rounded-full bg-brand-accent transition-all" aria-label="Slide 1"></button>
            <button type="button" onclick="goToBanner(1)" class="banner-dot w-2 h-2 rounded-full bg-white/60 transition-all" aria-label="Slide 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- KHU VỰC DANH MỤC SẢN PHẨM CHUẨN FLATSOME (2 CỘT TRÊN MOBILE, 4 CỘT TRÊN MÁY TÍNH) -->
    <div id="thue-xe-tu-lai" class="space-y-8 md:space-y-10">

      <!-- SECTION 2: THUÊ XE 4 CHỖ TỰ LÁI -->
      <section id="xe-4-cho" class="scroll-mt-28">
        <div class="fl-container">
          <div class="fl-section-heading">
            <h2 class="fl-section-title">Thuê xe 4 chỗ tự lái</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Đặt nhanh <i class="fa-solid fa-angle-right"></i>
            </a>
          </div>
          <div id="grid-xe-4-cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- SECTION 3: THUÊ XE 5 CHỖ TỰ LÁI -->
      <section id="xe-5-cho" class="scroll-mt-28">
        <div class="fl-container">
          <div class="fl-section-heading">
            <h2 class="fl-section-title">Thuê xe 5 chỗ tự lái</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Đặt nhanh <i class="fa-solid fa-angle-right"></i>
            </a>
          </div>
          <div id="grid-xe-5-cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- SECTION 4: THUÊ XE 7 CHỖ TỰ LÁI -->
      <section id="xe-7-cho" class="scroll-mt-28">
        <div class="fl-container">
          <div class="fl-section-heading">
            <h2 class="fl-section-title">Thuê xe 7 chỗ tự lái</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Đặt nhanh <i class="fa-solid fa-angle-right"></i>
            </a>
          </div>
          <div id="grid-xe-7-cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- SECTION 5: THUÊ XE ĐIỆN (VINFAST VF5, VF6, VF7, VF8...) -->
      <section id="xe-dien-vinfast" class="scroll-mt-28">
        <div class="fl-container">
          <div class="fl-section-heading">
            <h2 class="fl-section-title">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Đặt nhanh <i class="fa-solid fa-angle-right"></i>
            </a>
          </div>
          <div id="grid-xe-dien" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- SECTION 6: BỘ LỌC THUÊ XE SỐ SÀN / SỐ TỰ ĐỘNG -->
      <section id="xe-so-san-tu-dong" class="scroll-mt-28">
        <div class="fl-container">
          <div class="fl-section-heading flex-wrap">
            <h2 class="fl-section-title">Thuê xe số sàn / Số tự động</h2>
            <div class="flex items-center gap-1.5">
              <button type="button" onclick="renderTransmissionFilter('all')" id="btn-trans-all"
                class="px-3 py-1 rounded-full text-xs font-semibold bg-brand-primary text-white transition">Tất cả</button>
              <button type="button" onclick="renderTransmissionFilter('AT')" id="btn-trans-at"
                class="px-3 py-1 rounded-full text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-primary transition">Số tự động</button>
              <button type="button" onclick="renderTransmissionFilter('MT')" id="btn-trans-mt"
                class="px-3 py-1 rounded-full text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-primary transition">Số sàn</button>
            </div>
          </div>
          <div id="grid-so-san-tu-dong" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- SECTION 7: THUÊ XE CÓ TÀI XẾ -->
      <section id="thue-xe-co-tai" class="scroll-mt-28">
        <div class="fl-container">
          <div class="fl-section-heading">
            <h2 class="fl-section-title">Thuê xe có tài xế</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Tư vấn lộ trình <i class="fa-solid fa-angle-right"></i>
            </a>
          </div>
          <div id="grid-co-tai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

      <!-- SECTION 8: DỊCH VỤ & TUYẾN ĐIỂM -->
      <section id="dich-vu-tuyen-diem" class="scroll-mt-28">
        <div class="fl-container">
          <div class="fl-section-heading">
            <h2 class="fl-section-title">Dịch vụ &amp; Tuyến điểm</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Đặt tuyến trọn gói <i class="fa-solid fa-angle-right"></i>
            </a>
          </div>
          <div id="grid-dich-vu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>
      </section>

    </div>

    <!-- SECTION 9: GIỚI THIỆU VỀ XE DỊCH VỤ DU LỊCH VÂN KHÁNH -->
    <section id="gioi-thieu" class="mt-10 scroll-mt-28">
      <div class="fl-container">
        <div class="bg-white border border-slate-200 rounded-xl p-5 md:p-7 shadow-sm">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
            <div class="lg:col-span-7 space-y-3">
              <div class="fl-section-heading mb-3">
                <h2 class="fl-section-title">Giới thiệu Xe Dịch Vụ Du Lịch Vân Khánh</h2>
              </div>
              <p class="text-sm text-slate-600 leading-relaxed">
                <strong>Xe Dịch Vụ Du Lịch Vân Khánh</strong> (<span class="text-brand-primary font-semibold">xedulichvankhanh.com</span>) là đơn vị chuyên cung cấp dịch vụ <strong>cho thuê xe tự lái 4 - 5 - 7 chỗ, xe điện VinFast</strong> và <strong>thuê xe du lịch có tài xế từ 4 đến 29 chỗ, Limousine cao cấp</strong> tại Tiên Phước và khu vực Đà Nẵng – Miền Trung.
              </p>
              <p class="text-sm text-slate-600 leading-relaxed">
                Với đội xe đời mới luôn được bảo dưỡng định kỳ, nội thất sạch sẽ thơm tho cùng đội ngũ tài xế giàu kinh nghiệm, am hiểu các tuyến điểm du lịch (Sân bay Đà Nẵng, Hội An, Cù Lao Chàm, Bà Nà Hills, Núi Thần Tài, Huế – Lăng Cô), Vân Khánh cam kết mang đến chuyến đi an toàn, đúng giờ và chi phí tối ưu nhất.
              </p>
              <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                <div class="bg-slate-50 border border-slate-100 rounded-lg p-3 text-center">
                  <div class="text-lg font-extrabold text-brand-primary">100%</div>
                  <div class="text-xs text-slate-600">Xe đời mới sạch đẹp</div>
                </div>
                <div class="bg-slate-50 border border-slate-100 rounded-lg p-3 text-center">
                  <div class="text-lg font-extrabold text-brand-primary">24/7</div>
                  <div class="text-xs text-slate-600">Giao nhận xe tận nơi</div>
                </div>
                <div class="bg-slate-50 border border-slate-100 rounded-lg p-3 text-center">
                  <div class="text-lg font-extrabold text-brand-primary">5 Phút</div>
                  <div class="text-xs text-slate-600">Thủ tục nhanh gọn</div>
                </div>
                <div class="bg-slate-50 border border-slate-100 rounded-lg p-3 text-center">
                  <div class="text-lg font-extrabold text-brand-primary">0đ</div>
                  <div class="text-xs text-slate-600">Không phụ phí ẩn</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
                <img
                  src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1000"
                  onerror="this.onerror=null; this.src='https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG=w1000';"
                  alt="Đội xe dịch vụ du lịch Vân Khánh"
                  class="w-full h-full object-cover"
                >
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SECTION 10: BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME -->
    <section id="bang-gia" class="mt-10 scroll-mt-28">
      <div class="fl-container">
        <div class="fl-section-heading">
          <h2 class="fl-section-title">Bảng giá thuê xe tham khảo</h2>
          <span class="text-xs text-slate-500">Cập nhật mới nhất</span>
        </div>

        <div class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse min-w-[540px]">
              <thead>
                <tr class="bg-brand-primary text-white text-xs sm:text-sm">
                  <th class="py-3 px-4 font-semibold">Danh mục / Dòng xe</th>
                  <th class="py-3 px-4 font-semibold">Hình thức</th>
                  <th class="py-3 px-4 font-semibold">Giá niêm yết</th>
                  <th class="py-3 px-4 font-semibold">Giá ưu đãi</th>
                  <th class="py-3 px-4 font-semibold text-right">Thao tác</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 text-xs sm:text-sm">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</td>
                  <td class="py-3 px-4 text-slate-600">Tự lái / Ngày</td>
                  <td class="py-3 px-4 text-slate-400 line-through">800.000đ – 900.000đ</td>
                  <td class="py-3 px-4 font-bold text-brand-sale">700.000đ – 800.000đ</td>
                  <td class="py-3 px-4 text-right">
                    <a href="#bao-gia-form" onclick="prefillQuote('Thuê xe 4 chỗ tự lái')" class="text-xs font-semibold text-brand-primary hover:underline">Đặt xe</a>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Xe 5 chỗ gầm cao (Peugeot 3008, CX5, CX-3, Sonet)</td>
                  <td class="py-3 px-4 text-slate-600">Tự lái / Ngày</td>
                  <td class="py-3 px-4 text-slate-400 line-through">900.000đ – 1.250.000đ</td>
                  <td class="py-3 px-4 font-bold text-brand-sale">800.000đ – 1.100.000đ</td>
                  <td class="py-3 px-4 text-right">
                    <a href="#bao-gia-form" onclick="prefillQuote('Thuê xe 5 chỗ tự lái')" class="text-xs font-semibold text-brand-primary hover:underline">Đặt xe</a>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Xe 7 chỗ tự lái (Xpander, Sorento, Sedona, Carnival)</td>
                  <td class="py-3 px-4 text-slate-600">Tự lái / Ngày</td>
                  <td class="py-3 px-4 text-slate-400 line-through">1.000.000đ – 2.200.000đ</td>
                  <td class="py-3 px-4 font-bold text-brand-sale">900.000đ – 1.950.000đ</td>
                  <td class="py-3 px-4 text-right">
                    <a href="#bao-gia-form" onclick="prefillQuote('Thuê xe 7 chỗ tự lái')" class="text-xs font-semibold text-brand-primary hover:underline">Đặt xe</a>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Xe điện VinFast (VF5, VF6, VF7, VF8)</td>
                  <td class="py-3 px-4 text-slate-600">Tự lái / Ngày</td>
                  <td class="py-3 px-4 text-slate-400 line-through">750.000đ – 1.400.000đ</td>
                  <td class="py-3 px-4 font-bold text-brand-sale">650.000đ – 1.200.000đ</td>
                  <td class="py-3 px-4 text-right">
                    <a href="#bao-gia-form" onclick="prefillQuote('Thuê xe điện VinFast')" class="text-xs font-semibold text-brand-primary hover:underline">Đặt xe</a>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Thuê xe có tài xế (4 chỗ, 7 chỗ, 16 chỗ, 29 chỗ, Limousine)</td>
                  <td class="py-3 px-4 text-slate-600">Trọn gói / Tuyến</td>
                  <td class="py-3 px-4 text-slate-400 line-through">1.100.000đ – 3.500.000đ</td>
                  <td class="py-3 px-4 font-bold text-brand-sale">Từ 950.000đ</td>
                  <td class="py-3 px-4 text-right">
                    <a href="#bao-gia-form" onclick="prefillQuote('Thuê xe có tài xế')" class="text-xs font-semibold text-brand-primary hover:underline">Báo giá</a>
                  </td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Đưa đón sân bay Đà Nẵng / Hội An / Bà Nà Hills / Huế</td>
                  <td class="py-3 px-4 text-slate-600">1 chiều / 2 chiều</td>
                  <td class="py-3 px-4 text-slate-400 line-through">350.000đ – 1.800.000đ</td>
                  <td class="py-3 px-4 font-bold text-brand-sale">Từ 280.000đ</td>
                  <td class="py-3 px-4 text-right">
                    <a href="#bao-gia-form" onclick="prefillQuote('Đưa đón sân bay / Tuyến du lịch')" class="text-xs font-semibold text-brand-primary hover:underline">Đặt tuyến</a>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-2.5 bg-slate-50 text-xs text-slate-500 border-t border-slate-100">
            * Giá có thể thay đổi nhẹ vào dịp lễ, Tết. Liên hệ Hotline/Zalo <strong>0984.144.244</strong> để nhận báo giá chính xác và ưu đãi thuê dài ngày.
          </div>
        </div>
      </div>
    </section>

    <!-- SECTION 11: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
    <section id="bao-gia-form" class="mt-10 scroll-mt-28">
      <div class="fl-container">
        <div class="bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
          <div class="grid grid-cols-1 lg:grid-cols-12">
            <!-- Cột thông tin hỗ trợ bên trái -->
            <div class="lg:col-span-5 bg-brand-primary text-white p-6 md:p-8 flex flex-col justify-between">
              <div class="space-y-4">
                <h2 class="text-xl md:text-2xl font-extrabold leading-tight">
                  Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh
                </h2>
                <p class="text-sm text-blue-100 leading-relaxed">
                  Điền thông tin lịch trình của bạn, đội ngũ <strong>Xe Dịch Vụ Du Lịch Vân Khánh</strong> sẽ gọi lại tư vấn và giữ xe đời mới nhất chỉ sau 5 phút.
                </p>
                <div class="space-y-3 pt-2 text-sm">
                  <div class="flex items-start gap-3">
                    <i class="fa-solid fa-phone-volume text-amber-300 mt-1"></i>
                    <div>
                      <div class="text-xs text-blue-200">Hotline / Zalo 24/7</div>
                      <a href="tel:0984144244" class="font-bold text-base hover:text-amber-300">0984.144.244</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <i class="fa-solid fa-location-dot text-amber-300 mt-1"></i>
                    <div>
                      <div class="text-xs text-blue-200">Địa chỉ văn phòng</div>
                      <div class="font-medium">05 Trần Quý Cáp, Tiên Phước, Đà Nẵng</div>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <i class="fa-solid fa-globe text-amber-300 mt-1"></i>
                    <div>
                      <div class="text-xs text-blue-200">Website chính thức</div>
                      <div class="font-medium">xedulichvankhanh.com</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="mt-6 pt-5 border-t border-white/15 text-xs text-blue-100">
                Cam kết báo giá trọn gói minh bạch – hỗ trợ xuất hóa đơn VAT theo yêu cầu.
              </div>
            </div>

            <!-- Cột biểu mẫu nhập liệu bên phải -->
            <div class="lg:col-span-7 p-5 md:p-8">
              <form id="quote-request-form" onsubmit="handleQuoteSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input type="text" id="q-name" required placeholder="Nhập họ tên của bạn"
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
                <div>
                  <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input type="tel" id="q-phone" required placeholder="VD: 0984.144.244"
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
                <div>
                  <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần thuê *</label>
                  <select id="q-service" required
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                    <option value="Thuê xe điện VinFast">Thuê xe điện (VinFast VF5, VF6, VF7, VF8)</option>
                    <option value="Thuê xe số sàn / Số tự động">Thuê xe số sàn / Số tự động</option>
                    <option value="Thuê xe có tài xế">Thuê xe có tài xế (4 - 29 chỗ / Limousine)</option>
                    <option value="Đưa đón sân bay / Tuyến du lịch">Đưa đón sân bay / Tuyến du lịch</option>
                    <option value="Thuê xe cưới hỏi / Theo tháng">Thuê xe cưới hỏi / Thuê xe theo tháng</option>
                  </select>
                </div>
                <div>
                  <label for="q-car" class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe hoặc Tuyến điểm</label>
                  <input type="text" id="q-car" placeholder="VD: Carnival 2022, VinFast VF6, đi Hội An..."
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
                <div>
                  <label for="q-start" class="block text-xs font-semibold text-slate-700 mb-1">Ngày nhận xe</label>
                  <input type="date" id="q-start"
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
                <div>
                  <label for="q-end" class="block text-xs font-semibold text-slate-700 mb-1">Ngày trả xe</label>
                  <input type="date" id="q-end"
                    class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                </div>
                <div class="sm:col-span-2">
                  <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú thêm (điểm đón, yêu cầu đặc biệt)</label>
                  <textarea id="q-note" rows="3" placeholder="Ví dụ: Giao xe tại sân bay Đà Nẵng lúc 8h sáng..."
                    class="w-full p-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                </div>
                <div class="sm:col-span-2 flex flex-wrap items-center gap-3 pt-1">
                  <button type="submit"
                    class="px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-sm shadow transition">
                    <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi yêu cầu báo giá
                  </button>
                  <a href="https://zalo.me/0984144244" target="_blank" rel="noopener noreferrer"
                    class="px-5 py-2.5 rounded-lg border border-brand-primary text-brand-primary hover:bg-brand-light font-semibold text-sm transition">
                    Nhắn Zalo báo giá ngay
                  </a>
                </div>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SECTION 12: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KINH NGHIỆM) -->
    <section id="tin-tuc" class="mt-10 scroll-mt-28">
      <div class="fl-container">
        <div class="fl-section-heading">
          <h2 class="fl-section-title">Tin tức &amp; Kinh nghiệm thuê xe</h2>
          <span class="text-xs text-slate-500">Cẩm nang du lịch Đà Nẵng</span>
        </div>

        <div id="grid-articles" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- SECTION 13: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK TRÊN TRANG CHỦ -->
    <section id="lien-he" class="mt-10 scroll-mt-28">
      <div class="fl-container">
        <div class="fl-section-heading">
          <h2 class="fl-section-title">Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
          <!-- Google Map thực tế đưa ra ngoài trang chủ -->
          <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
              <div class="text-sm font-bold text-brand-primary">
                <i class="fa-solid fa-map-location-dot text-brand-accent mr-1.5"></i>
                05 Trần Quý Cáp, Tiên Phước, Đà Nẵng
              </div>
              <a href="https://www.google.com/maps/search/?api=1&query=05+Tr%E1%BA%A7n+Qu%C3%BD+C%C3%A1p,+Ti%C3%AAn+Ph%C6%B0%E1%BB%9Bc,+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank" rel="noopener noreferrer"
                class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
                Mở bản đồ lớn <i class="fa-solid fa-up-right-from-square text-[10px]"></i>
              </a>
            </div>
            <div class="w-full h-[300px] sm:h-[340px] bg-slate-100">
              <iframe
                title="Bản đồ Xe Dịch Vụ Du Lịch Vân Khánh - 05 Trần Quý Cáp, Tiên Phước, Đà Nẵng"
                src="https://maps.google.com/maps?q=05+Tr%E1%BA%A7n+Qu%C3%BD+C%C3%A1p,+Ti%C3%AAn+Ph%C6%B0%E1%BB%9Bc,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
            </div>
          </div>

          <!-- Fanpage Facebook đưa ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between">
              <div class="text-sm font-bold text-brand-primary">
                <i class="fa-brands fa-facebook text-[#1877F2] mr-1.5"></i>
                Fanpage Xe Dịch Vụ Du Lịch Vân Khánh
              </div>
              <span class="text-[11px] font-medium text-emerald-600">Đang hoạt động</span>
            </div>

            <!-- Hộp giao diện Fanpage chuẩn đẹp, luôn hiển thị ổn định trên mọi trình duyệt -->
            <div class="p-4 flex-1 flex flex-col justify-between gap-4">
              <div class="rounded-xl overflow-hidden border border-slate-200">
                <!-- Ảnh bìa Fanpage -->
                <div class="relative h-32 bg-brand-primary">
                  <img
                    src="https://drive.google.com/thumbnail?id=1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo&sz=w800"
                    onerror="this.onerror=null; this.src='https://lh3.googleusercontent.com/d/1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo=w800';"
                    alt="Ảnh bìa Fanpage Xe Dịch Vụ Du Lịch Vân Khánh"
                    class="w-full h-full object-cover opacity-85"
                  >
                  <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                  <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-3">
                    <img
                      src="https://drive.google.com/thumbnail?id=1OrrvuAX375Kka1NfBT1LmFTGYXMwMVQr&sz=w200"
                      alt="Avatar Fanpage Vân Khánh"
                      class="w-12 h-12 rounded-lg bg-white p-1 object-contain border-2 border-white shadow"
                    >
                    <div class="min-w-0 text-white">
                      <div class="font-bold text-sm leading-tight truncate">Xe Dịch Vụ Du Lịch Vân Khánh</div>
                      <div class="text-[11px] text-slate-200">5.2K lượt thích • Thuê xe Đà Nẵng</div>
                    </div>
                  </div>
                </div>

                <!-- Bài đăng nổi bật trên Fanpage -->
                <div class="p-3 bg-slate-50 space-y-2 text-xs text-slate-600">
                  <p class="leading-relaxed">
                    Cập nhật liên tục hình ảnh xe thực tế giao khách mỗi ngày: Vios, CX5, Carnival, VinFast VF5/VF6/VF7 và lịch chạy ghép/bao xe Đà Nẵng – Hội An – Bà Nà Hills – Huế.
                  </p>
                  <div class="flex items-center gap-2 pt-1">
                    <a href="https://www.facebook.com/search/top?q=Xe%20D%E1%BB%8Bch%20V%E1%BB%A5%20Du%20L%E1%BB%8Bch%20V%C3%A2n%20Kh%C3%A1nh"
                      target="_blank" rel="noopener noreferrer"
                      class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#145dbf] text-white font-semibold transition">
                      <i class="fa-brands fa-facebook"></i> Theo dõi Trang
                    </a>
                    <a href="https://zalo.me/0984144244"
                      target="_blank" rel="noopener noreferrer"
                      class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 font-semibold transition">
                      <i class="fa-solid fa-comment-dots text-[#1877F2]"></i> Nhắn tin ngay
                    </a>
                  </div>
                </div>
              </div>

              <!-- Thông tin liên hệ nhanh bổ sung -->
              <div class="grid grid-cols-2 gap-2.5 text-xs">
                <a href="tel:0984144244" class="flex items-center gap-2 p-2.5 rounded-lg bg-brand-light text-brand-primary font-semibold hover:bg-brand-primary hover:text-white transition">
                  <i class="fa-solid fa-phone"></i> 0984.144.244
                </a>
                <a href="https://zalo.me/0984144244" target="_blank" rel="noopener noreferrer"
                  class="flex items-center gap-2 p-2.5 rounded-lg bg-sky-50 text-sky-700 font-semibold hover:bg-sky-600 hover:text-white transition">
                  <i class="fa-solid fa-comments"></i> Zalo Tư Vấn
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================================
       FOOTER CHUẨN FLATSOME GỌN ĐẸP
       ======================================================================== -->
  <footer class="bg-brand-dark text-slate-200 pt-10 pb-6 border-t-4 border-brand-accent">
    <div class="fl-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">
        <!-- Cột 1: Thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img src="https://drive.google.com/thumbnail?id=1OrrvuAX375Kka1NfBT1LmFTGYXMwMVQr&sz=w300"
              alt="Logo Xe Dịch Vụ Du Lịch Vân Khánh"
              class="h-10 w-auto bg-white rounded-md p-1 object-contain">
            <div>
              <div class="font-bold text-white text-sm uppercase">Du Lịch Vân Khánh</div>
              <div class="text-xs text-amber-300">xedulichvankhanh.com</div>
            </div>
          </div>
          <p class="text-xs text-slate-300 leading-relaxed">
            Chuyên cho thuê xe ô tô tự lái, xe điện VinFast và xe du lịch có tài xế uy tín hàng đầu tại Tiên Phước – Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Liên hệ -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase tracking-wide">Thông tin liên hệ</h3>
          <ul class="space-y-2 text-xs text-slate-300">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-amber-400 mt-0.5"></i>
              <span>05 Trần Quý Cáp, Tiên Phước, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-amber-400"></i>
              <a href="tel:0984144244" class="hover:text-amber-300 font-semibold">0984.144.244</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-amber-400"></i>
              <span>xedulichvankhanh.com</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-clock text-amber-400"></i>
              <span>Phục vụ 24/7 kể cả Lễ, Tết</span>
            </li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục thuê xe -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase tracking-wide">Dịch vụ nổi bật</h3>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#xe-4-cho" class="hover:text-amber-300">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#xe-5-cho" class="hover:text-amber-300">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#xe-7-cho" class="hover:text-amber-300">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#xe-dien-vinfast" class="hover:text-amber-300">Thuê xe điện VinFast</a></li>
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300">Thuê xe có tài xế 4 - 29 chỗ</a></li>
          </ul>
        </div>

        <!-- Cột 4: Tuyến du lịch -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase tracking-wide">Tuyến điểm phổ biến</h3>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Thuê xe đi Huế – Lăng Cô</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Thuê xe cưới hỏi / Thuê xe theo tháng</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 text-center text-xs text-slate-400">
        © 2026 <strong class="text-white">Xe Dịch Vụ Du Lịch Vân Khánh</strong> (xedulichvankhanh.com). Tất cả các quyền được bảo lưu.
      </div>
    </div>
  </footer>

  <!-- ========================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH PC & MOBILE)
       ======================================================================== -->
  <div class="fl-floating-contact" aria-label="Liên hệ nhanh">
    <!-- Nút Zalo -->
    <a href="https://zalo.me/0984144244" target="_blank" rel="noopener noreferrer"
      class="fl-contact-btn bg-[#0068FF]" title="Chat Zalo 0984.144.244">
      <span class="font-extrabold text-xs tracking-tighter bg-white text-[#0068FF] w-6 h-6 rounded-full inline-flex items-center justify-center">Zalo</span>
      <span class="btn-label">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/search/top?q=Xe%20D%E1%BB%8Bch%20V%E1%BB%A5%20Du%20L%E1%BB%8Bch%20V%C3%A2n%20Kh%C3%A1nh"
      target="_blank" rel="noopener noreferrer"
      class="fl-contact-btn bg-[#1877F2]" title="Fanpage Facebook Vân Khánh">
      <i class="fa-brands fa-facebook-f text-base"></i>
      <span class="btn-label">Facebook</span>
    </a>

    <!-- Nút Hotline -->
    <a href="tel:0984144244"
      class="fl-contact-btn bg-[#d32f2f] fl-hotline-pulse" title="Gọi Hotline 0984.144.244">
      <i class="fa-solid fa-phone-volume text-sm"></i>
      <span class="btn-label">0984.144.244</span>
    </a>
  </div>

  <!-- ========================================================================
       GIỎ HÀNG / DANH SÁCH XE ĐẶT (SLIDE-OUT DRAWER CHUẨN FLATSOME)
       ======================================================================== -->
  <div id="cart-overlay" onclick="closeCartDrawer()" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="cart-drawer"
    class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="px-4 py-3.5 bg-brand-primary text-white flex items-center justify-between">
      <h3 class="font-bold text-sm uppercase flex items-center gap-2">
        <i class="fa-solid fa-cart-shopping"></i> Giỏ đặt xe của bạn
      </h3>
      <button type="button" onclick="closeCartDrawer()" aria-label="Đóng giỏ hàng"
        class="w-8 h-8 rounded-lg bg-white/15 hover:bg-white/25 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Danh sách xe trong giỏ được render bằng JS -->
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium text-slate-600">Tạm tính (1 ngày/chuyến):</span>
        <span id="cart-total-price" class="font-extrabold text-base text-brand-sale">0₫</span>
      </div>
      <button type="button" onclick="checkoutFromCart()"
        class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-sm transition">
        Gửi yêu cầu giữ xe ngay
      </button>
    </div>
  </aside>

  <!-- ========================================================================
       MODAL XEM CHI TIẾT XE / BÀI VIẾT & HỘP THÔNG BÁO (KHÔNG DÙNG ALERT)
       ======================================================================== -->
  <div id="detail-modal" class="fixed inset-0 z-[80] hidden items-center justify-center p-3 sm:p-4 bg-black/60 backdrop-blur-[1px]">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeDetailModal()" aria-label="Đóng"
        class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detail-modal-body" class="p-5 sm:p-6 clear-both"></div>
    </div>
  </div>

  <!-- Thông báo Toast gọn nhẹ -->
  <div id="toast-box"
    class="fixed top-20 left-1/2 -translate-x-1/2 z-[90] hidden bg-brand-dark text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl border border-white/15">
  </div>

  <!-- ========================================================================
       JAVASCRIPT: DỮ LIỆU ĐỘI XE CHÍNH XÁC TỪ GOOGLE DRIVE & TƯƠNG TÁC
       ======================================================================== -->
  <script>
    /**
     * Hàm chuyển đổi ID ảnh Google Drive sang đường dẫn hiển thị ổn định kèm ảnh dự phòng
     */
    function driveImgUrl(id, size = 1000) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
    }

    function driveFallbackUrl(id, title) {
      return `https://lh3.googleusercontent.com/d/${id}=w1000`;
    }

    /**
     * Định dạng tiền tệ VNĐ chuẩn Flatsome
     */
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    /**
     * DỮ LIỆU ĐẦY ĐỦ CÁC DÒNG XE & DỊCH VỤ (ĐÚNG TÊN VÀ LINK ẢNH NGƯỜI DÙNG CUNG CẤP)
     */
    const PRODUCTS = [
      // --- 1. THUÊ XE 4 CHỖ TỰ LÁI ---
      {
        id: 'vios-2021',
        name: 'XE VIOS 2021 AT',
        category: 'xe-4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'AT',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        originalPrice: 800000,
        salePrice: 700000,
        discount: 13,
        unit: '/ngày',
        specs: '4 chỗ • Số tự động (AT) • Xăng tiết kiệm • Giao xe tận nơi'
      },
      {
        id: 'cerato-2020',
        name: 'XE KIA CERATO 2020 AT',
        category: 'xe-4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'AT',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        originalPrice: 850000,
        salePrice: 750000,
        discount: 12,
        unit: '/ngày',
        specs: '4 chỗ • Số tự động (AT) • Khoang rộng thể thao • Camera lùi'
      },
      {
        id: 'mazda3-2019',
        name: 'XE MAZDA 3 2019',
        category: 'xe-4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'AT',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        originalPrice: 900000,
        salePrice: 780000,
        discount: 13,
        unit: '/ngày',
        specs: '4 chỗ • Số tự động • Thiết kế sang trọng • Cửa sổ trời'
      },
      {
        id: 'elantra-2020',
        name: 'XE ELANTRA 2020 AT',
        category: 'xe-4-cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'AT',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        originalPrice: 850000,
        salePrice: 750000,
        discount: 12,
        unit: '/ngày',
        specs: '4 chỗ • Số tự động (AT) • Vận hành đầm chắc • Nội thất da'
      },

      // --- 2. THUÊ XE 5 CHỖ TỰ LÁI ---
      {
        id: 'peugeot-3008-2020',
        name: 'XE PEUGEOT 3008 2020',
        category: 'xe-5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'AT',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        originalPrice: 1250000,
        salePrice: 1100000,
        discount: 12,
        unit: '/ngày',
        specs: '5 chỗ SUV châu Âu • Số tự động • Cửa sổ trời toàn cảnh'
      },
      {
        id: 'cx5-2021',
        name: 'XE CX5 2021',
        category: 'xe-5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'AT',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        originalPrice: 1150000,
        salePrice: 1000000,
        discount: 13,
        unit: '/ngày',
        specs: '5 chỗ gầm cao • Số tự động • Loa Bose cao cấp • Rộng rãi'
      },
      {
        id: 'mazda-cx3-2023',
        name: 'XE MAZDA CX-3 2023',
        category: 'xe-5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'AT',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        originalPrice: 950000,
        salePrice: 850000,
        discount: 11,
        unit: '/ngày',
        specs: '5 chỗ đô thị đời mới 2023 • Số tự động • Tiết kiệm nhiên liệu'
      },
      {
        id: 'kia-sonet-2023',
        name: 'XE KIA SONET 2023',
        category: 'xe-5-cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'AT',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        originalPrice: 900000,
        salePrice: 800000,
        discount: 11,
        unit: '/ngày',
        specs: '5 chỗ gầm cao 2023 • Số tự động • Gọn gàng linh hoạt phố'
      },

      // --- 3. THUÊ XE 7 CHỖ TỰ LÁI ---
      {
        id: 'sedona-2019',
        name: 'XE SEDONA 2019',
        category: 'xe-7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'AT',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        originalPrice: 1500000,
        salePrice: 1300000,
        discount: 13,
        unit: '/ngày',
        specs: '7 chỗ MPV hạng sang • Cửa lùa điện • Ghế rộng du lịch gia đình'
      },
      {
        id: 'xpander-2022',
        name: 'XE XPANDER 2022 AT',
        category: 'xe-7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'AT',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        originalPrice: 1050000,
        salePrice: 900000,
        discount: 14,
        unit: '/ngày',
        specs: '7 chỗ MPV quốc dân • Số tự động (AT) • Cực tiết kiệm xăng'
      },
      {
        id: 'carnival-2022',
        name: 'XE CARNIVAL 2022',
        category: 'xe-7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'AT',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        originalPrice: 2200000,
        salePrice: 1950000,
        discount: 11,
        unit: '/ngày',
        specs: '7 chỗ VIP đời mới • Khoang thương gia • Đẳng cấp đón khách'
      },
      {
        id: 'sorento-2021',
        name: 'XE KIA SORENTO 2021',
        category: 'xe-7-cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'AT',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        originalPrice: 1450000,
        salePrice: 1250000,
        discount: 14,
        unit: '/ngày',
        specs: '7 chỗ SUV mạnh mẽ • Số tự động • Camera 360 an toàn'
      },

      // --- 4. THUÊ XE ĐIỆN VINFAST ---
      {
        id: 'vinfast-vf5',
        name: 'Vinfast VF5',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'AT',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        originalPrice: 750000,
        salePrice: 650000,
        discount: 13,
        unit: '/ngày',
        specs: 'Xe điện 5 chỗ • Êm ái không mùi xăng • Tiết kiệm chi phí di chuyển'
      },
      {
        id: 'vinfast-vf6',
        name: 'Vinfast VF6',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'AT',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        originalPrice: 1050000,
        salePrice: 900000,
        discount: 14,
        unit: '/ngày',
        specs: 'SUV điện B-SUV • Pin dung lượng cao • Hỗ trợ lái thông minh'
      },
      {
        id: 'vinfast-vf7',
        name: 'Vinfast VF7',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'AT',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        originalPrice: 1350000,
        salePrice: 1150000,
        discount: 15,
        unit: '/ngày',
        specs: 'SUV điện thể thao • Thiết kế ấn tượng • Tăng tốc cực êm'
      },

      // --- MẪU XE HỖ TRỢ SỐ SÀN (ĐÁP ỨNG DANH MỤC SỐ SÀN / SỐ TỰ ĐỘNG) ---
      {
        id: 'vios-mt',
        name: 'XE VIOS 2021 (Số sàn MT)',
        category: 'so-san',
        categoryLabel: 'Thuê xe số sàn / Số tự động',
        transmission: 'MT',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        originalPrice: 700000,
        salePrice: 600000,
        discount: 14,
        unit: '/ngày',
        specs: '4 chỗ • Số sàn (MT) • Tiết kiệm nhiên liệu tối đa đi đường dài'
      },
      {
        id: 'xpander-mt',
        name: 'XE XPANDER 2022 (Số sàn MT)',
        category: 'so-san',
        categoryLabel: 'Thuê xe số sàn / Số tự động',
        transmission: 'MT',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        originalPrice: 900000,
        salePrice: 780000,
        discount: 13,
        unit: '/ngày',
        specs: '7 chỗ • Số sàn (MT) • Leo dốc khỏe, chở đủ 7 người và hành lý'
      },

      // --- 5. THUÊ XE CÓ TÀI XẾ ---
      {
        id: 'co-tai-4',
        name: 'Thuê xe 4 chỗ có tài',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Tài xế',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        originalPrice: 1100000,
        salePrice: 950000,
        discount: 14,
        unit: '/ngày',
        specs: 'Xe 4 chỗ đời mới kèm tài xế lịch sự, đúng giờ, rành đường'
      },
      {
        id: 'co-tai-7',
        name: 'Thuê xe 7 chỗ có tài',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Tài xế',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        originalPrice: 1350000,
        salePrice: 1150000,
        discount: 15,
        unit: '/ngày',
        specs: 'Xe 7 chỗ gia đình kèm tài xế kinh nghiệm du lịch miền Trung'
      },
      {
        id: 'co-tai-16',
        name: 'Thuê xe 16 chỗ',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Tài xế',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        originalPrice: 1850000,
        salePrice: 1600000,
        discount: 14,
        unit: '/ngày',
        specs: 'Xe 16 chỗ Ford Transit / Solati rộng rãi cho đoàn gia đình, công ty'
      },
      {
        id: 'co-tai-29',
        name: 'Thuê xe 29 chỗ',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Tài xế',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        originalPrice: 2800000,
        salePrice: 2450000,
        discount: 13,
        unit: '/ngày',
        specs: 'Xe 29 chỗ Thaco / Samco bầu hơi êm ái, micro karaoke, cốp rộng'
      },
      {
        id: 'co-tai-limo',
        name: 'Thuê xe Limousine cao cấp',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'Tài xế',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        originalPrice: 3500000,
        salePrice: 3100000,
        discount: 11,
        unit: '/ngày',
        specs: 'Limousine VIP ghế massage, wifi tốc độ cao, đón đối tác sang trọng'
      },

      // --- 6. DỊCH VỤ & TUYẾN ĐIỂM ---
      {
        id: 'dv-san-bay',
        name: 'Đưa đón sân bay Đà Nẵng',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Trọn gói',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        originalPrice: 350000,
        salePrice: 280000,
        discount: 20,
        unit: '/chuyến',
        specs: 'Đón tận sảnh sân bay Đà Nẵng đúng giờ bay, không lo chờ đợi'
      },
      {
        id: 'dv-hoi-an',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Trọn gói',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        originalPrice: 700000,
        salePrice: 580000,
        discount: 17,
        unit: '/chuyến',
        specs: 'Đưa đón 1 chiều hoặc 2 chiều phố cổ Hội An & cảng Cửa Đại đi Cù Lao Chàm'
      },
      {
        id: 'dv-ba-na',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Trọn gói',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        originalPrice: 850000,
        salePrice: 720000,
        discount: 15,
        unit: '/chuyến',
        specs: 'Xe đời mới đưa đón tận cổng cáp treo Bà Nà Hills & suối khoáng Núi Thần Tài'
      },
      {
        id: 'dv-hue',
        name: 'Thuê xe đi Huế – Lăng Cô',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Trọn gói',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        originalPrice: 1650000,
        salePrice: 1400000,
        discount: 15,
        unit: '/chuyến',
        specs: 'Hành trình qua đèo Hải Vân – vịnh Lăng Cô – Kinh thành Huế trọn ngày'
      },
      {
        id: 'dv-cuoi-hoi',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Trọn gói',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        originalPrice: 1800000,
        salePrice: 1500000,
        discount: 17,
        unit: '/gói',
        specs: 'Xe hoa sang trọng kèm xe đưa đón họ hàng 7 - 16 - 29 chỗ đồng bộ'
      },
      {
        id: 'dv-theo-thang',
        name: 'Thuê xe theo tháng',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'Hợp đồng',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        originalPrice: 16000000,
        salePrice: 13500000,
        discount: 16,
        unit: '/tháng',
        specs: 'Hợp đồng linh hoạt tự lái hoặc có tài cho cá nhân, chuyên gia, doanh nghiệp'
      }
    ];

    /**
     * DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
     */
    const ARTICLES = [
      {
        id: 'art-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng nhanh gọn, tiết kiệm chi phí',
        date: '15/12/2026',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Cần chuẩn bị giấy tờ gì khi thuê xe tự lái? Mẹo kiểm tra xe trước khi nhận giúp chuyến đi an tâm tuyệt đối.',
        content: 'Để thuê xe tự lái nhanh chóng tại Xe Dịch Vụ Du Lịch Vân Khánh, quý khách chỉ cần chuẩn bị CCCD gắn chip và Giấy phép lái xe hạng B1/B2 còn hiệu lực. Trước khi nhận xe, nhân viên sẽ cùng bạn quay video kiểm tra ngoại thất, mức xăng/pin và bàn giao đầy đủ giấy tờ xe hợp lệ. Đặt xe sớm trước 2-3 ngày sẽ luôn chọn được đúng mẫu xe đời mới với giá ưu đãi nhất.'
      },
      {
        id: 'art-2',
        title: 'Nên thuê xe điện VinFast VF5, VF6 hay VF7 cho chuyến du lịch gia đình?',
        date: '10/12/2026',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'So sánh ưu điểm các dòng xe điện VinFast tự lái tại Đà Nẵng: êm ái, rộng rãi và tiết kiệm đến 50% chi phí nhiên liệu.',
        content: 'VinFast VF5 nhỏ gọn lý tưởng cho gia đình trẻ 2-4 người di chuyển nội thành Đà Nẵng và Hội An. VinFast VF6 rộng rãi hơn, phù hợp đi Bà Nà Hills hoặc Lăng Cô. Trong khi đó, VinFast VF7 mang đến cảm giác lái thể thao, khoang nội thất đẳng cấp cho những chuyến đi xa. Tại Vân Khánh, tất cả xe điện đều được sạc đầy trước khi giao tận tay khách hàng.'
      },
      {
        id: 'art-3',
        title: 'Lịch trình gợi ý đi Hội An – Bà Nà Hills – Huế bằng xe du lịch riêng',
        date: '04/12/2026',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Chủ động thời gian nghỉ ngơi, chụp ảnh sống ảo tại Cầu Vàng, Đèo Hải Vân và Phố Cổ Hội An mà không bị gò bó theo tour ghép.',
        content: 'Thuê xe riêng có tài xế tại Vân Khánh giúp gia đình có người lớn tuổi và trẻ nhỏ hoàn toàn thoải mái về giờ giấc. Ngày 1 đón sân bay đi Bà Nà Hills; Ngày 2 khám phá Rừng Dừa Bảy Mẫu – Phố cổ Hội An; Ngày 3 chinh phục Đèo Hải Vân – Vịnh Lăng Cô – Đại Nội Huế. Tài xế am hiểu quán ăn ngon địa phương sẽ tư vấn miễn phí suốt hành trình.'
      },
      {
        id: 'art-4',
        title: 'Bảng giá dịch vụ đưa đón sân bay Đà Nẵng & Tiên Phước 24/7 mới nhất',
        date: '28/11/2026',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        excerpt: 'Cam kết đón đúng giờ hạ cánh, giá trọn gói không phát sinh phụ phí khi chuyến bay bị trễ giờ.',
        content: 'Xe Dịch Vụ Du Lịch Vân Khánh cung cấp xe 4 chỗ, 7 chỗ và 16 chỗ chuyên tuyến Tiên Phước – Tam Kỳ – Hội An – Sân bay Quốc tế Đà Nẵng. Chỉ cần nhắn mã chuyến bay qua Zalo 0984.144.244, tài xế sẽ chủ động theo dõi giờ hạ cánh và chờ sẵn tại cổng ra để hỗ trợ hành lý cho quý khách.'
      }
    ];

    /**
     * TẠO THẺ SẢN PHẨM CHUẨN FLATSOME:
     * - % giảm giá ở góc trái bên trên
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không cắt chữ, không tràn viền
     * - Giá gốc gạch ngang + Giá khuyến mãi đỏ nổi bật
     */
    function createProductCardHTML(item) {
      const imgPrimary = driveImgUrl(item.driveId, 800);
      const imgFallback = driveFallbackUrl(item.driveId, item.name);
      const placeholder = `https://placehold.co/600x450/0c4a82/ffffff?text=${encodeURIComponent(item.name)}`;

      return `
        <article id="card-${item.id}" class="fl-product-card">
          <div class="fl-product-img-box cursor-pointer" onclick="openProductDetail('${item.id}')">
            <span class="fl-sale-badge">-${item.discount}%</span>
            <img
              src="${imgPrimary}"
              alt="${item.name}"
              loading="lazy"
              onerror="if(!this.dataset.tried){this.dataset.tried='1';this.src='${imgFallback}';}else{this.onerror=null;this.src='${placeholder}';}"
            >
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <h3 class="fl-product-name cursor-pointer hover:text-brand-primary transition" onclick="openProductDetail('${item.id}')">
                ${item.name}
              </h3>
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                <span class="text-[11px] sm:text-xs text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
                <span class="text-xs sm:text-sm font-bold text-brand-sale">${formatVND(item.salePrice)}<span class="text-[10px] sm:text-[11px] font-normal text-slate-500">${item.unit}</span></span>
              </div>
            </div>
            <div class="flex items-center gap-1.5 pt-1 border-t border-slate-100">
              <button type="button" onclick="addToCart('${item.id}')"
                class="flex-1 py-1.5 px-2 rounded-md bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-xs font-semibold transition text-center">
                Đặt xe
              </button>
              <button type="button" onclick="openProductDetail('${item.id}')"
                class="py-1.5 px-2.5 rounded-md border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] sm:text-xs font-medium transition"
                aria-label="Xem chi tiết ${item.name}">
                Chi tiết
              </button>
            </div>
          </div>
        </article>
      `;
    }

    /**
     * RENDER TẤT CẢ CÁC DANH MỤC SẢN PHẨM & BÀI VIẾT
     */
    function renderAllSections() {
      const mapSections = {
        'grid-xe-4-cho': PRODUCTS.filter(p => p.category === 'xe-4-cho'),
        'grid-xe-5-cho': PRODUCTS.filter(p => p.category === 'xe-5-cho'),
        'grid-xe-7-cho': PRODUCTS.filter(p => p.category === 'xe-7-cho'),
        'grid-xe-dien': PRODUCTS.filter(p => p.category === 'xe-dien'),
        'grid-co-tai': PRODUCTS.filter(p => p.category === 'co-tai'),
        'grid-dich-vu': PRODUCTS.filter(p => p.category === 'dich-vu'),
      };

      Object.keys(mapSections).forEach(gridId => {
        const el = document.getElementById(gridId);
        if (el) {
          el.innerHTML = mapSections[gridId].map(createProductCardHTML).join('');
        }
      });

      // Render mặc định khu vực Số sàn / Số tự động
      renderTransmissionFilter('all');

      // Render danh mục bài viết trang chủ
      const artGrid = document.getElementById('grid-articles');
      if (artGrid) {
        artGrid.innerHTML = ARTICLES.map(art => `
          <article onclick="openArticleDetail('${art.id}')"
            class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer flex flex-col">
            <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
              <img
                src="${driveImgUrl(art.driveId, 700)}"
                onerror="this.onerror=null; this.src='${driveFallbackUrl(art.driveId, art.title)}';"
                alt="${art.title}"
                loading="lazy"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
              >
            </div>
            <div class="p-3.5 flex-1 flex flex-col justify-between">
              <div>
                <div class="text-[11px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</div>
                <h3 class="text-sm font-bold text-slate-800 hover:text-brand-primary leading-snug mb-1.5">${art.title}</h3>
                <p class="text-xs text-slate-600 leading-relaxed">${art.excerpt}</p>
              </div>
              <div class="mt-3 text-xs font-semibold text-brand-primary">
                Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px] ml-0.5"></i>
              </div>
            </div>
          </article>
        `).join('');
      }
    }

    /**
     * LỌC DANH MỤC SỐ SÀN / SỐ TỰ ĐỘNG
     */
    function renderTransmissionFilter(type) {
      const grid = document.getElementById('grid-so-san-tu-dong');
      const selfDriveCars = PRODUCTS.filter(p =>
        ['xe-4-cho', 'xe-5-cho', 'xe-7-cho', 'so-san'].includes(p.category)
      );

      let list = [];
      if (type === 'MT') {
        list = selfDriveCars.filter(p => p.transmission === 'MT');
      } else if (type === 'AT') {
        list = selfDriveCars.filter(p => p.transmission === 'AT').slice(0, 4);
      } else {
        // Hiển thị đại diện cả số sàn và số tự động gọn đẹp (4 xe)
        list = [
          PRODUCTS.find(p => p.id === 'vios-mt'),
          PRODUCTS.find(p => p.id === 'xpander-mt'),
          PRODUCTS.find(p => p.id === 'vios-2021'),
          PRODUCTS.find(p => p.id === 'xpander-2022')
        ].filter(Boolean);
      }

      grid.innerHTML = list.map(createProductCardHTML).join('');

      // Cập nhật trạng thái nút lọc
      ['all', 'at', 'mt'].forEach(key => {
        const btn = document.getElementById('btn-trans-' + key);
        if (!btn) return;
        const isActive = (type.toLowerCase() === key);
        btn.className = isActive
          ? 'px-3 py-1 rounded-full text-xs font-semibold bg-brand-primary text-white transition'
          : 'px-3 py-1 rounded-full text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-primary transition';
      });
    }

    /* ========================================================================
       BANNER SLIDER TỰ TRƯỢT MỖI 3 GIÂY (3000ms)
       ======================================================================== */
    let currentBannerIndex = 0;
    const totalBanners = 2;
    let bannerTimer = null;

    function updateBannerUI() {
      const track = document.getElementById('banner-track');
      if (track) {
        track.style.transform = `translateX(-${currentBannerIndex * 100}%)`;
      }
      document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
        if (idx === currentBannerIndex) {
          dot.className = 'banner-dot w-5 h-2 rounded-full bg-brand-accent transition-all';
        } else {
          dot.className = 'banner-dot w-2 h-2 rounded-full bg-white/60 transition-all';
        }
      });
    }

    function nextBanner() {
      currentBannerIndex = (currentBannerIndex + 1) % totalBanners;
      updateBannerUI();
      restartBannerTimer();
    }

    function prevBanner() {
      currentBannerIndex = (currentBannerIndex - 1 + totalBanners) % totalBanners;
      updateBannerUI();
      restartBannerTimer();
    }

    function goToBanner(idx) {
      currentBannerIndex = idx;
      updateBannerUI();
      restartBannerTimer();
    }

    function restartBannerTimer() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        currentBannerIndex = (currentBannerIndex + 1) % totalBanners;
        updateBannerUI();
      }, 3000);
    }

    /* ========================================================================
       TÌM KIẾM TRỰC TIẾP TRÊN HEADER
       ======================================================================== */
    function handleLiveSearch(keyword) {
      const dropdown = document.getElementById('search-results-dropdown');
      const q = keyword.trim().toLowerCase();
      if (!q) {
        dropdown.classList.add('hidden');
        dropdown.innerHTML = '';
        return;
      }

      const matches = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.categoryLabel.toLowerCase().includes(q) ||
        p.specs.toLowerCase().includes(q)
      );

      if (matches.length === 0) {
        dropdown.innerHTML = `<div class="p-3 text-xs text-slate-500 text-center">Không tìm thấy dòng xe phù hợp với "${keyword}"</div>`;
      } else {
        dropdown.innerHTML = matches.slice(0, 6).map(item => `
          <div onclick="selectSearchItem('${item.id}')"
            class="flex items-center gap-3 p-2.5 hover:bg-slate-50 cursor-pointer transition">
            <img src="${driveImgUrl(item.driveId, 200)}" alt="${item.name}"
              class="w-12 h-9 object-cover rounded border border-slate-100 shrink-0">
            <div class="min-w-0 flex-1">
              <div class="text-xs font-semibold text-slate-800 truncate">${item.name}</div>
              <div class="text-[11px] font-bold text-brand-sale">${formatVND(item.salePrice)}${item.unit}</div>
            </div>
          </div>
        `).join('');
      }
      dropdown.classList.remove('hidden');
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('search-input');
      handleLiveSearch(input.value);
    }

    function selectSearchItem(id) {
      document.getElementById('search-results-dropdown').classList.add('hidden');
      openProductDetail(id);
    }

    // Ẩn gợi ý tìm kiếm khi bấm ra ngoài
    document.addEventListener('click', (e) => {
      const form = document.getElementById('search-form');
      const dropdown = document.getElementById('search-results-dropdown');
      if (form && dropdown && !form.contains(e.target) && !dropdown.contains(e.target)) {
        dropdown.classList.add('hidden');
      }
    });

    /* ========================================================================
       GIỎ HÀNG ĐẶT XE (FLATSOME CART DRAWER)
       ======================================================================== */
    let cart = [];

    function addToCart(productId) {
      const product = PRODUCTS.find(p => p.id === productId);
      if (!product) return;

      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ đặt xe`);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find(c => c.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(c => c.id !== productId);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cart-count-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalAmount = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      badge.textContent = totalCount;
      totalEl.textContent = formatVND(totalAmount);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-12 text-slate-400 space-y-2">
            <i class="fa-solid fa-car-side text-3xl text-slate-300"></i>
            <p class="text-xs sm:text-sm">Chưa có xe nào trong danh sách đặt.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex items-center gap-3 p-2.5 bg-white border border-slate-200 rounded-lg">
          <img src="${driveImgUrl(item.driveId, 200)}" alt="${item.name}"
            class="w-16 h-12 object-cover rounded shrink-0">
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-slate-800 break-words">${item.name}</div>
            <div class="text-xs font-bold text-brand-sale mt-0.5">${formatVND(item.salePrice)}${item.unit}</div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)"
                class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)"
                class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 xe để đặt lịch!');
        return;
      }
      const names = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
      closeCartDrawer();
      document.getElementById('q-car').value = names;
      scrollToSection('bao-gia-form');
      showToast('Đã điền danh sách xe vào form báo giá!');
    }

    /* ========================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM & BÀI VIẾT
       ======================================================================== */
    function openProductDetail(productId) {
      const item = PRODUCTS.find(p => p.id === productId);
      if (!item) return;

      const modal = document.getElementById('detail-modal');
      const body = document.getElementById('detail-modal-body');

      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
            <span class="fl-sale-badge">-${item.discount}%</span>
            <img src="${driveImgUrl(item.driveId, 1000)}"
              onerror="this.onerror=null; this.src='${driveFallbackUrl(item.driveId, item.name)}';"
              alt="${item.name}" class="w-full h-full object-cover">
          </div>
          <div class="space-y-3">
            <div class="text-xs font-semibold text-brand-primary uppercase">${item.categoryLabel}</div>
            <h3 class="text-lg font-extrabold text-slate-900 leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
              <span class="text-xl font-extrabold text-brand-sale">${formatVND(item.salePrice)}<span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${item.specs}</p>
            <ul class="text-xs text-slate-600 space-y-1.5 bg-slate-50 p-3 rounded-lg border border-slate-100">
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i> Giao xe tận nơi tại Đà Nẵng &amp; Tiên Phước</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i> Xe vệ sinh khử khuẩn sạch sẽ trước khi giao</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i> Hỗ trợ sự cố kỹ thuật trên đường 24/7</li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-2">
              <button type="button" onclick="addToCart('${item.id}'); closeDetailModal(); openCartDrawer();"
                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-xs sm:text-sm transition">
                Thêm vào giỏ đặt xe
              </button>
              <a href="tel:0984144244"
                class="py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs sm:text-sm transition">
                Gọi 0984.144.244
              </a>
            </div>
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openArticleDetail(articleId) {
      const art = ARTICLES.find(a => a.id === articleId);
      if (!art) return;

      const modal = document.getElementById('detail-modal');
      const body = document.getElementById('detail-modal-body');

      body.innerHTML = `
        <div class="space-y-4">
          <div class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${art.date} • Xe Dịch Vụ Du Lịch Vân Khánh</div>
          <h3 class="text-lg sm:text-xl font-extrabold text-brand-primary leading-snug">${art.title}</h3>
          <div class="rounded-xl overflow-hidden aspect-[16/9] bg-slate-100">
            <img src="${driveImgUrl(art.driveId, 1000)}" alt="${art.title}" class="w-full h-full object-cover">
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">${art.content}</p>
          <div class="p-4 rounded-xl bg-brand-light text-xs sm:text-sm text-brand-primary flex flex-wrap items-center justify-between gap-2">
            <span>Cần tư vấn đặt xe nhanh? Gọi ngay <strong>0984.144.244</strong></span>
            <a href="#bao-gia-form" onclick="closeDetailModal()"
              class="px-4 py-2 rounded-lg bg-brand-primary text-white font-semibold text-xs">Nhận báo giá</a>
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ========================================================================
       XỬ LÝ FORM YÊU CẦU BÁO GIÁ & TIỆN ÍCH ĐIỀU HƯỚNG
       ======================================================================== */
    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      const service = document.getElementById('q-service').value;
      const car = document.getElementById('q-car').value.trim();

      const modal = document.getElementById('detail-modal');
      const body = document.getElementById('detail-modal-body');

      body.innerHTML = `
        <div class="text-center py-4 space-y-3">
          <div class="w-14 h-14 mx-auto rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl">
            <i class="fa-solid fa-circle-check"></i>
          </div>
          <h3 class="text-lg font-extrabold text-slate-900">Đã tiếp nhận yêu cầu báo giá!</h3>
          <p class="text-sm text-slate-600 max-w-md mx-auto">
            Cảm ơn <strong>${name}</strong>. Vân Khánh đã ghi nhận yêu cầu <strong>${service}</strong> ${car ? `(${car})` : ''} và sẽ liên hệ số <strong>${phone}</strong> trong vòng 5 phút.
          </p>
          <div class="flex flex-wrap justify-center gap-2 pt-2">
            <a href="https://zalo.me/0984144244" target="_blank" rel="noopener noreferrer"
              class="px-5 py-2.5 rounded-lg bg-[#0068FF] text-white font-bold text-xs sm:text-sm">
              Kết nối Zalo 0984.144.244 ngay
            </a>
            <button type="button" onclick="closeDetailModal()"
              class="px-5 py-2.5 rounded-lg border border-slate-300 text-slate-700 font-semibold text-xs sm:text-sm">
              Đóng lại
            </button>
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.getElementById('quote-request-form').reset();
    }

    function prefillQuote(serviceText) {
      const sel = document.getElementById('q-service');
      if (sel) {
        for (let opt of sel.options) {
          if (opt.value === serviceText) {
            sel.value = serviceText;
            break;
          }
        }
      }
    }

    function scrollToSection(id) {
      const el = document.getElementById(id);
      if (el) {
        el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function highlightItem(itemId) {
      setTimeout(() => {
        const card = document.getElementById('card-' + itemId);
        if (card) {
          card.scrollIntoView({ behavior: 'smooth', block: 'center' });
          card.classList.add('ring-2', 'ring-brand-accent');
          setTimeout(() => card.classList.remove('ring-2', 'ring-brand-accent'), 2000);
        }
      }, 150);
    }

    function filterByGroup() {
      scrollToSection('xe-4-cho');
    }

    function resetFilter() {
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    /* Menu điện thoại */
    function openMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
      document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.add('hidden');
      document.getElementById('mobile-drawer').classList.add('-translate-x-full');
    }

    function toggleMobileSubmenu(id, btn) {
      const sub = document.getElementById(id);
      const icon = btn.querySelector('i');
      if (sub) {
        sub.classList.toggle('hidden');
        if (icon) icon.classList.toggle('rotate-180');
      }
    }

    /* Toast thông báo */
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => box.classList.add('hidden'), 2600);
    }

    /* Khởi chạy toàn bộ ứng dụng sau khi tải trang */
    window.addEventListener('DOMContentLoaded', () => {
      renderAllSections();
      renderCart();
      updateBannerUI();
      restartBannerTimer();

      const openBtn = document.getElementById('mobile-menu-open');
      if (openBtn) openBtn.addEventListener('click', openMobileMenu);
    });
  </script>
</body>
</html>
