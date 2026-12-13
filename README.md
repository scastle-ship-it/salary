<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>給与計算アプリ</title>
    <style>
        :root {
            --primary: #007aff;
            --bg-color: #f2f2f7;
            --card-bg: #ffffff;
            --text-main: #1c1c1e;
            --text-sub: #8e8e93;
            --border: #e5e5ea;
            --sat-color: #007aff;
            --sun-color: #ff3b30;
            --header-bg: rgba(255, 255, 255, 0.95);
            --table-th-bg: #f8f8f8;
        }

        @media (prefers-color-scheme: dark) {
            :root {
                --primary: #0a84ff;
                --bg-color: #000000;
                --card-bg: #1c1c1e;
                --text-main: #f2f2f7;
                --text-sub: #98989f;
                --border: #38383a;
                --sat-color: #0a84ff;
                --sun-color: #ff453a;
                --header-bg: rgba(28, 28, 30, 0.95);
                --table-th-bg: #2c2c2e;
            }
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            margin: 0;
            padding: 0;
            padding-top: 140px;
            padding-bottom: 40px;
            transition: background-color 0.3s, color 0.3s;
        }

        .app-header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background: var(--header-bg);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--border);
            padding: 10px 15px;
            z-index: 1000;
            display: flex;
            flex-direction: column;
            gap: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .header-top-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .month-picker-container {
            position: relative;
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 6px 12px;
            display: flex;
            align-items: center;
            cursor: pointer;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }
        .month-picker-container input[type="month"] {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            opacity: 0;
            cursor: pointer;
            font-size: 18px;
        }
        .month-display-text {
            font-size: 15px;
            font-weight: bold;
            color: var(--primary);
            pointer-events: none;
        }

        .total-salary {
            font-size: 20px;
            font-weight: bold;
            color: var(--primary);
        }

        .header-bottom-row {
            display: flex;
            gap: 6px;
            align-items: center;
            justify-content: space-between;
        }

        .view-switch {
            display: flex;
            background: var(--border);
            border-radius: 8px;
            padding: 2px;
            flex: 2.2;
        }
        .view-switch label {
            flex: 1;
            text-align: center;
            padding: 5px 0;
            font-size: 11px;
            font-weight: bold;
            color: var(--text-sub);
            border-radius: 6px;
            cursor: pointer;
            transition: 0.2s;
        }
        .view-switch input { display: none; }
        .view-switch input:checked + label {
            background: var(--card-bg);
            color: var(--text-main);
            box-shadow: 0 1px 2px rgba(0,0,0,0.1);
        }

        .action-buttons-group {
            display: flex;
            gap: 4px;
            flex: 1.8;
        }
        .action-btn {
            flex: 1;
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 6px;
            padding: 4px 2px;
            font-size: 10px;
            font-weight: bold;
            color: var(--text-main);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 2px;
            white-space: nowrap;
        }

        .dropdown-panel {
            display: none;
            position: absolute;
            top: 100%;
            left: 10px;
            right: 10px;
            max-width: 100%;
            background: var(--card-bg);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 12px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.15);
            z-index: 1001;
            box-sizing: border-box;
            max-height: 80vh;
            overflow-y: auto;
        }
        .dropdown-panel.open { display: block; }

        .settings-section-title {
            font-size: 12px;
            font-weight: bold;
            color: var(--text-sub);
            margin-bottom: 8px;
            margin-top: 10px;
        }
        .settings-section-title:first-child { margin-top: 0; }

        .settings-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }
        .setting-item { display: flex; flex-direction: column; gap: 2px; margin-bottom: 4px; }
        .setting-item.full-width { grid-column: 1 / -1; }
        .setting-item label { font-size: 11px; color: var(--text-sub); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .setting-item input, .setting-item select {
            width: 100%;
            padding: 6px;
            border: 1px solid var(--border);
            border-radius: 6px;
            font-size: 13px;
            background: var(--bg-color);
            color: var(--text-main);
            outline: none;
            height: 32px;
        }
        .setting-item input:disabled {
            opacity: 0.4;
            cursor: not-allowed;
        }
        .setting-item input[type="number"] { text-align: right; font-size: 14px; }

        .loc-setting-row {
            display: flex;
            gap: 6px;
            align-items: center;
            margin-bottom: 6px;
        }
        .loc-setting-row input[type="text"] {
            flex: 1.3;
            padding: 6px 8px;
            border: 1px solid var(--border);
            border-radius: 6px;
            font-size: 13px;
            background: var(--bg-color);
            color: var(--text-main);
            outline: none;
            min-width: 0;
            height: 32px;
        }
        .loc-setting-row input[type="number"] {
            flex: 1;
            padding: 6px 8px;
            border: 1px solid var(--border);
            border-radius: 6px;
            font-size: 13px;
            background: var(--bg-color);
            color: var(--text-main);
            text-align: right;
            outline: none;
            min-width: 0;
            height: 32px;
        }
        .loc-del-btn {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text-sub);
            border-radius: 6px;
            width: 28px;
            height: 32px;
            font-size: 14px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }
        .loc-add-btn {
            width: 100%;
            padding: 6px;
            background: var(--bg-color);
            border: 1px dashed var(--border);
            border-radius: 6px;
            color: var(--primary);
            font-size: 12px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 2px;
        }

        .period-box {
            background: var(--bg-color);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 10px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .period-year-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }
        .period-year-row label {
            font-size: 12px;
            font-weight: bold;
            color: var(--text-main);
        }
        .period-year-select {
            padding: 6px 10px;
            border: 1px solid var(--border);
            border-radius: 6px;
            background: var(--card-bg);
            color: var(--primary);
            font-size: 13px;
            font-weight: bold;
            outline: none;
        }
        .period-inputs {
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .native-date-input {
            flex: 1;
            width: 100%;
            padding: 8px 2px;
            border: 1px solid var(--border);
            border-radius: 6px;
            background: var(--card-bg);
            color: var(--text-main);
            font-size: 12px;
            outline: none;
            text-align: center;
        }
        .period-result {
            font-size: 15px;
            font-weight: bold;
            color: var(--primary);
            text-align: right;
        }

        /* --- 明細モーダル用スタイル --- */
        .payslip-modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 2000;
            justify-content: center;
            align-items: center;
            padding: 15px;
        }
        .payslip-modal.open { display: flex; }
        .payslip-content {
            background: #fff;
            color: #333;
            width: 100%;
            max-width: 440px;
            border-radius: 12px;
            padding: 18px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            max-height: 90vh;
            overflow-y: auto;
            border: 2px solid #555;
        }
        .payslip-header-title {
            text-align: center;
            font-size: 18px;
            font-weight: bold;
            color: #444;
            border-bottom: 2px solid #444;
            padding-bottom: 6px;
            margin-bottom: 10px;
            letter-spacing: 2px;
        }
        .payslip-sub-row {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            margin-bottom: 8px;
            font-weight: bold;
        }
        .payslip-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 11px;
            margin-top: 10px;
            border: 1.5px solid #444;
        }
        .payslip-table th, .payslip-table td {
            border: 1px solid #444;
            padding: 5px 6px;
        }
        .payslip-table th {
            background: #f0f0f0;
            text-align: center;
        }
        .payslip-loc-cell {
            background: #fafafa;
            text-align: center;
            font-weight: bold;
            white-space: nowrap;
            width: 64px;
        }
        .payslip-close-btn {
            display: block;
            width: 100%;
            margin-top: 15px;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 8px;
            padding: 10px;
            font-size: 14px;
            font-weight: bold;
            cursor: pointer;
            text-align: center;
        }

        /* --- バックアップモーダル用スタイル --- */
        .backup-modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.55);
            z-index: 2100;
            justify-content: center;
            align-items: center;
            padding: 15px;
        }
        .backup-modal.open { display: flex; }
        .backup-content {
            background: var(--card-bg);
            color: var(--text-main);
            width: 100%;
            max-width: 420px;
            border-radius: 14px;
            padding: 18px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            border: 1px solid var(--border);
        }
        .backup-title {
            font-size: 16px;
            font-weight: bold;
            margin-bottom: 6px;
            color: var(--text-main);
        }
        .backup-desc {
            font-size: 12px;
            color: var(--text-sub);
            margin-bottom: 10px;
            line-height: 1.4;
        }
        .backup-textarea {
            width: 100%;
            height: 120px;
            padding: 8px;
            border: 1px solid var(--border);
            border-radius: 8px;
            background: var(--bg-color);
            color: var(--text-main);
            font-size: 12px;
            font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
            resize: none;
            outline: none;
            word-break: break-all;
        }
        .backup-status {
            font-size: 12px;
            font-weight: bold;
            min-height: 18px;
            margin-top: 6px;
            color: #34c759;
        }
        .backup-status.error { color: #ff3b30; }
        .backup-btn-row {
            display: flex;
            gap: 8px;
            margin-top: 10px;
        }
        .backup-primary-btn {
            flex: 1;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 8px;
            padding: 10px;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
        }
        .backup-secondary-btn {
            flex: 1;
            background: var(--bg-color);
            color: var(--text-main);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 10px;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
            padding: 10px;
            animation: fadeIn 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* --- カードデザイン --- */
        .day-card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.04);
            border: 1px solid var(--border);
            scroll-margin-top: 150px;
        }

        .day-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            font-size: 18px;
            font-weight: bold;
        }

        .dow-sat { color: var(--sat-color); }
        .dow-sun { color: var(--sun-color); }

        .segment-group {
            display: flex;
            flex-wrap: wrap;
            gap: 5px;
            margin-bottom: 15px;
            align-items: center;
        }

        .segment-label {
            font-size: 12px;
            color: var(--text-sub);
            width: 100%;
            margin-bottom: 2px;
            font-weight: 500;
        }

        .segment-item { flex: 1; position: relative; min-width: 32px; }
        .segment-loc-group .segment-item { min-width: 22%; }
        .segment-item input { position: absolute; opacity: 0; width: 0; height: 0; }
        .segment-item span {
            display: block;
            text-align: center;
            padding: 8px 2px;
            background: var(--bg-color);
            border: 1px solid var(--border);
            border-radius: 8px;
            font-size: 12px;
            color: var(--text-main);
            transition: 0.2s;
            cursor: pointer;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .segment-item input:checked + span {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
            font-weight: bold;
        }

        .card-dial-wrap {
            position: relative;
            background: var(--bg-color);
            border: 1px solid var(--border);
            border-radius: 8px;
            height: 35px;
            flex: 1.2;
            min-width: 85px;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            transition: 0.2s;
        }
        .dial-select {
            width: 100%;
            height: 100%;
            background: transparent;
            border: none;
            color: var(--text-main);
            font-size: 13px;
            font-weight: bold;
            text-align: center;
            text-align-last: center;
            outline: none;
            cursor: pointer;
            appearance: none;
            -webkit-appearance: none;
            padding: 0 10px;
        }
        .card-dial-wrap.active {
            background: var(--primary);
            border-color: var(--primary);
        }
        .card-dial-wrap.active .dial-select {
            color: white;
        }

        .bottom-row {
            display: flex;
            gap: 10px;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
        }

        .ios-toggle-container {
            display: flex;
            align-items: center;
            gap: 6px;
            cursor: pointer;
        }
        .ios-toggle-label {
            font-size: 13px;
            font-weight: 500;
            color: var(--text-main);
        }
        .ios-switch {
            position: relative;
            display: inline-block;
            width: 48px;
            height: 29px;
        }
        .ios-switch input { opacity: 0; width: 0; height: 0; }
        .ios-slider {
            position: absolute;
            cursor: pointer;
            top: 0; left: 0; right: 0; bottom: 0;
            background-color: #e9e9ea;
            transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border-radius: 29px;
            border: 1px solid rgba(0,0,0,0.04);
        }
        @media (prefers-color-scheme: dark) {
            .ios-slider { background-color: #3a3a3c; }
        }
        .ios-slider:before {
            position: absolute;
            content: "";
            height: 25px;
            width: 25px;
            left: 2px;
            bottom: 1px;
            background-color: white;
            transition: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border-radius: 50%;
            box-shadow: 0 3px 8px rgba(0,0,0,0.15), 0 1px 1px rgba(0,0,0,0.16);
        }
        .ios-switch input:checked + .ios-slider { background-color: #34c759; }
        .ios-switch input:checked + .ios-slider:before { transform: translateX(19px); }

        .time-inputs-group {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-left: auto;
        }
        .direct-time-wrap {
            display: flex;
            align-items: center;
            gap: 4px;
        }
        .direct-time-wrap span {
            font-size: 11px;
            color: var(--text-sub);
            white-space: nowrap;
        }
        .direct-time-wrap input {
            width: 62px;
            padding: 6px;
            border: 1px solid var(--border);
            border-radius: 8px;
            font-size: 14px;
            text-align: right;
            background: var(--bg-color);
            color: var(--text-main);
            outline: none;
        }

        /* --- テーブルデザイン --- */
        .table-wrapper {
            background: var(--card-bg);
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.04);
            margin-bottom: 12px;
            border: 1px solid var(--border);
            width: 100%;
            overflow: visible;
        }
        .app-table {
            width: 100%;
            border-collapse: collapse;
            table-layout: fixed; 
        }
        .app-table th, .app-table td {
            border: 1px solid var(--border);
            padding: 4px 1px; 
            text-align: center;
            font-size: 10px; 
            vertical-align: middle;
            word-wrap: break-word; 
        }
        .app-table th {
            color: var(--text-sub);
            font-weight: normal;
        }
        .col-date { font-weight: bold; }
        
        .app-table thead {
            position: sticky;
            z-index: 10;
        }
        .app-table thead th {
            background-color: var(--table-th-bg);
            box-shadow: inset 0 1px 0 var(--border), inset 0 -1px 0 var(--border);
        }
        
        .table-radio {
            transform: scale(0.9); 
            margin: 0;
            cursor: pointer;
        }
        .table-direct-time {
            width: 100%;
            padding: 2px 0;
            border: 1px solid var(--border);
            border-radius: 4px;
            text-align: center;
            background: var(--bg-color);
            color: var(--text-main);
            font-size: 10px;
            box-sizing: border-box;
            outline: none;
        }
        .table-dial-wrap {
            height: 22px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: var(--bg-color);
            border: 1px solid var(--border);
            border-radius: 4px;
            overflow: hidden;
            width: 100%;
            transition: 0.2s;
        }
        .table-dial-wrap .dial-select {
            font-size: 9px;
            padding: 0;
            text-indent: 0px;
        }
        .table-dial-wrap.active {
            background: var(--primary);
            border-color: var(--primary);
        }
        .table-dial-wrap.active .dial-select {
            color: white;
        }
        .data-row {
            scroll-margin-top: 150px;
        }
    </style>
</head>
<body>

    <header class="app-header">
        <div class="header-top-row">
            <div class="month-picker-container" id="picker-wrapper">
                <span class="month-display-text" id="month-display"></span>
                <input type="month" id="month-picker">
            </div>
            <div class="total-salary" id="total-salary">¥0</div>
        </div>

        <div class="header-bottom-row">
            <div class="view-switch">
                <input type="radio" id="view-card" name="view-mode" value="card" checked>
                <label for="view-card">カード</label>
                
                <input type="radio" id="view-table" name="view-mode" value="table">
                <label for="view-table">テーブル</label>
            </div>

            <div class="action-buttons-group">
                <button class="action-btn" id="payslip-toggle-btn">明細</button>
                <button class="action-btn" id="period-toggle-btn">期間</button>
                <button class="action-btn" id="settings-toggle-btn">設定</button>
            </div>
        </div>

        <div class="dropdown-panel" id="period-dropdown">
            <div class="settings-section-title">期間指定</div>
            <div class="period-box">
                <div class="period-year-row">
                    <label for="period-year-select">年指定:</label>
                    <select id="period-year-select" class="period-year-select"></select>
                </div>
                <div class="period-inputs">
                    <input type="date" id="period-start" class="native-date-input">
                    <span style="color:var(--text-sub);">〜</span>
                    <input type="date" id="period-end" class="native-date-input">
                </div>
                <div class="period-result" id="period-total">期間合計: ¥0</div>
            </div>
        </div>

        <div class="dropdown-panel" id="settings-dropdown">
            <div class="settings-section-title">給料設定 (今月以降に適用)</div>
            
            <div class="settings-grid" id="settings-area" style="margin-bottom: 10px;">
                <div class="setting-item">
                    <label>時給 (円)</label>
                    <input type="number" id="wage">
                </div>
                <div class="setting-item">
                    <label id="label-admin-rate">事務給単価 (円)</label>
                    <input type="number" id="admin">
                </div>
                <div class="setting-item full-width">
                    <label>事務給の計算方式</label>
                    <select id="admin-mode">
                        <option value="slots_and_days">(コマ数 + 出勤日数) × 事務給単価</option>
                        <option value="slots">コマ数 × 事務給単価</option>
                        <option value="days">出勤日数 × 事務給単価</option>
                        <option value="time">事務時間(分) × 事務時給 ÷ 60</option>
                        <option value="none">なし</option>
                    </select>
                </div>
            </div>

            <div class="settings-section-title">授業時間 (1コマあたり)</div>
            <div class="settings-grid" id="settings-time-area" style="margin-bottom: 10px;">
                <div class="setting-item">
                    <label>通常授業 (分)</label>
                    <input type="number" id="regular-minutes" value="50">
                </div>
                <div class="setting-item">
                    <label>講習授業 (分)</label>
                    <input type="number" id="training-minutes" value="75">
                </div>
            </div>

            <div class="settings-section-title">勤務地・交通費 (往復)</div>
            <div id="locations-settings-list"></div>
            <button type="button" class="loc-add-btn" id="add-loc-btn">＋ 勤務地を追加</button>

            <div class="settings-section-title" style="margin-top:15px;">データのバックアップ・お引越し</div>
            <div style="display:flex; gap:8px;">
                <button type="button" class="action-btn" id="export-btn" style="border-color:var(--text-sub); color:var(--text-main); padding:7px 2px;">データをコピー</button>
                <button type="button" class="action-btn" id="import-btn" style="border-color:var(--text-sub); color:var(--text-main); padding:7px 2px;">データを復元</button>
            </div>
        </div>
    </header>

    <div class="payslip-modal" id="payslip-modal">
        <div class="payslip-content">
            <div class="payslip-header-title">給与明細プレビュー</div>
            <div class="payslip-sub-row">
                <span id="ps-month-label"></span>
            </div>
            <div class="payslip-sub-row" style="font-size:11px; color:#565656; border-bottom:1px solid #ccc; padding-bottom:4px;">
                <span>労働日数: <strong id="ps-days">0</strong> 日</span>
            </div>

            <table class="payslip-table">
                <tr>
                    <th>労働時間</th>
                    <td colspan="3" id="ps-total-hours" style="font-weight:bold; text-align:right;">0時間 0分</td>
                </tr>
                <tbody id="ps-items-body"></tbody>
                <tr>
                    <th>合 計</th>
                    <td colspan="3" id="ps-subtotal" style="text-align:right; font-weight:bold;">¥0</td>
                </tr>
                <tr>
                    <th>差引支給額</th>
                    <td colspan="3" id="ps-final" style="text-align:right; font-weight:bold; font-size:14px; color:var(--primary);">¥0</td>
                </tr>
            </table>

            <button type="button" class="payslip-close-btn" id="payslip-close-btn">閉じる</button>
        </div>
    </div>

    <div class="backup-modal" id="backup-modal">
        <div class="backup-content">
            <div class="backup-title" id="backup-title">データのバックアップ</div>
            <div class="backup-desc" id="backup-desc"></div>
            <textarea class="backup-textarea" id="backup-textarea" spellcheck="false"></textarea>
            <div class="backup-status" id="backup-status"></div>
            <div class="backup-btn-row">
                <button type="button" class="backup-primary-btn" id="backup-action-btn">コピーする</button>
                <button type="button" class="backup-secondary-btn" id="backup-file-btn">ファイル保存</button>
            </div>
            <div class="backup-btn-row" style="margin-top:6px;">
                <button type="button" class="backup-secondary-btn" id="backup-close-btn">閉じる</button>
            </div>
            <input type="file" id="backup-file-input" accept=".json,.txt,application/json,text/plain" style="display:none;">
        </div>
    </div>

    <div class="container" id="main-container">
        <div id="main-content"></div>
    </div>

<script>
    const STORAGE_KEY = 'salaryData_App'; 

    const defaultLocations = [
        { id: 'loc1', name: '勤務地1', tr: '0' },
        { id: 'loc2', name: '勤務地2', tr: '0' },
        { id: 'loc3', name: '勤務地3', tr: '0' },
        { id: 'loc4', name: '勤務地4', tr: '0' }
    ];

    const defaultSettings = { 
        wage: "1300", admin: "150", adminHourly: "1300", adminMode: "slots_and_days",
        regularMinutes: "50", trainingMinutes: "75",
        locations: defaultLocations
    };

    const legacyLocIdMap = {
        aiko: 'loc1',
        honatsugi: 'loc2',
        atsugibayashi: 'loc3',
        isehara: 'loc4'
    };

    function escapeHtml(str) {
        return String(str ?? '')
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;');
    }

    function migrateSettings(s) {
        if (!s) return JSON.parse(JSON.stringify(defaultSettings));
        const res = { ...defaultSettings, ...s };
        if (res.adminHourly === undefined) {
            res.adminHourly = res.wage || "1300";
        }
        if (!Array.isArray(res.locations) || res.locations.length === 0) {
            res.locations = [
                { id: 'loc1', name: '勤務地1', tr: s.trAiko ?? '0' },
                { id: 'loc2', name: '勤務地2', tr: s.trHon ?? '0' },
                { id: 'loc3', name: '勤務地3', tr: s.trAtsu ?? '0' },
                { id: 'loc4', name: '勤務地4', tr: s.trIse ?? '0' }
            ];
        }
        return res;
    }

    function migrateData(data) {
        if (!data || typeof data !== 'object') {
            return { globalSettings: JSON.parse(JSON.stringify(defaultSettings)), months: {} };
        }
        data.globalSettings = migrateSettings(data.globalSettings);
        if (!data.months) data.months = {};
        for (const m in data.months) {
            if (data.months[m].settings) {
                data.months[m].settings = migrateSettings(data.months[m].settings);
            }
            const days = data.months[m].days || {};
            for (const d in days) {
                if (days[d].loc && legacyLocIdMap[days[d].loc]) {
                    days[d].loc = legacyLocIdMap[days[d].loc];
                }
            }
        }
        return data;
    }

    function parseBackupText(raw) {
        const cleaned = raw
            .replace(/^\uFEFF/, '')
            .replace(/[\u201C\u201D\uFF02]/g, '"')
            .replace(/[\u2018\u2019\uFF07]/g, "'")
            .trim();
        return JSON.parse(cleaned);
    }

    function getLatestData() {
        let appDataStr = localStorage.getItem(STORAGE_KEY);
        if (appDataStr) {
            return migrateData(JSON.parse(appDataStr));
        }
        return { globalSettings: JSON.parse(JSON.stringify(defaultSettings)), months: {} };
    }

    const daysOfWeek = ['日', '月', '火', '水', '木', '金', '土'];

    let currentView = 'card';
    let backupMode = 'export';
    let isRestoring = false;
    let savedData = getLatestData();
    localStorage.setItem(STORAGE_KEY, JSON.stringify(savedData));

    const elements = {
        monthPicker: document.getElementById('month-picker'),
        monthDisplay: document.getElementById('month-display'),
        mainContainer: document.getElementById('main-container'),
        mainContent: document.getElementById('main-content'),
        totalSalary: document.getElementById('total-salary'),
        settingsToggleBtn: document.getElementById('settings-toggle-btn'),
        periodToggleBtn: document.getElementById('period-toggle-btn'),
        payslipToggleBtn: document.getElementById('payslip-toggle-btn'),
        settingsDropdown: document.getElementById('settings-dropdown'),
        periodDropdown: document.getElementById('period-dropdown'),
        payslipModal: document.getElementById('payslip-modal'),
        payslipCloseBtn: document.getElementById('payslip-close-btn'),
        
        wage: document.getElementById('wage'),
        admin: document.getElementById('admin'),
        labelAdminRate: document.getElementById('label-admin-rate'),
        adminMode: document.getElementById('admin-mode'),
        regularMinutes: document.getElementById('regular-minutes'),
        trainingMinutes: document.getElementById('training-minutes'),
        locationsSettingsList: document.getElementById('locations-settings-list'),
        addLocBtn: document.getElementById('add-loc-btn'),

        viewRadios: document.getElementsByName('view-mode'),
        periodYearSelect: document.getElementById('period-year-select'),
        periodStart: document.getElementById('period-start'),
        periodEnd: document.getElementById('period-end'),
        periodTotal: document.getElementById('period-total'),
        exportBtn: document.getElementById('export-btn'),
        importBtn: document.getElementById('import-btn'),
        backupModal: document.getElementById('backup-modal'),
        backupTitle: document.getElementById('backup-title'),
        backupDesc: document.getElementById('backup-desc'),
        backupTextarea: document.getElementById('backup-textarea'),
        backupStatus: document.getElementById('backup-status'),
        backupActionBtn: document.getElementById('backup-action-btn'),
        backupFileBtn: document.getElementById('backup-file-btn'),
        backupFileInput: document.getElementById('backup-file-input'),
        backupCloseBtn: document.getElementById('backup-close-btn')
    };

    function copyTextForIOS(textareaEl) {
        textareaEl.focus();
        textareaEl.select();
        textareaEl.setSelectionRange(0, 999999);
        let ok = false;
        try {
            ok = document.execCommand('copy');
        } catch (e) {
            ok = false;
        }
        if (!ok && navigator.clipboard && window.isSecureContext) {
            navigator.clipboard.writeText(textareaEl.value).catch(() => {});
        }
        return ok;
    }

    function executeRestore(rawText) {
        if (!rawText || !rawText.trim()) {
            elements.backupStatus.classList.add('error');
            elements.backupStatus.textContent = 'データが入力されていません。';
            return;
        }
        try {
            const parsed = parseBackupText(rawText);
            if (parsed && typeof parsed === 'object' && parsed.months) {
                isRestoring = true;
                savedData = migrateData(parsed);
                localStorage.setItem(STORAGE_KEY, JSON.stringify(savedData));
                elements.backupStatus.classList.remove('error');
                elements.backupStatus.textContent = '✓ 復元完了！再読み込みします...';
                setTimeout(() => location.reload(), 500);
            } else {
                elements.backupStatus.classList.add('error');
                elements.backupStatus.textContent = 'データ形式が正しくありません。';
            }
        } catch (err) {
            elements.backupStatus.classList.add('error');
            elements.backupStatus.textContent = '読み込みに失敗しました。文字列の最初（{）から最後（}）まで途切れていないか確認してください。';
        }
    }

    function openBackupModal(mode) {
        backupMode = mode;
        elements.settingsDropdown.classList.remove('open');
        elements.periodDropdown.classList.remove('open');
        elements.backupStatus.classList.remove('error');
        elements.backupStatus.textContent = '';

        if (mode === 'export') {
            saveData();
            elements.backupTitle.textContent = 'データのコピー（バックアップ）';
            elements.backupDesc.textContent = '下の文字列をコピーするか、「ファイル保存」で .json ファイルとして保存してください。';
            elements.backupTextarea.readOnly = true;
            elements.backupTextarea.value = JSON.stringify(savedData);
            elements.backupActionBtn.textContent = '全選択してコピー';
            elements.backupFileBtn.textContent = 'ファイル保存';
            elements.backupModal.classList.add('open');

            const copied = copyTextForIOS(elements.backupTextarea);
            if (copied) {
                elements.backupStatus.textContent = '✓ クリップボードにコピーしました！';
            } else {
                elements.backupStatus.textContent = '枠内を選択済みにしました。「コピー」を押してください。';
            }
        } else {
            elements.backupTitle.textContent = 'データの復元';
            elements.backupDesc.textContent = 'バックアップ文字列を貼り付けて「復元を実行」を押すか、「ファイルから選択」で読み込んでください。（現在のデータは上書きされます）';
            elements.backupTextarea.readOnly = false;
            elements.backupTextarea.value = '';
            elements.backupTextarea.placeholder = 'ここにバックアップデータを貼り付け...';
            elements.backupActionBtn.textContent = '復元を実行';
            elements.backupFileBtn.textContent = 'ファイルから選択';
            elements.backupModal.classList.add('open');
            setTimeout(() => elements.backupTextarea.focus(), 50);
        }
    }

    function populatePeriodYears(currentYear) {
        const yearSet = new Set([currentYear - 1, currentYear, currentYear + 1]);
        Object.keys(savedData.months || {}).forEach(m => {
            const y = parseInt(m.split('-')[0]);
            if (!isNaN(y)) yearSet.add(y);
        });
        const sortedYears = Array.from(yearSet).sort((a, b) => a - b);

        let opts = `<option value="custom">カスタム期間</option>`;
        sortedYears.forEach(y => {
            opts += `<option value="${y}">${y}年 (1/1〜12/31)</option>`;
        });
        elements.periodYearSelect.innerHTML = opts;
        elements.periodYearSelect.value = String(currentYear);
    }

    function setPeriodToYear(year) {
        elements.periodStart.value = `${year}-01-01`;
        elements.periodEnd.value = `${year}-12-31`;
        elements.periodYearSelect.value = String(year);
        calculatePeriodTotal();
    }

    function syncYearSelectWithInputs() {
        const s = elements.periodStart.value;
        const e = elements.periodEnd.value;
        if (s && e && s.endsWith('-01-01') && e.endsWith('-12-31') && s.slice(0, 4) === e.slice(0, 4)) {
            const y = s.slice(0, 4);
            const hasOption = Array.from(elements.periodYearSelect.options).some(opt => opt.value === y);
            if (!hasOption) {
                const opt = document.createElement('option');
                opt.value = y;
                opt.textContent = `${y}年 (1/1〜12/31)`;
                elements.periodYearSelect.appendChild(opt);
            }
            elements.periodYearSelect.value = y;
        } else {
            elements.periodYearSelect.value = 'custom';
        }
    }

    function init() {
        const now = new Date();
        const y = now.getFullYear();
        const m = String(now.getMonth() + 1).padStart(2, '0');
        elements.monthPicker.value = `${y}-${m}`;
        updateMonthDisplay();

        populatePeriodYears(y);
        elements.periodStart.value = `${y}-01-01`;
        elements.periodEnd.value = `${y}-12-31`;
        
        document.getElementById('view-card').checked = true;
        currentView = 'card';

        renderData();
        scrollToToday();

        elements.monthPicker.addEventListener('change', () => { 
            updateMonthDisplay(); 
            renderData(); 
            scrollToToday();
        });
        
        ['change', 'input'].forEach(evt => {
            elements.mainContent.addEventListener(evt, (e) => {
                if (evt === 'change') {
                    if (e.target.name && e.target.name.startsWith('slots_')) {
                        const row = e.target.closest('.data-row');
                        if (row) {
                            const dialSelect = row.querySelector('.dial-select');
                            const dialWrap = row.querySelector('.card-dial-wrap, .table-dial-wrap');
                            if (dialSelect) dialSelect.value = ""; 
                            if (dialWrap) dialWrap.classList.remove('active');
                        }
                    }
                    if (e.target.classList.contains('dial-select')) {
                        const row = e.target.closest('.data-row');
                        if (row && e.target.value !== "") {
                            const radios = row.querySelectorAll('input[name*="slots_"]');
                            radios.forEach(r => r.checked = false);
                            const dialWrap = row.querySelector('.card-dial-wrap, .table-dial-wrap');
                            if (dialWrap) dialWrap.classList.add('active');
                        } else {
                            const dialWrap = row.querySelector('.card-dial-wrap, .table-dial-wrap');
                            if (dialWrap) dialWrap.classList.remove('active');
                        }
                    }
                }
                updateAndSave();
            });
        });

        const settingsArea = document.getElementById('settings-area');
        settingsArea.addEventListener('input', updateAndSave);
        settingsArea.addEventListener('change', updateAndSave);

        elements.adminMode.addEventListener('change', () => {
            const currentMonth = elements.monthPicker.value;
            const currentSettings = getSettingsForMonth(currentMonth);
            if (elements.adminMode.value === 'time') {
                elements.admin.value = currentSettings.adminHourly ?? "1300";
            } else {
                elements.admin.value = currentSettings.admin ?? "150";
            }
            saveData();
            renderData();
        });

        const settingsTimeArea = document.getElementById('settings-time-area');
        settingsTimeArea.addEventListener('input', updateAndSave);
        settingsTimeArea.addEventListener('change', updateAndSave);

        elements.locationsSettingsList.addEventListener('input', (e) => {
            saveData();
            if (e.target.classList.contains('loc-name-input')) {
                const locId = e.target.closest('.loc-setting-row').dataset.locId;
                const newName = e.target.value.trim() || '未設定';
                document.querySelectorAll(`.loc-label-text[data-loc-id="${locId}"]`).forEach(el => {
                    el.textContent = newName;
                });
                document.querySelectorAll(`.loc-th-text[data-loc-id="${locId}"]`).forEach(el => {
                    el.innerHTML = formatTableHeaderLabel(newName);
                });
            }
        });

        elements.locationsSettingsList.addEventListener('click', (e) => {
            if (e.target.classList.contains('loc-del-btn')) {
                e.stopPropagation();
                const rows = elements.locationsSettingsList.querySelectorAll('.loc-setting-row');
                if (rows.length <= 1) return;
                e.target.closest('.loc-setting-row').remove();
                saveData();
                renderData();
            }
        });

        elements.addLocBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            const newId = 'loc_' + Date.now();
            const count = elements.locationsSettingsList.querySelectorAll('.loc-setting-row').length + 1;
            const rowHtml = createLocSettingRowHtml({ id: newId, name: `勤務地${count}`, tr: '0' }, true);
            elements.locationsSettingsList.insertAdjacentHTML('beforeend', rowHtml);
            updateDeleteButtonsVisibility();
            saveData();
            renderData();
        });

        elements.periodYearSelect.addEventListener('change', () => {
            const val = elements.periodYearSelect.value;
            if (val !== 'custom') {
                setPeriodToYear(val);
            }
        });
        elements.periodStart.addEventListener('change', () => {
            syncYearSelectWithInputs();
            calculatePeriodTotal();
        });
        elements.periodEnd.addEventListener('change', () => {
            syncYearSelectWithInputs();
            calculatePeriodTotal();
        });

        elements.settingsToggleBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            elements.settingsDropdown.classList.toggle('open');
            elements.periodDropdown.classList.remove('open');
        });
        elements.periodToggleBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            elements.periodDropdown.classList.toggle('open');
            elements.settingsDropdown.classList.remove('open');
            calculatePeriodTotal();
        });
        elements.payslipToggleBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            elements.settingsDropdown.classList.remove('open');
            elements.periodDropdown.classList.remove('open');
            generatePayslipData();
            elements.payslipModal.classList.add('open');
        });
        elements.payslipCloseBtn.addEventListener('click', () => {
            elements.payslipModal.classList.remove('open');
        });

        document.addEventListener('click', (e) => {
            if (!elements.settingsDropdown.contains(e.target) && e.target !== elements.settingsToggleBtn) elements.settingsDropdown.classList.remove('open');
            if (!elements.periodDropdown.contains(e.target) && e.target !== elements.periodToggleBtn) elements.periodDropdown.classList.remove('open');
            if (e.target === elements.payslipModal) elements.payslipModal.classList.remove('open');
            if (e.target === elements.backupModal) elements.backupModal.classList.remove('open');
        });

        Array.from(elements.viewRadios).forEach(radio => {
            radio.addEventListener('change', (e) => {
                updateAndSave(); 
                currentView = e.target.value;
                elements.mainContainer.style.animation = 'none';
                elements.mainContainer.offsetHeight; 
                elements.mainContainer.style.animation = null;
                renderData();    
                scrollToToday();
            });
        });

        elements.exportBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            openBackupModal('export');
        });

        elements.importBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            openBackupModal('import');
        });

        elements.backupActionBtn.addEventListener('click', () => {
            if (backupMode === 'export') {
                const copied = copyTextForIOS(elements.backupTextarea);
                elements.backupStatus.classList.remove('error');
                elements.backupStatus.textContent = copied
                    ? '✓ コピーしました！'
                    : '全選択しました。表示メニューの「コピー」を押してください。';
            } else {
                executeRestore(elements.backupTextarea.value);
            }
        });

        elements.backupFileBtn.addEventListener('click', () => {
            if (backupMode === 'export') {
                saveData();
                const blob = new Blob([JSON.stringify(savedData)], { type: 'application/json' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                const todayStr = new Date().toISOString().slice(0, 10);
                a.href = url;
                a.download = `salary_backup_${todayStr}.json`;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
                elements.backupStatus.classList.remove('error');
                elements.backupStatus.textContent = '✓ バックアップファイルを保存しました！';
            } else {
                elements.backupFileInput.value = '';
                elements.backupFileInput.click();
            }
        });

        elements.backupFileInput.addEventListener('change', (e) => {
            const file = e.target.files && e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                elements.backupTextarea.value = reader.result;
                executeRestore(reader.result);
            };
            reader.onerror = () => {
                elements.backupStatus.classList.add('error');
                elements.backupStatus.textContent = 'ファイルの読み込みに失敗しました。';
            };
            reader.readAsText(file, 'UTF-8');
        });

        elements.backupCloseBtn.addEventListener('click', () => {
            elements.backupModal.classList.remove('open');
        });

        window.addEventListener('visibilitychange', () => {
            if (document.visibilityState === 'hidden') saveData();
        });
        window.addEventListener('pagehide', () => saveData());
    }

    function formatTableHeaderLabel(name) {
        const s = escapeHtml(name || '');
        if (s.length <= 2) return s;
        const mid = Math.ceil(s.length / 2);
        return s.slice(0, mid) + '<br>' + s.slice(mid);
    }

    function createLocSettingRowHtml(loc, canDelete) {
        return `
            <div class="loc-setting-row" data-loc-id="${escapeHtml(loc.id)}">
                <input type="text" class="loc-name-input" value="${escapeHtml(loc.name)}" placeholder="勤務地名">
                <input type="number" class="loc-tr-input" value="${escapeHtml(loc.tr)}" placeholder="交通費(円)">
                <button type="button" class="loc-del-btn" style="${canDelete ? '' : 'visibility:hidden;'}" title="削除">×</button>
            </div>`;
    }

    function updateDeleteButtonsVisibility() {
        const rows = elements.locationsSettingsList.querySelectorAll('.loc-setting-row');
        const canDelete = rows.length > 1;
        rows.forEach(r => {
            const btn = r.querySelector('.loc-del-btn');
            if (btn) btn.style.visibility = canDelete ? 'visible' : 'hidden';
        });
    }

    function renderLocationSettings(locations) {
        const canDelete = locations.length > 1;
        elements.locationsSettingsList.innerHTML = locations
            .map(loc => createLocSettingRowHtml(loc, canDelete))
            .join('');
    }

    function updateSettingsLabels() {
        const mode = elements.adminMode.value;
        if (mode === 'time') {
            elements.labelAdminRate.textContent = '事務時給 (円)';
            elements.admin.disabled = false;
        } else if (mode === 'none') {
            elements.labelAdminRate.textContent = '事務給 (なし)';
            elements.admin.disabled = true;
        } else {
            elements.labelAdminRate.textContent = '事務給単価 (円)';
            elements.admin.disabled = false;
        }
    }

    function scrollToToday() {
        setTimeout(() => {
            const now = new Date();
            const todayDay = now.getDate();
            const currentSelectedMonth = elements.monthPicker.value;
            const todayMonth = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;

            if (currentSelectedMonth === todayMonth) {
                const targetElem = document.querySelector(`.data-row[data-day="${todayDay}"]`);
                if (targetElem) {
                    targetElem.scrollIntoView({ behavior: 'auto', block: 'center' });
                }
            }
        }, 10);
    }

    function updateMonthDisplay() {
        const val = elements.monthPicker.value;
        if (val) {
            const [y, m] = val.split('-');
            elements.monthDisplay.textContent = `${y}年${parseInt(m)}月`;
        }
    }

    function getSettingsForMonth(targetMonth) {
        let latestSettings = savedData.globalSettings || defaultSettings;
        if (savedData.months[targetMonth] && savedData.months[targetMonth].settings) {
            latestSettings = savedData.months[targetMonth].settings;
        } else {
            const sortedMonths = Object.keys(savedData.months).sort();
            for (const m of sortedMonths) {
                if (m <= targetMonth && savedData.months[m] && savedData.months[m].settings) {
                    latestSettings = savedData.months[m].settings;
                }
            }
        }
        return migrateSettings(latestSettings);
    }

    function calcAdminPay(slots, days, adminMinutes, settings) {
        const mode = settings.adminMode || 'slots_and_days';
        if (mode === 'none') return 0;
        if (mode === 'time') {
            const hourlyRate = parseFloat(settings.adminHourly) || 0;
            return (adminMinutes / 60) * hourlyRate;
        }
        const rate = parseFloat(settings.admin) || 0;
        if (mode === 'slots') return slots * rate;
        if (mode === 'days') return days * rate;
        return (slots + days) * rate;
    }

    function createDialOptions(selectedValue, isTable = false) {
        let defaultLabel = isTable ? "" : "6コマ~";
        let opts = `<option value="" disabled selected style="display:none;">${defaultLabel}</option>`;
        for (let i = 6; i <= 15; i++) {
            const selected = (String(selectedValue) === String(i)) ? 'selected' : '';
            const label = isTable ? `${i}` : `${i}コマ`;
            opts += `<option value="${i}" ${selected}>${label}</option>`;
        }
        return opts;
    }

    function renderData() {
        const currentMonth = elements.monthPicker.value;
        const [year, month] = currentMonth.split('-');
        const daysInMonth = new Date(year, month, 0).getDate();
        const monthData = savedData.months[currentMonth] || { settings: null, days: {} };
        const currentSettings = getSettingsForMonth(currentMonth);
        const locations = currentSettings.locations || defaultLocations;
        const defaultLocId = locations[0].id;
        
        elements.wage.value = currentSettings.wage;
        elements.adminMode.value = currentSettings.adminMode || "slots_and_days";
        elements.admin.value = (elements.adminMode.value === 'time')
            ? (currentSettings.adminHourly ?? "1300")
            : (currentSettings.admin ?? "150");
        elements.regularMinutes.value = currentSettings.regularMinutes || "50";
        elements.trainingMinutes.value = currentSettings.trainingMinutes || "75";
        renderLocationSettings(locations);
        updateSettingsLabels();

        const isAdminTimeMode = (elements.adminMode.value === 'time');

        let html = '';

        if (currentView === 'table') {
            const locCount = locations.length;
            const fixedPct = isAdminTimeMode ? (8.5 + 5.3 * 7 + 10 + 10 + 6.5) : (9 + 6.2 * 7 + 12 + 6.8);
            const locColPct = ((100 - fixedPct) / locCount).toFixed(2);

            const colsHtml = isAdminTimeMode ? `
                <colgroup>
                    <col class="col-date" style="width:8.5%;">
                    <col style="width:5.3%;" span="7">
                    <col style="width:10%;">
                    <col style="width:10%;">
                    <col style="width:${locColPct}%;" span="${locCount}">
                    <col style="width:6.5%;">
                </colgroup>` : `
                <colgroup>
                    <col class="col-date" style="width:9%;">
                    <col style="width:6.2%;" span="7">
                    <col style="width:12%;">
                    <col style="width:${locColPct}%;" span="${locCount}">
                    <col style="width:6.8%;">
                </colgroup>`;

            const locThs = locations
                .map(loc => `<th class="loc-th-text" data-loc-id="${escapeHtml(loc.id)}">${formatTableHeaderLabel(loc.name)}</th>`)
                .join('');

            html += `<div class="table-wrapper"><table class="app-table">
                ${colsHtml}
                <thead>
                    <tr>
                        <th rowspan="2">日付</th>
                        <th colspan="7">コマ数</th>
                        <th rowspan="2" style="line-height:1.2;">勤務<br>時間<br><span style="font-size:8px;">(分)</span></th>
                        ${isAdminTimeMode ? '<th rowspan="2" style="line-height:1.2;">事務<br>時間<br><span style="font-size:8px;">(分)</span></th>' : ''}
                        <th colspan="${locCount}">勤務地</th>
                        <th rowspan="2">講<br>習</th>
                    </tr>
                    <tr>
                        <th style="display:none;"></th>
                        <th>0</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6~</th>
                        <th style="display:none;"></th>
                        ${isAdminTimeMode ? '<th style="display:none;"></th>' : ''}
                        <th style="display:none;"></th>
                        ${locThs}
                        <th style="display:none;"></th>
                    </tr>
                </thead><tbody>`;
        }

        for (let i = 1; i <= daysInMonth; i++) {
            const dateStr = `${year}-${month}-${String(i).padStart(2, '0')}`;
            const date = new Date(year, month - 1, i);
            const dow = date.getDay();
            let dowClass = '';
            if (dow === 0) dowClass = 'dow-sun';
            if (dow === 6) dowClass = 'dow-sat';

            const dayData = monthData.days[i] || { slots: "0", customSlots: "", time: "", adminTime: "", loc: defaultLocId, training: false };
            const trainingChecked = dayData.training ? 'checked' : '';
            const activeLocId = locations.some(l => l.id === dayData.loc) ? dayData.loc : defaultLocId;
            
            const hasCustom = dayData.customSlots !== undefined && dayData.customSlots !== "" && parseInt(dayData.customSlots) >= 6;
            const customVal = hasCustom ? dayData.customSlots : "";
            const dialActiveClass = hasCustom ? "active" : "";
            const adminTimeVal = dayData.adminTime || "";

            if (currentView === 'card') {
                let slotsHtml = '';
                for (let s = 0; s <= 5; s++) {
                    const checked = (!hasCustom && dayData.slots === String(s)) ? 'checked' : '';
                    slotsHtml += `<label class="segment-item"><input type="radio" name="slots_${i}" value="${s}" ${checked}><span>${s}</span></label>`;
                }
                slotsHtml += `<div class="card-dial-wrap dial-select-wrap ${dialActiveClass}"><select class="dial-select">${createDialOptions(customVal, false)}</select></div>`;

                let locHtml = '';
                locations.forEach(loc => {
                    const checked = (activeLocId === loc.id) ? 'checked' : '';
                    locHtml += `<label class="segment-item"><input type="radio" name="loc_${i}" value="${escapeHtml(loc.id)}" ${checked}><span class="loc-label-text" data-loc-id="${escapeHtml(loc.id)}">${escapeHtml(loc.name)}</span></label>`;
                });

                const adminTimeInputHtml = isAdminTimeMode ? `
                    <div class="direct-time-wrap">
                        <span>事務(分):</span>
                        <input type="number" class="admin-time" step="1" value="${adminTimeVal}" placeholder="0">
                    </div>` : '';

                html += `
                    <div class="day-card data-row" data-day="${i}" data-date="${dateStr}">
                        <div class="day-header"><span>${i}日 <span class="${dowClass}">(${daysOfWeek[dow]})</span></span></div>
                        <div class="segment-label">コマ数</div><div class="segment-group">${slotsHtml}</div>
                        <div class="segment-label">勤務地</div><div class="segment-group segment-loc-group">${locHtml}</div>
                        <div class="bottom-row">
                            <label class="ios-toggle-container">
                                <span class="ios-toggle-label">講習</span>
                                <div class="ios-switch"><input type="checkbox" class="is-training" ${trainingChecked}><span class="ios-slider"></span></div>
                            </label>
                            <div class="time-inputs-group">
                                <div class="direct-time-wrap">
                                    <span>勤務(分):</span>
                                    <input type="number" class="direct-time" step="1" value="${dayData.time}" placeholder="0">
                                </div>
                                ${adminTimeInputHtml}
                            </div>
                        </div>
                    </div>`;
            } else {
                html += `
                    <tr class="data-row" data-day="${i}" data-date="${dateStr}">
                        <td class="col-date ${dowClass}">${i}日<br><span style="font-size:8px;">(${daysOfWeek[dow]})</span></td>`;
                
                for (let s = 0; s <= 5; s++) {
                    const checked = (!hasCustom && dayData.slots === String(s)) ? 'checked' : '';
                    html += `<td><input type="radio" name="slots_${i}" value="${s}" class="table-radio" ${checked}></td>`;
                }
                
                html += `<td><div class="table-dial-wrap ${dialActiveClass}"><select class="dial-select">${createDialOptions(customVal, true)}</select></div></td>`;
                html += `<td><input type="number" class="direct-time table-direct-time" step="1" value="${dayData.time}"></td>`;
                if (isAdminTimeMode) {
                    html += `<td><input type="number" class="admin-time table-direct-time" step="1" value="${adminTimeVal}"></td>`;
                }
                
                locations.forEach(loc => {
                    const checked = (activeLocId === loc.id) ? 'checked' : '';
                    html += `<td><input type="radio" name="loc_${i}" value="${escapeHtml(loc.id)}" class="table-radio" ${checked}></td>`;
                });

                html += `<td><input type="checkbox" class="is-training table-radio" ${trainingChecked}></td></tr>`;
            }
        }
        
        if (currentView === 'table') html += `</tbody></table></div>`;
        elements.mainContent.innerHTML = html;
        
        if (currentView === 'table') {
            const headerHeight = document.querySelector('.app-header').offsetHeight;
            const thead = document.querySelector('.app-table thead');
            if (thead) {
                thead.style.top = headerHeight + 'px';
            }
        }

        calculateTotal();
    }

    function updateAndSave() {
        saveData();
        calculateTotal();
    }

    function calculateDailyPay(row, settings) {
        const locations = settings.locations || defaultLocations;
        const defaultLocId = locations[0].id;
        const dialSelect = row.querySelector('.dial-select');
        let slots = 0;
        if (dialSelect && dialSelect.value !== "") { slots = parseInt(dialSelect.value) || 0; } 
        else {
            const checkedSlotRadio = row.querySelector(`input[name*="slots_"]:checked`);
            slots = checkedSlotRadio ? parseInt(checkedSlotRadio.value) : 0;
        }

        const directMinutes = parseFloat(row.querySelector('.direct-time').value) || 0;
        const adminTimeEl = row.querySelector('.admin-time');
        const adminMinutes = adminTimeEl ? (parseFloat(adminTimeEl.value) || 0) : 0;
        const rawLoc = row.querySelector(`input[name*="loc_"]:checked`)?.value || defaultLocId;
        const loc = locations.some(l => l.id === rawLoc) ? rawLoc : defaultLocId;
        const isTraining = row.querySelector('.is-training').checked;

        const wage = parseFloat(settings.wage) || 0;
        const locObj = locations.find(l => l.id === loc) || locations[0];
        const trFee = parseFloat(locObj?.tr) || 0;
        
        const regularMins = parseFloat(settings.regularMinutes) || 50;
        const trainingMins = parseFloat(settings.trainingMinutes) || 75;
        const isAdminTimeMode = (settings.adminMode === 'time');

        let dailyBase = 0;
        let isWorked = false;
        let minutes = 0;
        let adminSlots = 0;
        let adminDays = 0;

        if (directMinutes > 0) {
            minutes = directMinutes;
            dailyBase = (minutes / 60) * wage;
            isWorked = true;
            adminSlots = 0;
            adminDays = 0;
        } else if (slots > 0) {
            minutes = isTraining ? slots * trainingMins : slots * regularMins;
            dailyBase = (minutes / 60) * wage;
            isWorked = true;
            adminSlots = slots;
            adminDays = 1;
        }

        if (isAdminTimeMode && adminMinutes > 0) {
            isWorked = true;
        }

        const totalWorkMinutes = minutes + (isAdminTimeMode ? adminMinutes : 0);

        if (!isWorked) {
            return { base: 0, transport: 0, slots: 0, workedDays: 0, adminSlots: 0, adminDays: 0, adminMinutes: 0, minutes: 0, loc, isWorked: false };
        }

        return {
            base: dailyBase,
            transport: trFee,
            slots: slots,
            workedDays: 1,
            adminSlots: adminSlots,
            adminDays: adminDays,
            adminMinutes: isAdminTimeMode ? adminMinutes : 0,
            minutes: totalWorkMinutes,
            loc: loc,
            isWorked: true
        };
    }

    function calculateTotal() {
        const currentMonth = elements.monthPicker.value;
        const currentSettings = getSettingsForMonth(currentMonth);

        let totalBaseAndTransport = 0;
        let totalAdminSlots = 0;
        let totalAdminDays = 0;
        let totalAdminMinutes = 0;

        const rows = elements.mainContent.querySelectorAll('.data-row');
        rows.forEach(row => {
            const res = calculateDailyPay(row, currentSettings);
            if (res.isWorked) {
                totalAdminSlots += res.adminSlots;
                totalAdminDays += res.adminDays;
                totalAdminMinutes += res.adminMinutes;
                totalBaseAndTransport += res.base + res.transport;
            }
        });

        const totalAdminPay = calcAdminPay(totalAdminSlots, totalAdminDays, totalAdminMinutes, currentSettings);
        const finalSalary = totalBaseAndTransport + totalAdminPay;

        elements.totalSalary.textContent = '¥' + Math.floor(finalSalary).toLocaleString();
        calculatePeriodTotal();
    }

    function generatePayslipData() {
        const currentMonth = elements.monthPicker.value;
        const [year, month] = currentMonth.split('-');
        const currentSettings = getSettingsForMonth(currentMonth);
        const locations = currentSettings.locations || defaultLocations;
        const showAdmin = (currentSettings.adminMode !== 'none');

        document.getElementById('ps-month-label').textContent = `${year}年 ${parseInt(month)}月分`;

        const stats = {};
        locations.forEach(loc => {
            stats[loc.id] = {
                name: loc.name,
                base: 0,
                tr: 0,
                mins: 0,
                adminSlots: 0,
                adminDays: 0,
                adminMins: 0
            };
        });

        let totalDays = 0, totalMins = 0;

        const rows = elements.mainContent.querySelectorAll('.data-row');
        rows.forEach(row => {
            const res = calculateDailyPay(row, currentSettings);
            if (res.isWorked && stats[res.loc]) {
                totalDays += res.workedDays;
                totalMins += res.minutes;
                const st = stats[res.loc];
                st.base += res.base;
                st.tr += res.transport;
                st.mins += res.minutes;
                st.adminSlots += res.adminSlots;
                st.adminDays += res.adminDays;
                st.adminMins += res.adminMinutes;
            }
        });

        const rowsPerLoc = showAdmin ? 3 : 2;
        const totalPayRows = locations.length * rowsPerLoc;

        let bodyHtml = '';
        let subtotal = 0;

        locations.forEach((loc, idx) => {
            const st = stats[loc.id];
            const adminPay = showAdmin ? calcAdminPay(st.adminSlots, st.adminDays, st.adminMins, currentSettings) : 0;
            subtotal += st.base + adminPay + st.tr;

            const h = Math.floor(st.mins / 60);
            const m = st.mins % 60;

            bodyHtml += `
                <tr>
                    ${idx === 0 ? `<th rowspan="${totalPayRows}">支<br>給<br>額</th>` : ''}
                    <td rowspan="${rowsPerLoc}" class="payslip-loc-cell">${escapeHtml(st.name)}</td>
                    <td>基本給 (${h}時間${m}分)</td>
                    <td style="text-align:right;">¥${Math.floor(st.base).toLocaleString()}</td>
                </tr>`;

            if (showAdmin) {
                bodyHtml += `
                    <tr>
                        <td>事務給</td>
                        <td style="text-align:right;">¥${Math.floor(adminPay).toLocaleString()}</td>
                    </tr>`;
            }

            bodyHtml += `
                <tr>
                    <td>交通費</td>
                    <td style="text-align:right;">¥${Math.floor(st.tr).toLocaleString()}</td>
                </tr>`;
        });

        document.getElementById('ps-items-body').innerHTML = bodyHtml;

        const hours = Math.floor(totalMins / 60);
        const mins = totalMins % 60;

        document.getElementById('ps-days').textContent = totalDays;
        document.getElementById('ps-total-hours').textContent = `${hours}時間 ${mins}分`;
        document.getElementById('ps-subtotal').textContent = '¥' + Math.floor(subtotal).toLocaleString();
        document.getElementById('ps-final').textContent = '¥' + Math.floor(subtotal).toLocaleString();
    }

    function calculatePeriodTotal() {
        const startStr = elements.periodStart.value;
        const endStr = elements.periodEnd.value;
        if (!startStr || !endStr) return;
        const startDate = new Date(startStr);
        const endDate = new Date(endStr);
        if (startDate > endDate) { elements.periodTotal.textContent = "期間合計: 日付エラー"; return; }

        let periodFinal = 0;

        for (const monthKey in savedData.months) {
            const monthData = savedData.months[monthKey];
            const mSettings = getSettingsForMonth(monthKey);
            const locations = mSettings.locations || defaultLocations;
            const days = monthData.days || {};

            for (const dayKey in days) {
                const [year, month] = monthKey.split('-');
                const dateStr = `${year}-${month}-${String(dayKey).padStart(2, '0')}`;
                const targetDate = new Date(dateStr);

                if (targetDate >= startDate && targetDate <= endDate) {
                    const dayData = days[dayKey];
                    const hasCustom = dayData.customSlots !== undefined && dayData.customSlots !== "" && parseInt(dayData.customSlots) >= 6;
                    const slots = hasCustom ? parseInt(dayData.customSlots) : parseInt(dayData.slots || 0);
                    const directMinutes = parseFloat(dayData.time || 0);
                    const adminMinutes = parseFloat(dayData.adminTime || 0);
                    const loc = dayData.loc || locations[0].id;
                    const isTraining = dayData.training;
                    const wage = parseFloat(mSettings.wage) || 0;
                    const isAdminTimeMode = (mSettings.adminMode === 'time');

                    const locObj = locations.find(l => l.id === loc) || locations[0];
                    const trFee = parseFloat(locObj?.tr) || 0;

                    const regularMins = parseFloat(mSettings.regularMinutes) || 50;
                    const trainingMins = parseFloat(mSettings.trainingMinutes) || 75;

                    let dailyBase = 0;
                    let isWorked = false;
                    let dailyAdminSlots = 0;
                    let dailyAdminDays = 0;

                    if (directMinutes > 0) { 
                        dailyBase = (directMinutes / 60) * wage; 
                        isWorked = true; 
                    } else if (slots > 0) { 
                        const minutes = isTraining ? slots * trainingMins : slots * regularMins; 
                        dailyBase = (minutes / 60) * wage; 
                        isWorked = true; 
                        dailyAdminSlots = slots;
                        dailyAdminDays = 1;
                    }

                    if (isAdminTimeMode && adminMinutes > 0) {
                        isWorked = true;
                    }

                    if (isWorked) {
                        const dailyAdminPay = calcAdminPay(dailyAdminSlots, dailyAdminDays, isAdminTimeMode ? adminMinutes : 0, mSettings);
                        periodFinal += dailyBase + trFee + dailyAdminPay;
                    }
                }
            }
        }

        elements.periodTotal.textContent = `期間合計: ¥${Math.floor(periodFinal).toLocaleString()}`;
    }

    function saveData() {
        if (isRestoring) return;
        const currentMonth = elements.monthPicker.value;
        const prevSettings = getSettingsForMonth(currentMonth);
        const locRows = elements.locationsSettingsList.querySelectorAll('.loc-setting-row');
        const locations = Array.from(locRows).map((row, idx) => ({
            id: row.dataset.locId || `loc_${idx + 1}`,
            name: row.querySelector('.loc-name-input').value.trim() || `勤務地${idx + 1}`,
            tr: row.querySelector('.loc-tr-input').value
        }));

        const mode = elements.adminMode.value;
        const currentSettings = { 
            wage: elements.wage.value,
            admin: (mode !== 'time' && mode !== 'none') ? elements.admin.value : prevSettings.admin,
            adminHourly: (mode === 'time') ? elements.admin.value : prevSettings.adminHourly,
            adminMode: mode,
            regularMinutes: elements.regularMinutes.value,
            trainingMinutes: elements.trainingMinutes.value,
            locations: locations
        };

        if (!savedData.months[currentMonth]) { savedData.months[currentMonth] = { settings: {}, days: {} }; }
        savedData.months[currentMonth].settings = JSON.parse(JSON.stringify(currentSettings));
        savedData.globalSettings = JSON.parse(JSON.stringify(currentSettings));

        Object.keys(savedData.months).forEach(m => {
            if (m > currentMonth && savedData.months[m]) {
                savedData.months[m].settings = JSON.parse(JSON.stringify(currentSettings));
            }
        });

        const existingDays = savedData.months[currentMonth].days || {};
        const daysData = {};
        const rows = elements.mainContent.querySelectorAll('.data-row');
        rows.forEach(row => {
            const day = row.dataset.day;
            const dialSelect = row.querySelector('.dial-select');
            const customSlotsVal = (dialSelect && dialSelect.value !== "") ? dialSelect.value : "";
            const adminTimeEl = row.querySelector('.admin-time');
            const adminTimeVal = adminTimeEl ? adminTimeEl.value : (existingDays[day]?.adminTime || "");

            daysData[day] = {
                slots: row.querySelector(`input[name*="slots_"]:checked`)?.value || "0",
                customSlots: customSlotsVal,
                time: row.querySelector('.direct-time').value,
                adminTime: adminTimeVal,
                loc: row.querySelector(`input[name*="loc_"]:checked`)?.value || locations[0].id,
                training: row.querySelector('.is-training').checked
            };
        });
        savedData.months[currentMonth].days = daysData;
        localStorage.setItem(STORAGE_KEY, JSON.stringify(savedData));
        calculatePeriodTotal();
    }

    init();
</script>

</body>
</html>
