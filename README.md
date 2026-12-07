<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zübeyde Ulusal | Kişisel Tanıtım Sayfası</title>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-gradient: linear-gradient(135deg, #eef8f4 0%, #eaf0fc 50%, #fdf5ea 100%);
            --card-bg: rgba(255, 255, 255, 0.92);
            --mint: #a8e4cc;
            --lavender: #cbb9f7;
            --sage: #c3e2ba;
            --apricot: #f9d4b7;
            --sky: #bce2f7;
            --text-main: #2f3d46;
            --text-muted: #5a6b78;
            --accent: #4c837b;
            --theme-glow: rgba(168, 228, 204, 0.55);
        }

        body.mood-curious {
            --bg-gradient: linear-gradient(135deg, #e8f3fc 0%, #ece8fc 55%, #f5f9fc 100%);
            --accent: #4a6fa5;
            --theme-glow: rgba(188, 226, 247, 0.6);
        }

        body.mood-inspired {
            --bg-gradient: linear-gradient(135deg, #f3ecfc 0%, #fcf1e6 55%, #eefaf3 100%);
            --accent: #7b5ea7;
            --theme-glow: rgba(203, 185, 247, 0.6);
        }

        body.mood-cozy {
            --bg-gradient: linear-gradient(135deg, #fdf3e7 0%, #f4f8ec 55%, #eef4fa 100%);
            --accent: #9c6b43;
            --theme-glow: rgba(249, 212, 183, 0.65);
        }

        body.mood-explorer {
            --bg-gradient: linear-gradient(135deg, #e6f7f1 0%, #e7f3fa 55%, #f6f8e8 100%);
            --accent: #2e7d6b;
            --theme-glow: rgba(168, 228, 204, 0.65);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Quicksand', sans-serif;
        }

        body {
            background: var(--bg-gradient);
            background-size: 200% 200%;
            animation: bgShift 16s ease infinite;
            min-height: 100vh;
            color: var(--text-main);
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 50px 20px 70px;
            position: relative;
            overflow-x: hidden;
            transition: background 0.6s ease;
        }

        @keyframes bgShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(18px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Canlı Arka Plan Pastel Baloncukları */
        .bg-shape {
            position: fixed;
            border-radius: 50%;
            filter: blur(70px);
            z-index: -1;
            opacity: 0.72;
            animation: floatShape 11s ease-in-out infinite alternate;
            transition: background 0.6s ease;
        }
        .s1 { width: 340px; height: 340px; background: var(--mint); top: -70px; left: -70px; }
        .s2 { width: 380px; height: 380px; background: var(--lavender); bottom: -90px; right: -70px; animation-delay: -4s; }
        .s3 { width: 280px; height: 280px; background: var(--apricot); top: 38%; left: 62%; animation-delay: -7s; }
        .s4 { width: 220px; height: 220px; background: var(--sky); bottom: 18%; left: 10%; animation-delay: -2s; }

        @keyframes floatShape {
            0% { transform: translate(0, 0) scale(1) rotate(0deg); }
            100% { transform: translate(32px, -28px) scale(1.09) rotate(8deg); }
        }

        /* Dil Değiştirme Butonu */
        .lang-switch {
            position: fixed;
            top: 20px;
            right: 24px;
            background: var(--card-bg);
            border: 2px solid var(--mint);
            padding: 9px 18px;
            border-radius: 999px;
            cursor: pointer;
            font-weight: 700;
            font-size: 0.92rem;
            color: var(--text-main);
            box-shadow: 0 8px 20px rgba(47, 61, 70, 0.1);
            transition: all 0.25s ease;
            backdrop-filter: blur(10px);
            z-index: 100;
        }

        .lang-switch:hover {
            transform: translateY(-2px) scale(1.03);
            background: var(--mint);
        }

        /* Ana Profil Kartı */
        .profile-card {
            background: var(--card-bg);
            backdrop-filter: blur(14px);
            max-width: 800px;
            width: 100%;
            border-radius: 34px;
            padding: 42px 34px;
            text-align: center;
            box-shadow: 0 18px 42px rgba(47, 61, 70, 0.08), 0 0 0 4px var(--theme-glow);
            border: 2px solid rgba(255, 255, 255, 0.95);
            margin-bottom: 28px;
            animation: fadeUp 0.6s ease both;
            transition: box-shadow 0.5s ease;
        }

        .avatar {
            width: 108px;
            height: 108px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--mint), var(--lavender), var(--apricot));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 44px;
            margin: 0 auto 18px;
            box-shadow: 0 10px 24px rgba(76, 131, 123, 0.22);
            border: 4px solid #fff;
            transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
            cursor: pointer;
            animation: gentlePulse 3.5s ease-in-out infinite;
        }

        @keyframes gentlePulse {
            0%, 100% { box-shadow: 0 10px 24px rgba(76, 131, 123, 0.2); }
            50% { box-shadow: 0 12px 30px rgba(155, 126, 222, 0.35); }
        }

        .avatar:hover {
            transform: rotate(14deg) scale(1.1);
        }

        h1 {
            font-size: 2.05rem;
            font-weight: 700;
            margin-bottom: 6px;
            color: #233038;
        }

        .subtitle {
            font-size: 1.06rem;
            color: var(--accent);
            font-weight: 700;
            margin-bottom: 16px;
        }

        .bio {
            font-size: 1rem;
            line-height: 1.75;
            color: var(--text-muted);
            max-width: 640px;
            margin: 0 auto 22px;
        }

        /* Rozetler */
        .tags-wrap {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            margin-bottom: 24px;
        }

        .tag-badge {
            font-size: 0.86rem;
            font-weight: 700;
            padding: 7px 15px;
            border-radius: 999px;
            color: #2f3d46;
            transition: transform 0.25s ease, box-shadow 0.25s ease;
            cursor: default;
        }

        .tag-badge:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 6px 14px rgba(47, 61, 70, 0.08);
        }

        .t1 { background: #dff6ec; }
        .t2 { background: #eae3fc; }
        .t3 { background: #fdecd9; }
        .t4 { background: #e3f4fa; }

        .email-pill {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: linear-gradient(135deg, var(--mint) 0%, var(--sky) 50%, var(--apricot) 100%);
            background-size: 200% 200%;
            color: #233038;
            text-decoration: none;
            padding: 12px 26px;
            border-radius: 999px;
            font-weight: 700;
            font-size: 0.95rem;
            box-shadow: 0 6px 18px rgba(76, 131, 123, 0.2);
            transition: transform 0.25s ease, box-shadow 0.25s ease, background-position 0.5s ease;
            cursor: pointer;
            border: none;
        }

        .email-pill:hover {
            transform: translateY(-2px) scale(1.03);
            background-position: 100% 50%;
            box-shadow: 0 10px 24px rgba(76, 131, 123, 0.28);
        }

        /* Günlük Mod Seçici Kartı */
        .mood-card {
            background: var(--card-bg);
            backdrop-filter: blur(12px);
            max-width: 800px;
            width: 100%;
            border-radius: 28px;
            padding: 22px 26px;
            border: 2px solid rgba(255, 255, 255, 0.95);
            box-shadow: 0 10px 26px rgba(47, 61, 70, 0.06);
            margin-bottom: 26px;
            animation: fadeUp 0.7s ease both;
        }

        .mood-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 14px;
        }

        .mood-title {
            font-weight: 700;
            font-size: 1.02rem;
            color: #233038;
        }

        .mood-status {
            font-size: 0.88rem;
            font-weight: 700;
            color: var(--accent);
            background: rgba(255, 255, 255, 0.8);
            padding: 5px 12px;
            border-radius: 999px;
            border: 1px solid rgba(76, 131, 123, 0.22);
        }

        .mood-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .mood-btn {
            background: #f5f8fa;
            border: 2px solid transparent;
            color: #2f3d46;
            padding: 9px 16px;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.22s ease;
        }

        .mood-btn:hover {
            transform: translateY(-2px);
            background: #eaf4f1;
        }

        .mood-btn.active {
            background: linear-gradient(135deg, var(--mint), var(--lavender));
            border-color: #ffffff;
            box-shadow: 0 6px 16px rgba(76, 131, 123, 0.22);
            transform: translateY(-2px) scale(1.03);
        }

        .section-hint {
            font-size: 0.96rem;
            color: var(--text-muted);
            margin-bottom: 18px;
            font-weight: 700;
            text-align: center;
        }

        /* Baloncuk Kutular */
        .bubbles-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(330px, 1fr));
            gap: 20px;
            max-width: 800px;
            width: 100%;
            align-items: start;
            margin-bottom: 30px;
            animation: fadeUp 0.8s ease both;
        }

        .bubble-box {
            background: var(--card-bg);
            border-radius: 28px;
            padding: 22px 25px;
            cursor: pointer;
            transition: transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.28s ease;
            border: 2px solid rgba(255, 255, 255, 0.95);
            box-shadow: 0 8px 24px rgba(47, 61, 70, 0.06);
            position: relative;
            overflow: hidden;
        }

        .bubble-box::before {
            content: "";
            position: absolute;
            top: 0;
            left: -100%;
            width: 60%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.55), transparent);
            transition: left 0.65s ease;
            pointer-events: none;
        }

        .bubble-box:hover::before {
            left: 130%;
        }

        .bubble-box:nth-child(1) { border-bottom: 5px solid #96d8be; }
        .bubble-box:nth-child(2) { border-bottom: 5px solid #bfa9f2; }
        .bubble-box:nth-child(3) { border-bottom: 5px solid #f4c29b; }
        .bubble-box:nth-child(4) { border-bottom: 5px solid #9fd2f0; }

        .bubble-box:hover {
            transform: translateY(-5px) scale(1.01);
            box-shadow: 0 14px 28px rgba(47, 61, 70, 0.1);
        }

        .bubble-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            font-weight: 700;
            font-size: 1.08rem;
            color: #233038;
        }

        .bubble-title-wrap {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .bubble-icon {
            font-size: 1.38rem;
            transition: transform 0.3s ease;
        }

        .bubble-box:hover .bubble-icon {
            transform: scale(1.15) rotate(-6deg);
        }

        .arrow {
            font-size: 0.85rem;
            transition: transform 0.3s ease;
            color: var(--accent);
            flex-shrink: 0;
        }

        .bubble-box.active .arrow {
            transform: rotate(180deg);
        }

        .bubble-collapse {
            display: grid;
            grid-template-rows: 0fr;
            transition: grid-template-rows 0.36s ease;
        }

        .bubble-box.active .bubble-collapse {
            grid-template-rows: 1fr;
        }

        .bubble-inner {
            overflow: hidden;
        }

        .bubble-content {
            padding-top: 14px;
            margin-top: 14px;
            border-top: 1px dashed rgba(76, 131, 123, 0.3);
            font-size: 0.95rem;
            line-height: 1.72;
            color: var(--text-muted);
        }

        .bubble-content h4 {
            color: #233038;
            font-size: 1rem;
            margin: 14px 0 6px;
        }

        .bubble-content h4:first-child {
            margin-top: 0;
        }

        .bubble-content p {
            margin-bottom: 10px;
        }

        .bubble-content p:last-child {
            margin-bottom: 0;
        }

        .bubble-content ul {
            padding-left: 18px;
            margin-bottom: 10px;
        }

        .bubble-content li {
            margin-bottom: 6px;
        }

        /* Günün İlham Sözü Kutusu */
        .quote-card {
            background: var(--card-bg);
            backdrop-filter: blur(12px);
            max-width: 800px;
            width: 100%;
            border-radius: 26px;
            padding: 20px 26px;
            border: 2px solid rgba(255, 255, 255, 0.95);
            box-shadow: 0 8px 24px rgba(47, 61, 70, 0.06);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            flex-wrap: wrap;
            margin-bottom: 28px;
        }

        .quote-text-wrap {
            flex: 1;
            min-width: 240px;
        }

        .quote-label {
            font-size: 0.8rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.6px;
            color: var(--accent);
            margin-bottom: 4px;
        }

        .quote-text {
            font-size: 0.98rem;
            font-weight: 600;
            color: var(--text-main);
            font-style: italic;
        }

        .quote-btn {
            background: linear-gradient(135deg, #e7f6f0, #ebe5fc);
            border: 1.5px solid rgba(76, 131, 123, 0.25);
            color: #233038;
            padding: 9px 18px;
            border-radius: 999px;
            font-size: 0.86rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.22s ease;
            white-space: nowrap;
        }

        .quote-btn:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 6px 14px rgba(76, 131, 123, 0.16);
        }

        /* Kısa Not Bırakma Duvarı */
        .notes-card {
            background: var(--card-bg);
            backdrop-filter: blur(14px);
            max-width: 800px;
            width: 100%;
            border-radius: 30px;
            padding: 28px 30px;
            border: 2px solid rgba(255, 255, 255, 0.95);
            box-shadow: 0 12px 30px rgba(47, 61, 70, 0.07);
        }

        .notes-header {
            margin-bottom: 18px;
        }

        .notes-header h3 {
            font-size: 1.2rem;
            color: #233038;
            margin-bottom: 4px;
        }

        .notes-header p {
            font-size: 0.92rem;
            color: var(--text-muted);
        }

        .note-form {
            display: grid;
            grid-template-columns: 1fr 2fr auto;
            gap: 12px;
            margin-bottom: 22px;
        }

        .note-input {
            background: #f6f9fb;
            border: 2px solid #e2ecf2;
            border-radius: 18px;
            padding: 11px 15px;
            font-size: 0.92rem;
            color: #233038;
            outline: none;
            transition: border-color 0.2s ease, background 0.2s ease;
        }

        .note-input:focus {
            border-color: var(--accent);
            background: #ffffff;
        }

        .note-submit {
            background: linear-gradient(135deg, var(--mint), var(--sky));
            border: none;
            border-radius: 18px;
            padding: 11px 20px;
            font-weight: 700;
            font-size: 0.92rem;
            color: #233038;
            cursor: pointer;
            transition: transform 0.22s ease, box-shadow 0.22s ease;
            white-space: nowrap;
        }

        .note-submit:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 18px rgba(76, 131, 123, 0.22);
        }

        .notes-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 14px;
        }

        .sticky-note {
            background: linear-gradient(160deg, #ffffff 0%, #f4faf7 100%);
            border: 1.5px solid rgba(76, 131, 123, 0.18);
            border-radius: 20px;
            padding: 15px 17px;
            box-shadow: 0 6px 16px rgba(47, 61, 70, 0.04);
            animation: fadeUp 0.35s ease both;
            position: relative;
        }

        .sticky-note:nth-child(3n+2) {
            background: linear-gradient(160deg, #ffffff 0%, #f6f2fd 100%);
        }

        .sticky-note:nth-child(3n+3) {
            background: linear-gradient(160deg, #ffffff 0%, #fef6ec 100%);
        }

        .sticky-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            margin-bottom: 8px;
            font-size: 0.82rem;
        }

        .sticky-author {
            font-weight: 700;
            color: #233038;
        }

        .sticky-mood {
            background: rgba(255, 255, 255, 0.85);
            padding: 2px 8px;
            border-radius: 999px;
            font-weight: 700;
            color: var(--accent);
        }

        .sticky-text {
            font-size: 0.93rem;
            line-height: 1.55;
            color: var(--text-muted);
            word-break: break-word;
        }

        .sticky-time {
            margin-top: 8px;
            font-size: 0.75rem;
            color: #8899a6;
        }

        /* Toast Bildirimi */
        .toast {
            position: fixed;
            bottom: 24px;
            left: 50%;
            transform: translateX(-50%) translateY(80px);
            background: #233038;
            color: #fff;
            padding: 11px 22px;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 600;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.16);
            opacity: 0;
            transition: all 0.35s ease;
            z-index: 200;
            pointer-events: none;
        }

        .toast.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }

        @media (max-width: 720px) {
            .note-form {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 600px) {
            h1 { font-size: 1.65rem; }
            .profile-card, .notes-card { padding: 26px 20px; }
            .bubbles-container { grid-template-columns: 1fr; }
            .quote-card { flex-direction: column; align-items: flex-start; }
        }
    </style>
</head>
<body class="mood-explorer">

    <div class="bg-shape s1"></div>
    <div class="bg-shape s2"></div>
    <div class="bg-shape s3"></div>
    <div class="bg-shape s4"></div>

    <button type="button" class="lang-switch" id="langBtn">🇬🇧 English</button>

    <div class="profile-card">
        <div class="avatar" id="avatarIcon" title="Tıkla ve ikon değiştir!">🌿</div>
        <h1>Zübeyde Ulusal</h1>
        <div class="subtitle" data-tr="Sosyal Hizmet Öğrencisi & İçerik Tasarımcısı" data-en="Social Work Student & Content Designer">
            Sosyal Hizmet Öğrencisi & İçerik Tasarımcısı
        </div>
        <p class="bio"
           data-tr="Merhaba! İnsanların hayatına dokunan sosyal çalışmalarda yer almayı, yaratıcı tasarımlar üretmeyi ve gezerek öğrenmeyi çok seven bir üniversite öğrencisiyim. Detayları görmek için aşağıdaki baloncuklara tıklayabilirsin!"
           data-en="Hello! I am a university student who loves taking part in social initiatives that touch people's lives, creating designs, and learning by exploring and traveling. Click on the bubbles below to see the details!">
            Merhaba! İnsanların hayatına dokunan sosyal çalışmalarda yer almayı, yaratıcı tasarımlar üretmeyi ve gezerek öğrenmeyi çok seven bir üniversite öğrencisiyim. Detayları görmek için aşağıdaki baloncuklara tıklayabilirsin!
        </p>

        <div class="tags-wrap">
            <span class="tag-badge t1" data-tr="🧭 Gezerek Öğrenme" data-en="🧭 Learning by Exploring">🧭 Gezerek Öğrenme</span>
            <span class="tag-badge t2" data-tr="🤝 Sosyal Hizmet Gönüllüsü" data-en="🤝 Social Work Volunteer">🤝 Sosyal Hizmet Gönüllüsü</span>
            <span class="tag-badge t3" data-tr="🎨 Görsel Tasarım" data-en="🎨 Visual Design">🎨 Görsel Tasarım</span>
            <span class="tag-badge t4" data-tr="🌱 Sürekli Gelişim" data-en="🌱 Continuous Growth">🌱 Sürekli Gelişim</span>
        </div>

        <a href="mailto:zu.ulusal@gmail.com" class="email-pill" id="emailBtn">
            <span>✉️</span>
            <span data-tr="İletişim: zu.ulusal@gmail.com" data-en="Contact: zu.ulusal@gmail.com">İletişim: zu.ulusal@gmail.com</span>
        </a>
    </div>

    <!-- Günlük Mod Seçici -->
    <div class="mood-card">
        <div class="mood-top">
            <div class="mood-title" data-tr="🌤️ Bugünkü Modun Nasıl?" data-en="🌤️ How Is Your Mood Today?">🌤️ Bugünkü Modun Nasıl?</div>
            <div class="mood-status" id="moodStatus" data-tr="Seçili Mod: 🧭 Gezgin" data-en="Current Mood: 🧭 Explorer">Seçili Mod: 🧭 Gezgin</div>
        </div>
        <div class="mood-buttons">
            <button type="button" class="mood-btn active" data-mood="explorer" data-tr="🧭 Gezgin" data-en="🧭 Explorer">🧭 Gezgin</button>
            <button type="button" class="mood-btn" data-mood="curious" data-tr="🔍 Meraklı" data-en="🔍 Curious">🔍 Meraklı</button>
            <button type="button" class="mood-btn" data-mood="inspired" data-tr="✨ İlham Dolu" data-en="✨ Inspired">✨ İlham Dolu</button>
            <button type="button" class="mood-btn" data-mood="cozy" data-tr="☕ Sıcak & Sakin" data-en="☕ Warm & Cozy">☕ Sıcak & Sakin</button>
        </div>
    </div>

    <div class="section-hint" data-tr="✨ Başlıklı kutucuklara tıklayarak detayları açabilirsin" data-en="✨ Click on the bubble boxes to open details">
        ✨ Başlıklı kutucuklara tıklayarak detayları açabilirsin
    </div>

    <div class="bubbles-container">

        <!-- 1. Eğitim ve Hedefler -->
        <div class="bubble-box" role="button" tabindex="0" aria-expanded="false">
            <div class="bubble-header">
                <div class="bubble-title-wrap">
                    <span class="bubble-icon">🎓</span>
                    <span data-tr="Eğitim ve Hedefler" data-en="Education & Goals">Eğitim ve Hedefler</span>
                </div>
                <span class="arrow">▼</span>
            </div>
            <div class="bubble-collapse">
                <div class="bubble-inner">
                    <div class="bubble-content">
                        <h4 data-tr="🎓 Eğitimim" data-en="🎓 My Education">🎓 Eğitimim</h4>
                        <p data-tr="İstanbul Sabahattin Zaim Üniversitesi Sosyal Hizmet Bölümü'nde lisans eğitimime devam ediyorum. Eğitim sürecimde insanları, toplumu ve sosyal sorunları daha yakından tanımayı; ihtiyaç sahibi bireylere ve dezavantajlı gruplara nasıl destek olunabileceğini öğrenmeyi amaçlıyorum."
                           data-en="I am pursuing my undergraduate degree in the Department of Social Work at Istanbul Sabahattin Zaim University. During my education, I aim to get to know people, society, and social issues more closely, and learn how to support individuals in need and disadvantaged groups.">
                            İstanbul Sabahattin Zaim Üniversitesi Sosyal Hizmet Bölümü'nde lisans eğitimime devam ediyorum. Eğitim sürecimde insanları, toplumu ve sosyal sorunları daha yakından tanımayı; ihtiyaç sahibi bireylere ve dezavantajlı gruplara nasıl destek olunabileceğini öğrenmeyi amaçlıyorum.
                        </p>
                        <p data-tr="Lise eğitimimi de Sosyal Hizmet alanında tamamladım; bu sayede alana olan ilgim lise yıllarımdan itibaren şekillenmeye başladı. Üniversite hayatımda ise derslerimin yanı sıra sosyal sorumluluk projelerine, gönüllülük çalışmalarına ve bölüm etkinliklerine katılarak kendimi geliştiriyorum."
                           data-en="I also completed my high school education in Social Work, so my interest in the field has been taking shape since high school. At university, alongside my classes, I develop myself by joining social responsibility projects, volunteer work, and department events.">
                            Lise eğitimimi de Sosyal Hizmet alanında tamamladım; bu sayede alana olan ilgim lise yıllarımdan itibaren şekillenmeye başladı. Üniversite hayatımda ise derslerimin yanı sıra sosyal sorumluluk projelerine, gönüllülük çalışmalarına ve bölüm etkinliklerine katılarak kendimi geliştiriyorum.
                        </p>

                        <h4 data-tr="🌱 Hedeflerim" data-en="🌱 My Goals">🌱 Hedeflerim</h4>
                        <p data-tr="En büyük hedeflerimden biri üniversite eğitimimi başarıyla tamamlayarak Sosyal Hizmet Uzmanı olmak. İnsanların hayatlarına dokunabilmek, sorunlarına çözüm üretme sürecinde destek olmak ve topluma faydalı çalışmalar gerçekleştirmek istiyorum."
                           data-en="One of my biggest goals is to graduate successfully and become a Social Worker. I want to touch people's lives, support them in finding solutions to their problems, and carry out work that benefits society.">
                            En büyük hedeflerimden biri üniversite eğitimimi başarıyla tamamlayarak Sosyal Hizmet Uzmanı olmak. İnsanların hayatlarına dokunabilmek, sorunlarına çözüm üretme sürecinde destek olmak ve topluma faydalı çalışmalar gerçekleştirmek istiyorum.
                        </p>
                        <p data-tr="Aynı zamanda kamu kurumlarında görev alarak devlet memuru olmayı hedefliyorum. Eğitimime devam ederken iş hayatında da deneyim kazanmak ve kendimi her yönden geliştirmek istiyorum."
                           data-en="I also aim to become a civil servant in public institutions. While continuing my studies, I want to gain work experience and grow in every aspect.">
                            Aynı zamanda kamu kurumlarında görev alarak devlet memuru olmayı hedefliyorum. Eğitimime devam ederken iş hayatında da deneyim kazanmak ve kendimi her yönden geliştirmek istiyorum.
                        </p>
                        <p data-tr="Gelecekte mesleğini severek yapan, sorumluluk sahibi, kendini sürekli geliştiren ve insanlara fayda sağlayan bir sosyal hizmet uzmanı olmak en büyük hayallerim arasında."
                           data-en="Becoming a social worker who loves their profession, takes responsibility, continuously improves, and helps people is among my greatest dreams.">
                            Gelecekte mesleğini severek yapan, sorumluluk sahibi, kendini sürekli geliştiren ve insanlara fayda sağlayan bir sosyal hizmet uzmanı olmak en büyük hayallerim arasında.
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <!-- 2. Topluluk ve Projeler -->
        <div class="bubble-box" role="button" tabindex="0" aria-expanded="false">
            <div class="bubble-header">
                <div class="bubble-title-wrap">
                    <span class="bubble-icon">🤝</span>
                    <span data-tr="Topluluk ve Projeler" data-en="Community & Projects">Topluluk ve Projeler</span>
                </div>
                <span class="arrow">▼</span>
            </div>
            <div class="bubble-collapse">
                <div class="bubble-inner">
                    <div class="bubble-content">
                        <h4 data-tr="🤝 Sosyal Sorumluluk ve Topluluk" data-en="🤝 Social Responsibility & Community">🤝 Sosyal Sorumluluk ve Topluluk</h4>
                        <p data-tr="Üniversite hayatımda sosyal etkinliklere ve topluluk çalışmalarına aktif olarak katılmaya önem veriyorum. İstanbul Sabahattin Zaim Üniversitesi Sosyal Hizmet Kulübü'nde başkan yardımcısı olarak görev alıyorum."
                           data-en="I value actively participating in social events and club activities during university. I serve as Vice President of the Social Work Club at Istanbul Sabahattin Zaim University.">
                            Üniversite hayatımda sosyal etkinliklere ve topluluk çalışmalarına aktif olarak katılmaya önem veriyorum. İstanbul Sabahattin Zaim Üniversitesi Sosyal Hizmet Kulübü'nde başkan yardımcısı olarak görev alıyorum.
                        </p>
                        <p data-tr="Bu görev sayesinde ekip çalışması, iletişim, organizasyon ve sorumluluk alma konularında kendimi geliştirme fırsatı buluyorum. Farklı insanlarla tanışmak, ortak amaçlar doğrultusunda çalışmak ve sosyal farkındalık oluşturmak benim için oldukça değerli."
                           data-en="Through this role, I get to improve my teamwork, communication, organization, and responsibility skills. Meeting different people, working toward shared goals, and raising social awareness mean a lot to me.">
                            Bu görev sayesinde ekip çalışması, iletişim, organizasyon ve sorumluluk alma konularında kendimi geliştirme fırsatı buluyorum. Farklı insanlarla tanışmak, ortak amaçlar doğrultusunda çalışmak ve sosyal farkındalık oluşturmak benim için oldukça değerli.
                        </p>

                        <h4 data-tr="🌍 Projeler ve Etkinlikler" data-en="🌍 Projects & Events">🌍 Projeler ve Etkinlikler</h4>
                        <p data-tr="Üniversite hayatım boyunca sosyal sorumluluk çalışmalarında ve çeşitli etkinliklerde yer almaya özen gösteriyorum:"
                           data-en="Throughout my university life, I take care to participate in social responsibility initiatives and various events:">
                            Üniversite hayatım boyunca sosyal sorumluluk çalışmalarında ve çeşitli etkinliklerde yer almaya özen gösteriyorum:
                        </p>
                        <ul>
                            <li data-tr="3 Aralık Dünya Engelliler Günü: Farkındalık oluşturmak amacıyla düzenlenen etkinliklerde ve kulüp standında görev aldım."
                                data-en="December 3 International Day of Persons with Disabilities: I took part in awareness events and at the club booth.">
                                3 Aralık Dünya Engelliler Günü: Farkındalık oluşturmak amacıyla düzenlenen etkinliklerde ve kulüp standında görev aldım.
                            </li>
                            <li data-tr="Sosyal Hizmet Kulübü Çalışmaları: Kulüp etkinliklerinin planlanması, organizasyonu ve yürütülmesinde aktif rol alıyorum."
                                data-en="Social Work Club Activities: I play an active role in planning, organizing, and running club events.">
                                Sosyal Hizmet Kulübü Çalışmaları: Kulüp etkinliklerinin planlanması, organizasyonu ve yürütülmesinde aktif rol alıyorum.
                            </li>
                            <li data-tr="Islamic Relief Türkiye Kurum Ziyareti: Kurumun çalışma alanlarını, sosyal yardım faaliyetlerini ve dezavantajlı gruplara yönelik projelerini tanıma fırsatı buldum."
                                data-en="Islamic Relief Turkiye Institutional Visit: I had the opportunity to learn about the organization's work areas, social aid activities, and projects for disadvantaged groups.">
                                Islamic Relief Türkiye Kurum Ziyareti: Kurumun çalışma alanlarını, sosyal yardım faaliyetlerini ve dezavantajlı gruplara yönelik projelerini tanıma fırsatı buldum.
                            </li>
                            <li data-tr="Üniversite Etkinlikleri: Sosyal sorumluluk, gönüllülük ve farkındalık çalışmalarına katılarak yeni deneyimler kazanıyorum."
                                data-en="University Events: I gain new experiences by joining social responsibility, volunteering, and awareness activities.">
                                Üniversite Etkinlikleri: Sosyal sorumluluk, gönüllülük ve farkındalık çalışmalarına katılarak yeni deneyimler kazanıyorum.
                            </li>
                        </ul>
                        <p data-tr="Bu çalışmaların bana yalnızca deneyim kazandırmadığını, aynı zamanda sosyal hizmet alanına bakış açımı da geliştirdiğini düşünüyorum. Gelecekte daha fazla projede yer alarak topluma fayda sağlayan çalışmaların bir parçası olmak istiyorum."
                           data-en="I believe these experiences have not only given me practical skills but also broadened my perspective on social work. In the future, I want to take part in more projects that benefit society.">
                            Bu çalışmaların bana yalnızca deneyim kazandırmadığını, aynı zamanda sosyal hizmet alanına bakış açımı da geliştirdiğini düşünüyorum. Gelecekte daha fazla projede yer alarak topluma fayda sağlayan çalışmaların bir parçası olmak istiyorum.
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <!-- 3. Tasarım ve Yaratıcılık -->
        <div class="bubble-box" role="button" tabindex="0" aria-expanded="false">
            <div class="bubble-header">
                <div class="bubble-title-wrap">
                    <span class="bubble-icon">🎨</span>
                    <span data-tr="Tasarım ve Yaratıcılık" data-en="Design & Creativity">Tasarım ve Yaratıcılık</span>
                </div>
                <span class="arrow">▼</span>
            </div>
            <div class="bubble-collapse">
                <div class="bubble-inner">
                    <div class="bubble-content">
                        <h4 data-tr="🎨 Tasarım ve Yaratıcılık" data-en="🎨 Design & Creativity">🎨 Tasarım ve Yaratıcılık</h4>
                        <p data-tr="Yaratıcılığı ve yeni fikirler üretmeyi seven biriyim. Görsel tasarımlar hazırlamak, renklerle oynamak ve farklı fikirleri bir araya getirerek ortaya güzel işler çıkarmak ilgimi çekiyor."
                           data-en="I love creativity and generating new ideas. Creating visual designs, playing with colors, and bringing different ideas together to produce great work excites me.">
                            Yaratıcılığı ve yeni fikirler üretmeyi seven biriyim. Görsel tasarımlar hazırlamak, renklerle oynamak ve farklı fikirleri bir araya getirerek ortaya güzel işler çıkarmak ilgimi çekiyor.
                        </p>
                        <p data-tr="Özellikle afiş, broşür, sunum ve sosyal medya tasarımları hazırlamaktan keyif alıyorum. Üniversitedeki kulüp çalışmalarında etkinlik afişleri, tanıtım materyalleri ve çeşitli görsel içeriklerin hazırlanmasıyla ilgileniyorum."
                           data-en="I especially enjoy designing posters, brochures, presentations, and social media graphics. In university club activities, I work on event posters, promotional materials, and various visual content.">
                            Özellikle afiş, broşür, sunum ve sosyal medya tasarımları hazırlamaktan keyif alıyorum. Üniversitedeki kulüp çalışmalarında etkinlik afişleri, tanıtım materyalleri ve çeşitli görsel içeriklerin hazırlanmasıyla ilgileniyorum.
                        </p>
                        <p data-tr="Benim için tasarım sadece güzel görünen şeyler oluşturmak değil, aynı zamanda bir fikri en iyi şekilde anlatabilmek. Bu nedenle hem estetik hem de işlevsel tasarımlar ortaya çıkarmaya çalışıyorum."
                           data-en="For me, design is not just about making things look pretty—it is about communicating an idea in the best possible way. That is why I aim to create designs that are both aesthetic and functional.">
                            Benim için tasarım sadece güzel görünen şeyler oluşturmak değil, aynı zamanda bir fikri en iyi şekilde anlatabilmek. Bu nedenle hem estetik hem de işlevsel tasarımlar ortaya çıkarmaya çalışıyorum.
                        </p>
                        <p data-tr="Kendimi bu alanda geliştirmeye, yeni tasarım fikirleri öğrenmeye ve hayal gücümü yaptığım çalışmalara yansıtmaya devam ediyorum."
                           data-en="I continue to improve in this area, learn new design ideas, and reflect my imagination in everything I create.">
                            Kendimi bu alanda geliştirmeye, yeni tasarım fikirleri öğrenmeye ve hayal gücümü yaptığım çalışmalara yansıtmaya devam ediyorum.
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <!-- 4. İlgi Alanlarım -->
        <div class="bubble-box" role="button" tabindex="0" aria-expanded="false">
            <div class="bubble-header">
                <div class="bubble-title-wrap">
                    <span class="bubble-icon">🌿</span>
                    <span data-tr="İlgi Alanlarım" data-en="My Interests">İlgi Alanlarım</span>
                </div>
                <span class="arrow">▼</span>
            </div>
            <div class="bubble-collapse">
                <div class="bubble-inner">
                    <div class="bubble-content">
                        <h4 data-tr="🌿 İlgi Alanlarım" data-en="🌿 My Interests">🌿 İlgi Alanlarım</h4>
                        <p data-tr="Yeni şeyler öğrenmek, kendimi geliştirmek, gezerek yeni yerler keşfetmek ve farklı deneyimler kazanmak ilgimi çekiyor. Özellikle insanlarla iletişim kurmak, farklı hayat hikâyelerini dinlemek ve insan davranışlarını anlamak benim için oldukça değerli."
                           data-en="I love learning new things, growing personally, discovering new places by traveling, and gaining diverse experiences. Connecting with people, listening to different life stories, and understanding human behavior are especially meaningful to me.">
                            Yeni şeyler öğrenmek, kendimi geliştirmek, gezerek yeni yerler keşfetmek ve farklı deneyimler kazanmak ilgimi çekiyor. Özellikle insanlarla iletişim kurmak, farklı hayat hikâyelerini dinlemek ve insan davranışlarını anlamak benim için oldukça değerli.
                        </p>
                        <p data-tr="İlgi alanlarım arasında:" data-en="Among my interests are:">İlgi alanlarım arasında:</p>
                        <ul>
                            <li data-tr="Gezerek Öğrenme: Yeni şehirler ve kültürler görmek, farklı yerleri keşfederek yerinde öğrenmek bana büyük ilham veriyor."
                                data-en="Learning by Exploring: Visiting new cities and cultures and learning on the go by exploring new places inspires me deeply.">
                                Gezerek Öğrenme: Yeni şehirler ve kültürler görmek, farklı yerleri keşfederek yerinde öğrenmek bana büyük ilham veriyor.
                            </li>
                            <li data-tr="Sosyal Hizmet: İnsanlara destek olmayı, toplumsal sorunları araştırmayı ve sosyal farkındalık çalışmalarını takip etmeyi seviyorum."
                                data-en="Social Work: I enjoy supporting people, researching social issues, and following social awareness initiatives.">
                                Sosyal Hizmet: İnsanlara destek olmayı, toplumsal sorunları araştırmayı ve sosyal farkındalık çalışmalarını takip etmeyi seviyorum.
                            </li>
                            <li data-tr="Tasarım ve Görsel Düzenleme: Afiş, broşür, sunum ve yaratıcı içerikler hazırlamak hoşuma gidiyor."
                                data-en="Design & Visual Editing: I enjoy creating posters, brochures, presentations, and creative content.">
                                Tasarım ve Görsel Düzenleme: Afiş, broşür, sunum ve yaratıcı içerikler hazırlamak hoşuma gidiyor.
                            </li>
                            <li data-tr="Teknoloji: Yeni dijital araçlar keşfetmek ve teknolojiyi kendimi geliştirmek için kullanmak ilgimi çekiyor."
                                data-en="Technology: I like discovering new digital tools and using technology to improve myself.">
                                Teknoloji: Yeni dijital araçlar keşfetmek ve teknolojiyi kendimi geliştirmek için kullanmak ilgimi çekiyor.
                            </li>
                            <li data-tr="Kişisel Gelişim: Yeni bilgiler edinmek, farklı bakış açıları kazanmak ve kendime yeni beceriler katmak istiyorum."
                                data-en="Personal Growth: I want to gain new knowledge, adopt fresh perspectives, and build new skills.">
                                Kişisel Gelişim: Yeni bilgiler edinmek, farklı bakış açıları kazanmak ve kendime yeni beceriler katmak istiyorum.
                            </li>
                            <li data-tr="Sosyal Etkinlikler: Yeni insanlarla tanışmak, ekip çalışmalarında bulunmak ve üniversite etkinliklerine katılmak bana keyif veriyor."
                                data-en="Social Events: Meeting new people, working in teams, and joining university events bring me joy.">
                                Sosyal Etkinlikler: Yeni insanlarla tanışmak, ekip çalışmalarında bulunmak ve üniversite etkinliklerine katılmak bana keyif veriyor.
                            </li>
                            <li data-tr="Gönüllülük: Topluma fayda sağlayan çalışmalarda yer almak ve sosyal sorumluluk projelerine katkıda bulunmak benim için önemli."
                                data-en="Volunteering: Taking part in work that benefits society and contributing to social responsibility projects is important to me.">
                                Gönüllülük: Topluma fayda sağlayan çalışmalarda yer almak ve sosyal sorumluluk projelerine katkıda bulunmak benim için önemli.
                            </li>
                        </ul>
                        <p data-tr="Boş zamanlarımda gezip yeni yerler görmeyi, yeni şeyler keşfetmeyi, yaratıcı fikirler üretmeyi ve kendime farklı alanlarda yeni uğraşlar edinmeyi seviyorum."
                           data-en="In my free time, I love traveling to see new places, discovering new things, coming up with creative ideas, and picking up new hobbies across different fields.">
                            Boş zamanlarımda gezip yeni yerler görmeyi, yeni şeyler keşfetmeyi, yaratıcı fikirler üretmeyi ve kendime farklı alanlarda yeni uğraşlar edinmeyi seviyorum.
                        </p>
                    </div>
                </div>
            </div>
        </div>

    </div>

    <!-- Günün İlham Sözü -->
    <div class="quote-card">
        <div class="quote-text-wrap">
            <div class="quote-label" data-tr="✨ Günün Küçük Notu" data-en="✨ Little Note of the Day">✨ Günün Küçük Notu</div>
            <div class="quote-text" id="quoteDisplay">“İnsanların hayatına dokunan küçük bir iyilik, dünyayı değiştiren büyük bir adımdır.”</div>
        </div>
        <button type="button" class="quote-btn" id="newQuoteBtn" data-tr="🔄 Yeni Söz" data-en="🔄 New Quote">🔄 Yeni Söz</button>
    </div>

    <!-- Kısa Not Bırakma Duvarı -->
    <div class="notes-card">
        <div class="notes-header">
            <h3 data-tr="💌 Kısa Not Bırak" data-en="💌 Leave a Short Note">💌 Kısa Not Bırak</h3>
            <p data-tr="Sayfayı ziyaret ettikten sonra küçük bir selam ya da not bırakabilirsin!" data-en="Feel free to leave a quick hello or note after visiting the page!">
                Sayfayı ziyaret ettikten sonra küçük bir selam ya da not bırakabilirsin!
            </p>
        </div>

        <form class="note-form" id="noteForm">
            <input type="text" class="note-input" id="noteName" maxlength="30" placeholder="Adın veya rumuzun">
            <input type="text" class="note-input" id="noteMessage" maxlength="160" placeholder="Kısa notun..." required>
            <button type="submit" class="note-submit" id="noteSubmitBtn">📌 Not Bırak</button>
        </form>

        <div class="notes-list" id="notesList"></div>
    </div>

    <div class="toast" id="toastMsg">📋 E-posta adresi kopyalandı!</div>

    <script>
        let currentLang = 'tr';
        let currentMoodKey = 'explorer';
        let quoteIndex = 0;

        const moodMeta = {
            explorer: { tr: '🧭 Gezgin', en: '🧭 Explorer' },
            curious: { tr: '🔍 Meraklı', en: '🔍 Curious' },
            inspired: { tr: '✨ İlham Dolu', en: '✨ Inspired' },
            cozy: { tr: '☕ Sıcak & Sakin', en: '☕ Warm & Cozy' }
        };

        const quotes = [
            {
                tr: '“İnsanların hayatına dokunan küçük bir iyilik, dünyayı değiştiren büyük bir adımdır.”',
                en: '“A small act of kindness that touches someone’s life is a big step toward changing the world.”'
            },
            {
                tr: '“Gezerek öğrenilen her yol, insana yepyeni bir pencere açar.”',
                en: '“Every road learned through travel opens a brand-new window to the world.”'
            },
            {
                tr: '“Yaratıcılık, hayal gücünün cesaretle buluştuğu yerde başlar.”',
                en: '“Creativity begins where imagination meets courage.”'
            },
            {
                tr: '“Birlikte üretmek ve paylaşmak, toplumu güzelleştiren en güçlü bağdır.”',
                en: '“Creating and sharing together is the strongest bond that makes society better.”'
            }
        ];

        const defaultNotes = [
            {
                name: 'Zeynep',
                mood: 'explorer',
                text: 'Sayfa harika olmuş, gezerek öğrenme detayı çok tatlı!',
                time: 'Bugün'
            },
            {
                name: 'Emre',
                mood: 'inspired',
                text: 'Renk geçişleri ve açılan kutular çok keyifli duruyor.',
                time: 'Bugün'
            }
        ];

        function loadNotes() {
            try {
                const saved = JSON.parse(localStorage.getItem('zubeyde_guest_notes'));
                return Array.isArray(saved) && saved.length > 0 ? saved : defaultNotes;
            } catch {
                return defaultNotes;
            }
        }

        let notes = loadNotes();

        function saveNotes() {
            try {
                localStorage.setItem('zubeyde_guest_notes', JSON.stringify(notes));
            } catch {
                // Depolama dolu veya kapalıysa sessizce devam et
            }
        }

        function escapeHTML(str) {
            return str
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        function renderNotes() {
            const listEl = document.getElementById('notesList');
            listEl.innerHTML = notes.map((n) => {
                const moodLabel = moodMeta[n.mood] ? moodMeta[n.mood][currentLang] : moodMeta.explorer[currentLang];
                return `
                    <div class="sticky-note">
                        <div class="sticky-top">
                            <span class="sticky-author">${escapeHTML(n.name || (currentLang === 'tr' ? 'Misafir' : 'Guest'))}</span>
                            <span class="sticky-mood">${moodLabel}</span>
                        </div>
                        <div class="sticky-text">${escapeHTML(n.text)}</div>
                        <div class="sticky-time">${escapeHTML(n.time || '')}</div>
                    </div>
                `;
            }).join('');
        }

        // Baloncuk aç/kapat
        document.querySelectorAll('.bubble-box').forEach((box) => {
            const toggle = () => {
                const isOpen = box.classList.toggle('active');
                box.setAttribute('aria-expanded', isOpen ? 'true' : 'false');
            };

            box.addEventListener('click', toggle);
            box.addEventListener('keydown', (e) => {
                if (e.key === 'Enter' || e.key === ' ') {
                    e.preventDefault();
                    toggle();
                }
            });
        });

        // Günlük mod seçimi
        function updateMoodStatusText() {
            const label = moodMeta[currentMoodKey][currentLang];
            document.getElementById('moodStatus').textContent =
                currentLang === 'tr' ? `Seçili Mod: ${label}` : `Current Mood: ${label}`;
        }

        document.querySelectorAll('.mood-btn').forEach((btn) => {
            btn.addEventListener('click', () => {
                const mood = btn.getAttribute('data-mood');
                currentMoodKey = mood;
                document.body.className = `mood-${mood}`;
                document.querySelectorAll('.mood-btn').forEach((b) => b.classList.remove('active'));
                btn.classList.add('active');
                updateMoodStatusText();
            });
        });

        // E-posta tıklayınca hem kopyala hem bildirim göster
        document.getElementById('emailBtn').addEventListener('click', () => {
            if (navigator.clipboard) {
                navigator.clipboard.writeText('zu.ulusal@gmail.com');
            }
            const toast = document.getElementById('toastMsg');
            toast.textContent = currentLang === 'tr'
                ? '📋 zu.ulusal@gmail.com panoya kopyalandı!'
                : '📋 zu.ulusal@gmail.com copied to clipboard!';
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2600);
        });

        // Avatar ikonuna tıklayınca emoji değiştir
        const avatars = ['🌿', '🧭', '🎨', '✨', '🌸'];
        let avatarIdx = 0;
        document.getElementById('avatarIcon').addEventListener('click', (e) => {
            avatarIdx = (avatarIdx + 1) % avatars.length;
            e.target.textContent = avatars[avatarIdx];
        });

        // Yeni ilham sözü getir
        document.getElementById('newQuoteBtn').addEventListener('click', () => {
            quoteIndex = (quoteIndex + 1) % quotes.length;
            document.getElementById('quoteDisplay').textContent = quotes[quoteIndex][currentLang];
        });

        // Kısa not bırakma
        document.getElementById('noteForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const nameInput = document.getElementById('noteName');
            const msgInput = document.getElementById('noteMessage');
            const text = msgInput.value.trim();
            if (!text) return;

            const name = nameInput.value.trim() || (currentLang === 'tr' ? 'Misafir' : 'Guest');
            const nowTime = new Date().toLocaleTimeString(currentLang === 'tr' ? 'tr-TR' : 'en-US', {
                hour: '2-digit',
                minute: '2-digit'
            });

            notes.unshift({
                name,
                mood: currentMoodKey,
                text,
                time: nowTime
            });

            saveNotes();
            renderNotes();
            msgInput.value = '';

            const toast = document.getElementById('toastMsg');
            toast.textContent = currentLang === 'tr' ? '💌 Notun duvara eklendi!' : '💌 Your note was added!';
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2400);
        });

        // Türkçe / İngilizce geçiş
        function setLanguage(lang) {
            currentLang = lang;
            const langBtn = document.getElementById('langBtn');
            langBtn.textContent = currentLang === 'tr' ? '🇬🇧 English' : '🇹🇷 Türkçe';

            document.querySelectorAll('[data-tr][data-en]').forEach((el) => {
                el.textContent = el.getAttribute(`data-${currentLang}`);
            });

            document.getElementById('quoteDisplay').textContent = quotes[quoteIndex][currentLang];
            document.getElementById('noteName').placeholder =
                currentLang === 'tr' ? 'Adın veya rumuzun' : 'Your name or nickname';
            document.getElementById('noteMessage').placeholder =
                currentLang === 'tr' ? 'Kısa notun...' : 'Your short note...';
            document.getElementById('noteSubmitBtn').textContent =
                currentLang === 'tr' ? '📌 Not Bırak' : '📌 Post Note';

            updateMoodStatusText();
            renderNotes();
            document.documentElement.lang = currentLang;
        }

        document.getElementById('langBtn').addEventListener('click', () => {
            setLanguage(currentLang === 'tr' ? 'en' : 'tr');
        });

        // İlk açılışta notları çiz
        renderNotes();
    </script>
</body>
</html>
 
