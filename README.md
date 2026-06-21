<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cute Pastel Money Tracker 🌸</title>
    
    <!-- Import Retro & Cute Fonts supporting Thai and English -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@300..700&family=Itim&family=Mali:wght@300..700&display=swap" rel="stylesheet">

    <style>
        /* CSS Variables for Dynamic Color Theme Switcher */
        :root {
            --bg-color: #fff0f3;
            --primary-color: #ff758f;
            --primary-hover: #ff4f72;
            --accent-color: #fff5f7;
            --border-color: #ffccd5;
            --btn-text: #ffffff;
        }

        /* Base Cute Styling */
        body { 
            font-family: 'Itim', 'Mali', 'Fredoka', sans-serif; 
            font-size: 24px; 
            max-width: 600px; 
            margin: 20px auto; 
            padding: 20px; 
            background-color: var(--bg-color); 
            color: #4a3c31; /* Soft chocolate brown instead of solid black */
            transition: background-color 0.3s ease;
        }
        
        input, select, textarea, button {
            font-family: 'Itim', 'Mali', 'Fredoka', sans-serif;
            font-size: 20px;
        }

        /* Top Bar Layout (Themes & Languages) */
        .top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            background: white;
            padding: 12px 20px;
            border: 3px solid #4a3c31;
            border-radius: 20px;
            box-shadow: 4px 4px 0px #4a3c31;
        }

        /* Theme Selector Buttons */
        .theme-switcher {
            display: flex;
            gap: 12px;
        }
        .theme-dot {
            width: 26px;
            height: 26px;
            border-radius: 50%;
            border: 3px solid #4a3c31;
            cursor: pointer;
            outline: none;
            transition: transform 0.1s ease, box-shadow 0.1s ease;
        }
        .theme-dot:hover {
            transform: scale(1.15);
        }
        .theme-dot.active {
            transform: scale(1.2);
            box-shadow: inset 0px 0px 0px 2px white;
        }
        .pink-dot { background-color: #ff758f; }
        .blue-dot { background-color: #60a5fa; }
        .purple-dot { background-color: #a78bfa; }
        .yellow-dot { background-color: #fbbf24; }

        /* Language Switcher Buttons */
        .lang-switcher {
            display: flex;
            gap: 6px;
        }
        .lang-btn {
            font-size: 14px;
            padding: 5px 10px;
            border: 3px solid #4a3c31;
            border-radius: 12px;
            background-color: white;
            color: #4a3c31;
            cursor: pointer;
            box-shadow: 2px 2px 0px #4a3c31;
            font-weight: bold;
            transition: transform 0.1s, box-shadow 0.1s;
        }
        .lang-btn.active {
            background-color: var(--primary-color);
            color: var(--btn-text);
        }
        .lang-btn:active {
            transform: translate(2px, 2px);
            box-shadow: 0px 0px 0px #4a3c31;
        }

        h2 {
            text-align: center;
            color: var(--primary-color); 
            font-size: 32px;
            font-weight: bold;
            margin-top: 10px;
            margin-bottom: 30px;
            text-shadow: 2px 2px 0px #fff, 4px 4px 0px #4a3c31;
            transition: color 0.3s ease;
        }

        h3 {
            font-size: 22px;
            color: #6c5ce7; 
            margin-top: 0;
            margin-bottom: 15px;
        }

        /* Cute Fluffy Cards */
        .card { 
            background: white; 
            padding: 24px; 
            margin-bottom: 25px; 
            border: 3px solid #4a3c31;
            border-radius: 26px; 
            box-shadow: 5px 5px 0px #4a3c31; 
        }

        /* Summary Boxes */
        .summary-grid { 
            display: grid; 
            grid-template-columns: repeat(3, 1fr); 
            gap: 12px; 
            margin-bottom: 25px; 
        }
        .summary-box { 
            background: var(--accent-color); 
            padding: 12px; 
            text-align: center; 
            border: 3px solid #4a3c31;
            border-radius: 20px;
            box-shadow: 4px 4px 0px #4a3c31;
            transition: background-color 0.3s ease;
        }
        .summary-box h4 { 
            margin: 0 0 5px 0; 
            color: var(--primary-color); 
            font-size: 16px;
            transition: color 0.3s ease;
        }
        .summary-box p { 
            margin: 0; 
            font-weight: 600; 
            font-size: 1.15em; 
            color: #4a3c31;
        }

        /* Budget & Analysis Info Block */
        .budget-info, .analysis-box {
            background-color: #f0f7ff; 
            padding: 16px;
            border: 3px solid #4a3c31;
            border-radius: 20px;
            box-shadow: 3px 3px 0px #4a3c31;
            margin-top: 15px;
        }
        .analysis-box {
            background-color: var(--accent-color); 
            transition: background-color 0.3s ease;
        }
        .budget-info p, .analysis-box p {
            margin: 8px 0;
            display: flex;
            justify-content: space-between;
            font-size: 1em;
        }
        .budget-info p:first-child, .analysis-box p:first-child { margin-top: 0; }
        .budget-info p:last-child, .analysis-box p:last-child { margin-bottom: 0; }
        .budget-info span, .analysis-box span {
            font-weight: 600;
        }

        /* Bouncy Ratio Bar */
        .ratio-bar-container {
            width: 100%;
            height: 24px;
            border: 3px solid #4a3c31;
            border-radius: 12px;
            background: #ffccd5; 
            position: relative;
            margin-top: 10px;
            margin-bottom: 10px;
            overflow: hidden;
        }
        .ratio-bar-fill {
            height: 100%;
            background: #c7f9cc; 
            width: 50%; 
            transition: width 0.3s ease;
        }

        form { 
            display: flex; 
            flex-direction: column; 
            gap: 12px; 
        }
        
        input, select { 
            padding: 12px; 
            border: 3px solid #4a3c31; 
            border-radius: 16px;
            font-size: 1.1rem; 
            outline: none;
            background-color: #ffffff;
            color: #4a3c31;
        }
        input:focus, select:focus {
            background-color: #fffdf0; 
            border-color: var(--primary-color);
        }

        /* Bouncy Cute Buttons */
        button { 
            font-size: 18px;
            font-weight: bold;
            padding: 12px; 
            border: 3px solid #4a3c31; 
            border-radius: 16px;
            background-color: var(--primary-color); 
            color: var(--btn-text); 
            cursor: pointer; 
            box-shadow: 4px 4px 0px #4a3c31;
            transition: transform 0.1s ease, box-shadow 0.1s ease, background-color 0.3s ease, color 0.3s ease;
        }
        button:hover { 
            background-color: var(--primary-hover); 
        }
        button:active {
            transform: translate(3px, 3px);
            box-shadow: 1px 1px 0px #4a3c31;
        }

        /* Budget Form custom adjustments */
        .budget-form {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
        }
        .budget-form input {
            flex: 1;
        }
        .budget-form button {
            background-color: #6c5ce7;
            color: white;
            box-shadow: 4px 4px 0px #4a3c31;
        }
        .budget-form button:hover {
            background-color: #5b4bc4;
        }

        ul { 
            list-style: none; 
            padding: 0; 
            margin: 0;
        }
        
        /* Fluffy interactive List items */
        li { 
            background: #fafafa; 
            padding: 14px; 
            margin-bottom: 12px;
            border: 3px solid #4a3c31;
            border-radius: 18px;
            box-shadow: 4px 4px 0px #4a3c31;
            display: flex; 
            justify-content: space-between; 
            align-items: center;
            cursor: pointer; 
            transition: transform 0.1s, box-shadow 0.1s, background-color 0.2s;
        }
        li:hover { 
            background-color: #ffebeb; 
            text-decoration: line-through; 
            transform: translate(2px, 2px);
            box-shadow: 2px 2px 0px #4a3c31;
        }

        .expense { color: #ff4f72; font-weight: 600; }
        .income { color: #2ecc71; font-weight: 600; }
        .budget-good { color: #2ecc71; }
        .budget-over { color: #ff4f72; font-weight: bold; }
        .instruction { 
            font-size: 0.85rem; 
            color: #8f8f8f; 
            text-align: center; 
            margin-top: -10px; 
            margin-bottom: 15px; 
            font-size: 15px;
            line-height: 1.5;
        }

        /* Cute Toggles for Importance selection */
        .necessity-group {
            display: flex;
            gap: 10px;
            margin-bottom: 5px;
        }
        .necessity-btn {
            flex: 1;
            display: inline-block;
            cursor: pointer;
            text-align: center;
        }
        .necessity-btn input {
            display: none; 
        }
        .necessity-btn span {
            display: block;
            padding: 12px;
            border: 3px solid #4a3c31;
            border-radius: 16px;
            background-color: #fafafa;
            font-size: 16px;
            font-weight: bold;
            box-shadow: 3px 3px 0px #4a3c31;
            transition: transform 0.1s ease, box-shadow 0.1s ease, background-color 0.2s;
        }
        .necessity-btn input:checked + span {
            background-color: var(--border-color); 
            box-shadow: inset 2px 2px 0px rgba(0,0,0,0.1);
            transform: translate(1px, 1px);
        }

        /* Username Nameplate styling */
        .nameplate-container {
            text-align: center;
            margin-bottom: 15px;
        }
        #username-input {
            font-size: 16px;
            padding: 10px;
            text-align: center;
            border: 3px solid #4a3c31;
            border-radius: 16px;
            box-shadow: 3px 3px 0px #4a3c31;
            width: 60%;
            background-color: #fffdf0;
            outline: none;
            transition: border-color 0.3s;
        }
        #username-input:focus {
            background-color: #ffffff;
            border-color: var(--primary-color);
        }
    </style>
</head>
<body>

    <!-- Top Bar containing Theme and Language changers -->
    <div class="top-bar">
        <!-- Palette Color Theme switcher -->
        <div class="theme-switcher">
            <button class="theme-dot pink-dot" data-theme="pink" onclick="setTheme('pink')" title="Pink Theme"></button>
            <button class="theme-dot blue-dot" data-theme="blue" onclick="setTheme('blue')" title="Blue Theme"></button>
            <button class="theme-dot purple-dot" data-theme="purple" onclick="setTheme('purple')" title="Purple Theme"></button>
            <button class="theme-dot yellow-dot" data-theme="yellow" onclick="setTheme('yellow')" title="Yellow Theme"></button>
        </div>
        
        <!-- Language Switcher -->
        <div class="lang-switcher">
            <button id="lang-btn-th" class="lang-btn" onclick="setLanguage('th')">TH</button>
            <button id="lang-btn-en" class="lang-btn" onclick="setLanguage('en')">EN</button>
        </div>
    </div>

    <!-- Editable Nameplate Container -->
    <div class="nameplate-container">
        <input type="text" id="username-input" placeholder="Type Your Name" maxlength="15">
    </div>

    <!-- App Title with ID -->
    <h2 id="app-title">My Cute Pixel Money Tracker 🌸</h2>

    <!-- Summary Section (Net Balance) -->
    <div class="summary-grid">
        <div class="summary-box">
            <h4 id="label-today">Today</h4>
            <p id="total-day">฿0.00</p>
        </div>
        <div class="summary-box">
            <h4 id="label-week">This Week</h4>
            <p id="total-week">฿0.00</p>
        </div>
        <div class="summary-box">
            <h4 id="label-month">This Month</h4>
            <p id="total-month">฿0.00</p>
        </div>
    </div>

    <!-- Budget Planner Card -->
    <div class="card">
        <h3 id="label-budget-planner">Budget Planner 🎯</h3>
        <div class="budget-form">
            <input type="number" id="budget-input" step="0.01" placeholder="Set Weekly Budget (฿)">
            <button id="save-budget-btn">Set 🌟</button>
        </div>
        <div class="budget-info">
            <p><span id="daily-alloc-label">Average Daily Allocation:</span> <span id="daily-alloc">฿0.00</span></p>
            <p><span id="monthly-alloc-label">Monthly Total Limit (4 Weeks):</span> <span id="monthly-alloc">฿0.00</span></p>
            <p><span id="day-left-label">Today's Leftover Budget:</span> <span id="day-left">฿0.00</span></p>
            <p><span id="week-left-label">This Week's Leftover Budget:</span> <span id="week-left">฿0.00</span></p>
        </div>
    </div>

    <!-- Behavior Analysis Card -->
    <div class="card">
        <h3 id="label-analysis">Analysis 📊</h3>
        <div class="analysis-box">
            <p><span id="necess-total-label">📌 รายจ่ายจำเป็น:</span> <span id="necess-total" class="budget-good">฿0.00</span></p>
            <p><span id="luxury-total-label">🧸 รายจ่ายไม่จำเป็น:</span> <span id="luxury-total" class="budget-over">฿0.00</span></p>
            <div style="margin-top: 15px;">
                <p id="label-ratio-bar" style="font-size: 13px; margin-bottom: 5px;">อัตราส่วนรายจ่าย (จำเป็น vs ไม่จำเป็น):</p>
                <div class="ratio-bar-container">
                    <div id="ratio-bar-fill" class="ratio-bar-fill"></div>
                </div>
                <p id="label-color-guides" style="font-size: 0.8em; margin: 0; display: flex; justify-content: space-between;">
                    <span style="color: #2ecc71;">จำเป็น (สีเขียว)</span>
                    <span style="color: #ff4f72;">ไม่จำเป็น (สีแดง)</span>
                </p>
            </div>
        </div>
    </div>

    <!-- Input Form -->
    <div class="card">
        <h3 id="label-add-tx">Add Transaction</h3>
        <form id="tx-form">
            <input type="text" id="desc" placeholder="Description" required>
            <input type="number" id="amount" step="0.01" placeholder="Amount (฿)" required>
            <select id="type">
                <option value="expense" id="opt-expense">Expense 💸</option>
                <option value="income" id="opt-income">Income 💰</option>
            </select>
            
            <!-- Radio Buttons for Necessity (จำเป็น vs ไม่จำเป็น) -->
            <div id="label-necessity" style="font-size: 14px; margin-top: 5px; margin-bottom: 3px;">ความสำคัญ:</div>
            <div class="necessity-group">
                <label class="necessity-btn">
                    <input type="radio" name="necessity" value="necessary" checked>
                    <span id="span-necess">จำเป็น 📌</span>
                </label>
                <label class="necessity-btn">
                    <input type="radio" name="necessity" value="luxury">
                    <span id="span-luxury">ไม่จำเป็น 🧸</span>
                </label>
            </div>

            <input type="date" id="date" required>
            <button type="submit" id="save-tx-btn">Save Transaction ✨</button>
        </form>
    </div>

    <!-- Transaction List with Date History Filter -->
    <div class="card">
        <h3 id="label-recent-tx">Recent Transactions</h3>
        
        <!-- Retro Date History Filter -->
        <div style="display: flex; flex-direction: column; gap: 5px; margin-bottom: 15px;">
            <div id="label-filter" style="font-size: 14px; margin-bottom: 2px;">กรองย้อนหลัง:</div>
            <select id="history-filter">
                <option value="all" id="opt-filter-all">ทั้งหมด (All Time)</option>
                <option value="today" id="opt-filter-today">วันนี้ (Today)</option>
                <option value="week" id="opt-filter-week">สัปดาห์นี้ (This Week)</option>
                <option value="month" id="opt-filter-month">เดือนนี้ (This Month)</option>
                <option value="last-month" id="opt-filter-last-month">เดือนที่แล้ว (Last Month)</option>
            </select>
            <p style="font-size: 0.9em; margin: 5px 0 0 0; text-align: right; font-weight: bold;">
                <span id="filtered-total-label">Filtered Total:</span> <span id="filtered-total" style="color: #6c5ce7;">฿0.00</span>
            </p>
        </div>

        <p id="label-tip" class="instruction">(Tip: Click on a transaction to delete it)</p>
        <ul id="tx-list"></ul>
    </div>

    <!-- Backup & Restore Section -->
    <div class="card" style="border: 3px solid #4a3c31; background-color: #fff;">
        <h3 id="label-backup">สำรองข้อมูล / Backup 💾</h3>
        <p id="label-backup-desc" style="font-size: 0.85em; color: #666; margin-top: 0; margin-bottom: 15px;">
            ดาวน์โหลดหรือกู้คืนประวัติการเงินของคุณ เพื่อป้องกันข้อมูลสูญหาย
        </p>
        <div style="display: flex; gap: 10px;">
            <button id="backup-btn" style="flex: 1; background-color: #6c5ce7;">แบคอัพลงเครื่อง 📥</button>
            <button id="restore-trigger-btn" style="flex: 1; background-color: #2ecc71;">กู้คืนข้อมูล 📤</button>
        </div>
        <!-- Hidden input for file picking -->
        <input type="file" id="restore-file-input" accept=".json" style="display: none;">
    </div>

    <script>
        // Multi-language Dictionary Setup
        const i18n = {
            th: {
                appTitleDefault: "บันทึกเงินสุดคิ้วท์ 🌸",
                today: "วันนี้",
                thisWeek: "สัปดาห์นี้",
                thisMonth: "เดือนนี้",
                budgetPlanner: "วางแผนงบประมาณ 🎯",
                setWeeklyBudget: "ตั้งงบรายสัปดาห์ (฿)",
                setBtn: "ตั้งค่า 🌟",
                dailyAlloc: "ค่าเฉลี่ยต่อวัน:",
                monthlyAlloc: "งบประมาณรายเดือน (4 สัปดาห์):",
                dayLeft: "งบวันนี้ที่เหลืออยู่:",
                weekLeft: "งบสัปดาห์นี้ที่เหลืออยู่:",
                analysis: "วิเคราะห์พฤติกรรม 📊",
                necessTotal: "📌 รายจ่ายจำเป็น:",
                luxuryTotal: "🧸 รายจ่ายไม่จำเป็น:",
                ratioLabel: "อัตราส่วนรายจ่าย (จำเป็น vs ไม่จำเป็น):",
                ratioColorNecess: "จำเป็น (สีเขียว)",
                ratioColorLuxury: "ไม่จำเป็น (สีแดง)",
                addTx: "เพิ่มรายการ",
                descPlaceholder: "คำอธิบาย (เช่น ชานมไข่มุก, ค่าบีทีเอส)",
                amountPlaceholder: "จำนวนเงิน (฿)",
                expenseOpt: "รายจ่าย 💸",
                incomeOpt: "รายรับ 💰",
                necessityLabel: "ความสำคัญ:",
                necessityBtn: "จำเป็น 📌",
                luxuryBtn: "ไม่จำเป็น 🧸",
                saveTxBtn: "บันทึกรายการ ✨",
                recentTx: "รายการล่าสุด",
                filterLabel: "กรองย้อนหลัง:",
                filterAll: "ทั้งหมด (All Time)",
                filterToday: "วันนี้ (Today)",
                filterWeek: "สัปดาห์นี้ (This Week)",
                filterMonth: "เดือนนี้ (This Month)",
                filterLastMonth: "เดือนที่แล้ว (Last Month)",
                filterSumLabel: "ยอดรวมในฟิลเตอร์:",
                tipDelete: "(คำแนะนำ: คลิกรายการเพื่อลบ)",
                backupRestore: "สำรองข้อมูล / Backup 💾",
                backupDesc: "ดาวน์โหลดหรือกู้คืนประวัติการเงินของคุณ เพื่อป้องกันข้อมูลสูญหาย",
                backupBtn: "แบคอัพลงเครื่อง 📥",
                restoreBtn: "กู้คืนข้อมูล 📤",
                typeYourName: "พิมพ์ชื่อของคุณ",
                restoreSuccess: "กู้คืนประวัติและงบประมาณของคุณสำเร็จเรียบร้อย! 🎉",
                restoreError: "ไฟล์นี้ไม่ใช่ไฟล์ข้อมูลแบคอัพที่ถูกต้อง กรุณาตรวจสอบอีกครั้งครับ"
            },
            en: {
                appTitleDefault: "Cute Pastel Money Tracker 🌸",
                today: "Today",
                thisWeek: "This Week",
                thisMonth: "This Month",
                budgetPlanner: "Budget Planner 🎯",
                setWeeklyBudget: "Set Weekly Budget (฿)",
                setBtn: "Set 🌟",
                dailyAlloc: "Average Daily Allocation:",
                monthlyAlloc: "Monthly Total Limit (4 Weeks):",
                dayLeft: "Today's Leftover Budget:",
                weekLeft: "This Week's Leftover Budget:",
                analysis: "Analysis 📊",
                necessTotal: "📌 Necessary Expenses:",
                luxuryTotal: "🧸 Unnecessary Expenses:",
                ratioLabel: "Expense Ratio (Necessary vs Unnecessary):",
                ratioColorNecess: "Necessary (Green)",
                ratioColorLuxury: "Unnecessary (Red)",
                addTx: "Add Transaction",
                descPlaceholder: "Description (e.g., Boba tea, BTS)",
                amountPlaceholder: "Amount (฿)",
                expenseOpt: "Expense 💸",
                incomeOpt: "Income 💰",
                necessityLabel: "Necessity:",
                necessityBtn: "Necessary 📌",
                luxuryBtn: "Unnecessary 🧸",
                saveTxBtn: "Save Transaction ✨",
                recentTx: "Recent Transactions",
                filterLabel: "Filter History:",
                filterAll: "All Time",
                filterToday: "Today",
                filterWeek: "This Week",
                filterMonth: "This Month",
                filterLastMonth: "Last Month",
                filterSumLabel: "Filtered Total:",
                tipDelete: "(Tip: Click on a transaction to delete it)",
                backupRestore: "Backup & Restore 💾",
                backupDesc: "Download or restore your financial history to prevent data loss.",
                backupBtn: "Download Backup 📥",
                restoreBtn: "Upload Backup 📤",
                typeYourName: "Type Your Name",
                restoreSuccess: "History and budget successfully restored! 🎉",
                restoreError: "This is not a valid backup file. Please check again."
            }
        };

        // Pastel Themes Definition
        const themes = {
            pink: {
                bg: '#fff0f3',
                primary: '#ff758f',
                primaryHover: '#ff4f72',
                accent: '#fff5f7',
                border: '#ffccd5',
                btnText: '#ffffff'
            },
            blue: {
                bg: '#f0f7ff',
                primary: '#60a5fa',
                primaryHover: '#3b82f6',
                accent: '#f8fafc',
                border: '#bfdbfe',
                btnText: '#ffffff'
            },
            purple: {
                bg: '#faf5ff',
                primary: '#a78bfa',
                primaryHover: '#8b5cf6',
                accent: '#fdf4ff',
                border: '#ddd6fe',
                btnText: '#ffffff'
            },
            yellow: {
                bg: '#fffdf0',
                primary: '#fbbf24',
                primaryHover: '#f59e0b',
                accent: '#fefce8',
                border: '#fde68a',
                btnText: '#4a3c31' // darker text for contrast on yellow background
            }
        };

        // Load saved theme
        let activeTheme = "pink";
        try {
            const savedTheme = localStorage.getItem('theme');
            if (savedTheme && themes[savedTheme]) {
                activeTheme = savedTheme;
            }
        } catch (error) {
            activeTheme = "pink";
        }

        // Apply selected theme variables to Root CSS
        function applyTheme(themeKey) {
            activeTheme = themeKey;
            const theme = themes[themeKey] || themes.pink;
            document.documentElement.style.setProperty('--bg-color', theme.bg);
            document.documentElement.style.setProperty('--primary-color', theme.primary);
            document.documentElement.style.setProperty('--primary-hover', theme.primaryHover);
            document.documentElement.style.setProperty('--accent-color', theme.accent);
            document.documentElement.style.setProperty('--border-color', theme.border);
            document.documentElement.style.setProperty('--btn-text', theme.btnText);

            // Highlight the active dot
            document.querySelectorAll('.theme-dot').forEach(dot => {
                dot.classList.toggle('active', dot.dataset.theme === themeKey);
            });
        }

        function setTheme(themeKey) {
            try {
                localStorage.setItem('theme', themeKey);
            } catch (error) {
                console.warn("Could not save theme selection.");
            }
            applyTheme(themeKey);
        }

        // Load saved language (defaulting to Thai)
        let currentLang = "th";
        try {
            const savedLang = localStorage.getItem('lang');
            if (savedLang === 'en' || savedLang === 'th') {
                currentLang = savedLang;
            }
        } catch (error) {
            currentLang = "th";
        }

        // Apply selected language to static elements in the DOM
        function applyLanguage() {
            // Highlight active lang switcher button
            document.getElementById('lang-btn-th').classList.toggle('active', currentLang === 'th');
            document.getElementById('lang-btn-en').classList.toggle('active', currentLang === 'en');

            const trans = i18n[currentLang];

            // Input placeholders
            document.getElementById('username-input').placeholder = trans.typeYourName;
            document.getElementById('budget-input').placeholder = trans.setWeeklyBudget;
            document.getElementById('desc').placeholder = trans.descPlaceholder;
            document.getElementById('amount').placeholder = trans.amountPlaceholder;

            // Element texts
            document.getElementById('label-today').innerText = trans.today;
            document.getElementById('label-week').innerText = trans.thisWeek;
            document.getElementById('label-month').innerText = trans.thisMonth;

            document.getElementById('label-budget-planner').innerText = trans.budgetPlanner;
            document.getElementById('save-budget-btn').innerText = trans.setBtn;

            document.getElementById('label-analysis').innerText = trans.analysis;
            document.getElementById('label-ratio-bar').innerText = trans.ratioLabel;
            document.getElementById('label-color-guides').innerHTML = `
                <span style="color: #2ecc71;">${trans.ratioColorNecess}</span>
                <span style="color: #ff4f72;">${trans.ratioColorLuxury}</span>
            `;

            document.getElementById('label-add-tx').innerText = trans.addTx;
            document.getElementById('opt-expense').innerText = trans.expenseOpt;
            document.getElementById('opt-income').innerText = trans.incomeOpt;
            document.getElementById('label-necessity').innerText = trans.necessityLabel;
            document.getElementById('span-necess').innerText = trans.necessityBtn;
            document.getElementById('span-luxury').innerText = trans.luxuryBtn;
            document.getElementById('save-tx-btn').innerText = trans.saveTxBtn;

            document.getElementById('label-recent-tx').innerText = trans.recentTx;
            document.getElementById('label-filter').innerText = trans.filterLabel;
            
            document.getElementById('opt-filter-all').innerText = trans.filterAll;
            document.getElementById('opt-filter-today').innerText = trans.filterToday;
            document.getElementById('opt-filter-week').innerText = trans.filterWeek;
            document.getElementById('opt-filter-month').innerText = trans.filterMonth;
            document.getElementById('opt-filter-last-month').innerText = trans.filterLastMonth;

            document.getElementById('label-tip').innerText = trans.tipDelete;

            document.getElementById('label-backup').innerText = trans.backupRestore;
            document.getElementById('label-backup-desc').innerText = trans.backupDesc;
            document.getElementById('backup-btn').innerText = trans.backupBtn;
            document.getElementById('restore-trigger-btn').innerText = trans.restoreBtn;

            updateTitle();
            updateUI();
        }

        // Change current active language
        function setLanguage(lang) {
            currentLang = lang;
            try {
                localStorage.setItem('lang', lang);
            } catch (error) {
                console.warn("Could not save language selection.");
            }
            applyLanguage();
        }

        // Load transactions from LocalStorage safely
        let transactions = [];
        try {
            const savedData = localStorage.getItem('transactions');
            transactions = savedData ? JSON.parse(savedData) : [];
        } catch (error) {
            console.warn("Storage is blocked. Using temporary in-memory storage.");
            transactions = [];
        }

        // Load weekly budget safely
        let weeklyBudget = 0;
        try {
            const savedBudget = localStorage.getItem('weeklyBudget');
            weeklyBudget = savedBudget ? parseFloat(savedBudget) : 0;
        } catch (error) {
            weeklyBudget = 0;
        }

        // Load Username Logic
        const usernameInput = document.getElementById('username-input');
        const appTitle = document.getElementById('app-title');
        let username = "";
        try {
            username = localStorage.getItem('username') || "";
        } catch (error) {
            username = "";
        }

        usernameInput.value = username;

        function updateTitle() {
            const trans = i18n[currentLang];
            const currentName = usernameInput.value.trim();
            if (currentName) {
                appTitle.innerText = currentLang === 'th' 
                    ? `บันทึกเงินของ ${currentName} 🌸` 
                    : `${currentName}'s Money Tracker 🌸`;
            } else {
                appTitle.innerText = trans.appTitleDefault;
            }
        }

        usernameInput.addEventListener('input', () => {
            try {
                localStorage.setItem('username', usernameInput.value);
            } catch (error) {
                console.warn("Could not save username.");
            }
            updateTitle();
        });

        if (weeklyBudget > 0) {
            document.getElementById('budget-input').value = weeklyBudget;
        }

        function setDefaultDate() {
            const today = new Date();
            const year = today.getFullYear();
            const month = String(today.getMonth() + 1).padStart(2, '0');
            const day = String(today.getDate()).padStart(2, '0');
            document.getElementById('date').value = `${year}-${month}-${day}`;
        }
        
        setDefaultDate();

        const form = document.getElementById('tx-form');
        const txList = document.getElementById('tx-list');
        const budgetInput = document.getElementById('budget-input');
        const saveBudgetBtn = document.getElementById('save-budget-btn');
        const historyFilter = document.getElementById('history-filter');

        // Refresh lists when historical date filter changes
        historyFilter.addEventListener('change', updateUI);

        saveBudgetBtn.addEventListener('click', () => {
            const parsedVal = parseFloat(budgetInput.value);
            weeklyBudget = isNaN(parsedVal) || parsedVal < 0 ? 0 : parsedVal;
            
            try {
                localStorage.setItem('weeklyBudget', weeklyBudget);
            } catch (error) {
                console.warn("Could not save budget data.");
            }
            
            updateUI();
        });

        form.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const necessityVal = document.querySelector('input[name="necessity"]:checked').value;
            
            const newTx = {
                id: Date.now(),
                desc: document.getElementById('desc').value,
                amount: parseFloat(document.getElementById('amount').value),
                type: document.getElementById('type').value,
                date: document.getElementById('date').value,
                necessity: necessityVal // Saves either 'necessary' or 'luxury'
            };

            transactions.push(newTx);
            
            try {
                localStorage.setItem('transactions', JSON.stringify(transactions));
            } catch (error) {
                console.warn("Could not save transaction data.");
            }
            
            form.reset();
            setDefaultDate();
            
            // Reset Necessity switch back to Necessary default
            document.querySelector('input[name="necessity"][value="necessary"]').checked = true;
            
            updateUI();
        });

        function deleteTransaction(id) {
            transactions = transactions.filter(tx => tx.id !== id);
            
            try {
                localStorage.setItem('transactions', JSON.stringify(transactions));
            } catch (error) {
                console.warn("Could not save deletion.");
            }
            
            updateUI();
        }

        function updateUI() {
            txList.innerHTML = '';
            const trans = i18n[currentLang];
            
            // Net balance dashboards
            let dayTotal = 0, weekTotal = 0, monthTotal = 0;
            let dayExpenses = 0, weekExpenses = 0;

            // Behavior Analysis totals (expenses only)
            let necessTotal = 0;
            let luxuryTotal = 0;

            // Filtered list accumulation
            let filteredTotalSum = 0;

            const today = new Date();
            today.setHours(0,0,0,0);

            const oneWeekAgo = new Date();
            oneWeekAgo.setDate(today.getDate() - 7);

            // Fetch selected filter key
            const filterValue = historyFilter.value;

            transactions.forEach(tx => {
                const txDate = new Date(tx.date);
                txDate.setHours(0,0,0,0);
                
                const value = tx.type === 'expense' ? -tx.amount : tx.amount;
                const necessity = tx.necessity || 'necessary'; 

                // Dashboards Calculations
                if (txDate.getTime() === today.getTime()) {
                    dayTotal += value;
                    if (tx.type === 'expense') dayExpenses += tx.amount;
                }

                if (txDate >= oneWeekAgo && txDate <= today) {
                    weekTotal += value;
                    if (tx.type === 'expense') weekExpenses += tx.amount;
                }

                if (txDate.getMonth() === today.getMonth() && txDate.getFullYear() === today.getFullYear()) {
                    monthTotal += value;
                }

                // Behavioral Analysis Calculations (All Expenses)
                if (tx.type === 'expense') {
                    if (necessity === 'necessary') {
                        necessTotal += tx.amount;
                    } else {
                        luxuryTotal += tx.amount;
                    }
                }

                // Check filter constraints before drawing item in list
                let shouldShow = false;

                if (filterValue === 'all') {
                    shouldShow = true;
                } else if (filterValue === 'today' && txDate.getTime() === today.getTime()) {
                    shouldShow = true;
                } else if (filterValue === 'week' && txDate >= oneWeekAgo && txDate <= today) {
                    shouldShow = true;
                } else if (filterValue === 'month' && txDate.getMonth() === today.getMonth() && txDate.getFullYear() === today.getFullYear()) {
                    shouldShow = true;
                } else if (filterValue === 'last-month') {
                    const lastMonth = new Date();
                    lastMonth.setMonth(today.getMonth() - 1);
                    if (txDate.getMonth() === lastMonth.getMonth() && txDate.getFullYear() === lastMonth.getFullYear()) {
                        shouldShow = true;
                    }
                }

                if (shouldShow) {
                    filteredTotalSum += value;

                    const li = document.createElement('li');
                    li.title = "Click to delete";
                    
                    const necessityLabelText = necessity === 'luxury' ? trans.luxuryBtn : trans.necessityBtn;
                    const necessityTag = tx.type === 'expense' 
                        ? ` <small style="color: ${necessity === 'luxury' ? '#ff4f72' : '#2ecc71'};">(${necessityLabelText})</small>`
                        : '';

                    li.innerHTML = `
                        <span>${tx.desc}${necessityTag} <small style="color: #8f8f8f; margin-left: 5px;">(${tx.date})</small></span>
                        <span class="${tx.type}">${tx.type === 'expense' ? '-' : '+'}${tx.amount.toLocaleString('th-TH', { minimumFractionDigits: 2 })} ฿</span>
                    `;

                    li.addEventListener('click', () => {
                        const confirmPromptText = currentLang === 'th' 
                            ? `คุณแน่ใจหรือไม่ว่าต้องการลบรายการ "${tx.desc}"?`
                            : `Are you sure you want to delete "${tx.desc}"?`;
                            
                        const confirmDelete = confirm(confirmPromptText);
                        if (confirmDelete) {
                            deleteTransaction(tx.id);
                        }
                    });

                    txList.appendChild(li);
                }
            });

            // Update Dashboards UI
            document.getElementById('total-day').innerText = formatCurrency(dayTotal);
            document.getElementById('total-week').innerText = formatCurrency(weekTotal);
            document.getElementById('total-month').innerText = formatCurrency(monthTotal);

            // Update Budget Info UI labels & values
            document.getElementById('daily-alloc-label').innerText = trans.dailyAlloc;
            document.getElementById('monthly-alloc-label').innerText = trans.monthlyAlloc;
            document.getElementById('day-left-label').innerText = trans.dayLeft;
            document.getElementById('week-left-label').innerText = trans.weekLeft;

            const dailyAllocation = weeklyBudget / 7;
            const monthlyTotalLimit = weeklyBudget * 4;
            
            const todayLeftover = dailyAllocation - dayExpenses;
            const weekLeftover = weeklyBudget - weekExpenses;

            document.getElementById('daily-alloc').innerText = formatCurrency(dailyAllocation);
            document.getElementById('monthly-alloc').innerText = formatCurrency(monthlyTotalLimit);

            const dayLeftSpan = document.getElementById('day-left');
            dayLeftSpan.innerText = formatCurrency(todayLeftover);
            dayLeftSpan.className = todayLeftover >= 0 ? "budget-good" : "budget-over";

            const weekLeftSpan = document.getElementById('week-left');
            weekLeftSpan.innerText = formatCurrency(weekLeftover);
            weekLeftSpan.className = weekLeftover >= 0 ? "budget-good" : "budget-over";

            // Update Behavior Analysis UI labels & values
            document.getElementById('necess-total-label').innerText = trans.necessTotal;
            document.getElementById('luxury-total-label').innerText = trans.luxuryTotal;

            document.getElementById('necess-total').innerText = formatCurrency(necessTotal);
            document.getElementById('luxury-total').innerText = formatCurrency(luxuryTotal);

            const totalExpense = necessTotal + luxuryTotal;
            const fillPercent = totalExpense > 0 ? (necessTotal / totalExpense) * 100 : 50;
            document.getElementById('ratio-bar-fill').style.width = `${fillPercent}%`;

            // Update Dynamic Filter Total
            document.getElementById('filtered-total-label').innerText = trans.filterSumLabel;
            const filterTotalSpan = document.getElementById('filtered-total');
            filterTotalSpan.innerText = formatCurrency(filteredTotalSum);
            if (filteredTotalSum >= 0) {
                filterTotalSpan.style.color = '#2ecc71';
            } else {
                filterTotalSpan.style.color = '#ff4f72';
            }
        }

        function formatCurrency(value) {
            const prefix = value < 0 ? '-' : '';
            const formattedValue = Math.abs(value).toLocaleString('th-TH', { minimumFractionDigits: 2 });
            return `${prefix}฿${formattedValue}`;
        }

        // --- Backup & Restore Actions ---
        const backupBtn = document.getElementById('backup-btn');
        const restoreTriggerBtn = document.getElementById('restore-trigger-btn');
        const restoreFileInput = document.getElementById('restore-file-input');

        // Backup download
        backupBtn.addEventListener('click', () => {
            const backupPayload = {
                transactions: transactions,
                weeklyBudget: weeklyBudget,
                username: usernameInput.value
            };
            
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(backupPayload));
            const downloadAnchor = document.createElement('a');
            const cleanDate = new Date().toISOString().split('T')[0];
            
            downloadAnchor.setAttribute("href", dataStr);
            downloadAnchor.setAttribute("download", `money_tracker_backup_${cleanDate}.json`);
            document.body.appendChild(downloadAnchor);
            downloadAnchor.click();
            downloadAnchor.remove();
        });

        // Trigger file select window
        restoreTriggerBtn.addEventListener('click', () => {
            restoreFileInput.click();
        });

        // Process file restoration
        restoreFileInput.addEventListener('change', (e) => {
            const selectedFile = e.target.files[0];
            if (!selectedFile) return;

            const reader = new FileReader();
            reader.onload = function(event) {
                try {
                    const parsedData = JSON.parse(event.target.result);
                    
                    if (parsedData.transactions) {
                        transactions = parsedData.transactions;
                        localStorage.setItem('transactions', JSON.stringify(transactions));
                    }
                    if (parsedData.weeklyBudget !== undefined) {
                        weeklyBudget = parsedData.weeklyBudget;
                        localStorage.setItem('weeklyBudget', weeklyBudget);
                        document.getElementById('budget-input').value = weeklyBudget || '';
                    }
                    if (parsedData.username !== undefined) {
                        username = parsedData.username;
                        localStorage.setItem('username', username);
                        usernameInput.value = username;
                    }
                    
                    applyLanguage(); 
                    alert(i18n[currentLang].restoreSuccess);
                } catch (err) {
                    alert(i18n[currentLang].restoreError);
                }
            };
            reader.readAsText(selectedFile);
        });

        // Initialize theme and language bindings
        applyTheme(activeTheme);
        applyLanguage();
    </script>
</body>
</html>
