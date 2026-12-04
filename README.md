<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>M-Shwari · Loan</title>
    <!-- Font Awesome 6 (free icons) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Google Font: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: #0b1a2b; /* deep navy backdrop for the "phone frame" */
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 16px;
        }

        /* realistic phone mockup container */
        .phone-frame {
            max-width: 420px;
            width: 100%;
            background: #f8fafc;
            border-radius: 44px;
            box-shadow: 0 30px 50px rgba(0, 0, 0, 0.6), 0 0 0 8px #1e2a3a, 0 0 0 12px #0f172a;
            overflow: hidden;
            transition: all 0.2s;
        }

        .app-screen {
            background: #ffffff;
            display: flex;
            flex-direction: column;
            min-height: 780px; /* typical phone aspect */
            border-radius: 36px;
            overflow-y: auto;
            scrollbar-width: none; /* firefox */
            -ms-overflow-style: none;
        }

        .app-screen::-webkit-scrollbar {
            display: none;
        }

        /* top status bar */
        .status-bar {
            display: flex;
            justify-content: space-between;
            padding: 14px 22px 8px 22px;
            background: #ffffff;
            font-size: 14px;
            font-weight: 600;
            color: #0f172a;
            letter-spacing: 0.2px;
        }

        .status-bar i {
            font-size: 13px;
            margin-left: 6px;
            color: #1e293b;
        }

        .time {
            font-weight: 500;
        }

        /* header */
        .app-header {
            padding: 8px 22px 16px 22px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .logo-icon {
            background: #0057b3; /* M-Shwari blue */
            color: white;
            width: 42px;
            height: 42px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            font-weight: 700;
            box-shadow: 0 6px 12px rgba(0, 87, 179, 0.2);
        }

        .logo-text {
            font-weight: 700;
            font-size: 20px;
            color: #0b2b4f;
            letter-spacing: -0.3px;
        }

        .logo-text span {
            color: #0057b3;
        }

        .profile-badge {
            background: #eef3fc;
            width: 44px;
            height: 44px;
            border-radius: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            color: #0057b3;
            border: 1.5px solid #d9e6ff;
        }

        /* main content */
        .content {
            padding: 0 22px 24px 22px;
            flex: 1;
        }

        /* balance card – realistic limelight */
        .balance-card {
            background: linear-gradient(135deg, #0057b3 0%, #003d82 100%);
            border-radius: 28px;
            padding: 24px 20px 20px 20px;
            color: white;
            margin-bottom: 24px;
            box-shadow: 0 15px 25px -8px rgba(0, 87, 179, 0.4);
            position: relative;
            overflow: hidden;
        }

        .balance-card::after {
            content: "⚡";
            font-size: 100px;
            position: absolute;
            right: -10px;
            bottom: -20px;
            opacity: 0.08;
            transform: rotate(15deg);
            pointer-events: none;
        }

        .balance-label {
            font-size: 15px;
            font-weight: 500;
            opacity: 0.85;
            letter-spacing: 0.2px;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .balance-label i {
            font-size: 16px;
        }

        .balance-amount {
            font-size: 40px;
            font-weight: 700;
            letter-spacing: -0.5px;
            line-height: 1.1;
            margin-bottom: 6px;
        }

        .balance-amount small {
            font-size: 18px;
            font-weight: 500;
            opacity: 0.8;
            margin-left: 4px;
        }

        .limit-row {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            font-weight: 500;
            margin-top: 14px;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
            padding-top: 14px;
        }

        .limit-row span:last-child {
            opacity: 0.9;
        }

        /* section title */
        .section-title {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 14px;
            font-weight: 600;
            color: #1e293b;
            font-size: 17px;
        }

        .section-title a {
            font-size: 14px;
            color: #0057b3;
            font-weight: 600;
            text-decoration: none;
        }

        /* quick loan stats */
        .stats-grid {
            display: flex;
            gap: 12px;
            margin-bottom: 28px;
        }

        .stat-item {
            background: #f1f6fe;
            flex: 1;
            border-radius: 18px;
            padding: 14px 12px;
            text-align: center;
            border: 1px solid #e0eaff;
        }

        .stat-label {
            font-size: 13px;
            color: #3b4e62;
            font-weight: 500;
            margin-bottom: 4px;
        }

        .stat-value {
            font-size: 18px;
            font-weight: 700;
            color: #003d82;
            letter-spacing: -0.2px;
        }

        .stat-value small {
            font-size: 12px;
            font-weight: 500;
            color: #0057b3;
        }

        /* loan slider section – interactive */
        .loan-calculator {
            background: #fafcff;
            border-radius: 26px;
            padding: 20px 18px;
            margin-bottom: 22px;
            border: 1px solid #e4edf9;
            box-shadow: 0 8px 18px -8px rgba(0, 0, 0, 0.05);
        }

        .calc-header {
            display: flex;
            justify-content: space-between;
            font-size: 15px;
            font-weight: 600;
            color: #1e2a3a;
            margin-bottom: 16px;
        }

        .calc-header i {
            color: #0057b3;
        }

        .loan-amount-display {
            font-size: 32px;
            font-weight: 700;
            color: #003d82;
            letter-spacing: -0.5px;
            margin-bottom: 8px;
        }

        .loan-amount-display small {
            font-size: 16px;
            font-weight: 500;
            color: #6b7c93;
        }

        input[type="range"] {
            width: 100%;
            height: 6px;
            -webkit-appearance: none;
            background: linear-gradient(90deg, #0057b3 0%, #0057b3 40%, #d9e6f5 40%, #d9e6f5 100%);
            border-radius: 10px;
            outline: none;
            margin: 16px 0 10px 0;
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 26px;
            height: 26px;
            background: #ffffff;
            border: 3px solid #0057b3;
            border-radius: 50%;
            box-shadow: 0 4px 10px rgba(0, 87, 179, 0.3);
            cursor: pointer;
            transition: 0.1s;
        }

        .range-labels {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            font-weight: 500;
            color: #54708f;
            margin-bottom: 18px;
        }

        .monthly-repayment {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: #e7f0ff;
            border-radius: 18px;
            padding: 12px 16px;
        }

        .monthly-label {
            font-size: 14px;
            font-weight: 500;
            color: #1e2a3a;
        }

        .monthly-label i {
            color: #0057b3;
            margin-right: 6px;
        }

        .monthly-value {
            font-size: 22px;
            font-weight: 700;
            color: #003d82;
            letter-spacing: -0.3px;
        }

        /* CTA button */
        .btn-primary {
            background: #0057b3;
            width: 100%;
            border: none;
            border-radius: 30px;
            padding: 18px 0;
            font-size: 17px;
            font-weight: 700;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            box-shadow: 0 12px 22px -8px rgba(0, 87, 179, 0.5);
            cursor: pointer;
            transition: all 0.15s ease;
            margin-bottom: 18px;
            letter-spacing: -0.2px;
            border: 1px solid #0057b3;
        }

        .btn-primary i {
            font-size: 18px;
        }

        .btn-primary:active {
            transform: scale(0.98);
            background: #004a9c;
            box-shadow: 0 6px 14px -6px #0057b3;
        }

        .btn-secondary {
            background: transparent;
            border: 1.5px solid #d0ddeb;
            border-radius: 30px;
            padding: 15px 0;
            font-weight: 600;
            font-size: 15px;
            color: #1e2a3a;
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            cursor: pointer;
            transition: 0.1s;
            margin-bottom: 8px;
        }

        .btn-secondary i {
            color: #0057b3;
        }

        .btn-secondary:active {
            background: #f0f4fb;
        }

        /* loan history snippet */
        .history-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 12px 0;
            border-bottom: 1px solid #edf2f9;
        }

        .history-item:last-child {
            border-bottom: none;
        }

        .history-left {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .history-icon {
            width: 44px;
            height: 44px;
            background: #eef5ff;
            border-radius: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #0057b3;
            font-size: 18px;
        }

        .history-details h4 {
            font-size: 15px;
            font-weight: 600;
            color: #0f172a;
            margin-bottom: 4px;
        }

        .history-details p {
            font-size: 12px;
            color: #68819e;
            font-weight: 500;
        }

        .history-amount {
            font-size: 15px;
            font-weight: 700;
            color: #0b2b4f;
        }

        .history-amount.paid {
            color: #12805c;
        }

        /* toast notification */
        .toast {
            visibility: hidden;
            min-width: 200px;
            background: #1e2a3a;
            color: #fff;
            text-align: center;
            border-radius: 40px;
            padding: 12px 22px;
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 14px;
            font-weight: 500;
            opacity: 0;
            transition: opacity 0.25s, visibility 0.25s;
            z-index: 999;
            box-shadow: 0 12px 22px rgba(0,0,0,0.3);
            white-space: nowrap;
        }

        .toast.show {
            visibility: visible;
            opacity: 1;
            bottom: 40px;
        }

        /* spacing */
        .spacer {
            height: 4px;
        }

        .divider {
            height: 1px;
            background: #eaf1fa;
            margin: 20px 0 12px 0;
        }

        /* scrollbar and touch */
        .app-screen {
            -webkit-overflow-scrolling: touch;
        }

        /* small tweaks */
        .limit-row i {
            margin-right: 6px;
        }

        .negative {
            color: #ffb3b3;
        }
    </style>
</head>
<body>
    <div class="phone-frame">
        <div class="app-screen" id="appScreen">
            <!-- status bar -->
            <div class="status-bar">
                <span class="time">9:41</span>
                <span>
                    <i class="fas fa-signal"></i>
                    <i class="fas fa-wifi"></i>
                    <i class="fas fa-battery-full"></i>
                </span>
            </div>

            <!-- header -->
            <div class="app-header">
                <div class="logo-area">
                    <div class="logo-icon">M</div>
                    <div class="logo-text">M-<span>Shwari</span></div>
                </div>
                <div class="profile-badge">
                    <i class="fas fa-user"></i>
                </div>
            </div>

            <!-- main content -->
            <div class="content">
                <!-- balance card -->
                <div class="balance-card">
                    <div class="balance-label">
                        <i class="fas fa-wallet"></i> Available limit
                    </div>
                    <div class="balance-amount" id="availableLimit">
                        KES 42,500 <small>00</small>
                    </div>
                    <div class="limit-row">
                        <span><i class="fas fa-circle-check"></i> Loan limit</span>
                        <span>KES 80,000</span>
                    </div>
                    <div class="limit-row">
                        <span><i class="fas fa-calendar-alt"></i> Next deduction</span>
                        <span>28 Jun 2025</span>
                    </div>
                </div>

                <!-- quick stats -->
                <div class="stats-grid">
                    <div class="stat-item">
                        <div class="stat-label">Interest (daily)</div>
                        <div class="stat-value">0.5<small>%</small></div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-label">Max tenure</div>
                        <div class="stat-value">30<small>days</small></div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-label">Fee</div>
                        <div class="stat-value">0<small>KES</small></div>
                    </div>
                </div>

                <!-- interactive loan calculator -->
                <div class="loan-calculator">
                    <div class="calc-header">
                        <span><i class="fas fa-coins"></i> Request loan</span>
                        <span id="loanTermDisplay">30 days</span>
                    </div>

                    <div class="loan-amount-display" id="loanAmountDisplay">
                        KES 15,000 <small>00</small>
                    </div>

                    <!-- slider min 500 max 42500 step 500 -->
                    <input type="range" id="loanSlider" min="500" max="42500" step="500" value="15000">

                    <div class="range-labels">
                        <span>KES 500</span>
                        <span>KES 42,500</span>
                    </div>

                    <div class="monthly-repayment">
                        <div class="monthly-label">
                            <i class="fas fa-calendar-week"></i> Repayment (30d)
                        </div>
                        <div class="monthly-value" id="repaymentValue">KES 15,225</div>
                    </div>
                </div>

                <!-- primary action -->
                <button class="btn-primary" id="requestLoanBtn">
                    <i class="fas fa-bolt"></i> Request loan
                </button>

                <!-- secondary actions -->
                <button class="btn-secondary" id="seeDetailsBtn">
                    <i class="fas fa-file-invoice"></i> Loan details & fees
                </button>

                <div class="divider"></div>

                <!-- recent activity -->
                <div class="section-title">
                    <span>Recent loans</span>
                    <a href="#" id="viewAllLink">View all</a>
                </div>

                <!-- history items (static) -->
                <div class="history-item">
                    <div class="history-left">
                        <div class="history-icon"><i class="fas fa-arrow-up"></i></div>
                        <div class="history-details">
                            <h4>Loan disbursed</h4>
                            <p>12 Jun 2025 · 15 days</p>
                        </div>
                    </div>
                    <div class="history-amount">KES 20,000</div>
                </div>
                <div class="history-item">
                    <div class="history-left">
                        <div class="history-icon"><i class="fas fa-check-circle"></i></div>
                        <div class="history-details">
                            <h4>Repayment</h4>
                            <p>05 Jun 2025 · auto-debit</p>
                        </div>
                    </div>
                    <div class="history-amount paid">- KES 8,250</div>
                </div>
                <div class="history-item">
                    <div class="history-left">
                        <div class="history-icon"><i class="fas fa-arrow-up"></i></div>
                        <div class="history-details">
                            <h4>Loan disbursed</h4>
                            <p>28 May 2025 · 30 days</p>
                        </div>
                    </div>
                    <div class="history-amount">KES 10,000</div>
                </div>

                <!-- subtle spacing -->
                <div class="spacer"></div>
            </div>
        </div>
    </div>

    <!-- toast -->
    <div id="toast" class="toast">Request submitted successfully!</div>

    <script>
        (function() {
            // DOM elements
            const slider = document.getElementById('loanSlider');
            const loanAmountDisplay = document.getElementById('loanAmountDisplay');
            const repaymentValue = document.getElementById('repaymentValue');
            const loanTermDisplay = document.getElementById('loanTermDisplay');
            const requestBtn = document.getElementById('requestLoanBtn');
            const detailsBtn = document.getElementById('seeDetailsBtn');
            const viewAllLink = document.getElementById('viewAllLink');
            const toast = document.getElementById('toast');

            // constants
            const DAILY_INTEREST_RATE = 0.005; // 0.5% daily
            const TERM_DAYS = 30; // fixed term for simplicity
            const MIN_LOAN =# MY-ONE-APP-MSHWARI-LOANS-