<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minimal Marksheet</title>
    <!-- Load Inter font -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <style>
        /* --- 1. Base & Reset --- */
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        /* Hide number input spinners */
        input[type=number] {
            -moz-appearance: textfield;
            appearance: textfield;
        }
        input[type=number]::-webkit-inner-spin-button,
        input[type=number]::-webkit-outer-spin-button {
            -webkit-appearance: none;
            margin: 0;
        }

        html, body {
            min-height: 100%;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            /* New background to see glass effect */
            background: linear-gradient(135deg, #024950 0%, #0FA4AF 100%); 
            display: flex;
            justify-content: center;
            align-items: flex-start;
            padding: 40px 20px;
            min-height: 100vh;
        }

        ::selection {
            background: rgba(0, 122, 255, 0.2);
        }

        /* --- 2. Layout & Main Container --- */
        .container {
            width: 100%;
            max-width: 1400px;
            margin: 0 auto;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 24px;
            flex-wrap: wrap;
            gap: 16px;
        }

        header h1 {
            font-size: 2.75rem; 
            font-weight: 800; 
            color: #FFFFFF; 
            letter-spacing: -0.5px;
        }

        .button-group {
            display: flex;
            gap: 12px;
        }

        /* --- 3. Buttons --- */
        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 10px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
            -webkit-tap-highlight-color: transparent;
        }

        .btn-primary {
            /* Golden Ratio Gradient */
            background-image: linear-gradient(135deg, #00E0FF 0%, #007AFF 61.8%, #005ECF 100%);
            color: white;
            box-shadow: 0 4px 15px rgba(0, 122, 255, 0.25);
        }
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 122, 255, 0.3);
        }
        .btn-primary:active {
            transform: translateY(0);
            box-shadow: 0 2px 10px rgba(0, 122, 255, 0.2);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.2); 
            color: #FFFFFF; /* White text for glass button */
            border: 1px solid rgba(255, 255, 255, 0.2); 
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
        }
        .btn-secondary:hover {
            transform: translateY(-2px);
            background: rgba(255, 255, 255, 0.35); /* Slightly less transparent on hover */
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.08);
        }
        .btn-secondary:active {
            transform: translateY(0);
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
        }

        /* --- 4. Glassmorphism Card Style --- */
        .glass-card {
            background: rgba(255, 255, 255, 0.15); 
            /* Frosted glass effect */
            backdrop-filter: blur(25px); 
            -webkit-backdrop-filter: blur(25px); 
            /* Soft border */
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 16px;
            /* Soft shadow */
            box-shadow: 0 10px 40px 0 rgba(0, 0, 0, 0.1); 
        }

        /* --- 5. Marksheet Table --- */
        .marksheet-container {
            /* Apply glass card style to container */
            padding: 0;
            overflow: hidden;
            /* Key for mobile responsiveness */
            overflow-x: auto;
        }

        .marksheet-table {
            width: 100%;
            border-collapse: collapse;
            min-width: 900px; /* Force scroll on smaller screens */
        }

        .marksheet-table th, 
        .marksheet-table td {
            padding: 16px 20px;
            text-align: left;
            white-space: nowrap;
        }

        /* Table Header */
        .marksheet-table thead {
            background: rgba(255, 255, 255, 0.1); 
        }

        .marksheet-table thead th {
            font-weight: 600;
            color: #AFDDE5; 
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        /* Table Body */
        .marksheet-table tbody tr {
            border-bottom: 1px solid rgba(255, 255, 255, 0.1); /* Faint white grid line */
            color: #FFFFFF; /* Ensure body text is white */
        }

        .marksheet-table tbody tr:last-child {
            border-bottom: none;
        }

        /* Sticky Subject Column */
        .marksheet-table th:first-child,
        .marksheet-table td:first-child {
            position: sticky;
            left: 0;
            background: rgba(255, 255, 255, 0.15); 
            text-align: left;
            font-weight: 600;
            color: #FFFFFF; 
            /* Add a faint shadow to show it's on top */
            box-shadow: 4px 0 8px rgba(0, 0, 0, 0.05);
            border-right: 1px solid rgba(255, 255, 255, 0.1); 
        }
        .marksheet-table th:first-child {
            background: rgba(255, 255, 255, 0.1); 
        }

        /* Table Footer - EDITED FOR BLURRED EFFECT */
        .marksheet-table tfoot tr {
            border-top: 2px solid rgba(255, 255, 255, 0.3); /* White border for contrast */
            background: rgba(255, 255, 255, 0.2); /* Semi-transparent white for glass effect */
            backdrop-filter: blur(5px); /* Ensure a small blur on the footer specifically */
            -webkit-backdrop-filter: blur(5px);
        }

        .marksheet-table tfoot th,
        .marksheet-table tfoot td {
            font-weight: 700;
            font-size: 1.1rem;
            color: #FFFFFF; 
        }
        .marksheet-table tfoot td {
            text-align: center;
        }

        /* --- 6. Input & Calculated Cells --- */
        .mark-input {
            width: 60px;
            padding: 10px;
            border: 1px solid rgba(255, 255, 255, 0.3); 
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.15); /* Slightly lighter transparent background */
            font-size: 1rem;
            text-align: center;
            font-weight: 500;
            transition: all 0.2s ease;
            color: #FFFFFF; 
        }

        .mark-input::placeholder {
            color: #AFDDE5; 
            font-weight: 400;
            opacity: 0.8; 
        }

        .mark-input:focus {
            outline: none;
            border-color: #007aff;
            background: rgba(255, 255, 255, 0.4); 
            box-shadow: 0 0 0 4px rgba(0, 122, 255, 0.15);
        }

        /* Validation & Color Coding (adjusted for dark theme) */
        .mark-input.invalid {
            border-color: #ff3b30;
            background: rgba(255, 59, 48, 0.2); /* Red transparent */
            color: #ffe5e5;
        }
        .mark-input.valid-green {
            border-color: #34c759;
            background: rgba(52, 199, 89, 0.2); /* Green transparent */
            color: #e5ffe5;
        }
        .mark-input.valid-yellow {
            border-color: #ffcc00;
            background: rgba(255, 204, 0, 0.2); /* Yellow transparent */
            color: #fffae5;
        }

        .cell-total, .cell-perc, .cell-grade {
            font-weight: 600;
            text-align: center;
            font-size: 1rem;
            color: #FFFFFF; 
        }

        .cell-grade {
            font-weight: 700;
            font-size: 1.1rem;
            color: #FFFFFF; 
        }

        /* --- 7. Custom Modal (for Clear All) --- */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.3);
            backdrop-filter: blur(4px);
            -webkit-backdrop-filter: blur(4px);
            z-index: 100;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.2s ease;
        }
        
        /* Modal Content - EDITED FOR BLURRED EFFECT AND DARK READABILITY */
        .modal-content {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 101;
            /* Use a dark, semi-transparent background for high contrast */
            background: rgba(15, 164, 175, 0.8); /* Dark teal with transparency */
            backdrop-filter: blur(30px); 
            -webkit-backdrop-filter: blur(30px); 
            border: 1px solid rgba(255, 255, 255, 0.4); /* Lighter border */
            border-radius: 16px;
            box-shadow: 0 10px 40px 0 rgba(0, 0, 0, 0.2);
            padding: 24px;
            width: 90%;
            max-width: 400px;
            opacity: 0;
            visibility: hidden;
            transform: translate(-50%, -45%);
            transition: all 0.2s ease;
            color: white; /* Ensure headings/text are white */
        }

        .modal-content h3 {
            font-weight: 700;
            font-size: 1.25rem;
            margin-bottom: 12px;
        }

        .modal-content p {
            font-size: 1rem;
            color: #E0F7FA; /* Lightest text color for body */
            margin-bottom: 24px;
        }

        .modal-buttons {
            display: flex;
            justify-content: flex-end;
            gap: 12px;
        }
        .btn-danger {
            background: #ff3b30;
            color: white;
            box-shadow: 0 4px 12px rgba(255, 59, 48, 0.2);
        }
        .btn-danger:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 16px rgba(255, 59, 48, 0.3);
        }

        /* Modal active state */
        .modal-backdrop.active,
        .modal-content.active {
            opacity: 1;
            visibility: visible;
        }
        .modal-content.active {
             transform: translate(-50%, -50%);
        }

        /* --- 8. Mobile Responsiveness --- */
        @media (max-width: 768px) {
            body {
                padding: 20px 10px;
            }

            header {
                flex-direction: column;
                align-items: flex-start;
                margin-bottom: 20px;
            }

            header h1 {
                font-size: 2rem;
            }

            .marksheet-table {
                min-width: 700px; 
            }

            .marksheet-container {
                width: 100%;
            }

            .marksheet-table th, 
            .marksheet-table td {
                padding: 12px 14px;
                font-size: 0.9rem;
            }

            .mark-input {
                width: 50px;
                min-width: 50px; 
                padding: 8px;
                font-size: 1rem;
            }

            .cell-total, .cell-perc, .cell-grade {
                font-size: 0.9rem;
            }
            .cell-grade {
                font-size: 1rem;
            }
            .button-group {
                width: 100%;
            }
            .button-group .btn {
                flex-grow: 1;
            }
        }

        /* --- 9. Print Styles --- */
        @media print {
            @page {
                size: A4 landscape;
                margin: 1cm;
            }

            body {
                background: #fff;
                padding: 0;
                font-family: sans-serif;
            }

            header, .button-group, .modal-backdrop, .modal-content {
                display: none !important;
            }

            .container {
                max-width: 100%;
                width: 100%;
                padding: 0;
                margin: 0;
            }

            .marksheet-container {
                box-shadow: none;
                border: 1px solid #ccc;
                backdrop-filter: none;
                background: #fff;
                padding: 0;
                overflow: visible;
            }

            .marksheet-table {
                font-size: 10pt;
                width: 100%;
                min-width: 0;
                border: 1px solid #ccc;
            }

            .marksheet-table th, 
            .marksheet-table td {
                padding: 8px 12px;
                color: #000;
                border: 1px solid #eee;
            }

            /* Remove sticky positioning for print */
            .marksheet-table th:first-child,
            .marksheet-table td:first-child {
                position: static;
                background: #fff;
                box-shadow: none;
                border-right: 1px solid #eee;
            }

            .marksheet-table thead {
                background: #f8f8f8;
            }

            .mark-input {
                border: none;
                background: transparent;
                padding: 0;
                text-align: center;
                width: auto;
                color: #000;
                font-weight: 500;
                font-size: 10pt;
            }
            
            /* Remove validation colors for print */
            .mark-input.invalid,
            .mark-input.valid-green,
            .mark-input.valid-yellow {
                border: none;
                background: transparent;
                color: #000;
            }

            .marksheet-table tfoot tr {
                border-top: 2px solid #000;
                background: #f0f0f0;
                backdrop-filter: none;
            }
        }
    </style>
</head>
<body>

    <main class="container">
        <header>
            <h1>Marksheet</h1>
            <div class="button-group">
                <button id="clear-btn" class="btn btn-secondary">Clear All</button>
                <button id="export-btn" class="btn btn-primary">Export PDF</button>
            </div>
        </header>

        <div class="marksheet-container glass-card">
            <table class="marksheet-table">
                <thead>
                    <tr>
                        <th>Subject</th>
                        <th>1st Sum (40)</th>
                        <th>Proj 1 (10)</th>
                        <th>2nd Sum (40)</th>
                        <th>Proj 2 (10)</th>
                        <th>3rd Sum (90)</th>
                        <th>Proj 3 (10)</th>
                        <th>Total (200)</th>
                        <th>Percent (%)</th>
                        <th>Grade</th>
                    </tr>
                </thead>
                <tbody>
                    <!-- Row: Bengali -->
                    <tr id="row-bengali">
                        <td>Bengali</td>
                        <td><input type="number" id="bengali-s1" class="mark-input" placeholder="—" data-max="40"></td>
                        <td><input type="number" id="bengali-p1" class="mark-input" placeholder="—" data-max="10"></td>
                        <td><input type="number" id="bengali-s2" class="mark-input" placeholder="—" data-max="40"></td>
                        <td><input type="number" id="bengali-p2" class="mark-input" placeholder="—" data-max="10"></td>
                        <td><input type="number" id="bengali-s3" class="mark-input" placeholder="—" data-max="90"></td>
                        <td><input type="number" id="bengali-p3" class="mark-input" placeholder="—" data-max="10"></td>
                        <td id="bengali-total" class="cell-total">— / 200</td>
                        <td id="bengali-perc" class="cell-perc">—</td>
                        <td id="bengali-grade" class="cell-grade">—</td>
                    </tr>
                    <!-- Row: English -->
                    <tr id="row-english">
                        <td>English</td>
                        <td><input type="number" id="english-s1" class="mark-input" placeholder="—" data-max="40"></td>
                        <td><input type="number" id="english-p1" class="mark-input" placeholder="—" data-max="10"></td>
                        <td><input type="number" id="english-s2" class="mark-input" placeholder="—" data-max="40"></td>
                        <td><input type="number" id="english-p2" class="mark-input" placeholder="—" data-max="10"></td>
                        <td><input type="number" id="english-s3" class="mark-input" placeholder="—" data-max="90"></td>
                        <td><input type="number" id="english-p3" class="mark-input" placeholder="—" data-max="10"></td>
                        <td id="english-total" class="cell-total">— / 200</td>
                        <td id="english-perc" class="cell-perc">—</td>
                        <td id="english-grade" class="cell-grade">—</td>
                    </tr>
                    <!-- Row: Geography -->
                    <tr id="row-geography">
                        <td>Geography</td>
                        <td><input type="number" id="geography-s1" class="mark-input" placeholder="—" data-max="40"></td>
                        <td><input type="number" id="geography-p1" class="mark-input" placeholder="—" data-max="10"></td>
                        <td><input type="number" id="geography-s2" class="mark-input" placeholder="—" data-max="40"></td>
                        <td><input type="number" id="geography-p2" class="mark-input" placeholder="—" data-max="10"></td>
                        <td><input type="number" id="geography-s3" class="mark-input" placeholder="—" data-max="90"></td>
                        <td><input type="number" id="geography-p3" class="mark-input" placeholder="—" data-max="10"></td>
                        <td id="geography-total" class="cell-total">— / 200</td>
                        <td id="geography-perc" class="cell-perc">—</td>
                        <td id="geography-grade" class="cell-grade">—</td>
                    </tr>
                    <!-- Row: History -->
                    <tr id="row-history">
                        <td>History</td>
                        <td><input type="number" id="history-s1" class="mark-input" placeholder="—" data-max="40"></td>
                        <td><input type="number" id="history-p1" class="mark-input" placeholder="—" data-max="10"></td>
                        <td><input type="number" id="history-s2" class="mark-input" placeholder="—" data-max="40"></td>
                        <td><input type="number" id="history-p2" class="mark-input" placeholder="—" data-max="10"></td>
                        <td><input type="number" id="history-s3" class="mark-input" placeholder="—" data-max="90"></td>
                        <td><input type="number" id="history-p3" class="mark-input" placeholder="—" data-max="10"></td>
                        <td id="history-total" class="cell-total">— / 200</td>
                        <td id="history-perc" class="cell-perc">—</td>
                        <td id="history-grade" class="cell-grade">—</td>
                    </tr>
                    <!-- Row: Physics -->
                    <tr id="row-physics">
                        <td>Physics</td>
                        <td><input type="numbe
