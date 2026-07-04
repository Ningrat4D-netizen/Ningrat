
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NINGRAT4D | Portal Eksklusif</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha3/dist/css/bootstrap.min.css" rel="stylesheet" crossorigin="anonymous">
    <style>
        :root {
            --neon: #00d9ff;
            --dark: #050816;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: var(--dark);
            color: #fff;
            font-family: 'Poppins', sans-serif;
            overflow-x: hidden;
        }

        /* ========== HERO SECTION ========== */
        .hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 50px 20px;
            text-align: center;
            background: linear-gradient(rgba(5, 8, 22, 0.3), rgba(5, 8, 22, 0.3)),
                        url('https://fluffy-copper-lflk8mfx.edgeone.dev/Fire%20(1).jpg');
            background-size: cover;
            background-position: center 60%;
            background-attachment: fixed;
        }

        .site-logo {
            width: 300px;
            margin-bottom: 20px;
            filter: drop-shadow(0 0 10px var(--neon));
            animation: lightning 2s ease-in-out infinite;
        }

        .main-feature-card {
            background: rgba(0, 0, 0, 0.5);
            padding: 12px;
            border-radius: 20px;
            border: 2px solid var(--neon);
            box-shadow: 0 0 50px var(--neon);
            max-width: 500px;
            margin-bottom: 30px;
            animation: float 4s ease-in-out infinite;
        }

        .main-feature-card img {
            width: 100%;
            border-radius: 12px;
            display: block;
        }

        h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: 3.5rem;
            text-transform: uppercase;
            text-shadow: 0 0 20px #ffffff, 0 0 10px var(--neon);
        }

        .hero p {
            font-size: 1.2rem;
            margin-top: 10px;
            text-shadow: 0 0 10px #ffffff;
        }

        .btn-hero {
            display: inline-block;
            padding: 15px 40px;
            background: var(--neon);
            color: #000;
            font-weight: bold;
            text-decoration: none;
            border-radius: 5px;
            margin-top: 30px;
            transition: 0.3s;
            box-shadow: 0 0 20px var(--neon);
            border: none;
            cursor: pointer;
        }

        .btn-hero:hover {
            box-shadow: 0 0 40px var(--neon);
            transform: scale(1.05);
        }

        /* ========== PROMO SECTION ========== */
        .contentdata {
            padding: 40px 15px;
        }

        .panelbg {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            overflow: hidden;
        }

        .panel-heading h3 {
            font-family: 'Orbitron', sans-serif;
            padding: 20px;
            margin: 0;
            font-size: 1.5rem;
            color: var(--neon);
            text-transform: uppercase;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .panel-body {
            font-size: 1rem;
            padding: 20px;
        }

        .promo-banner img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 10px 10px 0 0;
        }

        .promo-wrapper {
            width: 100%;
            background-color: #fff;
            border-radius: 0 0 10px 10px;
            margin-top: 0;
            padding: 15px;
        }

        /* Collapsible */
        .collapsible {
            color: white;
            cursor: pointer;
            padding: 0;
            width: 100%;
            border: none;
            text-align: left;
            outline: none;
            font-size: 15px;
            margin-bottom: 0;
            background: transparent;
        }

        .collapsible img {
            width: 100%;
            display: block;
            border-radius: 10px;
        }

        .content {
            padding: 0 0;
            max-height: 0;
            overflow: hidden;
            background-color: #ffffff;
            margin: -2px 0 2px 0;
            transition: max-height 0.2s ease-out;
        }

        .content h2 {
            color: #000;
            font-size: 1.3rem;
            margin: 15px 0 10px;
            font-weight: bold;
        }

        .content p,
        .content div,
        .content span {
            color: #000;
            font-size: 0.95rem;
            line-height: 1.6;
            margin-bottom: 8px;
        }

        .content table {
            width: 100%;
            max-width: 800px;
            margin: 20px auto;
            border: 4px solid #ddd;
            background-color: #fff;
        }

        .content table td {
            padding: 10px;
            text-align: center;
            background-color: #f09943;
            color: #000;
            font-weight: bold;
        }

        /* Blinking Button */
        .image-container {
            position: relative;
            display: inline-block;
            width: 100%;
            margin-bottom: 0;
        }

        .blinking-button {
            position: absolute;
            background-color: transparent;
            color: white;
            border: 2px solid #fff;
            padding: 8px 16px;
            font-size: 14px;
            font-weight: bold;
            cursor: pointer;
            border-radius: 5px;
            animation: blink 1s infinite;
            text-transform: uppercase;
            z-index: 10;
            left: 50%;
            top: 50%;
            transform: translate(-50%, -50%);
        }

        .blinking-button:hover {
            background-color: rgba(255, 255, 255, 0.1);
        }

        /* Promo Buttons */
        #button-promo {
            margin-top: 15px;
            text-align: center;
        }

        .button1,
        .button2 {
            border: none;
            border-radius: 8px;
            color: white;
            padding: 8px 20px;
            text-decoration: none;
            text-shadow: 1px 1px 1px #ffffff;
            margin: 4px 5px;
            cursor: pointer;
            display: inline-block;
            font-weight: bold;
            text-transform: uppercase;
            transition: 0.3s;
        }

        .button1 {
            background: linear-gradient(0deg, #74cae3 0%, #5bc0de 60%, #4ab9db 100%);
            border: 1px solid #4ab9db;
        }

        .button1:hover {
            background: linear-gradient(0deg, #64bdd8 0%, #3db1cf 60%, #2ea8cb 100%);
        }

        .button2 {
            background: linear-gradient(0deg, rgba(198, 145, 0, 1) 0%, rgba(255, 201, 53, 1) 100%);
            border: 1px solid rgba(198, 145, 0, 1);
        }

        .button2:hover {
            background: linear-gradient(0deg, rgb(133, 97, 0) 0%, rgb(179, 134, 13) 100%);
        }

        /* ========== POPUP OVERLAY ========== */
        .popup-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 9999;
            justify-content: center;
            align-items: center;
            animation: fadeIn 0.3s ease-in-out;
        }

        .popup-overlay.active {
            display: flex;
        }

        .popup-container {
            background: linear-gradient(135deg, #0A1929 0%, #1A237E 50%, #283593 100%);
            border-radius: 20px;
            max-width: 500px;
            width: 90%;
            position: relative;
            padding: 30px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
            animation: slideUp 0.4s ease-out;
        }

        .close-btn {
            position: absolute;
            top: 15px;
            right: 15px;
            background: rgba(255, 255, 255, 0.2);
            border: none;
            color: white;
            font-size: 24px;
            width: 35px;
            height: 35px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
            line-height: 1;
        }

        .close-btn:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: rotate(90deg);
        }

        .banner-image {
            width: 100%;
            border-radius: 15px;
            margin-bottom: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        .popup-content {
            text-align: center;
            color: white;
        }

        .popup-title {
            font-size: 24px;
            font-weight: bold;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            line-height: 1.3;
        }

        .popup-description {
            font-size: 16px;
            line-height: 1.6;
            margin-bottom: 20px;
            opacity: 0.95;
        }

        .cta-button {
            background: linear-gradient(135deg, #FFD700 0%, #FFC107 50%, #FFB300 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(255, 215, 0, 0.5);
            text-transform: uppercase;
            letter-spacing: 1px;
            width: 100%;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(255, 215, 0, 0.7);
        }

        .cta-button:active {
            transform: translateY(-1px);
        }

        /* ========== LIVE CHAT EYE CATCHER ========== */
        #livechat-eye-catcher {
            position: fixed;
            z-index: 999998;
            bottom: 0;
            right: 0;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        #livechat-eye-catcher.hidden {
            display: none !important;
        }

        #livechat-eye-catcher:hover {
            transform: translateY(-5px);
        }

        .eye-catcher-close {
            position: absolute;
            top: 0;
            right: 15px;
            width: 20px;
            height: 20px;
            line-height: 20px;
            text-align: center;
            color: #000;
            font-size: 16px;
            font-family: Arial, sans-serif;
            border-radius: 50%;
            background-color: rgba(255, 255, 255, 0.8);
            font-weight: bold;
            display: none;
        }

        #livechat-eye-catcher:hover .eye-catcher-close {
            display: block;
        }

        #livechat-eye-catcher-img img {
            display: block;
            border: 0;
            float: right;
            width: 300px;
            height: auto;
        }

        /* ========== ANIMATIONS ========== */
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        @keyframes lightning {
            0%, 10%, 20%, 30%, 100% {
                filter: drop-shadow(0 0 10px var(--neon)) brightness(1);
            }
            5%, 15%, 25% {
                filter: drop-shadow(0 0 30px var(--neon)) brightness(3);
            }
        }

        @keyframes blink {
            0%, 50% {
                opacity: 1;
                border-color: #fff;
                color: white;
            }
            51%, 100% {
                opacity: 0.3;
                border-color: #ccc;
                color: #ddd;
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes slideUp {
            from {
                transform: translateY(50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        /* ========== RESPONSIVE ========== */
        @media (max-width: 768px) {
            h1 {
                font-size: 2.2rem;
            }

            .site-logo {
                width: 200px;
            }

            .hero p {
                font-size: 1rem;
            }

            .blinking-button {
                padding: 4px 8px;
                font-size: 10px;
                border-radius: 3px;
            }

            .panel-heading h3 {
                font-size: 1.2rem;
            }

            #livechat-eye-catcher-img img {
                width: 200px;
            }
        }

        @media (max-width: 600px) {
            .popup-container {
                padding: 20px;
            }

            .popup-title {
                font-size: 20px;
            }

            .popup-description {
                font-size: 14px;
            }

            .cta-button {
                padding: 12px 30px;
                font-size: 16px;
            }
        }

        @media (max-width: 480px) {
            .blinking-button {
                padding: 3px 6px;
                font-size: 9px;
                border-width: 1px;
            }

            .button1,
            .button2 {
                padding: 6px 14px;
                font-size: 0.85rem;
            }
        }

        /* Utility */
        .desktop-only {
            display: block;
        }

        .mobile-only {
            display: none;
        }

        @media (max-width: 1000px) {
            .desktop-only {
                display: none !important;
            }

            .mobile-only {
                display: block !important;
            }
        }
    </style>
</head>
<body>

    <!-- ==================== HERO SECTION ==================== -->
    <header class="hero">
        <img src="https://ningrat4d88c.info/images/logoweb.png" alt="Logo NINGRAT4D" class="site-logo">

        <div class="main-feature-card">
            <img src="https://ningrat4dasli.info/images/transaksi.png" alt="Sistem Transaksi">
        </div>

        <h1>NINGRAT4D</h1>
        <p>Rasakan intensitas bermain dengan sistem transaksi terbaik.</p>
        <a href="https://ningrat4dasli.info/" class="btn-hero">Mulai Sekarang</a>
    </header>

    <!-- ==================== PROMO SECTION ==================== -->
    <section class="contentdata">
        <div class="container-fluid p-0">
            <div class="content-body">
                <div class="content-area">
                    <div id="content" class="content-box">
                        <div class="panel panelbg">
                            <div class="panel-heading">
                                <h3><span class="glyphicon glyphicon-tags"></span> Promosi</h3>
                            </div>
                            <div class="panel-body">

                                <!-- Banner Promo -->
                                <div class="promo-banner">
                                    <img src="https://ningrat4dasli.info/images/upload-Promo-20260104124612.jpg" alt="Promo Banner">
                                </div>

                                <div class="promo-wrapper">
                                    <!-- Promo 1: Bonus New Member -->
                                    <div class="image-container">
                                        <button type="button" class="collapsible">
                                            <img src="https://srclink.xyz/promo/ningrat4d/1.webp" alt="BONUS NEW MEMBER 15%">
                                        </button>
                                        <button class="blinking-button" onclick="toggleContent(this)">Klik disini</button>
                                    </div>
                                    <div class="content">
                                        <h2>1. BONUS NEW MEMBER 15%</h2>
                                        <p>- Bonus New Member 15% hanya berlaku untuk setiap MEMBER BARU</p>
                                        <p>- Bonus New Member hanya dapat di klaim oleh 1 individu dengan Alamat email, Nomor Telepon, Rekening Bank, dan Perangkat.</p>
                                        <p>- Bonus New Member hanya untuk member yang mendaftar dengan informasi yang Valid <strong>(Nomor Kontak, Nama dan Nomor rekening yang VALID)</strong></p>
                                        <p>- Bonus New Member 15% akan diberikan apabila sudah melakukan deposit pertama minimal Rp.100.000,- (Wajib Menggunakan Rekening Bank/E-wallet/QRIS)</p>
                                        <p>- Maksimal Bonus Rp.100.000 <strong>(Bonus tidak Bisa di gunakan Di Permainan TOGEL & DEPOSIT PULSA TIDAK BISA CLAIM BONUS)</strong></p>
                                        <p>- Jika Menggunakan Bonus untuk Bermain game Togel, Maka kemenangan dianggap TIDAK SAH & NINGRAT4D berhak menarik seluruh saldo</p>
                                        <p>- Bonus akan diberikan hanya kepada Member yang telah melakukan klaim ke CS kami melalui Livechat atau whatsapp dan tidak lebih dari 1x24 Jam</p>
                                        <p>- Syarat Untuk Withdraw adalah 6x Turn Over. Contoh:</p>
                                        <p>Deposit 100.000 + 15% = 115.000, maka 115.000 x 6 = 690.000 Turn Over yang harus di capai untuk melakukan withdraw.</p>
                                        <p>- Pihak NINGRAT4D berhak untuk membatalkan bonus & menarik semua kemenangan apabila terdeteksi melakukan kecurangan dalam permainan.</p>
                                        <p>- Semua keputusan dari NINGRAT4D sudah tidak dapat di ganggu gugat lagi</p>
                                        <p>- NINGRAT4D juga Berhak untuk membatalkan Promo bonus tanpa pemberitahuan terlebih dahulu.</p>
                                        <div id="button-promo">
                                            <a href="https://shortq.my/ningrat4d" class="button1">Daftar</a>
                                            <a href="https://ningrat.link/wa" class="button2">Claim Bonus</a>
                                        </div>
                                    </div>

                                    <!-- Promo 2: Bonus Deposit Harian -->
                                    <div class="image-container">
                                        <button type="button" class="collapsible">
                                            <img src="https://srclink.xyz/promo/ningrat4d/2.webp" alt="BONUS DEPOSIT HARIAN 10% SETIAP HARI">
                                        </button>
                                        <button class="blinking-button" onclick="toggleContent(this)">Klik disini</button>
                                    </div>
                                    <div class="content">
                                        <h2>2. BONUS DEPOSIT HARIAN 10%</h2>
                                        <p>- Bonus Deposit Harian ini diberikan kepada semua Member dengan Minimal Deposit Rp. 100.000,- (Wajib Menggunakan Rekening Bank/E-wallet/QRIS)</p>
                                        <p>- Maksimal Bonus Rp.100.000.</p>
                                        <p><strong>Bonus tidak Bisa di gunakan Di Permainan TOGEL & DEPOSIT PULSA TIDAK BISA CLAIM BONUS</strong></p>
                                        <p>- Bonus Deposit Harian Hanya Diberikan 1x Dalam Satu Hari.</p>
                                        <p>- Bonus Deposit Harian dapat di klaim oleh semua member yang terdaftar Di NINGRAT4D dengan informasi yang valid (Nomor Kontak, Nama & Nomor Rekening, Dan alamat e-mail)</p>
                                        <p>- Syarat Untuk Withdraw adalah 5x Turn Over. Contoh:</p>
                                        <p>Deposit 100.000 + 10% = 110.000, maka 110.000 x 5 = 550.000 Turn Over yang harus di capai untuk melakukan Withdraw.</p>
                                        <p>- Jika Menggunakan Bonus untuk Bermain game Togel, Maka kemenangan dianggap TIDAK SAH & NINGRAT4D berhak menarik seluruh saldo</p>
                                        <p>- Pihak NINGRAT4D berhak untuk membatalkan bonus & menarik semua kemenangan apabila terdeteksi melakukan kecurangan dalam permainan.</p>
                                        <p>- Semua keputusan dari NINGRAT4D sudah tidak dapat di ganggu gugat lagi</p>
                                        <p>- NINGRAT4D juga Berhak untuk membatalkan Promo bonus tanpa pemberitahuan terlebih dahulu.</p>
                                        <div id="button-promo">
                                            <a href="https://shortq.my/ningrat4d" class="button1">Daftar</a>
                                            <a href="https://ningrat.link/wa" class="button2">Claim Bonus</a>
                                        </div>
                                    </div>

                                    <!-- Promo 3: Bonus Rollingan Slot -->
                                    <div class="image-container">
                                        <button type="button" class="collapsible">
                                            <img src="https://srclink.xyz/promo/ningrat4d/3.webp" alt="BONUS ROLLINGAN SLOT GAME 0.5% (Tanpa Batas)">
                                        </button>
                                        <button class="blinking-button" onclick="toggleContent(this)">Klik disini</button>
                                    </div>
                                    <div class="content">
                                        <h2>3. BONUS ROLLINGAN SLOT GAME 0.5% (Tanpa Batas)</h2>
                                        <p>- Bonus dibagikan secara otomatis Setiap Hari Selasa, Dengan Minimal Turn Over 100.000.</p>
                                        <div id="button-promo">
                                            <a href="https://shortq.my/ningrat4d" class="button1">Daftar</a>
                                            <a href="https://ningrat.link/wa" class="button2">Claim Bonus</a>
                                        </div>
                                    </div>

                                    <!-- Promo 4: Bonus Cashback Tembak Ikan & Live Game -->
                                    <div class="image-container">
                                        <button type="button" class="collapsible">
                                            <img src="https://srclink.xyz/promo/ningrat4d/4.webp" alt="BONUS CASHBACK 15% (Tembak Ikan & Live Game)">
                                        </button>
                                        <button class="blinking-button" onclick="toggleContent(this)">Klik disini</button>
                                    </div>
                                    <div class="content">
                                        <h2>4. BONUS CASHBACK 15% (Tembak Ikan & Live Game)</h2>
                                        <p>- Bonus Dibagikan Secara Otomatis Setiap Hari SELASA.</p>
                                        <p>- Bonus Diberikan Dengan Nominal Kekalahan Sebesar Rp 250.000</p>
                                        <center>
                                            <table border="4">
                                                <tbody>
                                                    <tr>
                                                        <td><strong>Cashback 5%</strong></td>
                                                        <td><strong>Total Kekalahan 250.000 - 50.000.000</strong></td>
                                                    </tr>
                                                    <tr>
                                                        <td><strong>Cashback 7.5%</strong></td>
                                                        <td><strong>Total Kekalahan 50.000.000 - 100.000.000</strong></td>
                                                    </tr>
                                                    <tr>
                                                        <td><strong>Cashback 10%</strong></td>
                                                        <td><strong>Total Kekalahan di atas 100.000.000 - 250.000.000</strong></td>
                                                    </tr>
                                                    <tr>
                                                        <td><strong>Cashback 15%</strong></td>
                                                        <td><strong>Total Kekalahan di atas 250.000.000</strong></td>
                                                    </tr>
                                                </tbody>
                                            </table>
                                        </center>
                                        <div id="button-promo">
                                            <a href="https://shortq.my/ningrat4d" class="button1">Daftar</a>
                                            <a href="https://ningrat.link/wa" class="button2">Claim Bonus</a>
                                        </div>
                                    </div>

                                    <!-- Promo 5: Bonus Cashback Sportsbook -->
                                    <div class="image-container">
                                        <button type="button" class="collapsible">
                                            <img src="https://srclink.xyz/promo/ningrat4d/5.webp" alt="BONUS CASHBACK 5% (Sportsbook)">
                                        </button>
                                        <button class="blinking-button" onclick="toggleContent(this)">Klik disini</button>
                                    </div>
                                    <div class="content">
                                        <h2>5. BONUS CASHBACK 5% (Sportsbook)</h2>
                                        <p>- Bonus Dibagikan Secara Otomatis Setiap Hari SELASA.</p>
                                        <p>- Bonus Diberikan Dengan Minimal Kekalahan Sebesar Rp 250.000</p>
                                        <div id="button-promo">
                                            <a href="https://shortq.my/ningrat4d" class="button1">Daftar</a>
                                            <a href="https://ningrat.link/wa" class="button2">Claim Bonus</a>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== POPUP OVERLAY ==================== -->
    <div id="popupOverlay" class="popup-overlay">
        <div class="popup-container">
            <button id="closeBtn" class="close-btn">&times;</button>
            <img src="https://ningrat4dasli.info/images/upload-Promo-20260104124612.jpg" alt="Banner Promo" class="banner-image">
            <div class="popup-content">
                <div class="popup-title">Turnamen Slot Berhadiah!</div>
                <div class="popup-description">Daftar sekarang dan ikuti turnamen slot dengan total hadiah menarik.</div>
                <button id="ctaBtn" class="cta-button">Ikuti Turnamen</button>
            </div>
        </div>
    </div>

    <!-- ==================== LIVE CHAT EYE CATCHER ==================== -->
    <div id="livechat-eye-catcher" class="desktop-only">
        <div class="eye-catcher-close">&times;</div>
        <div id="livechat-eye-catcher-img">
            <img src="https://srclink.xyz/livechat/NINGRATCHAT.gif" alt="Chat">
        </div>
    </div>

    <!-- ==================== SCRIPTS ==================== -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha3/dist/js/bootstrap.bundle.min.js" crossorigin="anonymous"></script>
    <script src="https://static.zdasset.com/ekr/snippet.js?key=570fbfc5-b95f-4746-8871-ceb3d405bb83" id="ze-snippet"></script>

    <script>
        /* ==================== COLLAPSIBLE PROMO ==================== */
        function toggleContent(button) {
            const container = button.parentElement;
            const content = container.nextElementSibling;

            if (content.style.maxHeight && content.style.maxHeight !== "0px") {
                content.style.maxHeight = null;
            } else {
                content.style.maxHeight = content.scrollHeight + "px";
            }
        }

        const coll = document.getElementsByClassName("collapsible");
        for (let i = 0; i < coll.length; i++) {
            coll[i].addEventListener("click", function () {
                const container = this.parentElement;
                const content = container.nextElementSibling;
                if (content.style.maxHeight && content.style.maxHeight !== "0px") {
                    content.style.maxHeight = null;
                } else {
                    content.style.maxHeight = content.scrollHeight + "px";
                }
            });
        }

        /* ==================== POPUP ==================== */
        function checkURLPath() {
            const currentPath = window.location.pathname + window.location.search;
            return currentPath.includes('userarea.php');
        }

        function showPopup() {
            const overlay = document.getElementById('popupOverlay');
            if (overlay) {
                overlay.classList.add('active');
                document.body.style.overflow = 'hidden';
            }
        }

        function closePopup() {
            const overlay = document.getElementById('popupOverlay');
            if (overlay) {
                overlay.classList.remove('active');
                document.body.style.overflow = 'auto';
            }
        }

        const closeBtn = document.getElementById('closeBtn');
        if (closeBtn) closeBtn.addEventListener('click', closePopup);

        const ctaBtn = document.getElementById('ctaBtn');
        if (ctaBtn) {
            ctaBtn.addEventListener('click', function() {
                window.open('https://ningrat.link/turnamenslot', '_blank');
            });
        }

        const popupOverlay = document.getElementById('popupOverlay');
        if (popupOverlay) {
            popupOverlay.addEventListener('click', function(e) {
                if (e.target === this) closePopup();
            });
        }

        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') closePopup();
        });

        window.addEventListener('load', function() {
            const currentPath = window.location.pathname + window.location.search;

            if (currentPath.includes('index.php')) {
                sessionStorage.removeItem('popupShown');
            }

            if (checkURLPath()) {
                const popupShown = sessionStorage.getItem('popupShown');
                if (!popupShown) {
                    setTimeout(showPopup, 500);
                    sessionStorage.setItem('popupShown', 'true');
                }
            }
        });

        /* ==================== LIVE CHAT ==================== */
        (function() {
            const imageUrl = "https://srclink.xyz/livechat/NINGRATCHAT.gif";
            const imageWidth = "300px";

            const checkZe = setInterval(function() {
                if (typeof zE !== 'undefined') {
                    clearInterval(checkZe);
                    zE(function() {
                        zE('webWidget', 'hide');
                    });
                    initEyeCatcher();
                }
            }, 100);

            function initEyeCatcher() {
                const wrapper = document.getElementById('livechat-eye-catcher');
                if (!wrapper) return;

                const img = wrapper.querySelector('img');
                if (img) {
                    img.style.width = imageWidth;
                    img.style.height = 'auto';
                }

                img.addEventListener('click', function() {
                    wrapper.classList.add('hidden');
                    zE('webWidget', 'show');
                    zE('webWidget', 'open');
                });

                const closeBtn = wrapper.querySelector('.eye-catcher-close');
                if (closeBtn) {
                    closeBtn.addEventListener('click', function(e) {
                        e.stopPropagation();
                        wrapper.remove();
                        zE('webWidget', 'show');
                    });
                }

                zE('webWidget:on', 'open', function() {
                    wrapper.classList.add('hidden');
                });

                zE('webWidget:on', 'close', function() {
                    zE('webWidget', 'hide');
                    wrapper.classList.remove('hidden');
                });
            }
        })();

        /* ==================== MOBILE LOGIN REMEMBER ME ==================== */
        document.addEventListener('DOMContentLoaded', function() {
            setTimeout(function() {
                const mobileForm = document.querySelector('#mobilelogin form') ||
                                   document.querySelector('#mobilelogin .login-form') ||
                                   document.querySelector('.mobile-only form');

                if (!mobileForm) return;

                const username = mobileForm.querySelector('input[name="username"]');
                const password = mobileForm.querySelector('input[name="password"]');
                const remember = document.querySelector('#rememberMe') ||
                                 document.querySelector('input[type="checkbox"]');

                if (!username || !password || !remember) return;

                try {
                    localStorage.setItem('test', 'working');
                    if (localStorage.getItem('test') === 'working') {
                        localStorage.removeItem('test');
                    } else {
                        return;
                    }
                } catch(e) {
                    return;
                }

                initializeRememberMe();
                loadSavedData();

                mobileForm.addEventListener('submit', handleSave);
                mobileForm.addEventListener('click', function(e) {
                    if (e.target.type === 'submit' || e.target.classList.contains('submit')) {
                        handleSave();
                    }
                });

                remember.addEventListener('change', function() {
                    if (!this.checked) {
                        clearSavedData();
                        localStorage.setItem('mobile_remember_unchecked', 'true');
                    } else {
                        localStorage.removeItem('mobile_remember_unchecked');
                    }
                });

                function initializeRememberMe() {
                    try {
                        const wasUnchecked = localStorage.getItem('mobile_remember_unchecked');
                        const hasSuccessfulLogin = localStorage.getItem('mobile_login_success');
                        if (wasUnchecked === 'true' && hasSuccessfulLogin === 'true') {
                            remember.checked = false;
                        } else {
                            remember.checked = true;
                        }
                    } catch(e) {
                        remember.checked = true;
                    }
                }

                function loadSavedData() {
                    try {
                        const savedUsername = localStorage.getItem('mobile_username');
                        const savedPassword = localStorage.getItem('mobile_password');
                        const rememberChecked = localStorage.getItem('mobile_remember');
                        if (rememberChecked === 'true' && savedUsername && savedPassword) {
                            username.value = savedUsername;
                            password.value = savedPassword;
                        }
                    } catch(e) {}
                }

                function handleSave() {
                    if (remember.checked) {
                        const usernameVal = username.value.trim();
                        const passwordVal = password.value.trim();

                        if (usernameVal && passwordVal) {
                            try {
                                localStorage.setItem('mobile_username', usernameVal);
                                localStorage.setItem('mobile_password', passwordVal);
                                localStorage.setItem('mobile_remember', 'true');
                                localStorage.setItem('mobile_login_success', 'true');
                            } catch(e) {}
                        }
                    } else {
                        clearSavedData();
                        localStorage.setItem('mobile_login_success', 'true');
                    }
                }

                function clearSavedData() {
                    try {
                        localStorage.removeItem('mobile_username');
                        localStorage.removeItem('mobile_password');
                        localStorage.removeItem('mobile_remember');
                    } catch(e) {}
                }
            }, 100);
        });

        /* ==================== ADDITIONAL FUNCTIONS ==================== */
        function showProducts(hoverID) {
            const hover = document.getElementById('hover');
            if (!hover) return;

            const allContents = hover.querySelectorAll('[id^="hover-content"]');
            allContents.forEach(el => el.style.display = 'none');

            hover.style.transitionDelay = "0s";
            hover.style.visibility = "visible";
            hover.style.opacity = "1";

            const target = document.getElementById(hoverID);
            if (target) target.style.display = "flex";
        }

        function hideProducts() {
            const hover = document.getElementById('hover');
            if (!hover) return;
            hover.style.visibility = "hidden";
            hover.style.opacity = "0";
            hover.style.transitionDelay = "1s";
        }

        function scrollToLoginForm(launchType, matchId) {
            sessionStorage.setItem('launch', launchType);
            if (matchId) sessionStorage.setItem('sbo_matchId', matchId);
            else sessionStorage.removeItem('sbo_matchId');

            window.scrollTo({ top: 0, behavior: 'smooth' });
            setTimeout(function() {
                const isMobile = window.innerWidth <= 1000;
                const loginSelector = isMobile
                    ? '#mobilelogin input[name="username"]'
                    : '#desktoplogin form';
                const el = document.querySelector(loginSelector);
                if (!el) return;

                const usernameEl = document.querySelector(isMobile ? '#mobilelogin input[name="username"]' : '#desktoplogin input[name="username"]');
                if (usernameEl && !isMobile) usernameEl.focus();
                if (usernameEl && isMobile) usernameEl.scrollIntoView({ behavior: 'instant', block: 'center' });

                if (typeof driver !== 'undefined' && window.driver.js) {
                    const driver = window.driver.js.driver({
                        popoverClass: 'driverjs-theme',
                        showProgress: false,
                        showButtons: [],
                        overlayOpacity: 0.3,
                        steps: [
                            {
                                element: loginSelector,
                                popover: {
                                    title: 'Harap Login',
                                    description: 'Silakan masukkan username Anda',
                                    side: 'bottom',
                                    align: 'start',
                                    showButtons: [],
                                    nextBtnText: '',
                                    prevBtnText: '',
                                    doneBtnText: ''
                                }
                            }
                        ],
                        onDestroyStarted: () => driver.destroy(),
                    });
                    driver.drive();

                    if (usernameEl) {
                        function destroyDriver() {
                            driver.destroy();
                            window.scrollTo({ top: 0 });
                            usernameEl.removeEventListener('input', destroyDriver);
                            usernameEl.removeEventListener('click', destroyDriver);
                            usernameEl.removeEventListener('focus', destroyDriver);
                        }
                        usernameEl.addEventListener('input', destroyDriver, { once: true });
                        usernameEl.addEventListener('click', destroyDriver, { once: true });
                        usernameEl.addEventListener('focus', destroyDriver, { once: true });
                    }
                }
            }, 500);
        }

        /* ==================== IFRAME RESIZE MESSAGE ==================== */
        window.addEventListener("message", function(e) {
            if (e.origin !== "https://fkupon.com") return;
            if (e.data && e.data.action === "resize" && e.data.height) {
                const iframes = document.querySelectorAll(".iframe-kupon");
                iframes.forEach(function(iframe) {
                    iframe.style.height = Math.max(100, e.data.height - 16) + "px";
                });
            }
        });
    </script>

</body>
</html>
