<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Đà Thành Car - Gara Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng | dathanhcar.com</title>
  <meta name="description" content="Gara Ô Tô Đà Thành Car - 330-332-334 Mai Chí Thọ, Cẩm Lệ, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh ô tô, cứu hộ 24/7. Hotline: 0906.692.752." />
  <link rel="canonical" href="https://dathanhcar.com/" />

  <!-- Ảnh Thumbnail Logo khi chia sẻ đường link website trên Facebook, Zalo -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://dathanhcar.com/" />
  <meta property="og:site_name" content="Đà Thành Car" />
  <meta property="og:title" content="Đà Thành Car | Gara Sửa Chữa &amp; Bảo Dưỡng Ô Tô Đà Nẵng" />
  <meta property="og:description" content="Địa chỉ: 330-332-334 Mai Chí Thọ, Cẩm Lệ, Đà Nẵng. Hotline/Zalo: 0906.692.752. Chăm sóc, sửa chữa &amp; cứu hộ ô tô 24/7 chuyên nghiệp." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c=w1200" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c=w1200" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c=w128" />

  <!-- Font chữ Inter chuẩn hiện đại & Icon FontAwesome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS CDN & Cấu hình bảng màu theo tông Logo Đà Thành Car (Xanh Navy - Đỏ - Trắng) -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0F2547',   /* Xanh Navy đậm chuẩn Gara ô tô */
              dark: '#091830',      /* Xanh Navy sâu */
              accent: '#C81E1E',    /* Đỏ thể thao đồng bộ nhận diện */
              accentHover: '#A61717',
              gold: '#D97706',      /* Điểm nhấn vàng kim nhẹ */
              light: '#F4F6F9',     /* Nền xám sáng thanh lịch Flatsome */
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Khóa tuyệt đối tràn ngang để giao diện không bị lệch sang phải trên PC & Mobile */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      font-family: 'Inter', sans-serif;
      scroll-behavior: smooth;
      background-color: #ffffff;
      color: #1e293b;
    }

    /* Chiều ngang chuẩn 98% màn hình máy tính theo yêu cầu */
    .dt-container {
      width: 96%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
    }
    @media (min-width: 1024px) {
      .dt-container {
        width: 98%;
        max-width: 98%;
      }
    }

    /* Kích thước chuẩn 2 Banner tự trượt bằng nhau: Mobile 300x250 | PC 1920x1000 */
    .hero-banner-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .hero-banner-box {
        aspect-ratio: 1920 / 1000;
        max-height: 760px;
      }
    }

    /* Hiệu ứng chuyển mượt cho Banner */
    .banner-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.7s ease-in-out, visibility 0.7s ease-in-out;
    }
    .banner-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Menu danh mục 1 hàng trên máy tính - không bao giờ rớt chữ trong tên danh mục */
    .desktop-nav-link {
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }

    /* Dropdown mượt phong cách Flatsome */
    .nav-dropdown:hover .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* Gạch chân tiêu đề section đơn giản chuẩn Flatsome UX Builder */
    .ux-section-title {
      position: relative;
      display: inline-block;
      padding-bottom: 10px;
    }
    .ux-section-title::after {
      content: '';
      position: absolute;
      left: 50%;
      bottom: 0;
      transform: translateX(-50%);
      width: 56px;
      height: 3px;
      background-color: #C81E1E;
      border-radius: 999px;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi bật */
    @keyframes softPulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.45); }
      50% { box-shadow: 0 0 0 10px rgba(200, 30, 30, 0); }
    }
    .hotline-pulse {
      animation: softPulse 2.2s infinite;
    }
  </style>
</head>
<body class="bg-white text-slate-800 antialiased pb-16 md:pb-0">

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: HEADER (HÀNG TRÊN: LOGO GỌN + TÌM KIẾM | HÀNG DƯỚI: DANH MỤC 1 HÀNG) -->
  <!-- KHÔNG ĐỂ NÚT GỌI NGAY TRÊN HEADER ĐỂ TRÁNH TRÀN VIỀN -->
  <!-- ===================================================================== -->
  <header id="site-header" class="sticky top-0 z-40 w-full bg-white border-b border-slate-200 shadow-sm">
    <!-- Hàng trên: Logo chỉnh gọn nhỏ + Thanh tìm kiếm -->
    <div class="w-full bg-white border-b border-slate-100">
      <div class="dt-container py-2 sm:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Logo Đà Thành Car gọn nhỏ -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 focus:outline-none">
          <img
            src="https://lh3.googleusercontent.com/d/1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c=w500"
            data-drive-id="1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c"
            alt="Logo Đà Thành Car"
            onerror="handleImgFallback(this, 'Logo Da Thanh Car')"
            class="h-9 sm:h-11 w-auto max-w-[125px] sm:max-w-[160px] object-contain rounded-md"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm font-extrabold tracking-tight text-brand-primary uppercase">ĐÀ THÀNH CAR</span>
            <span class="text-[11px] font-medium text-slate-500">dathanhcar.com</span>
          </div>
        </a>

        <!-- Ô tìm kiếm ở hàng trên cùng -->
        <div class="relative flex-1 max-w-md ml-auto">
          <form id="header-search-form" class="flex items-center w-full" onsubmit="handleSiteSearch(event)">
            <input
              id="header-search-input"
              type="text"
              autocomplete="off"
              placeholder="Tìm dịch vụ, bảo dưỡng, sửa chữa..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-11 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:bg-white transition-colors"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 h-7 sm:h-8 w-8 sm:w-9 flex items-center justify-center bg-brand-primary hover:bg-brand-accent text-white rounded-md transition-colors"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>

          <!-- Hộp kết quả tìm kiếm nhanh -->
          <div id="search-results-box" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-72 overflow-y-auto p-2"></div>
        </div>

        <!-- Nút mở Menu Mobile -->
        <button
          id="mobile-menu-toggle"
          type="button"
          aria-label="Mở danh mục"
          onclick="toggleMobileMenu()"
          class="lg:hidden shrink-0 h-9 w-9 flex items-center justify-center rounded-lg border border-slate-300 text-brand-primary hover:bg-slate-100 transition-colors"
        >
          <i id="mobile-menu-icon" class="fa-solid fa-bars text-base"></i>
        </button>
      </div>
    </div>

    <!-- Hàng dưới (Máy tính): Thanh danh mục chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng -->
    <nav class="hidden lg:block w-full bg-brand-primary text-white">
      <div class="dt-container">
        <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0 m-0 list-none">
          <li>
            <a href="#trang-chu" class="desktop-nav-link px-3 xl:px-4 py-2.5 text-[12.5px] xl:text-[13.5px] font-semibold uppercase tracking-wide hover:bg-brand-accent transition-colors">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="desktop-nav-link px-3 xl:px-4 py-2.5 text-[12.5px] xl:text-[13.5px] font-semibold uppercase tracking-wide hover:bg-brand-accent transition-colors">
              Giới thiệu
            </a>
          </li>
          <li class="relative nav-dropdown">
            <a href="#dich-vu" class="desktop-nav-link px-3 xl:px-4 py-2.5 text-[12.5px] xl:text-[13.5px] font-semibold uppercase tracking-wide hover:bg-brand-accent transition-colors">
              <span>Dịch vụ sửa chữa</span>
              <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
            </a>
            <!-- Danh mục con 5 dịch vụ chính -->
            <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50 list-none">
              <li>
                <a href="#dich-vu" onclick="filterServices('bao-duong')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent border-b border-slate-100">
                  Bảo dưỡng định kỳ
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('dong-co')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent border-b border-slate-100">
                  Sửa chữa Động cơ – Hộp số
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('gam-lai')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent border-b border-slate-100">
                  Sửa chữa Hệ thống Gầm – Lái – Phanh
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('dien-lanh')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent border-b border-slate-100">
                  Điện – Điện lạnh ô tô
                </a>
              </li>
              <li>
                <a href="#dich-vu" onclick="filterServices('cuu-ho')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-brand-light hover:text-brand-accent">
                  Cứu hộ ô tô 24/7
                </a>
              </li>
            </ul>
          </li>
          <li>
            <a href="#bang-gia" class="desktop-nav-link px-3 xl:px-4 py-2.5 text-[12.5px] xl:text-[13.5px] font-semibold uppercase tracking-wide hover:bg-brand-accent transition-colors">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="desktop-nav-link px-3 xl:px-4 py-2.5 text-[12.5px] xl:text-[13.5px] font-semibold uppercase tracking-wide hover:bg-brand-accent transition-colors">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" class="desktop-nav-link px-3 xl:px-4 py-2.5 text-[12.5px] xl:text-[13.5px] font-semibold uppercase tracking-wide hover:bg-brand-accent transition-colors">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Menu xổ xuống tối ưu cho điện thoại & máy tính bảng -->
    <div id="mobile-menu" class="hidden lg:hidden w-full bg-white border-t border-slate-200 shadow-lg">
      <div class="dt-container py-3 flex flex-col gap-1">
        <a href="#trang-chu" onclick="closeMobileMenu()" class="px-3 py-2.5 text-sm font-semibold text-brand-primary rounded-lg hover:bg-brand-light">Trang chủ</a>
        <a href="#gioi-thieu" onclick="closeMobileMenu()" class="px-3 py-2.5 text-sm font-semibold text-brand-primary rounded-lg hover:bg-brand-light">Giới thiệu</a>

        <!-- Accordion Dịch vụ trên Mobile -->
        <div class="rounded-lg bg-slate-50 p-2">
          <button type="button" onclick="toggleMobileSubmenu()" class="w-full flex items-center justify-between px-2 py-1.5 text-sm font-semibold text-brand-primary">
            <span>Dịch vụ sửa chữa</span>
            <i id="mobile-sub-chevron" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
          <div id="mobile-submenu" class="mt-1 pl-3 flex flex-col gap-1 border-l-2 border-brand-accent/40">
            <a href="#dich-vu" onclick="filterServices('bao-duong'); closeMobileMenu();" class="py-1.5 px-2 text-xs font-medium text-slate-700 hover:text-brand-accent">• Bảo dưỡng định kỳ</a>
            <a href="#dich-vu" onclick="filterServices('dong-co'); closeMobileMenu();" class="py-1.5 px-2 text-xs font-medium text-slate-700 hover:text-brand-accent">• Sửa chữa Động cơ – Hộp số</a>
            <a href="#dich-vu" onclick="filterServices('gam-lai'); closeMobileMenu();" class="py-1.5 px-2 text-xs font-medium text-slate-700 hover:text-brand-accent">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
            <a href="#dich-vu" onclick="filterServices('dien-lanh'); closeMobileMenu();" class="py-1.5 px-2 text-xs font-medium text-slate-700 hover:text-brand-accent">• Điện – Điện lạnh ô tô</a>
            <a href="#dich-vu" onclick="filterServices('cuu-ho'); closeMobileMenu();" class="py-1.5 px-2 text-xs font-medium text-slate-700 hover:text-brand-accent">• Cứu hộ ô tô 24/7</a>
          </div>
        </div>

        <a href="#bang-gia" onclick="closeMobileMenu()" class="px-3 py-2.5 text-sm font-semibold text-brand-primary rounded-lg hover:bg-brand-light">Bảng giá</a>
        <a href="#tin-tuc" onclick="closeMobileMenu()" class="px-3 py-2.5 text-sm font-semibold text-brand-primary rounded-lg hover:bg-brand-light">Tin tức</a>
        <a href="#lien-he" onclick="closeMobileMenu()" class="px-3 py-2.5 text-sm font-semibold text-brand-primary rounded-lg hover:bg-brand-light">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: SLIDER 2 BANNER CHUYÊN NGHIỆP TỰ TRƯỢT 3 GIÂY     -->
  <!-- PC: 1920x1000 px | MOBILE: 300x250 px | CHỮ CÁCH XA VIỀN, KHÔNG CẮT CHỮ -->
  <!-- ===================================================================== -->
  <section id="trang-chu" class="w-full pt-2 sm:pt-3 bg-white">
    <div class="dt-container">
      <div
        id="hero-slider"
        class="hero-banner-box rounded-xl sm:rounded-2xl shadow-md bg-brand-dark select-none"
        ontouchstart="handleBannerTouchStart(event)"
        ontouchend="handleBannerTouchEnd(event)"
      >
        <!-- BANNER 1 -->
        <div class="banner-slide active" data-slide="0">
          <img
            src="https://lh3.googleusercontent.com/d/1iDha8Qbl_aQEr4QFp0E4BOVoenZGhPf5=w1920"
            data-drive-id="1iDha8Qbl_aQEr4QFp0E4BOVoenZGhPf5"
            alt="Gara Ô Tô Đà Thành Car - 330-332-334 Mai Chí Thọ, Cẩm Lệ, Đà Nẵng"
            onerror="handleImgFallback(this, 'Da Thanh Car Garage')"
            class="w-full h-full object-cover object-center"
          />
          <!-- Lớp phủ gradient đảm bảo chữ nổi bật tuyệt đối -->
          <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/90 via-brand-primary/70 to-brand-dark/35"></div>
          <!-- Vùng nội dung cách xa viền ảnh banner (safe padding cả Mobile & PC) -->
          <div class="absolute inset-0 flex items-center">
            <div class="w-full px-8 sm:px-14 md:px-20 lg:px-28 py-6 sm:py-10">
              <div class="max-w-2xl text-white space-y-2 sm:space-y-4">
                <p class="text-[11px] sm:text-sm md:text-base font-semibold tracking-wider uppercase text-amber-300 leading-snug">
                  Gara Ô Tô Đà Thành Car • Đà Nẵng
                </p>
                <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                  BẢO DƯỠNG &amp; SỬA CHỮA Ô TÔ CHUYÊN NGHIỆP
                </h1>
                <p class="text-[11px] sm:text-sm md:text-lg text-slate-100 leading-relaxed max-w-xl">
                  Động cơ – Hộp số – Gầm – Lái – Phanh – Điện lạnh chuẩn quy trình. Báo giá minh bạch, phụ tùng chính hãng.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#bao-gia-form" class="inline-flex items-center justify-center px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-sm font-bold shadow transition-colors">
                    Đặt lịch &amp; Báo giá
                  </a>
                  <a href="#dich-vu" class="inline-flex items-center justify-center px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-[11px] sm:text-sm font-semibold transition-colors">
                    Xem dịch vụ
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- BANNER 2 -->
        <div class="banner-slide" data-slide="1">
          <img
            src="https://lh3.googleusercontent.com/d/13_79yb8O1xDXyxMD3YboxDns97HVBjnv=w1920"
            data-drive-id="13_79yb8O1xDXyxMD3YboxDns97HVBjnv"
            alt="Xưởng sửa chữa &amp; cứu hộ ô tô 24/7 Đà Thành Car"
            onerror="handleImgFallback(this, 'Cuu Ho O To 24/7')"
            class="w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/90 via-brand-primary/70 to-brand-dark/35"></div>
          <div class="absolute inset-0 flex items-center">
            <div class="w-full px-8 sm:px-14 md:px-20 lg:px-28 py-6 sm:py-10">
              <div class="max-w-2xl text-white space-y-2 sm:space-y-4">
                <p class="text-[11px] sm:text-sm md:text-base font-semibold tracking-wider uppercase text-amber-300 leading-snug">
                  330-332-334 Mai Chí Thọ • Cẩm Lệ • Đà Nẵng
                </p>
                <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                  CHẨN ĐOÁN CHÍNH XÁC – CỨU HỘ Ô TÔ 24/7
                </h2>
                <p class="text-[11px] sm:text-sm md:text-lg text-slate-100 leading-relaxed max-w-xl">
                  Trang thiết bị hiện đại, kỹ thuật viên giàu kinh nghiệm. Hỗ trợ kích bình, thay lốp, cẩu kéo nhanh chóng mọi lúc.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="tel:0906692752" class="inline-flex items-center justify-center gap-1.5 px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-sm font-bold shadow transition-colors">
                    <i class="fa-solid fa-phone-volume"></i>
                    <span>0906.692.752</span>
                  </a>
                  <a href="#lien-he" class="inline-flex items-center justify-center px-3.5 sm:px-6 py-2 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 backdrop-blur-sm border border-white/40 text-white text-[11px] sm:text-sm font-semibold transition-colors">
                    Bản đồ chỉ đường
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều hướng trái / phải tinh gọn -->
        <button
          type="button"
          aria-label="Banner trước"
          onclick="prevBanner()"
          class="hidden sm:flex absolute left-3 top-1/2 -translate-y-1/2 z-10 w-9 h-9 md:w-10 md:h-10 items-center justify-center rounded-full bg-black/35 hover:bg-brand-accent text-white transition-colors"
        >
          <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
        </button>
        <button
          type="button"
          aria-label="Banner tiếp theo"
          onclick="nextBanner()"
          class="hidden sm:flex absolute right-3 top-1/2 -translate-y-1/2 z-10 w-9 h-9 md:w-10 md:h-10 items-center justify-center rounded-full bg-black/35 hover:bg-brand-accent text-white transition-colors"
        >
          <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo Slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
          <button type="button" onclick="goToBanner(0)" aria-label="Slide 1" class="banner-dot w-6 h-2 rounded-full bg-white transition-all"></button>
          <button type="button" onclick="goToBanner(1)" aria-label="Slide 2" class="banner-dot w-2.5 h-2 rounded-full bg-white/50 transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: THANH 4 GIÁ TRỊ CAM KẾT (PHONG CÁCH OTOBAOKHOA)    -->
  <!-- ===================================================================== -->
  <section class="w-full py-5 sm:py-7 bg-brand-light border-y border-slate-200 mt-4">
    <div class="dt-container">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
        <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex items-start gap-3">
          <div class="w-9 h-9 sm:w-11 sm:h-11 shrink-0 rounded-lg bg-brand-primary text-white flex items-center justify-center">
            <i class="fa-solid fa-truck-pickup text-sm sm:text-lg"></i>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Cứu hộ 24/7</h3>
            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Hỗ trợ nhanh tại Đà Nẵng: 0906.692.752</p>
          </div>
        </div>

        <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex items-start gap-3">
          <div class="w-9 h-9 sm:w-11 sm:h-11 shrink-0 rounded-lg bg-brand-accent text-white flex items-center justify-center">
            <i class="fa-solid fa-shield-halved text-sm sm:text-lg"></i>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Bảo hành rõ ràng</h3>
            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Phụ tùng chính hãng, cam kết chất lượng</p>
          </div>
        </div>

        <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex items-start gap-3">
          <div class="w-9 h-9 sm:w-11 sm:h-11 shrink-0 rounded-lg bg-brand-primary text-white flex items-center justify-center">
            <i class="fa-solid fa-screwdriver-wrench text-sm sm:text-lg"></i>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Kỹ thuật tay nghề cao</h3>
            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Đội ngũ thợ giàu kinh nghiệm đa dòng xe</p>
          </div>
        </div>

        <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex items-start gap-3">
          <div class="w-9 h-9 sm:w-11 sm:h-11 shrink-0 rounded-lg bg-brand-accent text-white flex items-center justify-center">
            <i class="fa-solid fa-file-invoice-dollar text-sm sm:text-lg"></i>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-brand-primary uppercase">Minh bạch chi phí</h3>
            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5 leading-snug">Kiểm tra kỹ, báo giá chi tiết trước khi làm</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: DANH MỤC DỊCH VỤ SỬA CHỮA & GÓI SẢN PHẨM          -->
  <!-- HIỂN THỊ 2 CỘT TRÊN ĐIỆN THOẠI, TÊN ĐẦY ĐỦ KHÔNG TRÀN/THIẾU CHỮ       -->
  <!-- KHÔNG CÓ NHÃN DÁN TRÊN TRANG CHỦ                                      -->
  <!-- ===================================================================== -->
  <section id="dich-vu" class="w-full py-10 sm:py-14 bg-white">
    <div class="dt-container">
      <!-- Tiêu đề section Flatsome đơn giản -->
      <div class="text-center max-w-3xl mx-auto mb-6 sm:mb-8">
        <h2 class="ux-section-title text-lg sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
          Dịch Vụ Sửa Chữa &amp; Bảo Dưỡng Ô Tô
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-3 leading-relaxed">
          Đà Thành Car cung cấp đầy đủ hạng mục bảo dưỡng, sửa chữa máy – gầm – điện lạnh và cứu hộ lưu động cho các dòng xe Toyota, Hyundai, Kia, Mazda, Honda, Ford, Mitsubishi, Mercedes, BMW...
        </p>
      </div>

      <!-- Thanh lọc danh mục trang chủ nhỏ gọn (không tràn viền) -->
      <div id="service-tabs" class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6 sm:mb-8">
        <button type="button" onclick="filterServices('all')" data-cat="all" class="service-tab-btn px-3 py-1.5 sm:px-4 sm:py-2 rounded-lg text-xs font-semibold bg-brand-primary text-white border border-brand-primary transition-colors">
          Tất cả dịch vụ
        </button>
        <button type="button" onclick="filterServices('bao-duong')" data-cat="bao-duong" class="service-tab-btn px-3 py-1.5 sm:px-4 sm:py-2 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors">
          Bảo dưỡng định kỳ
        </button>
        <button type="button" onclick="filterServices('dong-co')" data-cat="dong-co" class="service-tab-btn px-3 py-1.5 sm:px-4 sm:py-2 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors">
          Động cơ – Hộp số
        </button>
        <button type="button" onclick="filterServices('gam-lai')" data-cat="gam-lai" class="service-tab-btn px-3 py-1.5 sm:px-4 sm:py-2 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors">
          Gầm – Lái – Phanh
        </button>
        <button type="button" onclick="filterServices('dien-lanh')" data-cat="dien-lanh" class="service-tab-btn px-3 py-1.5 sm:px-4 sm:py-2 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors">
          Điện – Điện lạnh
        </button>
        <button type="button" onclick="filterServices('cuu-ho')" data-cat="cuu-ho" class="service-tab-btn px-3 py-1.5 sm:px-4 sm:py-2 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors">
          Cứu hộ 24/7
        </button>
      </div>

      <!-- Lưới 5 Danh mục chính + Gói dịch vụ sản phẩm (Chia 2 cột chuẩn trên Mobile, 4 cột trên PC) -->
      <div id="services-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5">
        <!-- Dữ liệu được render tự động từ JS để hỗ trợ lọc & tìm kiếm tức thì -->
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: GIỚI THIỆU ĐÀ THÀNH CAR                           -->
  <!-- ===================================================================== -->
  <section id="gioi-thieu" class="w-full py-10 sm:py-14 bg-brand-light border-y border-slate-200">
    <div class="dt-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-10 items-center">
        <!-- Cột ảnh xưởng thực tế -->
        <div class="lg:col-span-6 grid grid-cols-2 gap-3">
          <div class="col-span-2 rounded-xl overflow-hidden shadow-md bg-white border border-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1iDha8Qbl_aQEr4QFp0E4BOVoenZGhPf5=w1000"
              data-drive-id="1iDha8Qbl_aQEr4QFp0E4BOVoenZGhPf5"
              alt="Mặt tiền Gara Ô Tô Đà Thành Car"
              onerror="handleImgFallback(this, 'Gara Da Thanh Car')"
              class="w-full aspect-[16/10] object-cover"
            />
          </div>
          <div class="rounded-xl overflow-hidden shadow-sm bg-white border border-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/13_79yb8O1xDXyxMD3YboxDns97HVBjnv=w800"
              data-drive-id="13_79yb8O1xDXyxMD3YboxDns97HVBjnv"
              alt="Không gian xưởng sửa chữa Đà Thành Car"
              onerror="handleImgFallback(this, 'Xuong Sua Chua')"
              class="w-full aspect-[4/3] object-cover"
            />
          </div>
          <div class="rounded-xl overflow-hidden shadow-sm bg-white border border-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w800"
              data-drive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy"
              alt="Kỹ thuật viên bảo dưỡng xe tại Đà Thành Car"
              onerror="handleImgFallback(this, 'Ky Thuat Vien')"
              class="w-full aspect-[4/3] object-cover"
            />
          </div>
        </div>

        <!-- Cột nội dung giới thiệu -->
        <div class="lg:col-span-6 space-y-4">
          <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-brand-accent">
            Về Chúng Tôi • Công Ty TNHH Đà Thành Car
          </p>
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-primary leading-tight">
            Gara Sửa Chữa &amp; Chăm Sóc Ô Tô Tin Cậy Tại Cẩm Lệ, Đà Nẵng
          </h2>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
            Tọa lạc ngay mặt tiền rộng rãi tại <strong>330-332-334 Mai Chí Thọ, Hòa Xuân, Cẩm Lệ, Đà Nẵng</strong>, <strong>Đà Thành Car</strong> là địa chỉ quen thuộc của đông đảo chủ xe tại Đà Nẵng và khu vực miền Trung.
          </p>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
            Với hệ thống cầu nâng chuyên dụng, thiết bị chẩn đoán lỗi ECU hiện đại cùng đội ngũ kỹ thuật viên tâm huyết, chúng tôi cam kết kiểm tra đúng bệnh, báo đúng giá, sử dụng dầu nhớt và phụ tùng chính hãng giúp xế yêu của bạn luôn vận hành bền bỉ và an toàn trên mọi cung đường.
          </p>

          <!-- Thông số nổi bật đơn giản -->
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
            <div class="bg-white rounded-xl p-3 border border-slate-200 text-center">
              <div class="text-lg sm:text-xl font-extrabold text-brand-accent">5.000+</div>
              <div class="text-[11px] font-medium text-slate-600 mt-0.5">Lượt xe bảo dưỡng</div>
            </div>
            <div class="bg-white rounded-xl p-3 border border-slate-200 text-center">
              <div class="text-lg sm:text-xl font-extrabold text-brand-primary">100%</div>
              <div class="text-[11px] font-medium text-slate-600 mt-0.5">Phụ tùng rõ nguồn gốc</div>
            </div>
            <div class="bg-white rounded-xl p-3 border border-slate-200 text-center">
              <div class="text-lg sm:text-xl font-extrabold text-brand-accent">24/7</div>
              <div class="text-[11px] font-medium text-slate-600 mt-0.5">Cứu hộ khẩn cấp</div>
            </div>
            <div class="bg-white rounded-xl p-3 border border-slate-200 text-center">
              <div class="text-lg sm:text-xl font-extrabold text-brand-primary">98%</div>
              <div class="text-[11px] font-medium text-slate-600 mt-0.5">Khách hàng hài lòng</div>
            </div>
          </div>

          <div class="pt-2 flex flex-wrap gap-3">
            <a href="#bao-gia-form" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-accent text-white text-xs sm:text-sm font-bold transition-colors">
              <i class="fa-solid fa-calendar-check"></i>
              <span>Đặt lịch bảo dưỡng</span>
            </a>
            <a href="#lien-he" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-white border border-brand-primary text-brand-primary hover:bg-brand-primary hover:text-white text-xs sm:text-sm font-bold transition-colors">
              <i class="fa-solid fa-location-dot"></i>
              <span>Xem vị trí Gara</span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: BẢNG GIÁ DỊCH VỤ THAM KHẢO                        -->
  <!-- ===================================================================== -->
  <section id="bang-gia" class="w-full py-10 sm:py-14 bg-white">
    <div class="dt-container">
      <div class="text-center max-w-3xl mx-auto mb-7 sm:mb-9">
        <h2 class="ux-section-title text-lg sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
          Bảng Giá Dịch Vụ Tham Khảo
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-3 leading-relaxed">
          Mức giá minh bạch theo từng hạng mục và dòng xe. Gửi thông tin dòng xe bên dưới để kỹ thuật viên Đà Thành Car báo giá chính xác nhất.
        </p>
      </div>

      <!-- Bảng giá dạng Grid chuẩn Flatsome (không gây tràn ngang trên mobile) -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
        <!-- Gói 1 -->
        <div class="rounded-xl border border-slate-200 bg-white shadow-sm overflow-hidden flex flex-col">
          <div class="bg-brand-primary text-white px-5 py-3.5">
            <h3 class="text-sm sm:text-base font-bold">Bảo Dưỡng Định Kỳ Theo Cấp</h3>
            <p class="text-xs text-slate-200 mt-0.5">Mốc 5.000km – 10.000km – 40.000km</p>
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between space-y-4">
            <ul class="space-y-2.5 text-xs sm:text-sm text-slate-700">
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Thay nhớt máy + công kiểm tra 19 mục</span>
                <strong class="text-brand-accent shrink-0">Từ 550.000đ</strong>
              </li>
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Thay lọc nhớt, lọc gió động cơ &amp; điều hòa</span>
                <strong class="text-brand-accent shrink-0">Từ 250.000đ</strong>
              </li>
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Gói bảo dưỡng cấp trung (10.000km - 20.000km)</span>
                <strong class="text-brand-accent shrink-0">Từ 1.250.000đ</strong>
              </li>
              <li class="flex justify-between gap-2">
                <span>Gói bảo dưỡng cấp lớn (40.000km - 80.000km)</span>
                <strong class="text-brand-accent shrink-0">Từ 2.900.000đ</strong>
              </li>
            </ul>
            <a href="#bao-gia-form" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="w-full text-center py-2.5 rounded-lg bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary text-xs sm:text-sm font-bold transition-colors">
              Nhận báo giá theo dòng xe
            </a>
          </div>
        </div>

        <!-- Gói 2 -->
        <div class="rounded-xl border border-slate-200 bg-white shadow-sm overflow-hidden flex flex-col">
          <div class="bg-brand-accent text-white px-5 py-3.5">
            <h3 class="text-sm sm:text-base font-bold">Sửa Chữa Động Cơ – Hộp Số – Gầm</h3>
            <p class="text-xs text-red-100 mt-0.5">Xử lý triệt để rung giật, chảy nhớt, kêu gầm</p>
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between space-y-4">
            <ul class="space-y-2.5 text-xs sm:text-sm text-slate-700">
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Bảo dưỡng 4 bánh, vệ sinh má phanh</span>
                <strong class="text-brand-accent shrink-0">Từ 350.000đ</strong>
              </li>
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Cân chỉnh thước lái, kiểm tra rô-tuyn &amp; phuộc</span>
                <strong class="text-brand-accent shrink-0">Từ 450.000đ</strong>
              </li>
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Thay dầu hộp số tự động tuần hoàn</span>
                <strong class="text-brand-accent shrink-0">Từ 1.400.000đ</strong>
              </li>
              <li class="flex justify-between gap-2">
                <span>Xử lý chảy nhớt, đại tu máy &amp; hộp số</span>
                <strong class="text-brand-accent shrink-0">Báo giá thực tế</strong>
              </li>
            </ul>
            <a href="#bao-gia-form" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="w-full text-center py-2.5 rounded-lg bg-brand-light hover:bg-brand-accent hover:text-white text-brand-accent text-xs sm:text-sm font-bold transition-colors">
              Nhận báo giá theo dòng xe
            </a>
          </div>
        </div>

        <!-- Gói 3 -->
        <div class="rounded-xl border border-slate-200 bg-white shadow-sm overflow-hidden flex flex-col md:col-span-2 lg:col-span-1">
          <div class="bg-brand-primary text-white px-5 py-3.5">
            <h3 class="text-sm sm:text-base font-bold">Điện – Điện Lạnh &amp; Cứu Hộ 24/7</h3>
            <p class="text-xs text-slate-200 mt-0.5">Đọc lỗi chuyên dụng &amp; hỗ trợ lưu động</p>
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between space-y-4">
            <ul class="space-y-2.5 text-xs sm:text-sm text-slate-700">
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Kiểm tra, đọc xóa lỗi hộp đen ECU</span>
                <strong class="text-brand-accent shrink-0">Miễn phí / 200k</strong>
              </li>
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Bơm gas lạnh R134a, vệ sinh dàn lạnh nội soi</span>
                <strong class="text-brand-accent shrink-0">Từ 500.000đ</strong>
              </li>
              <li class="flex justify-between gap-2 pb-2 border-b border-slate-100">
                <span>Cứu hộ kích bình ắc quy / thay lốp tận nơi</span>
                <strong class="text-brand-accent shrink-0">Từ 200.000đ</strong>
              </li>
              <li class="flex justify-between gap-2">
                <span>Cẩu kéo xe cứu hộ về xưởng 24/7</span>
                <strong class="text-brand-accent shrink-0">Theo quãng đường</strong>
              </li>
            </ul>
            <a href="#bao-gia-form" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="w-full text-center py-2.5 rounded-lg bg-brand-light hover:bg-brand-primary hover:text-white text-brand-primary text-xs sm:text-sm font-bold transition-colors">
              Nhận báo giá nhanh
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: HÌNH ẢNH THỰC TẾ TẠI GARA ĐÀ THÀNH CAR            -->
  <!-- TÍCH HỢP ĐẦY ĐỦ 9 ẢNH THỰC TẾ + 2 ẢNH GARA                            -->
  <!-- ===================================================================== -->
  <section id="hinh-anh-gara" class="w-full py-10 sm:py-14 bg-brand-light border-y border-slate-200">
    <div class="dt-container">
      <div class="text-center max-w-3xl mx-auto mb-7 sm:mb-9">
        <h2 class="ux-section-title text-lg sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
          Hình Ảnh Thực Tế Tại Gara Đà Thành Car
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-3 leading-relaxed">
          Ghi nhận quy trình tiếp nhận, kiểm tra, sửa chữa máy – gầm – điện lạnh thực tế mỗi ngày tại xưởng 330-332-334 Mai Chí Thọ. Bấm vào ảnh để xem phóng lớn.
        </p>
      </div>

      <!-- Lưới ảnh thực tế: 2 cột trên mobile, 3-4 cột trên desktop -->
      <div id="garage-gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
        <!-- Render tự động toàn bộ ảnh thực tế từ JS -->
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ         -->
  <!-- ===================================================================== -->
  <section id="tin-tuc" class="w-full py-10 sm:py-14 bg-white">
    <div class="dt-container">
      <div class="text-center max-w-3xl mx-auto mb-6 sm:mb-8">
        <h2 class="ux-section-title text-lg sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
          Tin Tức &amp; Cẩm Nang Chăm Sóc Xe
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-3 leading-relaxed">
          Chia sẻ kiến thức bảo dưỡng định kỳ, dấu hiệu hư hỏng cần lưu ý và kinh nghiệm sử dụng ô tô bền bỉ từ kỹ thuật viên Đà Thành Car.
        </p>
      </div>

      <!-- Danh mục các bài viết trang chủ nhỏ gọn -->
      <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6 sm:mb-8">
        <button type="button" onclick="filterArticles('all')" data-art-cat="all" class="article-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-primary text-white border border-brand-primary transition-colors">
          Tất cả bài viết
        </button>
        <button type="button" onclick="filterArticles('bao-duong')" data-art-cat="bao-duong" class="article-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors">
          Kinh nghiệm bảo dưỡng
        </button>
        <button type="button" onclick="filterArticles('sua-chua')" data-art-cat="sua-chua" class="article-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors">
          Kỹ thuật sửa chữa
        </button>
        <button type="button" onclick="filterArticles('an-toan')" data-art-cat="an-toan" class="article-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors">
          An toàn &amp; Cứu hộ
        </button>
      </div>

      <!-- Lưới bài viết -->
      <div id="articles-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 sm:gap-6">
        <!-- Render tự động từ JS với 3 ảnh tin tức chuẩn Google Drive -->
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: FORM YÊU CẦU & BÁO GIÁ NGAY TRANG CHỦ             -->
  <!-- ===================================================================== -->
  <section id="bao-gia-form" class="w-full py-10 sm:py-14 bg-brand-primary text-white">
    <div class="dt-container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-10 items-center">
        <!-- Cột thông tin hỗ trợ nhanh -->
        <div class="lg:col-span-5 space-y-4">
          <p class="text-xs sm:text-sm font-bold uppercase tracking-wider text-amber-300">
            Tư Vấn Kỹ Thuật &amp; Đặt Lịch Hẹn
          </p>
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold leading-tight">
            Gửi Yêu Cầu Báo Giá Nhanh Tại Đà Thành Car
          </h2>
          <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
            Để lại thông tin dòng xe và tình trạng hiện tại, cố vấn dịch vụ của chúng tôi sẽ liên hệ tư vấn phương án tối ưu và gửi báo giá chi tiết trong vòng 15 phút.
          </p>

          <div class="space-y-3 pt-2">
            <div class="flex items-center gap-3 bg-white/10 rounded-xl p-3.5 border border-white/15">
              <div class="w-10 h-10 rounded-lg bg-brand-accent flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone text-base"></i>
              </div>
              <div class="min-w-0">
                <div class="text-[11px] text-slate-300">Hotline / Cứu hộ 24/7</div>
                <a href="tel:0906692752" class="text-base sm:text-lg font-extrabold text-white hover:text-amber-300">0906.692.752</a>
              </div>
            </div>

            <div class="flex items-center gap-3 bg-white/10 rounded-xl p-3.5 border border-white/15">
              <div class="w-10 h-10 rounded-lg bg-blue-600 flex items-center justify-center shrink-0">
                <i class="fa-solid fa-location-dot text-base"></i>
              </div>
              <div class="min-w-0">
                <div class="text-[11px] text-slate-300">Địa chỉ xưởng dịch vụ</div>
                <div class="text-xs sm:text-sm font-semibold text-white">330-332-334 Mai Chí Thọ, Cẩm Lệ, Đà Nẵng</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Cột Form Yêu cầu & Báo giá -->
        <div class="lg:col-span-7">
          <form id="quote-request-form" onsubmit="handleQuoteSubmit(event)" class="bg-white text-slate-800 rounded-2xl p-5 sm:p-7 shadow-xl space-y-4">
            <h3 class="text-base sm:text-lg font-extrabold text-brand-primary border-b border-slate-100 pb-3">
              Thông Tin Yêu Cầu Báo Giá
            </h3>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                <input id="q-phone" type="tel" required placeholder="VD: 0906 692 752" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="q-car" class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe / Năm sản xuất</label>
                <input id="q-car" type="text" placeholder="VD: Toyota Vios 2021, Mazda CX-5..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
              </div>
              <div>
                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                <select id="q-service" required class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                  <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km...)</option>
                  <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                  <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                  <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                  <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                  <option value="Tư vấn kiểm tra tổng quát">Tư vấn kiểm tra tổng quát</option>
                </select>
              </div>
            </div>

            <div>
              <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Mô tả tình trạng xe hoặc yêu cầu thêm</label>
              <textarea id="q-note" rows="3" placeholder="VD: Xe đi 40.000km cần bảo dưỡng cấp lớn, điều hòa mát yếu, phanh kêu nhẹ..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
            </div>

            <button type="submit" class="w-full py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold uppercase tracking-wide shadow-md transition-colors">
              Gửi Yêu Cầu Nhận Báo Giá Ngay
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: LIÊN HỆ - BẢN ĐỒ GOOGLE MAPS & FANPAGE TRANG CHỦ  -->
  <!-- ===================================================================== -->
  <section id="lien-he" class="w-full py-10 sm:py-14 bg-brand-light">
    <div class="dt-container">
      <div class="text-center max-w-3xl mx-auto mb-7 sm:mb-9">
        <h2 class="ux-section-title text-lg sm:text-2xl lg:text-3xl font-extrabold text-brand-primary uppercase">
          Bản Đồ Gara &amp; Kết Nối Fanpage
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-3 leading-relaxed">
          330-332-334 Mai Chí Thọ, Hòa Xuân, Cẩm Lệ, Đà Nẵng • Mở cửa: 07:30 – 17:30 hằng ngày (Cứu hộ 24/7)
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
        <!-- Cột Google Maps thực tế tại trang chủ -->
        <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
          <div class="px-4 sm:px-5 py-3.5 bg-brand-primary text-white flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold">
              <i class="fa-solid fa-map-location-dot text-amber-300"></i>
              <span>Bản đồ Google Maps – Đà Thành Car</span>
            </div>
            <a
              href="https://www.google.com/maps/search/?api=1&query=330-332-334+Mai+Chi+Tho,+Cam+Le,+Da+Nang"
              target="_blank"
              rel="noopener noreferrer"
              class="text-[11px] sm:text-xs font-semibold bg-white/15 hover:bg-brand-accent px-3 py-1 rounded-md transition-colors"
            >
              Mở chỉ đường <i class="fa-solid fa-arrow-up-right-from-square ml-1"></i>
            </a>
          </div>
          <div class="w-full flex-1 min-h-[320px] sm:min-h-[420px] bg-slate-100">
            <iframe
              title="Bản đồ Gara Ô Tô Đà Thành Car - 330-332-334 Mai Chí Thọ, Cẩm Lệ, Đà Nẵng"
              src="https://maps.google.com/maps?q=330%20Mai%20Ch%C3%AD%20Th%E1%BB%8D,%20H%C3%B2a%20Xu%C3%A2n,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0; min-height: 360px;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Cột Fanpage Facebook chính thức ngay ngoài trang chủ -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
          <div class="px-4 sm:px-5 py-3.5 bg-[#1877F2] text-white flex items-center justify-between gap-2">
            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold">
              <i class="fa-brands fa-facebook text-base"></i>
              <span>Fanpage Chính Thức Đà Thành Car</span>
            </div>
            <a
              href="https://www.facebook.com/profile.php?id=100085364964390"
              target="_blank"
              rel="noopener noreferrer"
              class="text-[11px] sm:text-xs font-semibold bg-white/20 hover:bg-white/30 px-3 py-1 rounded-md transition-colors"
            >
              Theo dõi trang
            </a>
          </div>

          <!-- Khung nhúng Fanpage Facebook + Thẻ kết nối nhanh đảm bảo luôn hiển thị đẹp -->
          <div class="p-4 flex-1 flex flex-col justify-between gap-4">
            <!-- Header nhận diện Fanpage trực quan -->
            <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200">
              <img
                src="https://lh3.googleusercontent.com/d/1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c=w300"
                data-drive-id="1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c"
                alt="Fanpage Đà Thành Car"
                onerror="handleImgFallback(this, 'Logo')"
                class="w-12 h-12 rounded-full object-contain bg-white border border-slate-200 p-1 shrink-0"
              />
              <div class="min-w-0 flex-1">
                <h3 class="text-sm font-bold text-brand-primary truncate">Gara Ô Tô Đà Thành Car</h3>
                <p class="text-[11px] text-slate-600">Cập nhật hình ảnh sửa chữa thực tế mỗi ngày</p>
              </div>
              <a
                href="https://www.facebook.com/profile.php?id=100085364964390"
                target="_blank"
                rel="noopener noreferrer"
                class="shrink-0 px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition-colors"
              >
                Xem Page
              </a>
            </div>

            <!-- Facebook Page Plugin chính thức -->
            <div class="w-full overflow-hidden rounded-xl border border-slate-200 bg-slate-50 flex justify-center">
              <iframe
                title="Fanpage Facebook Đà Thành Car"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100085364964390&tabs=timeline&width=500&height=320&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                width="100%"
                height="320"
                style="border:none; overflow:hidden; max-width: 500px;"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>

            <!-- Nút nhắn tin Messenger / Zalo trực tiếp -->
            <div class="grid grid-cols-2 gap-2.5">
              <a
                href="https://www.facebook.com/profile.php?id=100085364964390"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition-colors"
              >
                <i class="fa-brands fa-facebook-messenger"></i>
                <span>Nhắn Facebook</span>
              </a>
              <a
                href="https://zalo.me/0906692752"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center gap-2 py-2.5 px-3 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white text-xs font-bold transition-colors"
              >
                <i class="fa-solid fa-comment-dots"></i>
                <span>Chat Zalo ngay</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- UX BUILDER SECTION: FOOTER CHUẨN FLATSOME                             -->
  <!-- ===================================================================== -->
  <footer class="w-full bg-brand-dark text-slate-300 pt-10 pb-8">
    <div class="dt-container">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-8 pb-8 border-b border-white/10">
        <!-- Cột 1: Thông tin Gara -->
        <div class="lg:col-span-5 space-y-3">
          <div class="flex items-center gap-3">
            <div class="bg-white rounded-lg p-1.5 inline-flex items-center">
              <img
                src="https://lh3.googleusercontent.com/d/1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c=w400"
                data-drive-id="1l5WspfgKh_DmdloLWEK8FhxyRVH0yP9c"
                alt="Logo Đà Thành Car"
                onerror="handleImgFallback(this, 'Da Thanh Car')"
                class="h-9 w-auto max-w-[120px] object-contain"
              />
            </div>
            <div>
              <h3 class="text-base font-extrabold text-white uppercase">CÔNG TY TNHH ĐÀ THÀNH CAR</h3>
              <p class="text-xs text-amber-300">Website: dathanhcar.com</p>
            </div>
          </div>
          <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
            Trung tâm bảo dưỡng, sửa chữa động cơ – hộp số – gầm – lái – phanh – điện lạnh ô tô và cứu hộ 24/7 uy tín hàng đầu tại Cẩm Lệ, Đà Nẵng.
          </p>
          <ul class="space-y-2 text-xs sm:text-sm pt-1">
            <li class="flex items-start gap-2.5">
              <i class="fa-solid fa-location-dot text-brand-accent mt-1"></i>
              <span>330-332-334 Mai Chí Thọ, Hòa Xuân, Cẩm Lệ, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-phone text-brand-accent"></i>
              <a href="tel:0906692752" class="text-white font-bold hover:text-amber-300">0906.692.752</a>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-clock text-brand-accent"></i>
              <span>07:30 – 17:30 (Thứ 2 – Chủ Nhật) | Cứu hộ 24/7</span>
            </li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div class="lg:col-span-4 space-y-3">
          <h4 class="text-sm font-bold text-white uppercase tracking-wide border-l-4 border-brand-accent pl-2.5">
            Dịch Vụ Sửa Chữa
          </h4>
          <ul class="space-y-2 text-xs sm:text-sm">
            <li><a href="#dich-vu" onclick="filterServices('bao-duong')" class="hover:text-white transition-colors">• Bảo dưỡng định kỳ theo cấp</a></li>
            <li><a href="#dich-vu" onclick="filterServices('dong-co')" class="hover:text-white transition-colors">• Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="filterServices('gam-lai')" class="hover:text-white transition-colors">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="filterServices('dien-lanh')" class="hover:text-white transition-colors">• Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="filterServices('cuu-ho')" class="hover:text-white transition-colors">• Cứu hộ ô tô 24/7 Đà Nẵng</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục nhanh -->
        <div class="lg:col-span-3 space-y-3">
          <h4 class="text-sm font-bold text-white uppercase tracking-wide border-l-4 border-brand-accent pl-2.5">
            Danh Mục Trang Web
          </h4>
          <ul class="space-y-2 text-xs sm:text-sm">
            <li><a href="#trang-chu" class="hover:text-white transition-colors">• Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition-colors">• Giới thiệu</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition-colors">• Bảng giá dịch vụ</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition-colors">• Tin tức &amp; Cẩm nang</a></li>
            <li><a href="#lien-he" class="hover:text-white transition-colors">• Liên hệ &amp; Bản đồ</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-6 text-center text-xs text-slate-400">
        © 2026 <strong class="text-white">Đà Thành Car (dathanhcar.com)</strong> — 330-332-334 Mai Chí Thọ, Cẩm Lệ, Đà Nẵng. Hotline: 0906.692.752.
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (PC & ĐIỆN THOẠI)    -->
  <!-- ===================================================================== -->
  <!-- 1. Giao diện Máy tính: Cụm nút nổi gọn đẹp góc phải dưới -->
  <div class="hidden md:flex fixed bottom-6 right-5 z-50 flex-col items-end gap-2.5">
    <a
      href="https://www.facebook.com/profile.php?id=100085364964390"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2.5 bg-[#1877F2] hover:bg-blue-700 text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all"
      aria-label="Facebook Đà Thành Car"
    >
      <i class="fa-brands fa-facebook-f text-base w-5 text-center"></i>
      <span class="text-xs font-bold">Facebook</span>
    </a>

    <a
      href="https://zalo.me/0906692752"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2.5 bg-[#0068FF] hover:bg-blue-700 text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition-all"
      aria-label="Zalo Đà Thành Car"
    >
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] text-[10px] font-extrabold flex items-center justify-center">Z</span>
      <span class="text-xs font-bold">Chat Zalo</span>
    </a>

    <a
      href="tel:0906692752"
      class="hotline-pulse flex items-center gap-2.5 bg-brand-accent hover:bg-brand-accentHover text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-xl transition-all"
      aria-label="Gọi Hotline 0906.692.752"
    >
      <i class="fa-solid fa-phone-volume text-base w-5 text-center"></i>
      <span class="text-xs font-extrabold tracking-wide">0906.692.752</span>
    </a>
  </div>

  <!-- 2. Giao diện Điện thoại: Thanh liên hệ nhanh cố định đáy màn hình (không tràn viền) -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 shadow-[0_-4px_16px_rgba(0,0,0,0.08)] px-2 py-2">
    <div class="grid grid-cols-3 gap-2">
      <a
        href="tel:0906692752"
        class="flex items-center justify-center gap-1.5 py-2.5 px-2 rounded-xl bg-brand-accent text-white text-xs font-bold shadow-sm active:scale-95 transition-transform"
      >
        <i class="fa-solid fa-phone-volume"></i>
        <span>Hotline</span>
      </a>
      <a
        href="https://zalo.me/0906692752"
        target="_blank"
        rel="noopener noreferrer"
        class="flex items-center justify-center gap-1.5 py-2.5 px-2 rounded-xl bg-[#0068FF] text-white text-xs font-bold shadow-sm active:scale-95 transition-transform"
      >
        <span class="w-4 h-4 rounded-full bg-white text-[#0068FF] text-[10px] font-extrabold flex items-center justify-center">Z</span>
        <span>Zalo</span>
      </a>
      <a
        href="https://www.facebook.com/profile.php?id=100085364964390"
        target="_blank"
        rel="noopener noreferrer"
        class="flex items-center justify-center gap-1.5 py-2.5 px-2 rounded-xl bg-[#1877F2] text-white text-xs font-bold shadow-sm active:scale-95 transition-transform"
      >
        <i class="fa-brands fa-facebook-f"></i>
        <span>Facebook</span>
      </a>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- CÁC HỘP THOẠI MODAL (XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT / ẢNH / BÁO GIÁ) -->
  <!-- ===================================================================== -->
  <!-- Modal chung đọc bài viết & chi tiết dịch vụ -->
  <div id="detail-modal" class="hidden fixed inset-0 z-50 bg-black/65 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5" onclick="closeDetailModal(event)">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-slate-200" onclick="event.stopPropagation()">
      <div class="sticky top-0 bg-white border-b border-slate-200 px-5 py-3.5 flex items-center justify-between gap-3 z-10">
        <h3 id="modal-title" class="text-sm sm:text-base font-extrabold text-brand-primary leading-snug">Chi tiết</h3>
        <button type="button" onclick="hideDetailModal()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-brand-accent hover:text-white flex items-center justify-center shrink-0 transition-colors">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modal-body" class="p-5 space-y-4 text-xs sm:text-sm text-slate-700 leading-relaxed"></div>
    </div>
  </div>

  <!-- Modal Lightbox xem ảnh thực tế gara -->
  <div id="lightbox-modal" class="hidden fixed inset-0 z-50 bg-black/90 flex items-center justify-center p-3 sm:p-6" onclick="closeLightbox()">
    <button type="button" onclick="closeLightbox()" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-brand-accent text-white flex items-center justify-center text-lg">
      <i class="fa-solid fa-xmark"></i>
    </button>
    <div class="max-w-4xl w-full flex flex-col items-center gap-3" onclick="event.stopPropagation()">
      <img id="lightbox-img" src="" alt="Ảnh thực tế tại gara" class="max-h-[80vh] w-auto max-w-full rounded-xl shadow-2xl object-contain" />
      <p id="lightbox-caption" class="text-xs sm:text-sm text-white font-medium text-center"></p>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT ĐIỀU KHIỂN TOÀN BỘ WEBSITE                                 -->
  <!-- ===================================================================== -->
  <script>
    /**
     * Hàm dự phòng khi tải ảnh Google Drive:
     * Bước 1: Thử chuyển sang endpoint thumbnail Google Drive kích thước lớn
     * Bước 2: Chuyển sang ảnh placeholder sạch nếu mạng chặn Google Drive
     */
    function handleImgFallback(imgEl, fallbackLabel) {
      try {
        const step = imgEl.dataset.fallbackStep || '0';
        const driveId = imgEl.dataset.driveId;
        if (step === '0' && driveId) {
          imgEl.dataset.fallbackStep = '1';
          imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1200';
        } else {
          imgEl.onerror = null;
          const label = encodeURIComponent(fallbackLabel || 'Da Thanh Car');
          imgEl.src = 'https://placehold.co/800x600/0F2547/FFFFFF?text=' + label;
        }
      } catch (err) {
        imgEl.onerror = null;
      }
    }

    /* ==================== DỮ LIỆU DỊCH VỤ & SẢN PHẨM THỰC TẾ ==================== */
    const servicesData = [
      {
        id: 'sv-1',
        category: 'bao-duong',
        categoryName: 'Bảo dưỡng định kỳ',
        title: 'Bảo dưỡng định kỳ theo cấp (5.000km – 10.000km – 40.000km)',
        shortDesc: 'Thay nhớt máy chính hãng, lọc nhớt, lọc gió động cơ, lọc gió điều hòa và kiểm tra tổng quát 19 hạng mục an toàn.',
        price: 'Từ 550.000đ',
        driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
        details: [
          'Thay nhớt động cơ tổng hợp toàn phần phù hợp từng dòng xe.',
          'Thay lọc nhớt, vệ sinh hoặc thay mới lọc gió động cơ & lọc gió điều hòa.',
          'Kiểm tra nước làm mát, dầu phanh, dầu trợ lực lái, bình ắc quy.',
          'Kiểm tra độ mòn má phanh, lốp xe, hệ thống đèn chiếu sáng và cần gạt mưa.'
        ]
      },
      {
        id: 'sv-2',
        category: 'dong-co',
        categoryName: 'Động cơ – Hộp số',
        title: 'Sửa chữa Động cơ – Đại tu máy & Hộp số tự động/số sàn',
        shortDesc: 'Xử lý triệt để tình trạng chảy nhớt, máy rung giật, máy yếu, hao xăng, hộp số chuyển số giật cục.',
        price: 'Kiểm tra & báo giá',
        driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
        details: [
          'Đại tu động cơ, thay xéc-măng, bạc biên, phớt ghít, ron mặt máy chuẩn lực siết.',
          'Sửa chữa hộp số tự động (AT/CVT) và hộp số sàn (MT), thay dầu hộp số tuần hoàn.',
          'Xử lý triệt để rò rỉ nhớt nắp giàn cò, phớt đuôi trục cơ, cạc-te dầu.',
          'Vệ sinh kim phun, họng ga, bugi giúp khắc phục máy yếu và giảm hao nhiên liệu.'
        ]
      },
      {
        id: 'sv-3',
        category: 'gam-lai',
        categoryName: 'Gầm – Lái – Phanh',
        title: 'Sửa chữa Hệ thống Gầm – Thước lái – Giảm xóc – Phanh',
        shortDesc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, thay rô-tuyn, cao su càng A và bảo dưỡng hệ thống phanh (thắng).',
        price: 'Từ 350.000đ',
        driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
        details: [
          'Kiểm tra và xử lý tiếng kêu lục cục dưới gầm khi đi qua ổ gà.',
          'Phục hồi, cân chỉnh thước lái điện và thước lái thủy lực chính xác.',
          'Thay thế phuộc giảm xóc, bát bèo, rô-tuyn lái, rô-tuyn cân bằng, cao su càng A.',
          'Bảo dưỡng 4 cụm phanh, láng đĩa phanh, thay má phanh và dầu phanh chính hãng.'
        ]
      },
      {
        id: 'sv-4',
        category: 'dien-lanh',
        categoryName: 'Điện – Điện lạnh',
        title: 'Điện – Điện lạnh ô tô & Chẩn đoán lỗi ECU chuyên dụng',
        shortDesc: 'Sửa điều hòa ô tô mát yếu, bơm gas lạnh, vệ sinh dàn lạnh, sửa máy phát điện, củ đề và đọc lỗi máy chuyên hãng.',
        price: 'Từ 500.000đ',
        driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
        details: [
          'Chẩn đoán lỗi hệ thống điện thân xe, động cơ, ABS, túi khí bằng máy đọc lỗi chuyên dụng.',
          'Vệ sinh dàn lạnh nội soi khử mùi, nạp gas lạnh R134a tinh khiết.',
          'Sửa chữa, thay thế lốc lạnh (máy nén), dàn nóng, van tiết lưu, quạt giải nhiệt.',
          'Sửa chữa hệ thống khởi động (củ đề), máy phát điện và hệ thống dây điện xe.'
        ]
      },
      {
        id: 'sv-5',
        category: 'cuu-ho',
        categoryName: 'Cứu hộ 24/7',
        title: 'Cứu hộ ô tô 24/7 Đà Nẵng – Kích bình, thay lốp, cẩu kéo',
        shortDesc: 'Có mặt nhanh chóng tại Đà Nẵng hỗ trợ kích bình ắc quy, thay lốp dự phòng, kéo xe gặp sự cố về xưởng an toàn.',
        price: 'Hỗ trợ 24/7',
        driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
        details: [
          'Cứu hộ kích bình ắc quy tận nơi, kiểm tra máy phát và thay bình ắc quy mới chính hãng.',
          'Vá lốp lưu động, hỗ trợ thay lốp dự phòng nhanh chóng an toàn.',
          'Xe cứu hộ sàn trượt / cẩu kéo chuyên dụng đưa xe về Gara Đà Thành Car 24/7.',
          'Hotline điều phối cứu hộ khẩn cấp: 0906.692.752.'
        ]
      },
      {
        id: 'sv-6',
        category: 'bao-duong',
        categoryName: 'Bảo dưỡng định kỳ',
        title: 'Gói bảo dưỡng cấp lớn 40.000km – 80.000km toàn diện',
        shortDesc: 'Thay nhớt máy, dầu hộp số, dầu phanh, nước làm mát, lọc nhiên liệu, bugi và kiểm tra toàn bộ hệ thống gầm.',
        price: 'Từ 2.900.000đ',
        driveId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy',
        details: [
          'Thay toàn bộ dung dịch quan trọng: dầu động cơ, dầu hộp số, dầu phanh, nước làm mát.',
          'Thay lọc nhớt, lọc gió động cơ, lọc gió điều hòa, lọc xăng/lọc dầu nhiên liệu.',
          'Vệ sinh bướm ga, kim phun buồng đốt, kiểm tra dây curoa tổng và hệ thống phanh.'
        ]
      },
      {
        id: 'sv-7',
        category: 'dien-lanh',
        categoryName: 'Điện – Điện lạnh',
        title: 'Vệ sinh dàn lạnh nội soi & Nạp gas điều hòa chuyên sâu',
        shortDesc: 'Khắc phục điều hòa có mùi hôi, kém mát, đóng băng dàn lạnh mà không cần tháo taplo phức tạp.',
        price: 'Từ 500.000đ',
        driveId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu',
        details: [
          'Nội soi kiểm tra tình trạng bám bụi, nấm mốc trên bề mặt dàn lạnh.',
          'Phun dung dịch vệ sinh chuyên dụng diệt khuẩn và khử mùi điều hòa.',
          'Hút chân không, kiểm tra rò rỉ đường ống và nạp đủ định lượng gas lạnh chuẩn hãng.'
        ]
      },
      {
        id: 'sv-8',
        category: 'gam-lai',
        categoryName: 'Gầm – Lái – Phanh',
        title: 'Bảo dưỡng hệ thống phanh & Thay má phanh chính hãng',
        shortDesc: 'Vệ sinh ắc phanh, tra mỡ chịu nhiệt, kiểm tra đĩa thắng, thay dầu phanh giúp phanh ăn chắc, không kêu rít.',
        price: 'Từ 350.000đ',
        driveId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby',
        details: [
          'Tháo vệ sinh 4 cụm phanh, mài phẳng gờ má phanh và kiểm tra độ dày đĩa thắng.',
          'Vệ sinh và tra mỡ chịu nhiệt chuyên dụng cho ắc trượt heo phanh.',
          'Kiểm tra áp suất bầu trợ lực phanh, thay dầu phanh DOT4 chuẩn an toàn.'
        ]
      }
    ];

    /* ==================== DỮ LIỆU ẢNH THỰC TẾ TẠI GARA ==================== */
    const galleryData = [
      { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực cầu nâng bảo dưỡng ô tô tại Đà Thành Car' },
      { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Kiểm tra khoang động cơ & hệ thống làm mát' },
      { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Sửa chữa & bảo dưỡng hệ thống gầm, phanh an toàn' },
      { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Đội ngũ kỹ thuật viên kiểm tra xe kỹ lưỡng' },
      { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Quy trình đại tu động cơ và xử lý rò rỉ nhớt' },
      { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Bảo dưỡng định kỳ cho khách hàng tại Cẩm Lệ' },
      { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Chẩn đoán lỗi hệ thống điện – điện lạnh chuyên sâu' },
      { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Tiếp nhận đa dạng các dòng xe du lịch tại xưởng' },
      { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Hoàn thiện kiểm tra kỹ thuật trước khi bàn giao xe' },
      { id: '1iDha8Qbl_aQEr4QFp0E4BOVoenZGhPf5', caption: 'Gara Ô Tô Đà Thành Car – 330-332-334 Mai Chí Thọ' },
      { id: '13_79yb8O1xDXyxMD3YboxDns97HVBjnv', caption: 'Không gian xưởng dịch vụ rộng rãi, sạch sẽ' }
    ];

    /* ==================== DỮ LIỆU TIN TỨC & BÀI VIẾT TRANG CHỦ ==================== */
    const articlesData = [
      {
        id: 'art-1',
        category: 'bao-duong',
        categoryLabel: 'Kinh nghiệm bảo dưỡng',
        date: 'Cẩm nang bảo dưỡng',
        title: 'Lịch bảo dưỡng ô tô định kỳ theo các mốc 5.000km, 10.000km và 40.000km',
        excerpt: 'Nắm rõ các hạng mục cần thay thế theo từng mốc số km giúp động cơ luôn êm ái, tiết kiệm nhiên liệu và tránh hư hỏng lớn tốn kém.',
        driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        content: [
          'Bảo dưỡng định kỳ là cách tốt nhất để kéo dài tuổi thọ ô tô và giữ an toàn tuyệt đối khi di chuyển. Tại Đà Thành Car, chúng tôi khuyến nghị chủ xe tuân thủ đúng các mốc bảo dưỡng chuẩn hãng.',
          '• Mốc 5.000km (Cấp nhỏ): Thay dầu nhớt máy, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, nước rửa kính, áp suất lốp.',
          '• Mốc 10.000km (Cấp trung bình): Thay nhớt máy và lọc nhớt, đảo lốp, kiểm tra và vệ sinh hệ thống phanh 4 bánh, kiểm tra rô-tuyn gầm.',
          '• Mốc 40.000km (Cấp lớn): Thay lọc nhiên liệu, lọc gió, dầu phanh, dầu hộp số, nước làm mát, bugi (tùy loại), vệ sinh kim phun và cân chỉnh thước lái.'
        ]
      },
      {
        id: 'art-2',
        category: 'sua-chua',
        categoryLabel: 'Kỹ thuật sửa chữa',
        date: 'Kỹ thuật ô tô',
        title: '5 dấu hiệu cảnh báo động cơ & hệ thống gầm ô tô cần kiểm tra ngay',
        excerpt: 'Xe rung giật bất thường, máy yếu hao xăng, rò rỉ nhớt dưới gầm hoặc có tiếng kêu lục cục khi đánh lái là những tín hiệu không nên bỏ qua.',
        driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        content: [
          'Nhiều hư hỏng nặng trên động cơ và hệ thống gầm thường bắt đầu từ những dấu hiệu rất nhỏ. Phát hiện và xử lý sớm sẽ giúp tiết kiệm tới 60% chi phí sửa chữa.',
          '1. Đèn báo Check Engine sáng trên bảng đồng hồ táp-lô.',
          '2. Xuất hiện vệt dầu nhớt hoặc nước làm mát nhỏ giọt dưới gầm xe sau khi đỗ qua đêm.',
          '3. Động cơ nổ không đều, tăng tốc ì ạch và tiêu hao nhiên liệu nhiều hơn bình thường.',
          '4. Gầm xe phát ra tiếng kêu lục cục khi qua gờ giảm tốc hoặc vô-lăng bị lệch, rung nhẹ ở tốc độ cao.',
          'Hãy đưa xe đến Gara Đà Thành Car (330-332-334 Mai Chí Thọ) để được kỹ thuật viên kiểm tra và chẩn đoán miễn phí.'
        ]
      },
      {
        id: 'art-3',
        category: 'an-toan',
        categoryLabel: 'An toàn & Cứu hộ',
        date: 'An toàn lái xe',
        title: 'Cách xử lý nhanh khi ô tô chết máy, hết bình ắc quy hoặc thủng lốp giữa đường',
        excerpt: 'Giữ bình tĩnh, bật đèn cảnh báo nguy hiểm và nắm các bước xử lý an toàn trước khi gọi đội cứu hộ ô tô 24/7 hỗ trợ tận nơi.',
        driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        content: [
          'Sự cố hết bình ắc quy, xịt lốp hoặc quá nhiệt động cơ có thể xảy ra bất ngờ khi đang lưu thông. Dưới đây là 4 bước xử lý an toàn cho tài xế:',
          '• Bước 1: Bật ngay đèn cảnh báo nguy hiểm (Hazard) và đưa xe tấp sát vào lề đường an toàn.',
          '• Bước 2: Đặt vật cảnh báo phản quang cách đuôi xe từ 30m – 50m để các phương tiện khác dễ quan sát.',
          '• Bước 3: Không tự ý mở nắp két nước khi động cơ đang quá nóng để tránh bỏng hơi.',
          '• Bước 4: Gọi ngay Hotline cứu hộ 24/7 Đà Thành Car: 0906.692.752 để kỹ thuật viên có mặt kích bình, thay lốp hoặc điều xe cẩu kéo hỗ trợ kịp thời.'
        ]
      }
    ];

    /* ==================== RENDER DỊCH VỤ (2 CỘT TRÊN MOBILE, KHÔNG CẮT CHỮ) ==================== */
    function renderServices(filterCat = 'all') {
      const container = document.getElementById('services-grid');
      if (!container) return;

      const list = filterCat === 'all'
        ? servicesData
        : servicesData.filter(item => item.category === filterCat);

      container.innerHTML = list.map(item => `
        <article class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow overflow-hidden flex flex-col">
          <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openServiceDetail('${item.id}')">
            <img
              src="https://lh3.googleusercontent.com/d/${item.driveId}=w700"
              data-drive-id="${item.driveId}"
              alt="${item.title}"
              loading="lazy"
              onerror="handleImgFallback(this, '${item.categoryName}')"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between gap-2.5">
            <div class="space-y-1.5">
              <div class="text-[10.5px] sm:text-xs font-semibold text-brand-accent uppercase tracking-wide">
                ${item.categoryName}
              </div>
              <h3
                onclick="openServiceDetail('${item.id}')"
                class="text-xs sm:text-sm font-bold text-brand-primary leading-snug break-words cursor-pointer hover:text-brand-accent transition-colors"
              >
                ${item.title}
              </h3>
              <p class="hidden sm:block text-xs text-slate-600 leading-relaxed">
                ${item.shortDesc}
              </p>
            </div>
            <div class="pt-2 border-t border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <span class="text-xs sm:text-sm font-extrabold text-brand-accent">${item.price}</span>
              <button
                type="button"
                onclick="openServiceDetail('${item.id}')"
                class="w-full sm:w-auto px-3 py-1.5 rounded-lg bg-brand-primary hover:bg-brand-accent text-white text-[11px] sm:text-xs font-semibold transition-colors text-center"
              >
                Xem chi tiết
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterServices(cat) {
      renderServices(cat);
      document.querySelectorAll('.service-tab-btn').forEach(btn => {
        const isActive = btn.dataset.cat === cat;
        btn.className = isActive
          ? 'service-tab-btn px-3 py-1.5 sm:px-4 sm:py-2 rounded-lg text-xs font-semibold bg-brand-primary text-white border border-brand-primary transition-colors'
          : 'service-tab-btn px-3 py-1.5 sm:px-4 sm:py-2 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors';
      });
    }

    /* ==================== RENDER THƯ VIỆN ẢNH THỰC TẾ GARA ==================== */
    function renderGallery() {
      const container = document.getElementById('garage-gallery-grid');
      if (!container) return;

      container.innerHTML = galleryData.map(photo => `
        <div
          onclick="openLightbox('${photo.id}', '${photo.caption.replace(/'/g, "\\'")}')"
          class="group bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm cursor-pointer"
        >
          <div class="w-full aspect-[4/3] overflow-hidden bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/${photo.id}=w700"
              data-drive-id="${photo.id}"
              alt="${photo.caption}"
              loading="lazy"
              onerror="handleImgFallback(this, 'Anh Thuc Te Gara')"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-2.5 text-[11px] sm:text-xs font-medium text-slate-700 leading-snug">
            ${photo.caption}
          </div>
        </div>
      `).join('');
    }

    /* ==================== RENDER BÀI VIẾT & TIN TỨC TRANG CHỦ ==================== */
    function renderArticles(cat = 'all') {
      const container = document.getElementById('articles-grid');
      if (!container) return;

      const list = cat === 'all'
        ? articlesData
        : articlesData.filter(a => a.category === cat);

      container.innerHTML = list.map(art => `
        <article class="bg-white rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow overflow-hidden flex flex-col">
          <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden cursor-pointer" onclick="openArticleDetail('${art.id}')">
            <img
              src="https://lh3.googleusercontent.com/d/${art.driveId}=w800"
              data-drive-id="${art.driveId}"
              alt="${art.title}"
              loading="lazy"
              onerror="handleImgFallback(this, 'Tin Tuc O To')"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between gap-3">
            <div class="space-y-2">
              <div class="text-[11px] font-bold uppercase text-brand-accent">${art.categoryLabel}</div>
              <h3
                onclick="openArticleDetail('${art.id}')"
                class="text-sm sm:text-base font-bold text-brand-primary leading-snug cursor-pointer hover:text-brand-accent transition-colors"
              >
                ${art.title}
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                ${art.excerpt}
              </p>
            </div>
            <div class="pt-2 border-t border-slate-100">
              <button
                type="button"
                onclick="openArticleDetail('${art.id}')"
                class="inline-flex items-center gap-1.5 text-xs sm:text-sm font-bold text-brand-primary hover:text-brand-accent transition-colors"
              >
                <span>Đọc chi tiết</span>
                <i class="fa-solid fa-arrow-right text-[11px]"></i>
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterArticles(cat) {
      renderArticles(cat);
      document.querySelectorAll('.article-tab-btn').forEach(btn => {
        const isActive = btn.dataset.artCat === cat;
        btn.className = isActive
          ? 'article-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-primary text-white border border-brand-primary transition-colors'
          : 'article-tab-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:border-brand-primary hover:text-brand-primary transition-colors';
      });
    }

    /* ==================== SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY ==================== */
    let currentBannerIndex = 0;
    let bannerTimer = null;
    let bannerTouchStartX = 0;

    function updateBannerUI() {
      const slides = document.querySelectorAll('.banner-slide');
      const dots = document.querySelectorAll('.banner-dot');
      slides.forEach((s, idx) => {
        s.classList.toggle('active', idx === currentBannerIndex);
      });
      dots.forEach((d, idx) => {
        if (idx === currentBannerIndex) {
          d.classList.add('w-6', 'bg-white');
          d.classList.remove('w-2.5', 'bg-white/50');
        } else {
          d.classList.remove('w-6', 'bg-white');
          d.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function nextBanner() {
      const total = document.querySelectorAll('.banner-slide').length;
      currentBannerIndex = (currentBannerIndex + 1) % total;
      updateBannerUI();
      restartBannerTimer();
    }

    function prevBanner() {
      const total = document.querySelectorAll('.banner-slide').length;
      currentBannerIndex = (currentBannerIndex - 1 + total) % total;
      updateBannerUI();
      restartBannerTimer();
    }

    function goToBanner(index) {
      currentBannerIndex = index;
      updateBannerUI();
      restartBannerTimer();
    }

    function restartBannerTimer() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        const total = document.querySelectorAll('.banner-slide').length;
        currentBannerIndex = (currentBannerIndex + 1) % total;
        updateBannerUI();
      }, 3000); // Tự động trượt đúng 3 giây
    }

    function handleBannerTouchStart(e) {
      if (e.touches && e.touches.length > 0) {
        bannerTouchStartX = e.touches[0].clientX;
      }
    }

    function handleBannerTouchEnd(e) {
      if (e.changedTouches && e.changedTouches.length > 0) {
        const diff = bannerTouchStartX - e.changedTouches[0].clientX;
        if (Math.abs(diff) > 40) {
          if (diff > 0) nextBanner();
          else prevBanner();
        }
      }
    }

    /* ==================== TÌM KIẾM NHANH TRÊN HEADER ==================== */
    function handleSiteSearch(event) {
      event.preventDefault();
      const input = document.getElementById('header-search-input');
      const box = document.getElementById('search-results-box');
      const keyword = (input.value || '').trim().toLowerCase();

      if (!keyword) {
        box.classList.add('hidden');
        return;
      }

      const matchedServices = servicesData.filter(s =>
        s.title.toLowerCase().includes(keyword) ||
        s.shortDesc.toLowerCase().includes(keyword) ||
        s.categoryName.toLowerCase().includes(keyword)
      );

      const matchedArticles = articlesData.filter(a =>
        a.title.toLowerCase().includes(keyword) ||
        a.excerpt.toLowerCase().includes(keyword)
      );

      let html = '';
      if (matchedServices.length === 0 && matchedArticles.length === 0) {
        html = `<div class="p-3 text-xs text-slate-600 text-center">Không tìm thấy kết quả cho "<strong>${keyword}</strong>". Vui lòng gọi <strong>0906.692.752</strong> để được tư vấn trực tiếp.</div>`;
      } else {
        matchedServices.forEach(s => {
          html += `
            <button type="button" onclick="openServiceDetail('${s.id}'); closeSearchBox();" class="w-full text-left flex items-center gap-3 p-2 rounded-lg hover:bg-brand-light transition-colors">
              <img src="https://lh3.googleusercontent.com/d/${s.driveId}=w160" data-drive-id="${s.driveId}" onerror="handleImgFallback(this, 'DV')" class="w-11 h-9 rounded object-cover shrink-0" />
              <div class="min-w-0">
                <div class="text-xs font-bold text-brand-primary truncate">${s.title}</div>
                <div class="text-[11px] text-brand-accent font-semibold">${s.categoryName} • ${s.price}</div>
              </div>
            </button>
          `;
        });
        matchedArticles.forEach(a => {
          html += `
            <button type="button" onclick="openArticleDetail('${a.id}'); closeSearchBox();" class="w-full text-left flex items-center gap-3 p-2 rounded-lg hover:bg-brand-light transition-colors">
              <img src="https://lh3.googleusercontent.com/d/${a.driveId}=w160" data-drive-id="${a.driveId}" onerror="handleImgFallback(this, 'Tin')" class="w-11 h-9 rounded object-cover shrink-0" />
              <div class="min-w-0">
                <div class="text-xs font-bold text-brand-primary truncate">${a.title}</div>
                <div class="text-[11px] text-slate-500">Tin tức • ${a.categoryLabel}</div>
              </div>
            </button>
          `;
        });
      }

      box.innerHTML = html;
      box.classList.remove('hidden');
    }

    function closeSearchBox() {
      const box = document.getElementById('search-results-box');
      if (box) box.classList.add('hidden');
    }

    /* ==================== MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / LIGHTBOX ==================== */
    function openServiceDetail(id) {
      const item = servicesData.find(s => s.id === id);
      if (!item) return;

      document.getElementById('modal-title').textContent = item.title;
      document.getElementById('modal-body').innerHTML = `
        <img src="https://lh3.googleusercontent.com/d/${item.driveId}=w1000" data-drive-id="${item.driveId}" onerror="handleImgFallback(this, '${item.categoryName}')" class="w-full aspect-[16/10] object-cover rounded-xl border border-slate-200" />
        <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
          <span class="text-xs font-bold uppercase text-brand-accent">${item.categoryName}</span>
          <span class="text-sm font-extrabold text-brand-primary">Chi phí tham khảo: ${item.price}</span>
        </div>
        <p class="text-slate-700">${item.shortDesc}</p>
        <div class="bg-brand-light rounded-xl p-4 space-y-2 border border-slate-200">
          <div class="text-xs font-bold text-brand-primary uppercase">Hạng mục thực hiện tại Đà Thành Car:</div>
          <ul class="space-y-1.5 text-xs sm:text-sm text-slate-700 list-disc pl-5">
            ${item.details.map(d => `<li>${d}</li>`).join('')}
          </ul>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-2">
          <a href="#bao-gia-form" onclick="selectQuoteService('${item.categoryName}'); hideDetailModal();" class="text-center py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm transition-colors">
            Yêu cầu báo giá dịch vụ này
          </a>
          <a href="tel:0906692752" class="text-center py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs sm:text-sm transition-colors">
            Gọi tư vấn: 0906.692.752
          </a>
        </div>
      `;
      document.getElementById('detail-modal').classList.remove('hidden');
    }

    function openArticleDetail(id) {
      const art = articlesData.find(a => a.id === id);
      if (!art) return;

      document.getElementById('modal-title').textContent = art.title;
      document.getElementById('modal-body').innerHTML = `
        <img src="https://lh3.googleusercontent.com/d/${art.driveId}=w1000" data-drive-id="${art.driveId}" onerror="handleImgFallback(this, 'Tin Tuc')" class="w-full aspect-[16/10] object-cover rounded-xl border border-slate-200" />
        <div class="text-xs font-bold uppercase text-brand-accent">${art.categoryLabel} • Đà Thành Car</div>
        <div class="space-y-3 text-slate-700">
          ${art.content.map(p => `<p>${p}</p>`).join('')}
        </div>
        <div class="pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-3">
          <span class="text-xs font-semibold text-brand-primary">Cần tư vấn kỹ thuật miễn phí?</span>
          <a href="tel:0906692752" class="px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold">Hotline: 0906.692.752</a>
        </div>
      `;
      document.getElementById('detail-modal').classList.remove('hidden');
    }

    function closeDetailModal(e) {
      if (e.target.id === 'detail-modal') hideDetailModal();
    }

    function hideDetailModal() {
      document.getElementById('detail-modal').classList.add('hidden');
    }

    function openLightbox(driveId, caption) {
      const img = document.getElementById('lightbox-img');
      img.dataset.fallbackStep = '0';
      img.dataset.driveId = driveId;
      img.src = 'https://lh3.googleusercontent.com/d/' + driveId + '=w1400';
      img.onerror = function () { handleImgFallback(img, 'Anh Gara'); };
      document.getElementById('lightbox-caption').textContent = caption;
      document.getElementById('lightbox-modal').classList.remove('hidden');
    }

    function closeLightbox() {
      document.getElementById('lightbox-modal').classList.add('hidden');
    }

    /* ==================== XỬ LÝ FORM YÊU CẦU & BÁO GIÁ (KHÔNG DÙNG ALERT) ==================== */
    function selectQuoteService(serviceLabel) {
      const selectEl = document.getElementById('q-service');
      if (!selectEl) return;
      for (let i = 0; i < selectEl.options.length; i++) {
        if (selectEl.options[i].value.toLowerCase().includes(serviceLabel.toLowerCase()) ||
            selectEl.options[i].text.toLowerCase().includes(serviceLabel.toLowerCase())) {
          selectEl.selectedIndex = i;
          break;
        }
      }
    }

    function handleQuoteSubmit(event) {
      event.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      const car = document.getElementById('q-car').value.trim() || 'Chưa ghi rõ dòng xe';
      const service = document.getElementById('q-service').value;
      const note = document.getElementById('q-note').value.trim();

      document.getElementById('modal-title').textContent = 'Gửi Yêu Cầu Báo Giá Thành Công!';
      document.getElementById('modal-body').innerHTML = `
        <div class="text-center py-2 space-y-3">
          <div class="w-14 h-14 mx-auto rounded-full bg-green-100 text-green-600 flex items-center justify-center text-2xl">
            <i class="fa-solid fa-circle-check"></i>
          </div>
          <p class="text-sm sm:text-base font-bold text-brand-primary">Cảm ơn ${name} đã liên hệ Đà Thành Car!</p>
          <p class="text-xs sm:text-sm text-slate-600">
            Chúng tôi đã tiếp nhận yêu cầu báo giá và sẽ liên hệ qua số <strong>${phone}</strong> trong tối đa 15 phút.
          </p>
        </div>
        <div class="bg-brand-light rounded-xl p-4 text-xs sm:text-sm space-y-1.5 border border-slate-200">
          <div><strong>Dịch vụ:</strong> ${service}</div>
          <div><strong>Dòng xe:</strong> ${car}</div>
          ${note ? `<div><strong>Ghi chú:</strong> ${note}</div>` : ''}
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-2">
          <a href="https://zalo.me/0906692752" target="_blank" rel="noopener noreferrer" class="text-center py-2.5 rounded-lg bg-[#0068FF] text-white font-bold text-xs sm:text-sm">
            Gửi ảnh xe qua Zalo ngay
          </a>
          <button type="button" onclick="hideDetailModal()" class="py-2.5 rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold text-xs sm:text-sm">
            Đóng thông báo
          </button>
        </div>
      `;
      document.getElementById('detail-modal').classList.remove('hidden');
      event.target.reset();
    }

    /* ==================== ĐIỀU KHIỂN MENU MOBILE ==================== */
    function toggleMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      const icon = document.getElementById('mobile-menu-icon');
      const isHidden = menu.classList.contains('hidden');
      menu.classList.toggle('hidden');
      icon.className = isHidden ? 'fa-solid fa-xmark text-base' : 'fa-solid fa-bars text-base';
    }

    function closeMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      const icon = document.getElementById('mobile-menu-icon');
      if (menu) menu.classList.add('hidden');
      if (icon) icon.className = 'fa-solid fa-bars text-base';
    }

    function toggleMobileSubmenu() {
      const sub = document.getElementById('mobile-submenu');
      const chev = document.getElementById('mobile-sub-chevron');
      sub.classList.toggle('hidden');
      chev.classList.toggle('rotate-180');
    }

    /* ==================== KHỞI CHẠY KHI TẢI XONG TRANG ==================== */
    window.addEventListener('DOMContentLoaded', function () {
      renderServices('all');
      renderGallery();
      renderArticles('all');
      updateBannerUI();
      restartBannerTimer();

      // Tìm kiếm trực tiếp khi gõ trên ô tìm kiếm Header
      const searchInput = document.getElementById('header-search-input');
      if (searchInput) {
        searchInput.addEventListener('input', function () {
          if (this.value.trim().length > 0) {
            handleSiteSearch(new Event('submit'));
          } else {
            closeSearchBox();
          }
        });
      }

      // Tự đóng hộp kết quả tìm kiếm khi bấm ra ngoài
      document.addEventListener('click', function (e) {
        const form = document.getElementById('header-search-form');
        const box = document.getElementById('search-results-box');
        if (form && box && !form.contains(e.target) && !box.contains(e.target)) {
          box.classList.add('hidden');
        }
      });
    });
  </script>
</body>
</html>
