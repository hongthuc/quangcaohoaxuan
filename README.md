<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN | quangcaohoaxuan.com</title>
    <meta name="description" content="CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, Alu, hộp đèn, đèn LED, cắt khắc CNC - Laser tại 149 Đô Đốc Lân, Hòa Xuân, TP Đà Nẵng. Hotline: 0905.184.343.">

    <!-- Ảnh thumbnail (Logo) hiển thị khi chia sẻ link trang web lên Zalo, Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN">
    <meta property="og:url" content="https://quangcaohoaxuan.com/">
    <meta property="og:title" content="CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN - Làm Bảng Hiệu Quảng Cáo Đà Nẵng">
    <meta property="og:description" content="Chuyên thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu, cắt CNC - Laser giá xưởng tại 149 Đô Đốc Lân, Phường Hòa Xuân, TP Đà Nẵng. Hotline: 0905.184.343.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5=w1200">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5=w1200">
    <meta property="og:image:alt" content="Logo Công ty TNHH In Ấn Quảng Cáo Hòa Xuân">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN">
    <meta name="twitter:description" content="Thiết kế & thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - 0905.184.343">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5=w128">

    <!-- Google Fonts: Inter chuẩn rõ nét tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <style>
        /* Biến màu đồng bộ theo nhận diện thương hiệu Quảng Cáo Hòa Xuân (dễ chỉnh lại trên Flatsome Theme Options) */
        :root {
            --brand-primary: #C61F26;      /* Đỏ chủ đạo nổi bật chuẩn ngành in ấn quảng cáo */
            --brand-primary-dark: #9E161C; /* Đỏ đậm khi hover */
            --brand-secondary: #15325B;    /* Xanh navy chuyên nghiệp */
            --brand-accent: #F59E0B;       /* Vàng nhấn hài hòa */
            --text-dark: #222222;
            --text-muted: #666666;
            --border-light: #EAEAEA;
            --bg-soft: #F7F7F7;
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
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: var(--text-dark);
            background-color: #FFFFFF;
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện: 98% màn hình trên máy tính, 100% gọn gàng trên điện thoại, tuyệt đối không tràn viền */
        .flatsome-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .flatsome-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Thanh danh mục Desktop: chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng tên danh mục */
        .desktop-nav-link {
            white-space: nowrap;
            font-size: 12.5px;
            font-weight: 700;
            letter-spacing: 0.01em;
            text-transform: uppercase;
            transition: color 0.2s ease, background-color 0.2s ease;
        }

        /* Dropdown Flatsome sạch sẽ */
        .nav-dropdown-wrapper {
            position: relative;
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-dropdown-wrapper:hover .nav-dropdown-menu,
        .nav-dropdown-wrapper:focus-within .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Banner chính chuẩn tỷ lệ: Điện thoại 300x250px | Máy tính 1920x1000px */
        .hero-slider-viewport {
            position: relative;
            width: 100%;
            overflow: hidden;
            aspect-ratio: 300 / 250;
            min-height: 250px;
            background-color: #15325B;
        }

        @media (min-width: 768px) {
            .hero-slider-viewport {
                aspect-ratio: 1920 / 1000;
                min-height: 360px;
                max-height: 1000px;
            }
        }

        .hero-slides-track {
            display: flex;
            width: 200%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .hero-slide-item {
            width: 50%;
            height: 100%;
            position: relative;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* Tiêu đề Section chuẩn Theme Flatsome */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #EAEAEA;
            margin-bottom: 16px;
            padding-bottom: 8px;
        }
        .flatsome-section-title h2 {
            position: relative;
            display: inline-block;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--brand-secondary);
            margin: 0;
        }
        .flatsome-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 100%;
            height: 2px;
            background-color: var(--brand-primary);
        }

        /* Card sản phẩm chuẩn Flatsome */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #EFEFEF;
            border-radius: 6px;
            overflow: hidden;
            transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }
        .flatsome-product-card:hover {
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
            border-color: #DCDCDC;
            transform: translateY(-2px);
        }
        .flatsome-product-img-wrap {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            background-color: #F5F5F5;
            overflow: hidden;
        }
        .flatsome-product-img-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
        }
        .flatsome-product-card:hover .flatsome-product-img-wrap img {
            transform: scale(1.05);
        }

        /* Nhãn % giảm giá góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: var(--brand-primary);
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(198, 31, 38, 0.35);
            line-height: 1;
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không mất chữ */
        .flatsome-product-title {
            font-size: 13px;
            line-height: 1.4;
            font-weight: 500;
            color: #222222;
            word-wrap: break-word;
            overflow-wrap: break-word;
        }
        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        /* Nút liên hệ nổi Zalo, Facebook, Hotline */
        @keyframes soft-pulse {
            0% { box-shadow: 0 0 0 0 rgba(198, 31, 38, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(198, 31, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(198, 31, 38, 0); }
        }
        .hotline-pulse {
            animation: soft-pulse 2s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-[#222222]">

    <!-- ==================== HEADER CHUẨN FLATSOME ==================== -->
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG để nút Gọi ngay tránh tràn viền) -->
    <header class="sticky top-0 z-40 bg-white border-b border-gray-200 shadow-sm w-full">
        <div class="flatsome-container">
            <div class="flex items-center justify-between gap-2 sm:gap-4 py-2 sm:py-2.5">

                <!-- Nút Menu Mobile -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-9 h-9 rounded-md border border-gray-200 text-[#15325B] hover:bg-gray-50 flex-shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo công ty chỉnh gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 min-w-0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5=w320"
                        alt="Logo Công ty TNHH In Ấn Quảng Cáo Hòa Xuân"
                        class="h-9 sm:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
                        onerror="handleDriveFallback(this, '1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5', 'HOA XUAN', 140, 48)"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-[12px] md:text-[13px] font-extrabold text-[#15325B] tracking-tight">QUẢNG CÁO HÒA XUÂN</span>
                        <span class="text-[10.5px] font-medium text-[#C61F26]">quangcaohoaxuan.com</span>
                    </div>
                </a>

                <!-- Ô Tìm kiếm (Desktop & Mobile) -->
                <div class="flex-1 max-w-xl mx-1 sm:mx-4 min-w-0">
                    <form id="headerSearchForm" class="relative flex items-center w-full" onsubmit="handleSearchSubmit(event)">
                        <input
                            id="headerSearchInput"
                            type="text"
                            placeholder="Tìm bảng hiệu, hộp đèn, chữ nổi..."
                            autocomplete="off"
                            class="w-full h-9 sm:h-10 pl-3 pr-9 text-[12.5px] sm:text-[13.5px] bg-[#F5F6F8] border border-gray-200 rounded-full focus:outline-none focus:border-[#C61F26] focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-[#C61F26] text-white flex items-center justify-center hover:bg-[#9E161C] transition">
                            <i class="fa-solid fa-magnifying-glass text-[11px] sm:text-xs"></i>
                        </button>
                    </form>
                    <!-- Gợi ý tìm kiếm nhanh -->
                    <div id="searchDropdown" class="hidden absolute left-2 right-2 sm:left-auto sm:right-auto sm:w-[460px] mt-1.5 bg-white border border-gray-200 rounded-lg shadow-xl z-50 max-h-80 overflow-y-auto"></div>
                </div>

                <!-- Nút Giỏ hàng / Giỏ báo giá chuẩn Flatsome -->
                <button id="cartOpenBtn" type="button" onclick="toggleCartDrawer(true)" class="flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 py-1.5 sm:py-2 rounded-full border border-gray-200 hover:border-[#C61F26] hover:text-[#C61F26] transition flex-shrink-0">
                    <div class="relative">
                        <i class="fa-solid fa-bag-shopping text-base sm:text-lg text-[#15325B]"></i>
                        <span id="cartCountBadge" class="absolute -top-2 -right-2 min-w-[17px] h-[17px] px-1 rounded-full bg-[#C61F26] text-white text-[10px] font-bold flex items-center justify-center">0</span>
                    </div>
                    <span class="hidden md:inline text-[12.5px] font-semibold text-gray-700 whitespace-nowrap">Giỏ hàng</span>
                </button>

            </div>
        </div>

        <!-- Hàng dưới Header: Thanh Danh Mục Desktop (1 hàng gọn gàng, không xuống dòng tên danh mục) -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-[#15325B] text-white border-t border-white/10 w-full">
            <div class="flatsome-container">
                <ul class="flex items-center justify-center gap-5 xl:gap-7 py-2.5 m-0 list-none flex-nowrap">
                    <li>
                        <a href="#trang-chu" class="desktop-nav-link text-white hover:text-[#F59E0B] py-1">TRANG CHỦ</a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="desktop-nav-link text-white hover:text-[#F59E0B] py-1">GIỚI THIỆU</a>
                    </li>
                    <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="nav-dropdown-wrapper">
                        <a href="#dich-vu" class="desktop-nav-link text-white hover:text-[#F59E0B] py-1 inline-flex items-center gap-1">
                            DỊCH VỤ / LOẠI BẢNG HIỆU <i class="fa-solid fa-chevron-down text-[9px]"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full pt-2.5 z-50 w-72">
                            <div class="bg-white text-gray-800 rounded-md shadow-xl border border-gray-100 py-2">
                                <a href="#cat-chu-noi" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Bảng hiệu chữ nổi</a>
                                <a href="#cat-hop-den" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Bảng hiệu hộp đèn</a>
                                <a href="#cat-den-led" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Bảng hiệu đèn LED &amp; Điện tử</a>
                                <a href="#cat-mat-dung" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                                <a href="#cat-nganh-nghe" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Dịch vụ theo ngành nghề</a>
                            </div>
                        </div>
                    </li>
                    <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
                    <li class="nav-dropdown-wrapper">
                        <a href="#du-an" class="desktop-nav-link text-white hover:text-[#F59E0B] py-1 inline-flex items-center gap-1">
                            DỰ ÁN ĐÃ LÀM <i class="fa-solid fa-chevron-down text-[9px]"></i>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full pt-2.5 z-50 w-64">
                            <div class="bg-white text-gray-800 rounded-md shadow-xl border border-gray-100 py-2">
                                <a href="#du-an" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                                <a href="#du-an" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Hộp đèn / LED vẫy</a>
                                <a href="#du-an" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Backdrop lễ tân / Văn phòng</a>
                                <a href="#du-an" class="block px-4 py-2 text-[13px] font-medium hover:bg-red-50 hover:text-[#C61F26]">Chữ nổi nghệ thuật / Neon Sign</a>
                            </div>
                        </div>
                    </li>
                    <li>
                        <a href="#bang-gia" class="desktop-nav-link text-white hover:text-[#F59E0B] py-1">BẢNG GIÁ</a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="desktop-nav-link text-white hover:text-[#F59E0B] py-1">TIN TỨC</a>
                    </li>
                    <li>
                        <a href="#lien-he" class="desktop-nav-link text-white hover:text-[#F59E0B] py-1">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang gọn đẹp trên Điện thoại (không xuống dòng, dễ chạm) -->
        <div class="lg:hidden bg-[#15325B] text-white w-full overflow-x-auto no-scrollbar">
            <div class="flex items-center gap-4 px-3 py-2 w-max">
                <a href="#trang-chu" class="text-[11.5px] font-semibold uppercase whitespace-nowrap hover:text-[#F59E0B]">Trang chủ</a>
                <a href="#gioi-thieu" class="text-[11.5px] font-semibold uppercase whitespace-nowrap hover:text-[#F59E0B]">Giới thiệu</a>
                <a href="#dich-vu" class="text-[11.5px] font-semibold uppercase whitespace-nowrap hover:text-[#F59E0B]">Dịch vụ / Bảng hiệu</a>
                <a href="#du-an" class="text-[11.5px] font-semibold uppercase whitespace-nowrap hover:text-[#F59E0B]">Dự án đã làm</a>
                <a href="#bang-gia" class="text-[11.5px] font-semibold uppercase whitespace-nowrap hover:text-[#F59E0B]">Bảng giá</a>
                <a href="#tin-tuc" class="text-[11.5px] font-semibold uppercase whitespace-nowrap hover:text-[#F59E0B]">Tin tức</a>
                <a href="#lien-he" class="text-[11.5px] font-semibold uppercase whitespace-nowrap hover:text-[#F59E0B]">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MOBILE DRAWER MENU ==================== -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleMobileMenu(false)"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-gray-200 bg-[#15325B] text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh mục trang web</span>
            <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="overflow-y-auto flex-1 p-3 space-y-1 text-[13.5px]">
            <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-[#15325B] hover:bg-gray-100">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-[#15325B] hover:bg-gray-100">GIỚI THIỆU</a>

            <div class="border-t border-b border-gray-100 py-1.5">
                <a href="#dich-vu" onclick="toggleMobileMenu(false)" class="block px-3 py-2 font-bold text-[#C61F26]">DỊCH VỤ / LOẠI BẢNG HIỆU</a>
                <div class="pl-4 space-y-0.5 text-[13px] text-gray-700">
                    <a href="#cat-chu-noi" onclick="toggleMobileMenu(false)" class="block px-3 py-1.5 rounded hover:bg-gray-50">• Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" onclick="toggleMobileMenu(false)" class="block px-3 py-1.5 rounded hover:bg-gray-50">• Bảng hiệu hộp đèn</a>
                    <a href="#cat-den-led" onclick="toggleMobileMenu(false)" class="block px-3 py-1.5 rounded hover:bg-gray-50">• Bảng hiệu đèn LED &amp; Điện tử</a>
                    <a href="#cat-mat-dung" onclick="toggleMobileMenu(false)" class="block px-3 py-1.5 rounded hover:bg-gray-50">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" onclick="toggleMobileMenu(false)" class="block px-3 py-1.5 rounded hover:bg-gray-50">• Dịch vụ theo ngành nghề</a>
                </div>
            </div>

            <a href="#du-an" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-[#15325B] hover:bg-gray-100">DỰ ÁN ĐÃ LÀM</a>
            <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-[#15325B] hover:bg-gray-100">BẢNG GIÁ</a>
            <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-[#15325B] hover:bg-gray-100">TIN TỨC</a>
            <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-[#15325B] hover:bg-gray-100">LIÊN HỆ</a>
        </div>
        <div class="p-3.5 border-t border-gray-200 bg-gray-50 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-[#15325B]">CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN</p>
            <p><i class="fa-solid fa-location-dot text-[#C61F26] mr-1"></i> 149 Đô Đốc Lân, P. Hòa Xuân, TP Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-[#C61F26] mr-1"></i> 0905.184.343</p>
        </div>
    </aside>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY | PC 1920x1000 | MOBILE 300x250) -->
        <section aria-label="Banner quảng cáo" class="w-full bg-white py-2 sm:py-3">
            <div class="flatsome-container">
                <div class="hero-slider-viewport rounded-lg shadow-md" id="heroSlider">
                    <div class="hero-slides-track" id="heroSlidesTrack">

                        <!-- BANNER 1 -->
                        <div class="hero-slide-item">
                            <img
                                src="https://lh3.googleusercontent.com/d/1Y64gXO-COSRhb0EyJ52wkMuLcbCJNbOV=w1600"
                                alt="Thi công bảng hiệu quảng cáo Hòa Xuân Đà Nẵng"
                                class="absolute inset-0 w-full h-full object-cover"
                                onerror="handleDriveFallback(this, '1Y64gXO-COSRhb0EyJ52wkMuLcbCJNbOV', 'QUANG CAO HOA XUAN', 1600, 833)"
                            >
                            <!-- Lớp phủ tối tương phản cao giúp chữ cực kỳ nổi bật -->
                            <div class="absolute inset-0 bg-gradient-to-r from-[#0F2442]/92 via-[#15325B]/80 to-[#15325B]/45"></div>

                            <!-- Vùng an toàn cách xa 4 viền banner tuyệt đối không mất chữ trên Mobile 300x250 & PC 1920x1000 -->
                            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28">
                                <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-center w-full">
                                    <div class="md:col-span-8 text-white space-y-2 sm:space-y-4 lg:space-y-5">
                                        <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-[#F59E0B]">
                                            CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN
                                        </p>
                                        <h1 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-snug sm:leading-tight drop-shadow">
                                            THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                                        </h1>
                                        <p class="text-[11px] sm:text-sm md:text-base lg:text-xl text-gray-100 leading-relaxed max-w-2xl">
                                            Chữ nổi Mica, Inox 304, Mặt dựng Alu, Hộp đèn LED sắc nét – Gia công trực tiếp tại xưởng Đà Nẵng.
                                        </p>
                                        <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                            <a href="#bao-gia-form" class="inline-flex items-center gap-1.5 bg-[#C61F26] hover:bg-[#9E161C] text-white font-bold text-[11px] sm:text-sm lg:text-base px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-md shadow-lg transition">
                                                Nhận báo giá ngay <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                                            </a>
                                            <a href="#dich-vu" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-[11px] sm:text-sm lg:text-base px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-md transition">
                                                Xem mẫu bảng hiệu
                                            </a>
                                        </div>
                                    </div>
                                    <!-- Khung ảnh minh họa bên phải trên máy tính nằm gọn hoàn toàn trong banner -->
                                    <div class="hidden md:flex md:col-span-4 justify-end">
                                        <div class="w-full max-w-[340px] rounded-lg overflow-hidden border-2 border-white/30 shadow-2xl bg-white/10 p-1.5">
                                            <img
                                                src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w800"
                                                alt="Chữ nổi mica vàng viền inox vàng gương"
                                                class="w-full aspect-[4/3] object-cover rounded"
                                                onerror="handleDriveFallback(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'CHU NOI MICA INOX', 600, 450)"
                                            >
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="hero-slide-item">
                            <img
                                src="https://lh3.googleusercontent.com/d/1BH7inYfibSC1zUtqpe2MFRsntNVi6Oxa=w1600"
                                alt="Xưởng in ấn và gia công CNC Laser Quảng Cáo Hòa Xuân"
                                class="absolute inset-0 w-full h-full object-cover"
                                onerror="handleDriveFallback(this, '1BH7inYfibSC1zUtqpe2MFRsntNVi6Oxa', 'XUONG IN AN HOA XUAN', 1600, 833)"
                            >
                            <div class="absolute inset-0 bg-gradient-to-r from-[#7F1116]/92 via-[#A7181E]/82 to-[#15325B]/55"></div>

                            <!-- Vùng an toàn cách xa 4 viền banner -->
                            <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28">
                                <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-center w-full">
                                    <div class="md:col-span-8 text-white space-y-2 sm:space-y-4 lg:space-y-5">
                                        <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-[#FDE047]">
                                            XƯỞNG TRỰC TIẾP – 149 ĐÔ ĐỐC LÂN, HÒA XUÂN, ĐÀ NẴNG
                                        </p>
                                        <h2 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-snug sm:leading-tight drop-shadow">
                                            ĐÈN LED NEON SIGN – HỘP ĐÈN &amp; CẮT KHẮC CNC LASER
                                        </h2>
                                        <p class="text-[11px] sm:text-sm md:text-base lg:text-xl text-gray-100 leading-relaxed max-w-2xl">
                                            Khảo sát tận nơi miễn phí, thiết kế 3D chuẩn thẩm mỹ, tiến độ nhanh chóng và bảo hành dài hạn.
                                        </p>
                                        <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                            <a href="#du-an" class="inline-flex items-center gap-1.5 bg-[#15325B] hover:bg-[#0D213E] text-white font-bold text-[11px] sm:text-sm lg:text-base px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-md shadow-lg transition">
                                                Dự án đã thực hiện <i class="fa-solid fa-arrow-right text-[10px] sm:text-xs"></i>
                                            </a>
                                            <a href="tel:0905184343" class="inline-flex items-center gap-1.5 bg-white text-[#C61F26] hover:bg-gray-100 font-bold text-[11px] sm:text-sm lg:text-base px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-md shadow transition">
                                                <i class="fa-solid fa-phone"></i> 0905.184.343
                                            </a>
                                        </div>
                                    </div>
                                    <div class="hidden md:flex md:col-span-4 justify-end">
                                        <div class="w-full max-w-[340px] rounded-lg overflow-hidden border-2 border-white/30 shadow-2xl bg-white/10 p-1.5">
                                            <img
                                                src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w800"
                                                alt="Thi công đèn Neon Sign LED"
                                                class="w-full aspect-[4/3] object-cover rounded"
                                                onerror="handleDriveFallback(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'DEN NEON SIGN LED', 600, 450)"
                                            >
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút điều hướng slide gọn gàng sát mép ngoài -->
                    <button type="button" onclick="moveSlide(-1)" aria-label="Banner trước" class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                    </button>
                    <button type="button" onclick="moveSlide(1)" aria-label="Banner tiếp theo" class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo Slide -->
                    <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Slide 1" class="w-6 h-2 rounded-full bg-white transition-all"></button>
                        <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Slide 2" class="w-2 h-2 rounded-full bg-white/50 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: GIỚI THIỆU CÔNG TY (Bố cục 2 cột đơn giản chuẩn UX Builder) -->
        <section id="gioi-thieu" class="py-6 sm:py-10 bg-[#F9FAFB] border-y border-gray-100">
            <div class="flatsome-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-6 space-y-3">
                        <div class="flatsome-section-title">
                            <h2 class="text-[15px] sm:text-lg">GIỚI THIỆU CÔNG TY</h2>
                        </div>
                        <h3 class="text-base sm:text-xl font-bold text-[#15325B]">
                            CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN
                        </h3>
                        <p class="text-[13.5px] sm:text-sm text-gray-600 leading-relaxed">
                            Tọa lạc tại <strong>149 Đô Đốc Lân, Phường Hòa Xuân, TP Đà Nẵng</strong>, Công ty TNHH In Ấn Quảng Cáo Hòa Xuân là đơn vị uy tín chuyên tư vấn, thiết kế, in ấn và thi công trọn gói các hạng mục bảng hiệu quảng cáo, mặt dựng Alu, chữ nổi Mica – Inox, hộp đèn LED và cắt khắc CNC – Laser trên mọi chất liệu.
                        </p>
                        <p class="text-[13.5px] sm:text-sm text-gray-600 leading-relaxed">
                            Với xưởng sản xuất trực tiếp cùng đội ngũ kỹ thuật viên giàu kinh nghiệm, chúng tôi cam kết mang đến giải pháp nhận diện thương hiệu nổi bật, bền đẹp trước thời tiết miền Trung với mức chi phí tối ưu nhất.
                        </p>
                        <div class="grid grid-cols-2 gap-3 pt-2 text-[12.5px] sm:text-[13px]">
                            <div class="bg-white p-3 rounded-md border border-gray-200">
                                <span class="font-bold text-[#C61F26] block">Giá tận xưởng</span>
                                <span class="text-gray-600">Sản xuất trực tiếp không qua trung gian</span>
                            </div>
                            <div class="bg-white p-3 rounded-md border border-gray-200">
                                <span class="font-bold text-[#15325B] block">Bảo hành chu đáo</span>
                                <span class="text-gray-600">Hỗ trợ khảo sát &amp; lắp đặt nhanh tại Đà Nẵng</span>
                            </div>
                        </div>
                    </div>

                    <!-- 2 Ảnh thực tế công ty -->
                    <div class="lg:col-span-6 grid grid-cols-2 gap-3">
                        <div class="rounded-lg overflow-hidden border border-gray-200 shadow-sm bg-white">
                            <img
                                src="https://lh3.googleusercontent.com/d/1Y64gXO-COSRhb0EyJ52wkMuLcbCJNbOV=w900"
                                alt="Công ty TNHH In Ấn Quảng Cáo Hòa Xuân - Ảnh 1"
                                class="w-full aspect-[4/3] object-cover hover:scale-105 transition duration-300"
                                onerror="handleDriveFallback(this, '1Y64gXO-COSRhb0EyJ52wkMuLcbCJNbOV', 'CONG TY HOA XUAN 1', 600, 450)"
                            >
                        </div>
                        <div class="rounded-lg overflow-hidden border border-gray-200 shadow-sm bg-white">
                            <img
                                src="https://lh3.googleusercontent.com/d/1BH7inYfibSC1zUtqpe2MFRsntNVi6Oxa=w900"
                                alt="Công ty TNHH In Ấn Quảng Cáo Hòa Xuân - Ảnh 2"
                                class="w-full aspect-[4/3] object-cover hover:scale-105 transition duration-300"
                                onerror="handleDriveFallback(this, '1BH7inYfibSC1zUtqpe2MFRsntNVi6Oxa', 'CONG TY HOA XUAN 2', 600, 450)"
                            >
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: DỊCH VỤ / LOẠI BẢNG HIỆU (CHIA DANH MỤC RÕ RÀNG CHUẨN FLATSOME) -->
        <section id="dich-vu" class="py-6 sm:py-10 bg-white">
            <div class="flatsome-container space-y-9 sm:space-y-12">

                <!-- Bộ lọc nhảy nhanh danh mục chữ nhỏ gọn -->
                <div class="flex flex-wrap items-center justify-center gap-2 pb-1">
                    <a href="#cat-chu-noi" class="px-3 py-1.5 rounded-full text-[12px] font-semibold bg-[#F3F4F6] text-[#15325B] hover:bg-[#C61F26] hover:text-white transition whitespace-nowrap">Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" class="px-3 py-1.5 rounded-full text-[12px] font-semibold bg-[#F3F4F6] text-[#15325B] hover:bg-[#C61F26] hover:text-white transition whitespace-nowrap">Bảng hiệu hộp đèn</a>
                    <a href="#cat-den-led" class="px-3 py-1.5 rounded-full text-[12px] font-semibold bg-[#F3F4F6] text-[#15325B] hover:bg-[#C61F26] hover:text-white transition whitespace-nowrap">Đèn LED &amp; Điện tử</a>
                    <a href="#cat-mat-dung" class="px-3 py-1.5 rounded-full text-[12px] font-semibold bg-[#F3F4F6] text-[#15325B] hover:bg-[#C61F26] hover:text-white transition whitespace-nowrap">Mặt dựng &amp; Nội ngoại thất</a>
                    <a href="#cat-nganh-nghe" class="px-3 py-1.5 rounded-full text-[12px] font-semibold bg-[#F3F4F6] text-[#15325B] hover:bg-[#C61F26] hover:text-white transition whitespace-nowrap">Dịch vụ theo ngành nghề</a>
                </div>

                <!-- Container được render tự động từ danh sách sản phẩm chuẩn -->
                <div id="serviceCategoriesContainer" class="space-y-9 sm:space-y-12"></div>

            </div>
        </section>

        <!-- SECTION 4: DỰ ÁN ĐÃ LÀM -->
        <section id="du-an" class="py-6 sm:py-10 bg-[#F9FAFB] border-t border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[14px] sm:text-[17px]">DỰ ÁN ĐÃ LÀM</h2>
                    <a href="#bao-gia-form" class="text-[12px] font-semibold text-[#C61F26] hover:underline whitespace-nowrap">Tư vấn thi công <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="projectsGrid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- SECTION 5: BẢNG GIÁ THAM KHẢO -->
        <section id="bang-gia" class="py-6 sm:py-10 bg-white border-t border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[14px] sm:text-[17px]">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                    <span class="text-[12px] text-gray-500 hidden sm:inline">Đơn vị tính: VNĐ (chưa gồm VAT)</span>
                </div>

                <div class="overflow-x-auto rounded-lg border border-gray-200">
                    <table class="w-full text-left border-collapse text-[12.5px] sm:text-[13.5px]">
                        <thead>
                            <tr class="bg-[#15325B] text-white">
                                <th class="py-2.5 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                                <th class="py-2.5 px-3 sm:px-4 font-semibold">Quy cách chất liệu</th>
                                <th class="py-2.5 px-3 sm:px-4 font-semibold text-right whitespace-nowrap">Đơn giá tham khảo</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-200">
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium text-gray-800">Chữ nổi Mica / Viền Inox</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Mica Đài Loan 2-3mm, có đèn LED hoặc không đèn</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-[#C61F26] whitespace-nowrap">950.000₫ – 1.850.000₫ / m²</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium text-gray-800">Chữ nổi Inox 304 (Vàng gương / Xước)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Inox 304 chống gỉ, uốn nổi chân 2–5cm, hắt sáng</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-[#C61F26] whitespace-nowrap">2.800.000₫ – 4.200.000₫ / m²</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium text-gray-800">Ốp mặt dựng Alu (Aluminium)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Alu Triều Chen / Alcorest 3mm, khung sắt hộp mạ kẽm</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-[#C61F26] whitespace-nowrap">580.000₫ – 850.000₫ / m²</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium text-gray-800">Hộp đèn bạt Hiflex / Bạt 3M</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Khung sắt vuông 25, viền V nhôm, đèn LED tuýp/thanh</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-[#C61F26] whitespace-nowrap">550.000₫ – 1.450.000₫ / m²</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium text-gray-800">Hộp đèn hút nổi Mica / LED vẫy</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Khung nhôm định hình, in UV 2 mặt sắc nét</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-[#C61F26] whitespace-nowrap">750.000₫ – 1.900.000₫ / cái</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-medium text-gray-800">Đèn LED Neon Sign / Ma trận</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">LED Silicon 12V bền màu hoặc module P10 ngoài trời</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-[#C61F26] whitespace-nowrap">Liên hệ đo thực tế</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p class="text-[12px] text-gray-500 mt-2.5">
                    * Lưu ý: Giá có thể thay đổi tùy kích thước thực tế, vị trí lắp đặt và yêu cầu thiết kế. Liên hệ <strong>0905.184.343</strong> để nhận báo giá chính xác nhất.
                </p>
            </div>
        </section>

        <!-- SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
        <section id="tin-tuc" class="py-6 sm:py-10 bg-[#F9FAFB] border-t border-gray-100">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[14px] sm:text-[17px]">TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
                    <span class="text-[12px] text-[#15325B] font-medium">Cập nhật mới</span>
                </div>

                <div id="articlesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia-form" class="py-7 sm:py-10 bg-white border-t border-gray-100">
            <div class="flatsome-container">
                <div class="rounded-xl bg-[#15325B] text-white overflow-hidden shadow-md">
                    <div class="grid grid-cols-1 lg:grid-cols-12">
                        <!-- Thông tin hỗ trợ bên trái -->
                        <div class="lg:col-span-5 p-6 sm:p-8 flex flex-col justify-center space-y-4 bg-gradient-to-br from-[#15325B] to-[#0D213E]">
                            <h2 class="text-lg sm:text-2xl font-extrabold uppercase leading-snug">
                                GỬI YÊU CẦU &amp; NHẬN BÁO GIÁ MIỄN PHÍ
                            </h2>
                            <p class="text-[13px] sm:text-sm text-gray-200 leading-relaxed">
                                Để lại thông tin nhu cầu thi công bảng hiệu, hộp đèn, mặt dựng Alu hoặc in ấn. Đội ngũ kỹ thuật <strong>Quảng Cáo Hòa Xuân</strong> sẽ liên hệ tư vấn &amp; gửi bảng giá chi tiết trong 15 phút.
                            </p>
                            <div class="space-y-2.5 text-[13px] pt-1">
                                <div class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-location-dot text-[#F59E0B] mt-1"></i>
                                    <span>149 Đô Đốc Lân, Phường Hòa Xuân, TP Đà Nẵng</span>
                                </div>
                                <div class="flex items-center gap-2.5">
                                    <i class="fa-solid fa-phone text-[#F59E0B]"></i>
                                    <a href="tel:0905184343" class="font-bold hover:underline">Hotline / Zalo: 0905.184.343</a>
                                </div>
                                <div class="flex items-center gap-2.5">
                                    <i class="fa-solid fa-clock text-[#F59E0B]"></i>
                                    <span>Thứ 2 – Thứ 7: 06:00 – 19:00 | Chủ Nhật: 07:00 – 18:00</span>
                                </div>
                            </div>
                        </div>

                        <!-- Biểu mẫu báo giá bên phải -->
                        <div class="lg:col-span-7 p-6 sm:p-8 bg-white text-gray-800">
                            <form id="quoteRequestForm" onsubmit="handleQuoteSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-[13px] border border-gray-300 rounded-md focus:outline-none focus:border-[#C61F26]">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0905.xxx.xxx" class="w-full h-10 px-3 text-[13px] border border-gray-300 rounded-md focus:outline-none focus:border-[#C61F26]">
                                </div>
                                <div>
                                    <label for="qService" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Loại dịch vụ / Bảng hiệu</label>
                                    <select id="qService" class="w-full h-10 px-3 text-[13px] border border-gray-300 rounded-md bg-white focus:outline-none focus:border-[#C61F26]">
                                        <option value="Bảng hiệu chữ nổi Mica / Inox / Alu / Tôn">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                                        <option value="Bảng hiệu hộp đèn Hiflex / Hút nổi / Siêu mỏng / LED vẫy">Bảng hiệu hộp đèn (Hiflex / Hút nổi / LED vẫy)</option>
                                        <option value="Bảng hiệu LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED &amp; Điện tử</option>
                                        <option value="Ốp mặt dựng Alu / Vách CNC / Tranh dán tường 3D">Mặt dựng Alu &amp; Trang trí nội ngoại thất</option>
                                        <option value="Bảng hiệu Spa / Cafe / Shop / Công ty">Làm bảng hiệu trọn gói theo ngành nghề</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qSize" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                    <input id="qSize" type="text" placeholder="VD: Ngang 4m x Cao 1.2m" class="w-full h-10 px-3 text-[13px] border border-gray-300 rounded-md focus:outline-none focus:border-[#C61F26]">
                                </div>
                                <div class="sm:col-span-2">
                                    <label for="qNote" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                    <textarea id="qNote" rows="3" placeholder="Mô tả vị trí lắp đặt, chất liệu mong muốn hoặc thời gian cần hoàn thành..." class="w-full p-3 text-[13px] border border-gray-300 rounded-md focus:outline-none focus:border-[#C61F26]"></textarea>
                                </div>
                                <div class="sm:col-span-2 flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                                    <span class="text-[12px] text-gray-500"><i class="fa-solid fa-shield-halved text-[#15325B] mr-1"></i> Thông tin của bạn được bảo mật tuyệt đối.</span>
                                    <button type="submit" class="bg-[#C61F26] hover:bg-[#9E161C] text-white font-bold text-[13.5px] px-6 py-2.5 rounded-md shadow transition whitespace-nowrap">
                                        <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi yêu cầu báo giá
                                    </button>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 8: LIÊN HỆ - ĐƯA GOOGLE MAP & FANPAGE RA NGOÀI TRANG CHỦ -->
        <section id="lien-he" class="py-7 sm:py-10 bg-[#F9FAFB] border-t border-gray-200">
            <div class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[14px] sm:text-[17px]">BẢN ĐỒ GOOGLE MAP &amp; FANPAGE CHÍNH THỨC</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                    <!-- Google Map 149 Đô Đốc Lân, Phường Hòa Xuân, TP Đà Nẵng -->
                    <div class="lg:col-span-7 bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2">
                            <div class="min-w-0">
                                <h3 class="text-[13.5px] font-bold text-[#15325B] truncate">Bản đồ chỉ đường đến Xưởng Quảng Cáo Hòa Xuân</h3>
                                <p class="text-[12px] text-gray-500 truncate">149 Đô Đốc Lân, Phường Hòa Xuân, TP Đà Nẵng</p>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=149+%C4%90%C3%B4+%C4%90%E1%BB%91c+L%C3%A2n,+H%C3%B2a+Xu%C3%A2n,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener" class="text-[12px] font-semibold text-[#C61F26] hover:underline whitespace-nowrap flex-shrink-0">
                                Mở Google Maps <i class="fa-solid fa-up-right-from-square text-[10px]"></i>
                            </a>
                        </div>
                        <div class="w-full h-[320px] sm:h-[380px] bg-gray-100">
                            <iframe
                                title="Bản đồ Công ty TNHH In Ấn Quảng Cáo Hòa Xuân - 149 Đô Đốc Lân, Hòa Xuân, Đà Nẵng"
                                src="https://maps.google.com/maps?q=149%20%C4%90%C3%B4%20%C4%90%E1%BB%91c%20L%C3%A2n,%20H%C3%B2a%20Xu%C3%A2n,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                allowfullscreen=""
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                    </div>

                    <!-- Fanpage Facebook chính thức -->
                    <div class="lg:col-span-5 bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 min-w-0">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-lg"></i>
                                <h3 class="text-[13.5px] font-bold text-[#15325B] truncate">Fanpage Quảng Cáo Hòa Xuân</h3>
                            </div>
                            <a href="https://www.facebook.com/qc.hoa.xuan" target="_blank" rel="noopener" class="text-[12px] font-semibold text-[#1877F2] hover:underline whitespace-nowrap">
                                Truy cập Page
                            </a>
                        </div>
                        <div class="p-3 flex-1 flex flex-col justify-between gap-3">
                            <!-- Facebook Page Plugin Iframe -->
                            <div class="w-full overflow-hidden rounded border border-gray-100 bg-gray-50 flex justify-center">
                                <iframe
                                    title="Fanpage Công ty TNHH In Ấn Quảng Cáo Hòa Xuân"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fqc.hoa.xuan&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    width="100%"
                                    height="290"
                                    style="border:none;overflow:hidden;max-width:500px;"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                ></iframe>
                            </div>
                            <!-- Thẻ kết nối nhanh phòng trường hợp trình duyệt chặn cookie Facebook -->
                            <div class="flex items-center justify-between gap-3 p-3 rounded-md bg-[#F0F4FA] border border-blue-100">
                                <div class="flex items-center gap-2.5 min-w-0">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5=w160"
                                        alt="Avatar Fanpage"
                                        class="w-10 h-10 rounded-full object-contain bg-white p-1 border border-gray-200 flex-shrink-0"
                                        onerror="handleDriveFallback(this, '1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5', 'HX', 80, 80)"
                                    >
                                    <div class="min-w-0">
                                        <p class="text-[12.5px] font-bold text-[#15325B] truncate">In Ấn Quảng Cáo Hòa Xuân</p>
                                        <p class="text-[11px] text-gray-600 truncate">facebook.com/qc.hoa.xuan</p>
                                    </div>
                                </div>
                                <a href="https://www.facebook.com/qc.hoa.xuan" target="_blank" rel="noopener" class="bg-[#1877F2] hover:bg-blue-700 text-white text-[12px] font-semibold px-3 py-1.5 rounded-md whitespace-nowrap transition">
                                    <i class="fa-brands fa-facebook-messenger mr-1"></i> Nhắn tin
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-[#15325B] text-gray-200 pt-8 pb-20 sm:pb-8 border-t-4 border-[#C61F26] w-full">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-6 pb-6 border-b border-white/10 text-[13px]">
                <div class="md:col-span-5 space-y-2.5">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5=w240"
                            alt="Logo Quảng Cáo Hòa Xuân"
                            class="h-10 w-auto bg-white rounded px-1.5 py-0.5 object-contain"
                            onerror="handleDriveFallback(this, '1uQD_70tyCSQa-rc4kQ8EELKpFeo4COd5', 'HOA XUAN', 120, 40)"
                        >
                        <div>
                            <h3 class="font-extrabold text-white text-sm">CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN</h3>
                            <p class="text-[11.5px] text-[#F59E0B]">Website: quangcaohoaxuan.com</p>
                        </div>
                    </div>
                    <p class="text-gray-300 leading-relaxed">
                        Chuyên thiết kế, in ấn &amp; thi công bảng hiệu quảng cáo, chữ nổi Mica – Inox – Alu – Tôn, hộp đèn LED, mặt dựng Alu, cắt khắc CNC – Laser uy tín tại Đà Nẵng.
                    </p>
                    <ul class="space-y-1.5 text-gray-200 pt-1">
                        <li><i class="fa-solid fa-building text-[#F59E0B] w-4"></i> MST: 0402204148</li>
                        <li><i class="fa-solid fa-location-dot text-[#F59E0B] w-4"></i> 149 Đô Đốc Lân, Phường Hòa Xuân, TP Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-[#F59E0B] w-4"></i> Hotline / Zalo: <a href="tel:0905184343" class="font-bold text-white hover:underline">0905.184.343</a></li>
                    </ul>
                </div>

                <div class="md:col-span-3 space-y-2">
                    <h4 class="font-bold text-white uppercase text-[13px] border-b border-white/15 pb-1.5">Danh mục dịch vụ</h4>
                    <ul class="space-y-1.5 text-gray-300">
                        <li><a href="#cat-chu-noi" class="hover:text-white transition">• Bảng hiệu chữ nổi</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-white transition">• Bảng hiệu hộp đèn</a></li>
                        <li><a href="#cat-den-led" class="hover:text-white transition">• Bảng hiệu đèn LED &amp; Điện tử</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-white transition">• Mặt dựng Alu &amp; Vách ngăn CNC</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-white transition">• Bảng hiệu theo ngành nghề</a></li>
                    </ul>
                </div>

                <div class="md:col-span-4 space-y-2">
                    <h4 class="font-bold text-white uppercase text-[13px] border-b border-white/15 pb-1.5">Liên kết nhanh</h4>
                    <div class="grid grid-cols-2 gap-1.5 text-gray-300">
                        <a href="#trang-chu" class="hover:text-white transition">• Trang chủ</a>
                        <a href="#gioi-thieu" class="hover:text-white transition">• Giới thiệu</a>
                        <a href="#du-an" class="hover:text-white transition">• Dự án đã làm</a>
                        <a href="#bang-gia" class="hover:text-white transition">• Bảng giá</a>
                        <a href="#tin-tuc" class="hover:text-white transition">• Tin tức</a>
                        <a href="#lien-he" class="hover:text-white transition">• Liên hệ</a>
                    </div>
                    <div class="pt-3 flex items-center gap-2.5">
                        <a href="https://www.facebook.com/qc.hoa.xuan" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold px-3 py-1.5 rounded-md transition">
                            <i class="fa-brands fa-facebook-f"></i> Facebook
                        </a>
                        <a href="https://zalo.me/0905184343" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 bg-[#0068FF] hover:bg-blue-600 text-white text-xs font-semibold px-3 py-1.5 rounded-md transition">
                            <span class="font-extrabold">Z</span> Zalo 0905.184.343
                        </a>
                    </div>
                </div>
            </div>

            <div class="pt-4 text-center text-[12px] text-gray-400">
                © 2026 CÔNG TY TNHH IN ẤN QUẢNG CÁO HÒA XUÂN (quangcaohoaxuan.com). Bảo lưu mọi quyền.
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <!-- Tương thích mượt mà cả máy tính và điện thoại, không che khuất nội dung -->
    <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Zalo -->
        <a href="https://zalo.me/0905184343" target="_blank" rel="noopener" aria-label="Chat Zalo 0905.184.343" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg p-1.5 sm:px-3.5 sm:py-2 transition">
            <span class="w-8 h-8 sm:w-7 sm:h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-xs flex items-center justify-center flex-shrink-0">Zalo</span>
            <span class="hidden sm:inline text-[12.5px] font-bold pr-1 whitespace-nowrap">Chat Zalo</span>
        </a>
        <!-- Facebook -->
        <a href="https://www.facebook.com/qc.hoa.xuan" target="_blank" rel="noopener" aria-label="Fanpage Facebook Quảng Cáo Hòa Xuân" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1362C7] text-white rounded-full shadow-lg p-1.5 sm:px-3.5 sm:py-2 transition">
            <span class="w-8 h-8 sm:w-7 sm:h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center flex-shrink-0">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
            <span class="hidden sm:inline text-[12.5px] font-bold pr-1 whitespace-nowrap">Facebook</span>
        </a>
        <!-- Hotline nổi bật -->
        <a href="tel:0905184343" aria-label="Gọi Hotline 0905.184.343" class="hotline-pulse flex items-center gap-2 bg-[#C61F26] hover:bg-[#9E161C] text-white rounded-full shadow-xl p-1.5 sm:px-4 sm:py-2.5 transition">
            <span class="w-8 h-8 sm:w-7 sm:h-7 rounded-full bg-white text-[#C61F26] flex items-center justify-center flex-shrink-0">
                <i class="fa-solid fa-phone-volume text-sm"></i>
            </span>
            <span class="text-[12px] sm:text-[13px] font-extrabold pr-1.5 whitespace-nowrap">0905.184.343</span>
        </a>
    </div>

    <!-- ==================== MODAL CHI TIẾT SẢN PHẨM (FLATSOME QUICK VIEW) ==================== -->
    <div id="productModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-4" onclick="if(event.target === this) closeProductModal()">
        <div class="bg-white rounded-lg max-w-2xl w-full max-h-[92vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeProductModal()" aria-label="Đóng" class="absolute top-2.5 right-2.5 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="productModalContent" class="grid grid-cols-1 sm:grid-cols-2 gap-4 p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== MODAL XEM BÀI VIẾT TIN TỨC ==================== -->
    <div id="articleModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-4" onclick="if(event.target === this) closeArticleModal()">
        <div class="bg-white rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative p-5 sm:p-7">
            <button type="button" onclick="closeArticleModal()" aria-label="Đóng bài viết" class="absolute top-3 right-3 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="articleModalBody" class="space-y-3"></div>
        </div>
    </div>

    <!-- ==================== GIỎ HÀNG / GIỎ BÁO GIÁ (FLATSOME CART DRAWER) ==================== -->
    <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-gray-200 bg-[#15325B] text-white">
            <h3 class="font-bold text-sm uppercase"><i class="fa-solid fa-bag-shopping mr-2"></i>Giỏ hàng / Dự toán</h3>
            <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span>Tạm tính:</span>
                <span id="cartTotalPrice" class="text-[#C61F26] text-base">0₫</span>
            </div>
            <button type="button" onclick="checkoutCartToQuote()" class="w-full py-2.5 rounded-md bg-[#C61F26] hover:bg-[#9E161C] text-white font-bold text-sm transition">
                Gửi danh sách nhận báo giá
            </button>
        </div>
    </aside>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toastBox" class="fixed top-16 right-4 z-50 hidden max-w-xs bg-[#15325B] text-white text-[13px] px-4 py-3 rounded-lg shadow-xl border-l-4 border-[#F59E0B]"></div>

    <!-- ==================== JAVASCRIPT LOGIC ==================== -->
    <script>
        /**
         * Hàm tạo URL ảnh trực tiếp từ Google Drive ID + fallback dự phòng nếu link Drive giới hạn tải
         */
        function getDriveImgUrl(id, width = 800) {
            return `https://lh3.googleusercontent.com/d/${id}=w${width}`;
        }

        function handleDriveFallback(imgEl, id, labelText, w = 600, h = 450) {
            const step = Number(imgEl.dataset.fallbackStep || 0);
            if (step === 0) {
                imgEl.dataset.fallbackStep = 1;
                imgEl.src = `https://drive.google.com/thumbnail?id=${id}&sz=w${w}`;
            } else if (step === 1) {
                imgEl.dataset.fallbackStep = 2;
                imgEl.src = `https://placehold.co/${w}x${h}/f3f4f6/15325b?text=${encodeURIComponent(labelText)}`;
            }
        }

        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        /**
         * Dữ liệu đầy đủ danh mục Dịch vụ / Loại bảng hiệu đúng theo yêu cầu & hình ảnh thực tế từ Google Drive
         */
        const SERVICE_CATEGORIES = [
            {
                id: 'cat-chu-noi',
                title: 'Bảng hiệu chữ nổi',
                items: [
                    {
                        id: 'p1',
                        name: 'Chữ nổi mica vàng, viền inox vàng gương',
                        subType: 'Chữ nổi Mica (có đèn / không đèn)',
                        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                        oldPrice: 1650000,
                        price: 1390000,
                        unit: 'm²',
                        discount: 16,
                        desc: 'Mặt chữ Mica Đài Loan màu vàng xuyên sáng cao cấp, viền uốn nổi Inox 304 vàng gương sang trọng, có thể lắp đèn LED hắt sáng ban đêm cực kỳ nổi bật.'
                    },
                    {
                        id: 'p2',
                        name: 'Chữ nổi inox vàng đồng 304',
                        subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                        oldPrice: 3600000,
                        price: 2990000,
                        unit: 'm²',
                        discount: 17,
                        desc: 'Gia công từ chất liệu Inox 304 chuẩn chống oxy hóa, bề mặt vàng đồng bền màu vượt trội, phù hợp biển hiệu công ty, showroom và khách sạn.'
                    },
                    {
                        id: 'p3',
                        name: 'Chữ Tôn Sơn Tĩnh Điện',
                        subType: 'Chữ nổi Tôn sơn tĩnh điện',
                        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                        oldPrice: 1800000,
                        price: 1530000,
                        unit: 'm²',
                        discount: 15,
                        desc: 'Chữ nổi chất liệu tôn mạ kẽm dày dặn, sơn tĩnh điện ngoài trời chống bong tróc, chuyên dùng cho bộ chữ kích thước lớn trên nóc tòa nhà, nhà xưởng.'
                    },
                    {
                        id: 'p4',
                        name: 'Chữ nổi Alu',
                        subType: 'Chữ nổi Alu',
                        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                        oldPrice: 1150000,
                        price: 950000,
                        unit: 'm²',
                        discount: 17,
                        desc: 'Chữ nổi cắt CNC từ tấm hợp kim nhôm Aluminium nhẹ, độ bền cao, chịu nắng mưa tốt và chi phí cực kỳ hợp lý cho cửa hàng kinh doanh.'
                    }
                ]
            },
            {
                id: 'cat-hop-den',
                title: 'Bảng hiệu hộp đèn',
                items: [
                    {
                        id: 'p5',
                        name: 'Hộp đèn in bạt Hiflex',
                        subType: 'Hộp đèn bạt Hiflex / bạt 3M',
                        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                        oldPrice: 750000,
                        price: 620000,
                        unit: 'm²',
                        discount: 17,
                        desc: 'In kỹ thuật số độ phân giải cao trên bạt Hiflex xuyên sáng hoặc bạt 3M cao cấp, khung sắt hộp mạ kẽm chắc chắn, hệ thống LED sáng đều tiết kiệm điện.'
                    },
                    {
                        id: 'p6',
                        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                        subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                        oldPrice: 1250000,
                        price: 990000,
                        unit: 'cái',
                        discount: 21,
                        desc: 'Mica hút nổi 2 mặt kích thước 40cmx60cm (nhận làm mẫu tròn, vuông, elip theo yêu cầu), viền nhôm sơn tĩnh điện, in UV sắc nét thu hút ánh nhìn hai chiều.'
                    },
                    {
                        id: 'p7',
                        name: 'Hộp đèn siêu mỏng',
                        subType: 'Hộp đèn siêu mỏng (tranh điện)',
                        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                        oldPrice: 1600000,
                        price: 1350000,
                        unit: 'm²',
                        discount: 16,
                        desc: 'Tranh điện hộp đèn siêu mỏng khung nhôm nắp bật hoặc nắp hít nam châm, dễ dàng thay thế nội dung poster in backlit film cho trà sữa, nhà hàng, spa.'
                    },
                    {
                        id: 'p8',
                        name: 'Hộp Đèn LED Vẫy',
                        subType: 'Hộp đèn LED vẫy',
                        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                        oldPrice: 1950000,
                        price: 1650000,
                        unit: 'cái',
                        discount: 15,
                        desc: 'Biển LED vẫy 2 mặt hiệu ứng nhấp nháy nổi bật vào buổi tối, thiết kế nhỏ gọn treo vuông góc mặt tiền giúp khách đi đường dễ nhận diện từ xa.'
                    }
                ]
            },
            {
                id: 'cat-den-led',
                title: 'Bảng hiệu đèn LED & Điện tử',
                items: [
                    {
                        id: 'p9',
                        name: 'Biển LED ma trận',
                        subType: 'Bảng hiệu LED ma trận (chạy chữ)',
                        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                        oldPrice: 6800000,
                        price: 5800000,
                        unit: 'm²',
                        discount: 15,
                        desc: 'Bảng điện tử LED ma trận P10 1 màu, 3 màu hoặc full color ngoài trời chống nước, dễ dàng thay đổi nội dung chạy chữ quảng cáo trực tiếp qua điện thoại.'
                    },
                    {
                        id: 'p10',
                        name: 'Thi công đèn Neon Sign LED',
                        subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                        oldPrice: 1450000,
                        price: 1190000,
                        unit: 'bộ',
                        discount: 18,
                        desc: 'Đèn LED Neon Sign dây Silicon 12V uốn chữ nghệ thuật trên nền Mica trong, ánh sáng mịn đẹp không tỏa nhiệt, lý tưởng trang trí quán cafe, studio, shop.'
                    },
                    {
                        id: 'p11',
                        name: 'Màn hình LED quảng cáo',
                        subType: 'Màn hình LED quảng cáo',
                        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                        oldPrice: 15500000,
                        price: 13500000,
                        unit: 'm²',
                        discount: 13,
                        desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời độ sáng cao, trình chiếu video sắc nét phục vụ hội trường, showroom và biển quảng cáo lớn.'
                    }
                ]
            },
            {
                id: 'cat-mat-dung',
                title: 'Mặt dựng & Trang trí nội ngoại thất',
                items: [
                    {
                        id: 'p12',
                        name: 'Thi công tấm Alu',
                        subType: 'Ốp mặt dựng Alu (Aluminium)',
                        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                        oldPrice: 780000,
                        price: 650000,
                        unit: 'm²',
                        discount: 17,
                        desc: 'Thi công ốp mặt dựng tấm Alu ngoài trời phẳng đẹp, hệ khung sắt chịu lực chắc chắn, đa dạng màu sắc và chống thấm hiệu quả cho mặt tiền cửa hàng.'
                    },
                    {
                        id: 'p13',
                        name: 'Vách ngăn CNC',
                        subType: 'Vách ngăn CNC / Cắt khắc Laser',
                        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                        oldPrice: 1200000,
                        price: 980000,
                        unit: 'm²',
                        discount: 18,
                        desc: 'Cắt khắc CNC – Laser hoa văn tinh xảo trên gỗ MDF, nhựa Pima, Formex, Alu tạo vách ngăn trang trí không gian spa, văn phòng và nhà ở.'
                    },
                    {
                        id: 'p14',
                        name: 'Tranh Dán Tường 3D',
                        subType: 'Tranh dán tường, decal kính văn phòng',
                        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                        oldPrice: 320000,
                        price: 250000,
                        unit: 'm²',
                        discount: 22,
                        desc: 'In UV tranh dán tường 3D sắc nét, decal mờ cắt chữ dán kính văn phòng chuyên nghiệp, thi công sạch đẹp trong ngày.'
                    }
                ]
            },
            {
                id: 'cat-nganh-nghe',
                title: 'Dịch vụ theo ngành nghề',
                items: [
                    {
                        id: 'p15',
                        name: 'Bảng Quảng Cáo Spa',
                        subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
                        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                        oldPrice: 4800000,
                        price: 3950000,
                        unit: 'trọn gói',
                        discount: 18,
                        desc: 'Thiết kế & thi công bảng hiệu Spa, Thẩm mỹ viện phong cách sang trọng, tinh tế với nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương hắt sáng.'
                    },
                    {
                        id: 'p16',
                        name: 'Bảng hiệu Quán Cafe',
                        subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                        oldPrice: 4200000,
                        price: 3490000,
                        unit: 'trọn gói',
                        discount: 17,
                        desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng ấn tượng kết hợp chữ nổi đèn LED, hộp đèn hút nổi và menu tranh điện thu hút khách hàng.'
                    },
                    {
                        id: 'p17',
                        name: 'Bảng hiệu Shop thời trang',
                        subType: 'Bảng hiệu Shop thời trang / Showroom',
                        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                        oldPrice: 4500000,
                        price: 3750000,
                        unit: 'trọn gói',
                        discount: 17,
                        desc: 'Giải pháp bảng hiệu mặt tiền Shop thời trang, Showroom hiện đại, làm nổi bật phong cách thương hiệu cả ban ngày lẫn ban đêm.'
                    },
                    {
                        id: 'p18',
                        name: 'Bảng hiệu Công ty',
                        subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                        oldPrice: 3200000,
                        price: 2650000,
                        unit: 'trọn gói',
                        discount: 17,
                        desc: 'Làm bảng tên công ty Mica/Inox ăn mòn, bảng hiệu mặt tiền văn phòng và nhà xưởng chuẩn quy định pháp lý, bền đẹp theo thời gian.'
                    }
                ]
            }
        ];

        /**
         * Dữ liệu Dự án đã làm
         */
        const PROJECTS_DATA = [
            {
                id: 'pr1',
                name: 'Quán sữa chua cô Tây',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                oldPrice: 5200000,
                price: 4400000,
                discount: 15,
                desc: 'Thi công trọn gói mặt dựng Alu kết hợp bộ chữ nổi Mica phát sáng nổi bật cho Quán sữa chua cô Tây tại Đà Nẵng.'
            },
            {
                id: 'pr2',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                category: 'Hộp đèn / LED vẫy',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                oldPrice: 3800000,
                price: 3200000,
                discount: 16,
                desc: 'Lắp đặt hệ thống hộp đèn quảng cáo và biển LED vẫy chuẩn nhận diện thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'pr3',
                name: 'Backdrop Quầy Lễ Tân',
                category: 'Backdrop lễ tân / Văn phòng',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                oldPrice: 4600000,
                price: 3900000,
                discount: 15,
                desc: 'Thiết kế và thi công vách Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi Mica/Inox hắt đèn sang trọng.'
            },
            {
                id: 'pr4',
                name: 'Chữ nổi nghệ thuật',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                oldPrice: 2900000,
                price: 2450000,
                discount: 16,
                desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp ánh sáng LED Neon tinh tế tạo điểm nhấn check-in cho không gian kinh doanh.'
            }
        ];

        /**
         * Dữ liệu Bài viết / Tin tức trang chủ
         */
        const ARTICLES_DATA = [
            {
                id: 'art1',
                title: 'Kinh nghiệm chọn chất liệu làm bảng hiệu bền đẹp trước thời tiết Đà Nẵng',
                date: '20/12/2026',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'Nên chọn chữ nổi Mica, Inox 304 hay mặt dựng Alu để bảng hiệu luôn giữ màu sắc nổi bật suốt nhiều năm?',
                content: 'Khí hậu ven biển miền Trung có nắng gắt và độ ẩm cao, do đó việc lựa chọn vật tư chuẩn ngay từ đầu giúp tiết kiệm đáng kể chi phí bảo trì. Với mặt tiền ngoài trời, tấm Alu dày từ 3mm độ phủ nhôm 0.10mm trở lên kết hợp chữ nổi Inox 304 hoặc Mica Đài Loan và nguồn LED chống nước IP67 là lựa chọn bền bỉ nhất.'
            },
            {
                id: 'art2',
                title: 'So sánh hộp đèn bạt Hiflex, bạt 3M và hộp đèn Mica hút nổi',
                date: '15/12/2026',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Phân tích ưu nhược điểm và chi phí của 3 dòng hộp đèn quảng cáo phổ biến nhất hiện nay cho cửa hàng.',
                content: 'Hộp đèn bạt Hiflex có giá thành kinh tế, phù hợp biển lớn cần thi công nhanh. Hộp đèn bạt 3M in UV cho độ xuyên sáng mịn, sắc nét như thương hiệu ngân hàng. Trong khi đó, hộp đèn Mica hút nổi 40cmx60cm có kiểu dáng hiện đại, nhỏ gọn, cực kỳ thu hút khách đi từ hai hướng đường.'
            },
            {
                id: 'art3',
                title: 'Xu hướng thiết kế bảng hiệu Spa & Quán Cafe thu hút khách năm nay',
                date: '10/12/2026',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                excerpt: 'Gợi ý phối màu, ánh sáng đèn LED Neon Sign và chữ nổi hắt chân giúp mặt tiền cửa hàng trở nên sang trọng.',
                content: 'Các cửa hàng Spa và quán Cafe hiện nay ưu tiên thiết kế tối giản, sử dụng nền lam sóng hoặc Alu màu trung tính (kem, trắng, đen nhám) làm nổi bật chữ nổi Inox vàng gương hoặc đèn LED Neon Sign tạo chiều sâu vào buổi tối.'
            },
            {
                id: 'art4',
                title: 'Quy trình khảo sát, thiết kế 3D và thi công bảng hiệu tại Quảng Cáo Hòa Xuân',
                date: '05/12/2026',
                driveId: '1Y64gXO-COSRhb0EyJ52wkMuLcbCJNbOV',
                excerpt: 'Tìm hiểu 5 bước làm việc minh bạch từ khâu đo đạc miễn phí, duyệt bản vẽ đến bàn giao và bảo hành.',
                content: 'Bước 1: Tiếp nhận yêu cầu & khảo sát đo đạc tận nơi miễn phí tại Đà Nẵng. Bước 2: Tư vấn chất liệu tối ưu ngân sách & lên phối cảnh thiết kế. Bước 3: Báo giá chi tiết minh bạch. Bước 4: Gia công CNC – Laser tại xưởng 149 Đô Đốc Lân. Bước 5: Lắp đặt an toàn, nghiệm thu và kích hoạt chế độ bảo hành.'
            }
        ];

        // Gom tất cả sản phẩm để tìm kiếm & xem chi tiết nhanh
        const ALL_ITEMS = [
            ...SERVICE_CATEGORIES.flatMap(cat => cat.items.map(item => ({ ...item, categoryName: cat.title }))),
            ...PROJECTS_DATA.map(pr => ({ ...pr, subType: pr.category, unit: 'dự án', categoryName: 'Dự án đã làm' }))
        ];

        // Trạng thái giỏ hàng
        let cart = [];

        /**
         * Render toàn bộ các nhóm Dịch vụ / Loại bảng hiệu chuẩn thẻ Flatsome
         */
        function renderServiceCategories() {
            const container = document.getElementById('serviceCategoriesContainer');
            container.innerHTML = SERVICE_CATEGORIES.map(cat => `
                <div id="${cat.id}" class="scroll-mt-28">
                    <div class="flatsome-section-title">
                        <h2 class="text-[13.5px] sm:text-[16px]">${cat.title}</h2>
                        <span class="text-[11.5px] text-gray-500 whitespace-nowrap">${cat.items.length} mẫu tiêu biểu</span>
                    </div>
                    <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                        ${cat.items.map(item => createFlatsomeProductCard(item)).join('')}
                    </div>
                </div>
            `).join('');
        }

        /**
         * Render khu vực Dự án đã làm
         */
        function renderProjects() {
            const grid = document.getElementById('projectsGrid');
            grid.innerHTML = PROJECTS_DATA.map(pr => createFlatsomeProductCard({
                ...pr,
                subType: pr.category,
                unit: 'công trình'
            })).join('');
        }

        /**
         * Tạo HTML cho 1 Product Card chuẩn Flatsome:
         * - % giảm giá góc trái bên trên
         * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không cắt chữ
         * - Giá gốc gạch ngang + giá khuyến mãi nổi bật
         */
        function createFlatsomeProductCard(item) {
            return `
                <article class="flatsome-product-card">
                    <div class="flatsome-product-img-wrap cursor-pointer" onclick="openProductModal('${item.id}')">
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img
                            src="${getDriveImgUrl(item.driveId, 700)}"
                            alt="${item.name}"
                            loading="lazy"
                            onerror="handleDriveFallback(this, '${item.driveId}', '${item.name}', 600, 450)"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
                        <div class="space-y-1">
                            <p class="text-[10.5px] sm:text-[11px] text-gray-400 uppercase tracking-wide leading-tight">${item.subType}</p>
                            <h3 class="flatsome-product-title cursor-pointer hover:text-[#C61F26] transition" onclick="openProductModal('${item.id}')">
                                ${item.name}
                            </h3>
                        </div>
                        <div class="pt-1 border-t border-gray-100 space-y-2">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] sm:text-[12px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                                <span class="text-[13px] sm:text-[14px] font-bold text-[#C61F26]">${formatVND(item.price)}</span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${item.id}')" class="flex-1 py-1.5 px-2 rounded bg-[#15325B] hover:bg-[#C61F26] text-white text-[11px] sm:text-[12px] font-semibold transition text-center">
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${item.id}')" aria-label="Xem nhanh" class="py-1.5 px-2.5 rounded border border-gray-200 hover:border-[#15325B] text-gray-600 hover:text-[#15325B] text-[11px] sm:text-[12px] transition">
                                    <i class="fa-regular fa-eye"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        /**
         * Render danh mục bài viết trang chủ
         */
        function renderArticles() {
            const grid = document.getElementById('articlesGrid');
            grid.innerHTML = ARTICLES_DATA.map(art => `
                <article class="bg-white rounded-lg border border-gray-200 overflow-hidden hover:shadow-md transition flex flex-col cursor-pointer" onclick="openArticleModal('${art.id}')">
                    <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img
                            src="${getDriveImgUrl(art.driveId, 600)}"
                            alt="${art.title}"
                            loading="lazy"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            onerror="handleDriveFallback(this, '${art.driveId}', 'TIN TUC', 600, 380)"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between gap-2">
                        <div class="space-y-1.5">
                            <span class="text-[11px] text-gray-400"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</span>
                            <h3 class="text-[13.5px] font-bold text-[#15325B] leading-snug hover:text-[#C61F26] transition">${art.title}</h3>
                            <p class="text-[12.5px] text-gray-600 leading-relaxed">${art.excerpt}</p>
                        </div>
                        <span class="text-[12px] font-semibold text-[#C61F26] inline-flex items-center gap-1 pt-1">
                            Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Logic 2 Banner tự trượt mỗi 3 giây (3000ms)
         */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function updateSliderUI() {
            const track = document.getElementById('heroSlidesTrack');
            track.style.transform = `translateX(-${currentSlide * 50}%)`;
            for (let i = 0; i < totalSlides; i++) {
                const dot = document.getElementById(`dot-${i}`);
                if (i === currentSlide) {
                    dot.classList.remove('w-2', 'bg-white/50');
                    dot.classList.add('w-6', 'bg-white');
                } else {
                    dot.classList.remove('w-6', 'bg-white');
                    dot.classList.add('w-2', 'bg-white/50');
                }
            }
        }

        function moveSlide(step) {
            currentSlide = (currentSlide + step + totalSlides) % totalSlides;
            updateSliderUI();
            resetSliderAutoplay();
        }

        function goToSlide(index) {
            currentSlide = index;
            updateSliderUI();
            resetSliderAutoplay();
        }

        function resetSliderAutoplay() {
            if (sliderTimer) clearInterval(sliderTimer);
            sliderTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSliderUI();
            }, 3000); // Tự trượt đúng 3 giây
        }

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho banner
        function initBannerTouchSwipe() {
            const sliderEl = document.getElementById('heroSlider');
            let startX = 0;
            sliderEl.addEventListener('touchstart', (e) => {
                startX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', (e) => {
                const endX = e.changedTouches[0].screenX;
                if (startX - endX > 40) moveSlide(1);
                else if (endX - startX > 40) moveSlide(-1);
            }, { passive: true });
        }

        /**
         * Logic tìm kiếm trực tiếp trên thanh Header
         */
        function initSearch() {
            const input = document.getElementById('headerSearchInput');
            const dropdown = document.getElementById('searchDropdown');

            input.addEventListener('input', () => {
                const q = input.value.trim().toLowerCase();
                if (!q) {
                    dropdown.classList.add('hidden');
                    return;
                }
                const matches = ALL_ITEMS.filter(item =>
                    item.name.toLowerCase().includes(q) ||
                    (item.subType && item.subType.toLowerCase().includes(q)) ||
                    (item.categoryName && item.categoryName.toLowerCase().includes(q))
                );

                if (matches.length === 0) {
                    dropdown.innerHTML = `<div class="p-3 text-[13px] text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${input.value}"</div>`;
                } else {
                    dropdown.innerHTML = matches.slice(0, 8).map(item => `
                        <div onclick="openProductModal('${item.id}'); document.getElementById('searchDropdown').classList.add('hidden');" class="flex items-center gap-3 p-2.5 hover:bg-gray-50 cursor-pointer border-b border-gray-100 last:border-0">
                            <img src="${getDriveImgUrl(item.driveId, 160)}" alt="${item.name}" class="w-12 h-10 object-cover rounded flex-shrink-0 bg-gray-100" onerror="handleDriveFallback(this, '${item.driveId}', 'SP', 120, 90)">
                            <div class="min-w-0 flex-1">
                                <p class="text-[12.5px] font-semibold text-gray-800 leading-snug">${item.name}</p>
                                <p class="text-[11.5px] font-bold text-[#C61F26]">${formatVND(item.price)}</p>
                            </div>
                        </div>
                    `).join('');
                }
                dropdown.classList.remove('hidden');
            });

            document.addEventListener('click', (e) => {
                if (!document.getElementById('headerSearchForm').contains(e.target) && !dropdown.contains(e.target)) {
                    dropdown.classList.add('hidden');
                }
            });
        }

        function handleSearchSubmit(e) {
            e.preventDefault();
            const q = document.getElementById('headerSearchInput').value.trim().toLowerCase();
            if (!q) return;
            const found = ALL_ITEMS.find(i => i.name.toLowerCase().includes(q) || (i.subType && i.subType.toLowerCase().includes(q)));
            if (found) {
                document.getElementById('searchDropdown').classList.add('hidden');
                openProductModal(found.id);
            } else {
                showToast('Không tìm thấy sản phẩm phù hợp. Bạn có thể gửi yêu cầu báo giá trực tiếp.');
            }
        }

        /**
         * Modal chi tiết sản phẩm
         */
        function openProductModal(id) {
            const item = ALL_ITEMS.find(i => i.id === id);
            if (!item) return;

            const content = document.getElementById('productModalContent');
            content.innerHTML = `
                <div class="relative rounded-lg overflow-hidden bg-gray-100 aspect-[4/3]">
                    <span class="flatsome-sale-badge">-${item.discount}%</span>
                    <img src="${getDriveImgUrl(item.driveId, 900)}" alt="${item.name}" class="w-full h-full object-cover" onerror="handleDriveFallback(this, '${item.driveId}', '${item.name}', 600, 450)">
                </div>
                <div class="flex flex-col justify-between space-y-3">
                    <div class="space-y-2">
                        <span class="text-[11px] font-semibold uppercase text-gray-500">${item.subType}</span>
                        <h3 class="text-base sm:text-lg font-bold text-[#15325B] leading-snug">${item.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-sm text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-[#C61F26]">${formatVND(item.price)}</span>
                            <span class="text-xs text-gray-500">/ ${item.unit || 'm²'}</span>
                        </div>
                        <p class="text-[13px] text-gray-600 leading-relaxed">${item.desc}</p>
                        <div class="text-[12px] text-gray-600 bg-gray-50 p-2.5 rounded border border-gray-200 space-y-1">
                            <p><i class="fa-solid fa-check text-green-600 mr-1"></i> Khảo sát &amp; tư vấn thiết kế miễn phí tại Đà Nẵng</p>
                            <p><i class="fa-solid fa-check text-green-600 mr-1"></i> Sản xuất trực tiếp tại 149 Đô Đốc Lân, Hòa Xuân</p>
                        </div>
                    </div>
                    <div class="flex flex-col sm:flex-row gap-2 pt-2">
                        <button type="button" onclick="addToCart('${item.id}'); closeProductModal();" class="flex-1 py-2.5 px-4 rounded-md bg-[#C61F26] hover:bg-[#9E161C] text-white font-bold text-[13px] transition">
                            <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
                        </button>
                        <a href="https://zalo.me/0905184343" target="_blank" rel="noopener" class="flex-1 py-2.5 px-4 rounded-md bg-[#0068FF] hover:bg-blue-700 text-white font-bold text-[13px] text-center transition">
                            Tư vấn Zalo
                        </a>
                    </div>
                </div>
            `;
            const modal = document.getElementById('productModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('productModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Modal đọc bài viết
         */
        function openArticleModal(id) {
            const art = ARTICLES_DATA.find(a => a.id === id);
            if (!art) return;
            document.getElementById('articleModalBody').innerHTML = `
                <span class="text-xs text-gray-500"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</span>
                <h3 class="text-lg sm:text-xl font-bold text-[#15325B] leading-snug">${art.title}</h3>
                <img src="${getDriveImgUrl(art.driveId, 900)}" alt="${art.title}" class="w-full max-h-72 object-cover rounded-lg" onerror="handleDriveFallback(this, '${art.driveId}', 'BAI VIET', 700, 400)">
                <p class="text-[13.5px] sm:text-sm text-gray-700 leading-relaxed">${art.content}</p>
                <div class="pt-3 border-t border-gray-100 flex items-center justify-between flex-wrap gap-2">
                    <span class="text-xs font-semibold text-[#15325B]">Cần tư vấn làm bảng hiệu? Gọi ngay 0905.184.343</span>
                    <a href="#bao-gia-form" onclick="closeArticleModal()" class="bg-[#C61F26] text-white text-xs font-bold px-4 py-2 rounded-md">Nhận báo giá</a>
                </div>
            `;
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * Quản lý Giỏ hàng (Cart Drawer)
         */
        function addToCart(id) {
            const item = ALL_ITEMS.find(i => i.id === id);
            if (!item) return;
            const existing = cart.find(c => c.id === id);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...item, qty: 1 });
            }
            renderCart();
            showToast(`Đã thêm "${item.name}" vào giỏ hàng`);
        }

        function updateCartQty(id, delta) {
            const entry = cart.find(c => c.id === id);
            if (!entry) return;
            entry.qty += delta;
            if (entry.qty <= 0) {
                cart = cart.filter(c => c.id !== id);
            }
            renderCart();
        }

        function renderCart() {
            const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
            document.getElementById('cartCountBadge').textContent = totalCount;
            document.getElementById('cartTotalPrice').textContent = formatVND(totalPrice);

            const listEl = document.getElementById('cartItemsList');
            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-10 text-gray-400 space-y-2">
                        <i class="fa-solid fa-bag-shopping text-3xl"></i>
                        <p class="text-[13px]">Chưa có sản phẩm nào trong giỏ hàng.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex items-center gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img src="${getDriveImgUrl(item.driveId, 160)}" alt="${item.name}" class="w-14 h-12 object-cover rounded flex-shrink-0" onerror="handleDriveFallback(this, '${item.driveId}', 'SP', 120, 90)">
                    <div class="flex-1 min-w-0">
                        <p class="text-[12.5px] font-semibold text-gray-800 leading-snug">${item.name}</p>
                        <p class="text-[12px] font-bold text-[#C61F26] mt-0.5">${formatVND(item.price)}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function toggleCartDrawer(open) {
            const drawer = document.getElementById('cartDrawer');
            const backdrop = document.getElementById('cartBackdrop');
            if (open) {
                backdrop.classList.remove('hidden');
                drawer.classList.remove('translate-x-full');
            } else {
                backdrop.classList.add('hidden');
                drawer.classList.add('translate-x-full');
            }
        }

        function checkoutCartToQuote() {
            if (cart.length === 0) {
                showToast('Giỏ hàng đang trống. Vui lòng chọn mẫu bảng hiệu trước.');
                return;
            }
            const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
            document.getElementById('qNote').value = `Yêu cầu báo giá các sản phẩm đã chọn: ${summary}`;
            toggleCartDrawer(false);
            document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách sản phẩm vào Form báo giá bên dưới!');
        }

        /**
         * Điều khiển Menu Mobile Drawer
         */
        function toggleMobileMenu(open) {
            const drawer = document.getElementById('mobileDrawer');
            const backdrop = document.getElementById('mobileDrawerBackdrop');
            if (open) {
                backdrop.classList.remove('hidden');
                drawer.classList.remove('-translate-x-full');
            } else {
                backdrop.classList.add('hidden');
                drawer.classList.add('-translate-x-full');
            }
        }

        /**
         * Xử lý gửi Form báo giá
         */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
                return;
            }
            document.getElementById('quoteRequestForm').reset();
            showToast(`Cảm ơn ${name}! Quảng Cáo Hòa Xuân đã nhận yêu cầu và sẽ liên hệ qua số ${phone}.`);
        }

        /**
         * Hiển thị thông báo Toast gọn đẹp
         */
        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
            }, 3500);
        }

        /**
         * Khởi tạo toàn bộ trang sau khi tải xong
         */
        window.addEventListener('DOMContentLoaded', () => {
            renderServiceCategories();
            renderProjects();
            renderArticles();
            renderCart();
            initSearch();
            initBannerTouchSwipe();
            resetSliderAutoplay();

            document.getElementById('mobileMenuBtn').addEventListener('click', () => toggleMobileMenu(true));
        });
    </script>
</body>
</html>
