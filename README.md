<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CET Graduation Level – 41 Days Complete Study Schedule</title>
    <!-- Google Fonts: Poppins & Noto Sans Devanagari for crisp Hindi rendering -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;500;600;700&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #1e3a8a;
            --primary-light: #eff6ff;
            --secondary: #0f766e;
            --secondary-light: #f0fdfa;
            --accent: #d97706;
            --accent-light: #fffbeb;
            --danger: #b91c1c;
            --danger-light: #fef2f2;
            --bg-body: #f1f5f9;
            --bg-card: #ffffff;
            --text-main: #1e293b;
            --text-muted: #475569;
            --border-color: #cbd5e1;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.08), 0 2px 4px -2px rgba(0, 0, 0, 0.05);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Poppins', 'Noto Sans Devanagari', sans-serif;
            font-size: 18px;
            line-height: 1.7;
            background-color: var(--bg-body);
            color: var(--text-main);
            padding-bottom: 60px;
        }

        /* Header Section */
        header {
            background: linear-gradient(135deg, #1e3a8a 0%, #1d4ed8 50%, #0f766e 100%);
            color: #ffffff;
            padding: 45px 20px;
            text-align: center;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);
        }

        header h1 {
            font-size: 30px;
            font-weight: 700;
            margin-bottom: 10px;
            letter-spacing: 0.5px;
        }

        header p {
            font-size: 18px;
            opacity: 0.95;
            max-width: 850px;
            margin: 0 auto 25px auto;
        }

        .badge-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 12px;
            max-width: 900px;
            margin: 0 auto;
        }

        .hero-badge {
            background: rgba(255, 255, 255, 0.18);
            backdrop-filter: blur(6px);
            border: 1px solid rgba(255, 255, 255, 0.3);
            padding: 8px 18px;
            border-radius: 50px;
            font-size: 16px;
            font-weight: 600;
        }

        /* Navigation Bar */
        nav {
            background: #ffffff;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            padding: 12px 15px;
            overflow-x: auto;
            white-space: nowrap;
            text-align: center;
        }

        nav a {
            display: inline-block;
            color: var(--primary);
            text-decoration: none;
            font-weight: 600;
            font-size: 16px;
            padding: 6px 14px;
            margin: 0 4px;
            border-radius: 8px;
            transition: all 0.2s ease;
            background: var(--primary-light);
        }

        nav a:hover {
            background: var(--primary);
            color: #ffffff;
        }

        /* Main Container */
        .container {
            max-width: 1180px;
            margin: 30px auto;
            padding: 0 18px;
        }

        /* Overview Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 18px;
            margin-bottom: 35px;
        }

        .stat-card {
            background: var(--bg-card);
            border-radius: 14px;
            padding: 20px;
            box-shadow: var(--shadow);
            border-top: 5px solid var(--primary);
            text-align: center;
        }

        .stat-card.green { border-top-color: var(--secondary); }
        .stat-card.amber { border-top-color: var(--accent); }
        .stat-card.red { border-top-color: var(--danger); }

        .stat-label {
            font-size: 16px;
            color: var(--text-muted);
            font-weight: 500;
        }

        .stat-value {
            font-size: 22px;
            font-weight: 700;
            color: var(--text-main);
            margin-top: 4px;
        }

        /* Section Card */
        .section-card {
            background: var(--bg-card);
            border-radius: 16px;
            padding: 28px;
            margin-bottom: 35px;
            box-shadow: var(--shadow);
            border: 1px solid #e2e8f0;
        }

        .section-title {
            font-size: 24px;
            font-weight: 700;
            color: var(--primary);
            margin-bottom: 12px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--primary-light);
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 10px;
        }

        .date-pill {
            background: var(--primary);
            color: #ffffff;
            font-size: 16px;
            padding: 4px 14px;
            border-radius: 20px;
            font-weight: 600;
        }

        .phase-header {
            background: var(--primary-light);
            border-left: 5px solid var(--primary);
            padding: 14px 18px;
            border-radius: 8px;
            margin: 28px 0 16px 0;
        }

        .phase-header h3 {
            font-size: 21px;
            color: var(--primary);
            margin-bottom: 4px;
        }

        .phase-header span {
            font-size: 16px;
            font-weight: 600;
            color: var(--secondary);
        }

        /* Tables */
        .table-responsive {
            width: 100%;
            overflow-x: auto;
            margin: 15px 0;
            border-radius: 10px;
            border: 1px solid var(--border-color);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            font-size: 18px;
        }

        th {
            background-color: var(--primary);
            color: #ffffff;
            font-weight: 600;
            padding: 14px 16px;
            white-space: nowrap;
        }

        td {
            padding: 14px 16px;
            border-bottom: 1px solid #e2e8f0;
            vertical-align: top;
        }

        tr:nth-child(even) td {
            background-color: #f8fafc;
        }

        tr:hover td {
            background-color: #eff6ff;
        }

        .date-col {
            font-weight: 700;
            color: var(--primary);
            white-space: nowrap;
            width: 120px;
        }

        /* Info & Highlight Boxes */
        .info-box {
            background: var(--secondary-light);
            border-left: 5px solid var(--secondary);
            padding: 16px 20px;
            border-radius: 8px;
            margin: 16px 0;
        }

        .info-box strong {
            color: var(--secondary);
        }

        .warning-box {
            background: var(--accent-light);
            border-left: 5px solid var(--accent);
            padding: 16px 20px;
            border-radius: 8px;
            margin: 16px 0;
        }

        .mcq-list {
            margin: 10px 0 10px 24px;
        }

        .mcq-list li {
            margin-bottom: 6px;
        }

        /* Revision Days Grid (9 Jan - 14 Jan) */
        .rev-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .rev-card {
            background: #f8fafc;
            border: 1px solid var(--border-color);
            border-top: 5px solid var(--secondary);
            border-radius: 12px;
            padding: 20px;
        }

        .rev-card.final-day {
            border-top-color: var(--accent);
            background: var(--accent-light);
        }

        .rev-card h4 {
            font-size: 20px;
            color: var(--primary);
            margin-bottom: 12px;
            padding-bottom: 8px;
            border-bottom: 1px solid #cbd5e1;
        }

        .rev-card ul {
            list-style: none;
        }

        .rev-card ul li {
            padding: 6px 0;
            border-bottom: 1px dashed #cbd5e1;
        }

        .rev-card ul li:last-child {
            border-bottom: none;
        }

        .time-tag {
            display: inline-block;
            background: var(--primary-light);
            color: var(--primary);
            font-weight: 600;
            padding: 2px 8px;
            border-radius: 6px;
            margin-right: 6px;
            font-size: 16px;
        }

        /* Rules List */
        .rules-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .rule-item {
            background: var(--primary-light);
            padding: 16px;
            border-radius: 10px;
            border-left: 4px solid var(--primary);
            font-weight: 500;
        }

        /* Mission Footer Card */
        .mission-box {
            background: linear-gradient(135deg, #0f766e 0%, #1e3a8a 100%);
            color: #ffffff;
            border-radius: 16px;
            padding: 32px;
            text-align: center;
            margin-top: 30px;
            box-shadow: var(--shadow);
        }

        .mission-box h2 {
            font-size: 26px;
            margin-bottom: 10px;
        }

        .mission-dates {
            display: inline-block;
            background: rgba(255,255,255,0.2);
            padding: 8px 24px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 20px;
            margin: 10px 0 16px 0;
        }

        @media (max-width: 768px) {
            header h1 { font-size: 24px; }
            .section-card { padding: 18px; }
            .rev-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <h1>CET Graduation Level – Complete Study Schedule</h1>
        <p>आधिकारिक CET Graduation Level Syllabus PDF (पेज 15–23) के अनुसार व्यवस्थित 41 दिनों का संपूर्ण अध्ययन टाइम-टेबल (थ्योरी + MCQ + रिवीजन + मॉक टेस्ट)</p>
        <div class="badge-container">
            <span class="hero-badge">कुल दिन: 41 दिन</span>
            <span class="hero-badge">कुल अध्ययन: 328 घंटे</span>
            <span class="hero-badge">रोजाना पढ़ाई: 8 घंटे</span>
            <span class="hero-badge">परीक्षा पैटर्न: 150 प्रश्न / 300 अंक</span>
            <span class="hero-badge">नेगेटिव मार्किंग: 1/3 अंक</span>
        </div>
    </header>

    <!-- Quick Navigation -->
    <nav>
        <a href="#daily-routine">1. रोजाना का समय</a>
        <a href="#phase-1">Phase 1</a>
        <a href="#phase-2">Phase 2</a>
        <a href="#phase-3">Phase 3</a>
        <a href="#phase-4">Phase 4</a>
        <a href="#phase-5">Phase 5</a>
        <a href="#phase-6">Phase 6–8</a>
        <a href="#maths-schedule">3. गणित एवं रीजनिंग</a>
        <a href="#slot-3">4. 3–4 PM स्लॉट</a>
        <a href="#current-affairs">5. करंट अफेयर्स</a>
        <a href="#final-revision">6. अंतिम 6 दिन</a>
        <a href="#mock-tests">7 & 8. मॉक टेस्ट</a>
        <a href="#rules">9. तैयारी के नियम</a>
    </nav>

    <div class="container">

        <!-- Key Dates & Exam Overview Cards -->
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-label">तैयारी शुरू</div>
                <div class="stat-value">5 दिसंबर 2026</div>
            </div>
            <div class="stat-card green">
                <div class="stat-label">अंतिम पढ़ाई</div>
                <div class="stat-value">14 जनवरी 2027</div>
            </div>
            <div class="stat-card amber">
                <div class="stat-label">परीक्षा की तारीख</div>
                <div class="stat-value">15 जनवरी 2027</div>
            </div>
            <div class="stat-card red">
                <div class="stat-label">प्रश्नों का प्रकार</div>
                <div class="stat-value">सभी MCQ (1/3 -ve)</div>
            </div>
        </div>

        <!-- Section 1: Daily Fixed Routine -->
        <section id="daily-routine" class="section-card">
            <h2 class="section-title">
                <span>1. रोजाना का निश्चित समय (Daily Routine)</span>
                <span class="date-pill">कुल 8 घंटे प्रतिदिन</span>
            </h2>
            <p>हर दिन इसी समय के अनुसार पढ़ना है। केवल विषय और टॉपिक बदलेंगे।</p>
            
            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>समय</th>
                            <th>क्या पढ़ना है</th>
                            <th>अवधि</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">7:00–9:00 AM</td>
                            <td>मुख्य विषय की थ्योरी</td>
                            <td><strong>2 घंटे</strong></td>
                        </tr>
                        <tr>
                            <td class="date-col">9:00–10:00 AM</td>
                            <td>मुख्य विषय के MCQ</td>
                            <td><strong>1 घंटा</strong></td>
                        </tr>
                        <tr>
                            <td class="date-col">10:30–12:00 PM</td>
                            <td>दूसरा विषय थ्योरी</td>
                            <td><strong>1.5 घंटे</strong></td>
                        </tr>
                        <tr>
                            <td class="date-col">12:00–1:00 PM</td>
                            <td>दूसरे विषय के MCQ</td>
                            <td><strong>1 घंटा</strong></td>
                        </tr>
                        <tr>
                            <td class="date-col">2:00–3:00 PM</td>
                            <td>गणित एवं रीजनिंग</td>
                            <td><strong>1 घंटा</strong></td>
                        </tr>
                        <tr>
                            <td class="date-col">3:00–4:00 PM</td>
                            <td>भाषा / विज्ञान / कंप्यूटर / स्वास्थ्य</td>
                            <td><strong>1 घंटा</strong></td>
                        </tr>
                        <tr>
                            <td class="date-col">4:00–4:30 PM</td>
                            <td>करंट अफेयर्स एवं रिवीजन</td>
                            <td><strong>30 मिनट</strong></td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div class="info-box">
                <strong>ब्रेक टाइम:</strong> सुबह <strong>10:00–10:30 AM</strong> और दोपहर <strong>1:00–2:00 PM</strong> आराम एवं भोजन का समय रहेगा।
            </div>
        </section>

        <!-- Section 2: Phase-wise 41 Days Schedule -->
        <section class="section-card">
            <h2 class="section-title">
                <span>2. तारीख के अनुसार पूरा 41 दिनों का शेड्यूल</span>
                <span class="date-pill">5 Dec – 8 Jan (पहली पढ़ाई)</span>
            </h2>

            <!-- Phase 1 -->
            <div id="phase-1" class="phase-header">
                <h3>Phase 1 – राजस्थान इतिहास एवं संस्कृति</h3>
                <span>5 दिसंबर – 11 दिसंबर | लक्ष्य: राजस्थान इतिहास, कला, संस्कृति, साहित्य और परंपराओं को पूरा करना</span>
            </div>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>7–9 AM: थ्योरी (मुख्य विषय)</th>
                            <th>10:30–12 PM: दूसरा विषय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">5 Dec</td>
                            <td>प्राचीन सभ्यताएँ: कालीबंगा, आहड़, गणेश्वर, बालाथल, बैराठ</td>
                            <td>सामान्य हिंदी: संज्ञा, सर्वनाम, विशेषण</td>
                        </tr>
                        <tr>
                            <td class="date-col">6 Dec</td>
                            <td>राजस्थान के प्रमुख शासक, राजवंश एवं ऐतिहासिक घटनाएँ</td>
                            <td>English: Articles, Determiners, Tense</td>
                        </tr>
                        <tr>
                            <td class="date-col">7 Dec</td>
                            <td>शासकों की प्रशासनिक एवं राजस्व व्यवस्था</td>
                            <td>गणित: वर्ग, वर्गमूल, घनमूल, LCM-HCF</td>
                        </tr>
                        <tr>
                            <td class="date-col">8 Dec</td>
                            <td>दुर्ग, स्मारक, स्थापत्य कला एवं चित्रकला</td>
                            <td>रीजनिंग: संख्या एवं अक्षर श्रृंखला</td>
                        </tr>
                        <tr>
                            <td class="date-col">9 Dec</td>
                            <td>राजस्थानी साहित्य, रचनाएँ एवं क्षेत्रीय बोलियाँ</td>
                            <td>हिंदी: संधि, संधि विच्छेद, समास</td>
                        </tr>
                        <tr>
                            <td class="date-col">10 Dec</td>
                            <td>मेले, त्योहार, लोक संगीत, लोक नृत्य एवं हस्तशिल्प</td>
                            <td>English: Synonyms, Antonyms, One Word</td>
                        </tr>
                        <tr>
                            <td class="date-col">11 Dec</td>
                            <td>धार्मिक आंदोलन, संत, लोकदेवता एवं ऐतिहासिक स्थल</td>
                            <td>कंप्यूटर: विशेषताएँ, उपयोग, कंप्यूटर संगठन</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div class="info-box">
                <ul class="mcq-list">
                    <li><strong>हर दिन 9–10 बजे:</strong> उसी दिन के राजस्थान इतिहास या संस्कृति के 40–50 MCQ।</li>
                    <li><strong>12–1 बजे:</strong> दूसरे विषय के 30–40 MCQ।</li>
                    <li><strong>2–3 बजे गणित/रीजनिंग:</strong> संबंधित दिन का निर्धारित टॉपिक नीचे दिए गणित कैलेंडर से पढ़ें।</li>
                    <li><strong>3–4 बजे:</strong> संबंधित दिन का भाषा या कंप्यूटर अभ्यास।</li>
                </ul>
            </div>

            <!-- Phase 2 -->
            <div id="phase-2" class="phase-header">
                <h3>Phase 2 – भारत का इतिहास एवं स्वतंत्रता आंदोलन</h3>
                <span>12 दिसंबर – 15 दिसंबर</span>
            </div>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>7–9 AM: थ्योरी</th>
                            <th>10:30–12 PM: दूसरा विषय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">12 Dec</td>
                            <td>भारतीय इतिहास की महत्वपूर्ण घटनाएँ</td>
                            <td>गणित: प्रतिशत एवं औसत</td>
                        </tr>
                        <tr>
                            <td class="date-col">13 Dec</td>
                            <td>19वीं–20वीं सदी के सामाजिक एवं धार्मिक सुधार आंदोलन</td>
                            <td>हिंदी: उपसर्ग, प्रत्यय, विलोम एवं पर्यायवाची</td>
                        </tr>
                        <tr>
                            <td class="date-col">14 Dec</td>
                            <td>स्वतंत्रता आंदोलन के चरण, प्रमुख घटनाएँ एवं सेनानी</td>
                            <td>English: Voice एवं Narration</td>
                        </tr>
                        <tr>
                            <td class="date-col">15 Dec</td>
                            <td>राजस्थान में 1857, किसान एवं जनजातीय आंदोलन, राजनीतिक जागरण, प्रजामंडल एवं एकीकरण</td>
                            <td>कंप्यूटर: ऑपरेटिंग सिस्टम, इंटरनेट एवं ई-मेल</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <div class="info-box">
                <strong>इस चरण में MCQ विशेष:</strong> स्वतंत्रता सेनानी, आंदोलन, वर्ष, स्थान, सामाजिक सुधारक, राजस्थान के किसान आंदोलन एवं एकीकरण।
            </div>

            <!-- Phase 3 -->
            <div id="phase-3" class="phase-header">
                <h3>Phase 3 – राजस्थान एवं भारत का भूगोल</h3>
                <span>16 दिसंबर – 21 दिसंबर</span>
            </div>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>7–9 AM: थ्योरी</th>
                            <th>10:30–12 PM: दूसरा विषय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">16 Dec</td>
                            <td>राजस्थान की भूगर्भिक संरचना एवं भौतिक विभाग</td>
                            <td>भारत का भूगोल: पर्वत, पठार, मैदान एवं मरुस्थल</td>
                        </tr>
                        <tr>
                            <td class="date-col">17 Dec</td>
                            <td>राजस्थान की जलवायु, अपवाह तंत्र, नदियाँ एवं झीलें</td>
                            <td>भारत की जलवायु एवं मानसून</td>
                        </tr>
                        <tr>
                            <td class="date-col">18 Dec</td>
                            <td>राजस्थान के बाँध, तालाब एवं जल संरक्षण</td>
                            <td>भारत की नदियाँ, बाँध, झीलें एवं महासागर</td>
                        </tr>
                        <tr>
                            <td class="date-col">19 Dec</td>
                            <td>राजस्थान की मिट्टी, प्राकृतिक वनस्पति, वन्यजीव एवं अभयारण्य</td>
                            <td>भारत के वन्यजीव एवं अभयारण्य</td>
                        </tr>
                        <tr>
                            <td class="date-col">20 Dec</td>
                            <td>राजस्थान की रबी-खरीफ फसलें, खनिज एवं ऊर्जा संसाधन</td>
                            <td>भारत की प्रमुख फसलें, खनिज एवं ऊर्जा संसाधन</td>
                        </tr>
                        <tr>
                            <td class="date-col">21 Dec</td>
                            <td>राजस्थान की जनसंख्या, जनजातियाँ, पर्यटन एवं परिवहन</td>
                            <td>भारत की जनसंख्या, उद्योग, परिवहन, व्यापार, आपदा प्रबंधन एवं जलवायु परिवर्तन</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <div class="info-box">
                <strong>MCQ विशेष:</strong>
                <ul class="mcq-list">
                    <li>राजस्थान के जिले, नदियाँ, झीलें एवं बाँध।</li>
                    <li>अभयारण्य एवं राष्ट्रीय उद्यान।</li>
                    <li>खनिज एवं उत्पादन क्षेत्र।</li>
                    <li>जनजातियाँ।</li>
                    <li>भारत के पर्वत, नदियाँ एवं मानसून।</li>
                    <li>उद्योग एवं कृषि।</li>
                    <li>जलवायु परिवर्तन एवं आपदा प्रबंधन।</li>
                </ul>
            </div>

            <!-- Phase 4 -->
            <div id="phase-4" class="phase-header">
                <h3>Phase 4 – भारतीय संविधान एवं राजस्थान की राजनीति</h3>
                <span>22 दिसंबर – 26 दिसंबर</span>
            </div>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>7–9 AM: थ्योरी</th>
                            <th>10:30–12 PM: दूसरा विषय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">22 Dec</td>
                            <td>संविधान सभा, डॉ. अंबेडकर, संविधान की प्रकृति एवं प्रस्तावना</td>
                            <td>गणित: अनुपात-समानुपात एवं लाभ-हानि</td>
                        </tr>
                        <tr>
                            <td class="date-col">23 Dec</td>
                            <td>मौलिक अधिकार, नीति निदेशक तत्व एवं संघीय ढाँचा</td>
                            <td>हिंदी: शब्द शुद्धि, वाक्य शुद्धि</td>
                        </tr>
                        <tr>
                            <td class="date-col">24 Dec</td>
                            <td>संविधान संशोधन, आपातकाल एवं जनहित याचिका</td>
                            <td>English: Prepositions एवं Translation</td>
                        </tr>
                        <tr>
                            <td class="date-col">25 Dec</td>
                            <td>राष्ट्रपति, प्रधानमंत्री, मंत्रिपरिषद, संसद एवं सर्वोच्च न्यायालय</td>
                            <td>कंप्यूटर: RAM, ROM, फाइल सिस्टम, इनपुट-आउटपुट</td>
                        </tr>
                        <tr>
                            <td class="date-col">26 Dec</td>
                            <td>राष्ट्रीय आयोग एवं संस्थाएँ; राजस्थान के राज्यपाल, मुख्यमंत्री, विधानसभा, उच्च न्यायालय, RPSC, जिला प्रशासन, आयोग एवं पंचायती राज</td>
                            <td>गणित: साधारण एवं चक्रवृद्धि ब्याज</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <div class="info-box">
                <strong>MCQ विशेष:</strong> अनुच्छेद, मौलिक अधिकार, संवैधानिक संशोधन, आयोग, नियुक्तियाँ, कार्यकाल एवं राजस्थान की प्रशासनिक संस्थाएँ।
            </div>

            <!-- Phase 5 -->
            <div id="phase-5" class="phase-header">
                <h3>Phase 5 – भारत एवं राजस्थान की अर्थव्यवस्था</h3>
                <span>27 दिसंबर – 31 दिसंबर</span>
            </div>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>7–9 AM: थ्योरी</th>
                            <th>10:30–12 PM: दूसरा विषय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">27 Dec</td>
                            <td>बजट, बैंकिंग, लोक वित्त, GST एवं राष्ट्रीय आय</td>
                            <td>गणित: समय, चाल एवं दूरी</td>
                        </tr>
                        <tr>
                            <td class="date-col">28 Dec</td>
                            <td>आर्थिक वृद्धि, विकास, राजकोषीय एवं मौद्रिक नीति, सब्सिडी एवं PDS</td>
                            <td>हिंदी: अनेकार्थक शब्द, विराम चिह्न एवं पारिभाषिक शब्दावली</td>
                        </tr>
                        <tr>
                            <td class="date-col">29 Dec</td>
                            <td>ई-कॉमर्स, कृषि, उद्योग, सेवा एवं व्यापार क्षेत्र, हरित-श्वेत-नीली क्रांति</td>
                            <td>गणित: समय एवं कार्य</td>
                        </tr>
                        <tr>
                            <td class="date-col">30 Dec</td>
                            <td>पंचवर्षीय योजनाएँ, आर्थिक समस्याएँ, सुधार एवं उदारीकरण</td>
                            <td>English: Comprehension, Idioms एवं Phrases</td>
                        </tr>
                        <tr>
                            <td class="date-col">31 Dec</td>
                            <td>राजस्थान की फसलें, सिंचाई, नदी घाटी परियोजनाएँ, उद्योग, हस्तकला एवं निर्यात</td>
                            <td>राजस्थान की गरीबी, बेरोजगारी, योजनाएँ, सामाजिक न्याय, सहकारी आंदोलन, MGNREGA एवं VB-G RAM G</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <div class="info-box">
                <strong>इस चरण के MCQ:</strong> बजट, बैंकिंग, GST, आर्थिक क्रांतियाँ, पंचवर्षीय योजनाएँ, राजस्थान के उद्योग, योजनाएँ, परियोजनाएँ एवं वित्तीय संस्थाएँ।
            </div>

            <!-- Phase 6 -->
            <div id="phase-6" class="phase-header">
                <h3>Phase 6 – विज्ञान एवं प्रौद्योगिकी</h3>
                <span>1 जनवरी – 4 जनवरी</span>
            </div>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>7–9 AM: थ्योरी</th>
                            <th>10:30–12 PM: दूसरा विषय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">1 Jan</td>
                            <td>भौतिक एवं रासायनिक परिवर्तन, अम्ल, क्षार एवं लवण</td>
                            <td>कंप्यूटर: MS Word एवं MS Excel</td>
                        </tr>
                        <tr>
                            <td class="date-col">2 Jan</td>
                            <td>विद्युत धारा, ऊष्मा, कार्य एवं ऊर्जा</td>
                            <td>हिंदी: मुहावरे, लोकोक्तियाँ एवं एक शब्द</td>
                        </tr>
                        <tr>
                            <td class="date-col">3 Jan</td>
                            <td>आहार, पोषण, रक्त समूह, Rh फैक्टर एवं स्वास्थ्य देखभाल</td>
                            <td>English: Official एवं Technical Terms, Letter Structure</td>
                        </tr>
                        <tr>
                            <td class="date-col">4 Jan</td>
                            <td>संक्रामक, असंक्रामक एवं पशुजन्य रोग; पर्यावरणीय परिवर्तन एवं प्रभाव</td>
                            <td>कंप्यूटर: MS PowerPoint एवं साइबर सुरक्षा</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <!-- Phase 7 -->
            <div class="phase-header">
                <h3>Phase 7 – विज्ञान के शेष टॉपिक्स एवं जन स्वास्थ्य</h3>
                <span>5 जनवरी – 6 जनवरी</span>
            </div>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>7–9 AM: थ्योरी</th>
                            <th>10:30–12 PM: दूसरा विषय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">5 Jan</td>
                            <td>जैव विविधता, प्राकृतिक संसाधन संरक्षण, सतत विकास, पौधों एवं जानवरों का आर्थिक महत्व</td>
                            <td>जन स्वास्थ्य: प्राथमिक चिकित्सा एवं CPR</td>
                        </tr>
                        <tr>
                            <td class="date-col">6 Jan</td>
                            <td>राजस्थान के संदर्भ में कृषि, उद्यान, वानिकी, पशुपालन, ICT, रक्षा, अंतरिक्ष, उपग्रह एवं विज्ञान विकास</td>
                            <td>जन स्वास्थ्य: नशीले पदार्थ, बचाव, शारीरिक एवं मानसिक फिटनेस, सोशल मीडिया की लत</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <!-- Phase 8 -->
            <div class="phase-header">
                <h3>Phase 8 – सभी विषयों के शेष टॉपिक्स एवं पहली पढ़ाई की समाप्ति</h3>
                <span>7 जनवरी – 8 जनवरी</span>
            </div>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>7–9 AM: थ्योरी एवं अभ्यास</th>
                            <th>10:30–12 PM: दूसरा विषय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="date-col">7 Jan</td>
                            <td>गणित: द्विघात समीकरण, लघुगणक, ज्यामिति, त्रिकोणमिति, क्षेत्रफल, आयतन एवं आँकड़ों का चित्रात्मक निरूपण</td>
                            <td>हिंदी: राजभाषा की संवैधानिक स्थिति एवं कार्यालयी पत्र, आदेश, परिपत्र, अधिसूचना, अर्द्धशासकीय पत्र, निविदा एवं प्रेस विज्ञप्ति</td>
                        </tr>
                        <tr>
                            <td class="date-col">8 Jan</td>
                            <td>समसामयिक घटनाएँ, प्रसिद्ध व्यक्तित्व, राज्य एवं राष्ट्रीय कार्यक्रम, नीतियाँ, मौलिक कर्तव्य, नैतिक मूल्य एवं राजस्थान सार्वजनिक परीक्षा अधिनियम 2022</td>
                            <td>English: पूरे Grammar का अभ्यास, Translation, Comprehension एवं Vocabulary रिवीजन</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div class="warning-box">
                <strong>महत्वपूर्ण लक्ष्य:</strong> 8 जनवरी तक आपकी पहली पढ़ाई पूरी होनी चाहिए।
            </div>
        </section>

        <!-- Section 3: Maths & Reasoning Schedule -->
        <section id="maths-schedule" class="section-card">
            <h2 class="section-title">
                <span>3. गणित एवं रीजनिंग का अलग डेट-वाइज शेड्यूल</span>
                <span class="date-pill">रोजाना 2:00–3:00 PM</span>
            </h2>
            <p>गणित को केवल कुछ दिनों में नहीं पढ़ना है। हर दिन एक घंटा देना है।</p>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>गणित एवं रीजनिंग का टॉपिक</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td class="date-col">5 Dec</td><td>पूर्ण संख्याओं का वर्ग, वर्गमूल एवं घनमूल</td></tr>
                        <tr><td class="date-col">6 Dec</td><td>संख्या श्रृंखला एवं अक्षर श्रृंखला</td></tr>
                        <tr><td class="date-col">7 Dec</td><td>गुणनखंड एवं द्विघात समीकरण</td></tr>
                        <tr><td class="date-col">8 Dec</td><td>रक्त संबंध एवं मानसिक योग्यता</td></tr>
                        <tr><td class="date-col">9 Dec</td><td>लघुगणक</td></tr>
                        <tr><td class="date-col">10 Dec</td><td>LCM एवं HCF</td></tr>
                        <tr><td class="date-col">11 Dec</td><td>घड़ी एवं कैलेंडर</td></tr>
                        <tr><td class="date-col">12 Dec</td><td>प्रतिशत</td></tr>
                        <tr><td class="date-col">13 Dec</td><td>औसत</td></tr>
                        <tr><td class="date-col">14 Dec</td><td>लाभ एवं हानि</td></tr>
                        <tr><td class="date-col">15 Dec</td><td>साधारण ब्याज</td></tr>
                        <tr><td class="date-col">16 Dec</td><td>चक्रवृद्धि ब्याज</td></tr>
                        <tr><td class="date-col">17 Dec</td><td>अनुपात एवं समानुपात</td></tr>
                        <tr><td class="date-col">18 Dec</td><td>समय एवं कार्य</td></tr>
                        <tr><td class="date-col">19 Dec</td><td>चाल, समय एवं दूरी</td></tr>
                        <tr><td class="date-col">20 Dec</td><td>कोण एवं रेखाएँ</td></tr>
                        <tr><td class="date-col">21 Dec</td><td>त्रिभुज की सर्वांगसमता एवं सरल रेखीय आकृतियाँ</td></tr>
                        <tr><td class="date-col">22 Dec</td><td>क्षेत्रफल: त्रिभुज एवं आयत</td></tr>
                        <tr><td class="date-col">23 Dec</td><td>वृत्त एवं दीर्घवृत्त का क्षेत्रफल</td></tr>
                        <tr><td class="date-col">24 Dec</td><td>गोला एवं बेलन का क्षेत्रफल</td></tr>
                        <tr><td class="date-col">25 Dec</td><td>घन, शंकु, गोला एवं बेलन का आयतन</td></tr>
                        <tr><td class="date-col">26 Dec</td><td>माध्य, माध्यिका एवं बहुलक</td></tr>
                        <tr><td class="date-col">27 Dec</td><td>ग्राफ, बार चार्ट एवं पाई चार्ट</td></tr>
                        <tr><td class="date-col">28 Dec</td><td>रेखा आलेख एवं डेटा विश्लेषण</td></tr>
                        <tr><td class="date-col">29 Dec</td><td>प्रतिशत, औसत एवं अनुपात का अभ्यास</td></tr>
                        <tr><td class="date-col">30 Dec</td><td>लाभ-हानि एवं ब्याज का अभ्यास</td></tr>
                        <tr><td class="date-col">31 Dec</td><td>समय-कार्य एवं चाल-दूरी का अभ्यास</td></tr>
                        <tr><td class="date-col">1 Jan</td><td>रक्त संबंध, संख्या एवं अक्षर श्रृंखला</td></tr>
                        <tr><td class="date-col">2 Jan</td><td>घड़ी, कैलेंडर एवं मानसिक योग्यता</td></tr>
                        <tr><td class="date-col">3 Jan</td><td>ज्यामिति एवं त्रिभुज</td></tr>
                        <tr><td class="date-col">4 Jan</td><td>क्षेत्रफल एवं आयतन</td></tr>
                        <tr><td class="date-col">5 Jan</td><td>त्रिकोणमितीय अनुपात</td></tr>
                        <tr><td class="date-col">6 Jan</td><td>ऊँचाई एवं दूरी की सामान्य समस्याएँ</td></tr>
                        <tr><td class="date-col">7 Jan</td><td>सभी गणितीय सूत्रों का रिवीजन</td></tr>
                        <tr><td class="date-col">8 Jan</td><td>गणित एवं रीजनिंग का मिश्रित टेस्ट</td></tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- Section 4: Third Slot 3:00-4:00 PM -->
        <section id="slot-3" class="section-card">
            <h2 class="section-title">
                <span>4. तीसरे स्लॉट 3:00–4:00 PM का पूरा शेड्यूल</span>
                <span class="date-pill">भाषा, विज्ञान, कंप्यूटर एवं स्वास्थ्य</span>
            </h2>
            <p>इस एक घंटे में भाषा, विज्ञान, कंप्यूटर और जन स्वास्थ्य को पूरा करेंगे।</p>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>विषय</th>
                            <th>पढ़ने का टॉपिक</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td class="date-col">5 Dec</td><td>हिंदी</td><td>संज्ञा, सर्वनाम एवं विशेषण MCQ</td></tr>
                        <tr><td class="date-col">6 Dec</td><td>अंग्रेजी</td><td>Articles एवं Tense MCQ</td></tr>
                        <tr><td class="date-col">7 Dec</td><td>हिंदी</td><td>संधि एवं समास MCQ</td></tr>
                        <tr><td class="date-col">8 Dec</td><td>अंग्रेजी</td><td>Voice एवं Narration MCQ</td></tr>
                        <tr><td class="date-col">9 Dec</td><td>हिंदी</td><td>उपसर्ग, प्रत्यय एवं शब्दावली</td></tr>
                        <tr><td class="date-col">10 Dec</td><td>अंग्रेजी</td><td>Synonyms, Antonyms एवं Idioms</td></tr>
                        <tr><td class="date-col">11 Dec</td><td>कंप्यूटर</td><td>बेसिक कंप्यूटर MCQ</td></tr>
                        <tr><td class="date-col">12 Dec</td><td>हिंदी</td><td>वाक्य एवं शब्द शुद्धि</td></tr>
                        <tr><td class="date-col">13 Dec</td><td>अंग्रेजी</td><td>Prepositions एवं Translation</td></tr>
                        <tr><td class="date-col">14 Dec</td><td>कंप्यूटर</td><td>Operating System एवं Internet</td></tr>
                        <tr><td class="date-col">15 Dec</td><td>हिंदी</td><td>मुहावरे एवं लोकोक्तियाँ</td></tr>
                        <tr><td class="date-col">16 Dec</td><td>अंग्रेजी</td><td>Comprehension एवं Vocabulary</td></tr>
                        <tr><td class="date-col">17 Dec</td><td>कंप्यूटर</td><td>RAM, ROM एवं Memory</td></tr>
                        <tr><td class="date-col">18 Dec</td><td>हिंदी</td><td>पारिभाषिक शब्दावली</td></tr>
                        <tr><td class="date-col">19 Dec</td><td>अंग्रेजी</td><td>Letter Structure</td></tr>
                        <tr><td class="date-col">20 Dec</td><td>कंप्यूटर</td><td>Input एवं Output Devices</td></tr>
                        <tr><td class="date-col">21 Dec</td><td>हिंदी</td><td>कार्यालयी शब्दावली</td></tr>
                        <tr><td class="date-col">22 Dec</td><td>अंग्रेजी</td><td>Grammar Practice</td></tr>
                        <tr><td class="date-col">23 Dec</td><td>कंप्यूटर</td><td>MS Word</td></tr>
                        <tr><td class="date-col">24 Dec</td><td>हिंदी</td><td>संधि, समास एवं व्याकरण रिवीजन</td></tr>
                        <tr><td class="date-col">25 Dec</td><td>अंग्रेजी</td><td>Voice एवं Narration Practice</td></tr>
                        <tr><td class="date-col">26 Dec</td><td>कंप्यूटर</td><td>MS Excel</td></tr>
                        <tr><td class="date-col">27 Dec</td><td>हिंदी</td><td>हिंदी मिश्रित टेस्ट</td></tr>
                        <tr><td class="date-col">28 Dec</td><td>अंग्रेजी</td><td>English Mixed Test</td></tr>
                        <tr><td class="date-col">29 Dec</td><td>कंप्यूटर</td><td>MS PowerPoint</td></tr>
                        <tr><td class="date-col">30 Dec</td><td>विज्ञान</td><td>भौतिक एवं रासायनिक परिवर्तन MCQ</td></tr>
                        <tr><td class="date-col">31 Dec</td><td>विज्ञान</td><td>अम्ल, क्षार एवं लवण MCQ</td></tr>
                        <tr><td class="date-col">1 Jan</td><td>कंप्यूटर</td><td>साइबर सुरक्षा</td></tr>
                        <tr><td class="date-col">2 Jan</td><td>कंप्यूटर</td><td>E-Services</td></tr>
                        <tr><td class="date-col">3 Jan</td><td>कंप्यूटर</td><td>Artificial Intelligence</td></tr>
                        <tr><td class="date-col">4 Jan</td><td>जन स्वास्थ्य</td><td>First Aid एवं CPR MCQ</td></tr>
                        <tr><td class="date-col">5 Jan</td><td>जन स्वास्थ्य</td><td>नशे के दुष्प्रभाव एवं बचाव</td></tr>
                        <tr><td class="date-col">6 Jan</td><td>जन स्वास्थ्य</td><td>फिटनेस एवं सोशल मीडिया स्वास्थ्य जोखिम</td></tr>
                        <tr><td class="date-col">7 Jan</td><td>हिंदी एवं अंग्रेजी</td><td>दोनों का मिश्रित टेस्ट</td></tr>
                        <tr><td class="date-col">8 Jan</td><td>कंप्यूटर एवं स्वास्थ्य</td><td>मिश्रित MCQ टेस्ट</td></tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- Section 5: Current Affairs -->
        <section id="current-affairs" class="section-card">
            <h2 class="section-title">
                <span>5. करंट अफेयर्स का पूरा शेड्यूल</span>
                <span class="date-pill">रोज 4:00–4:30 PM</span>
            </h2>
            <p>इस आधे घंटे में रोजाना ये चीजें पढ़नी हैं:</p>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>करंट अफेयर्स की प्राथमिकता</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td class="date-col">5–8 Dec</td><td>राजस्थान की प्रमुख घटनाएँ एवं योजनाएँ</td></tr>
                        <tr><td class="date-col">9–12 Dec</td><td>राष्ट्रीय घटनाएँ एवं सरकारी नीतियाँ</td></tr>
                        <tr><td class="date-col">13–16 Dec</td><td>खेलकूद एवं पुरस्कार</td></tr>
                        <tr><td class="date-col">17–20 Dec</td><td>नियुक्तियाँ एवं प्रसिद्ध व्यक्तित्व</td></tr>
                        <tr><td class="date-col">21–24 Dec</td><td>विज्ञान, तकनीक एवं अंतरिक्ष</td></tr>
                        <tr><td class="date-col">25–28 Dec</td><td>राजस्थान एवं भारत की अर्थव्यवस्था</td></tr>
                        <tr><td class="date-col">29–31 Dec</td><td>पर्यावरण एवं अंतरराष्ट्रीय घटनाएँ</td></tr>
                        <tr><td class="date-col">1–4 Jan</td><td>राजस्थान एवं राष्ट्रीय योजनाओं का रिवीजन</td></tr>
                        <tr><td class="date-col">5–8 Jan</td><td>महत्वपूर्ण दिवस, पुरस्कार, खेल एवं नियुक्तियाँ</td></tr>
                        <tr><td class="date-col">9–14 Jan</td><td>दिसंबर 2026 तक के महत्वपूर्ण घटनाक्रम का अंतिम रिवीजन और उपलब्ध जनवरी अपडेट</td></tr>
                    </tbody>
                </table>
            </div>
            <div class="info-box">
                <strong>दैनिक अभ्यास:</strong> इसके साथ रोजाना <strong>5–10 पुराने करंट अफेयर्स MCQ</strong> भी दोहराएँ।
            </div>
        </section>

        <!-- Section 6: Final 6 Days Revision & Mock Test -->
        <section id="final-revision" class="section-card">
            <h2 class="section-title">
                <span>6. अंतिम 6 दिनों का रिवीजन एवं मॉक टेस्ट शेड्यूल</span>
                <span class="date-pill">9 जनवरी – 14 जनवरी</span>
            </h2>
            <p>इन छह दिनों में आपकी रणनीति बदल जाएगी। अब नए अध्याय नहीं पढ़ने हैं। जो पढ़ लिया है उसे मजबूत करना है।</p>

            <div class="rev-grid">
                <!-- 9 Jan -->
                <div class="rev-card">
                    <h4>9 जनवरी – राजस्थान इतिहास एवं संस्कृति</h4>
                    <ul>
                        <li><span class="time-tag">7:00–9:00 AM</span> (2 घंटे) राजस्थान की सभ्यताएँ, शासक, दुर्ग, स्थापत्य, चित्रकला।</li>
                        <li><span class="time-tag">9:00–10:00 AM</span> 100 राजस्थान इतिहास MCQ।</li>
                        <li><span class="time-tag">10:30–12:00 PM</span> साहित्य, बोलियाँ, मेले, त्योहार, लोकदेवता, संत एवं लोकनृत्य।</li>
                        <li><span class="time-tag">12:00–1:00 PM</span> संस्कृति के 50 MCQ।</li>
                        <li><span class="time-tag">2:00–3:00 PM</span> राजस्थान इतिहास एवं संस्कृति का मिश्रित टेस्ट।</li>
                        <li><span class="time-tag">3:00–4:00 PM</span> गलत प्रश्नों का रिवीजन।</li>
                        <li><span class="time-tag">4:00–4:30 PM</span> करंट अफेयर्स रिवीजन।</li>
                    </ul>
                </div>

                <!-- 10 Jan -->
                <div class="rev-card">
                    <h4>10 जनवरी – राजस्थान एवं भारत भूगोल</h4>
                    <ul>
                        <li><span class="time-tag">7:00–9:00</span> राजस्थान भूगोल रिवीजन।</li>
                        <li><span class="time-tag">9:00–10:00</span> राजस्थान भूगोल MCQ।</li>
                        <li><span class="time-tag">10:30–12:00</span> भारत भूगोल रिवीजन।</li>
                        <li><span class="time-tag">12:00–1:00</span> भारत भूगोल MCQ।</li>
                        <li><span class="time-tag">2:00–3:00</span> गणित एवं रीजनिंग मिश्रित प्रश्न।</li>
                        <li><span class="time-tag">3:00–4:00</span> मानचित्र एवं गलत प्रश्नों का रिवीजन।</li>
                        <li><span class="time-tag">4:00–4:30</span> करंट अफेयर्स।</li>
                    </ul>
                </div>

                <!-- 11 Jan -->
                <div class="rev-card">
                    <h4>11 जनवरी – संविधान एवं अर्थव्यवस्था</h4>
                    <ul>
                        <li><span class="time-tag">7:00–9:00</span> भारतीय संविधान एवं राजस्थान राजनीति।</li>
                        <li><span class="time-tag">9:00–10:00</span> संविधान एवं राजनीति MCQ।</li>
                        <li><span class="time-tag">10:30–12:00</span> भारत एवं राजस्थान अर्थव्यवस्था।</li>
                        <li><span class="time-tag">12:00–1:00</span> अर्थव्यवस्था MCQ।</li>
                        <li><span class="time-tag">2:00–3:00</span> गणित अभ्यास।</li>
                        <li><span class="time-tag">3:00–4:00</span> योजनाएँ एवं संवैधानिक संस्थाएँ।</li>
                        <li><span class="time-tag">4:00–4:30</span> करंट अफेयर्स।</li>
                    </ul>
                </div>

                <!-- 12 Jan -->
                <div class="rev-card">
                    <h4>12 जनवरी – इतिहास एवं विज्ञान</h4>
                    <ul>
                        <li><span class="time-tag">7:00–9:00</span> भारतीय इतिहास एवं स्वतंत्रता आंदोलन।</li>
                        <li><span class="time-tag">9:00–10:00</span> इतिहास MCQ।</li>
                        <li><span class="time-tag">10:30–12:00</span> विज्ञान एवं प्रौद्योगिकी।</li>
                        <li><span class="time-tag">12:00–1:00</span> विज्ञान MCQ।</li>
                        <li><span class="time-tag">2:00–3:00</span> रीजनिंग एवं गणित।</li>
                        <li><span class="time-tag">3:00–4:00</span> जन स्वास्थ्य एवं पर्यावरण।</li>
                        <li><span class="time-tag">4:00–4:30</span> करंट अफेयर्स।</li>
                    </ul>
                </div>

                <!-- 13 Jan -->
                <div class="rev-card">
                    <h4>13 जनवरी – भाषा एवं कंप्यूटर</h4>
                    <ul>
                        <li><span class="time-tag">7:00–9:00</span> सामान्य हिंदी।</li>
                        <li><span class="time-tag">9:00–10:00</span> हिंदी MCQ।</li>
                        <li><span class="time-tag">10:30–12:00</span> सामान्य अंग्रेजी।</li>
                        <li><span class="time-tag">12:00–1:00</span> अंग्रेजी MCQ।</li>
                        <li><span class="time-tag">2:00–3:00</span> गणित एवं रीजनिंग।</li>
                        <li><span class="time-tag">3:00–4:00</span> कंप्यूटर एवं जन स्वास्थ्य MCQ।</li>
                        <li><span class="time-tag">4:00–4:30</span> करंट अफेयर्स।</li>
                    </ul>
                </div>

                <!-- 14 Jan -->
                <div class="rev-card final-day">
                    <h4>14 जनवरी – अंतिम दिन (Final Day)</h4>
                    <ul>
                        <li><span class="time-tag">7:00–9:00</span> राजस्थान GK के शॉर्ट नोट्स।</li>
                        <li><span class="time-tag">9:00–10:00</span> महत्वपूर्ण राजस्थान MCQ।</li>
                        <li><span class="time-tag">10:30–12:00</span> संविधान, अर्थव्यवस्था एवं विज्ञान के नोट्स।</li>
                        <li><span class="time-tag">12:00–1:00</span> महत्वपूर्ण मिश्रित MCQ।</li>
                        <li><span class="time-tag">2:00–3:00</span> गणित के सूत्र एवं रीजनिंग ट्रिक्स।</li>
                        <li><span class="time-tag">3:00–4:00</span> हिंदी, अंग्रेजी एवं कंप्यूटर के महत्वपूर्ण नियम।</li>
                        <li><span class="time-tag">4:00–4:30</span> हल्का करंट अफेयर्स रिवीजन।</li>
                    </ul>
                </div>
            </div>

            <div class="warning-box">
                <strong>विशेष ध्यान दें:</strong> 14 जनवरी को नया टॉपिक नहीं पढ़ना है और न ही कठिन मॉक टेस्ट देना है।
            </div>
        </section>

        <!-- Section 7 & 8: Mock Test Calendar & Mock Day Timetable -->
        <section id="mock-tests" class="section-card">
            <h2 class="section-title">
                <span>7. पूरे मॉक टेस्ट का कैलेंडर</span>
                <span class="date-pill">सेक्शनल + फुल मॉक</span>
            </h2>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>तारीख</th>
                            <th>टेस्ट</th>
                            <th>समय</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td class="date-col">13 Dec</td><td>राजस्थान इतिहास टेस्ट</td><td>1 घंटा</td></tr>
                        <tr><td class="date-col">20 Dec</td><td>राजस्थान भूगोल टेस्ट</td><td>1 घंटा</td></tr>
                        <tr><td class="date-col">27 Dec</td><td>संविधान एवं राजनीति टेस्ट</td><td>1 घंटा</td></tr>
                        <tr><td class="date-col">3 Jan</td><td>अर्थव्यवस्था एवं विज्ञान टेस्ट</td><td>1 घंटा</td></tr>
                        <tr><td class="date-col">8 Jan</td><td>सभी विषयों का पहला फुल मॉक</td><td><strong>3 घंटे</strong></td></tr>
                        <tr><td class="date-col">9 Jan</td><td>फुल मॉक 1</td><td><strong>3 घंटे</strong></td></tr>
                        <tr><td class="date-col">10 Jan</td><td>फुल मॉक 2</td><td><strong>3 घंटे</strong></td></tr>
                        <tr><td class="date-col">11 Jan</td><td>फुल मॉक 3</td><td><strong>3 घंटे</strong></td></tr>
                        <tr><td class="date-col">12 Jan</td><td>फुल मॉक 4</td><td><strong>3 घंटे</strong></td></tr>
                        <tr><td class="date-col">13 Jan</td><td>फुल मॉक 5</td><td><strong>3 घंटे</strong></td></tr>
                    </tbody>
                </table>
            </div>

            <div class="info-box">
                8 जनवरी को सामान्य पढ़ाई के अंतिम हिस्से की जगह मॉक टेस्ट रखें और उसके बाद गलतियों का विश्लेषण करें। 9–13 जनवरी के टेस्ट के दिनों में सामान्य टाइम-टेबल के स्थान पर 3 घंटे का टेस्ट और लगभग 2 घंटे का विश्लेषण रखें। शेष समय में निर्धारित विषयों का रिवीजन करें।
            </div>

            <h2 class="section-title" style="margin-top: 35px;">
                <span>8. मॉक टेस्ट वाले दिन का 8 घंटे का टाइम-टेबल</span>
                <span class="date-pill">फुल मॉक शेड्यूल</span>
            </h2>
            <p>फुल मॉक टेस्ट के दिनों में यह समय रखें:</p>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>समय</th>
                            <th>काम</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td class="date-col">7:00–10:00 AM</td><td>150 प्रश्नों का फुल मॉक</td></tr>
                        <tr><td class="date-col">10:30–12:00 PM</td><td>गलत प्रश्नों का विश्लेषण</td></tr>
                        <tr><td class="date-col">12:00–1:00 PM</td><td>कमजोर टॉपिक्स की थ्योरी</td></tr>
                        <tr><td class="date-col">2:00–3:00 PM</td><td>गणित एवं रीजनिंग</td></tr>
                        <tr><td class="date-col">3:00–4:00 PM</td><td>भाषा / कंप्यूटर / विज्ञान</td></tr>
                        <tr><td class="date-col">4:00–4:30 PM</td><td>करंट अफेयर्स</td></tr>
                    </tbody>
                </table>
            </div>
            <p>इस प्रकार फुल मॉक वाले दिन भी 8 घंटे पूरे होंगे।</p>
        </section>

        <!-- Section 9: Final Preparation Rules -->
        <section id="rules" class="section-card">
            <h2 class="section-title">
                <span>9. अंतिम तैयारी के नियम</span>
            </h2>

            <div class="rules-grid">
                <div class="rule-item">1. हर मुख्य विषय के बाद कम से कम 40–50 MCQ लगाएँ।</div>
                <div class="rule-item">2. रोजाना गलत प्रश्नों की कॉपी बनाएँ।</div>
                <div class="rule-item">3. राजस्थान GK का बार-बार रिवीजन करें।</div>
                <div class="rule-item">4. गणित और रीजनिंग का एक भी दिन खाली न छोड़ें।</div>
                <div class="rule-item">5. मॉक टेस्ट में 1/3 नेगेटिव मार्किंग का ध्यान रखें।</div>
                <div class="rule-item">6. किसी प्रश्न का उत्तर नहीं आता तो बिना सोचे-समझे अनुमान लगाने से बचें।</div>
            </div>

            <div class="warning-box" style="margin-top: 22px;">
                <strong>एक जरूरी स्पष्टता:</strong> PDF में विषयवार प्रश्नों की निश्चित संख्या नहीं दी गई है। इसलिए यह शेड्यूल पूरे निर्धारित पाठ्यक्रम को कवर करने की अध्ययन योजना है, प्रश्नों के संभावित वितरण का दावा नहीं।
            </div>
        </section>

        <!-- Mission Footer Card -->
        <div class="mission-box">
            <h2>आपका CET मिशन</h2>
            <div class="mission-dates">5 Dec → 15 Jan</div>
            <p><strong>लक्ष्य:</strong> पूरे सिलेबस की पढ़ाई + MCQ + रिवीजन + मॉक टेस्ट</p>
            <p style="margin-top: 10px; opacity: 0.95;">इस शेड्यूल को रोजाना फॉलो करना है। कोई दिन छूट जाए तो अगले दिन दो विषयों का बोझ डालने के बजाय छूटा हुआ टॉपिक रिवीजन स्लॉट में पूरा करें।</p>
            <p style="margin-top: 12px; font-weight: 600;">आगे हम इसी शेड्यूल के अनुसार प्रतिदिन पढ़ेंगे—सबसे पहले 5 दिसंबर का पूरा 8 घंटे का अध्ययन, फिर उसी दिन के टॉपिक के नोट्स और परीक्षा स्तर के MCQ।</p>
        </div>

    </div>

</body>
</html>
