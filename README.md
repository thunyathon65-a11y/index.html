# index.html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FinanceQuest: ผจญภัยคลังหลวง</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #4A90E2;
            --primary-light: #EBF3FA;
            --primary-dark: #2B6CB0;
            --secondary: #6C5CE7;
            --accent: #FF7675;
            --success: #00B894;
            --warning: #FDCB6E;
            --bg-gradient: linear-gradient(135deg, #E0C3FC 0%, #8EC5FC 100%);
            --card-bg: rgba(255, 255, 255, 0.95);
            --text-dark: #2D3436;
            --text-muted: #636E72;
            --shadow-soft: 0 10px 30px rgba(0, 0, 0, 0.1);
            --shadow-btn: 0 4px 12px rgba(74, 144, 226, 0.3);
            --radius-lg: 24px;
            --radius-md: 16px;
            --radius-sm: 10px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Kanit', sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: var(--bg-gradient);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            color: var(--text-dark);
        }

        .container {
            width: 100%;
            max-width: 550px;
            background: var(--card-bg);
            backdrop-filter: blur(10px);
            border-radius: var(--radius-lg);
            padding: 28px 24px;
            box-shadow: var(--shadow-soft);
            border: 2px solid rgba(255, 255, 255, 0.8);
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
        }

        /* Title & Header */
        .app-title {
            text-align: center;
            font-size: 26px;
            font-weight: 700;
            color: var(--primary-dark);
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .app-subtitle {
            text-align: center;
            font-size: 14px;
            color: var(--text-muted);
            margin-bottom: 24px;
        }

        /* Screens */
        .screen {
            display: none;
            animation: fadeIn 0.4s cubic-bezier(0.39, 0.575, 0.565, 1) forwards;
        }

        .screen.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Login Screen */
        .input-group {
            margin-bottom: 20px;
        }

        .input-label {
            display: block;
            font-size: 15px;
            font-weight: 500;
            margin-bottom: 8px;
            color: var(--text-dark);
        }

        .custom-input {
            width: 100%;
            padding: 14px 18px;
            font-size: 16px;
            border: 2px solid #E2E8F0;
            border-radius: var(--radius-md);
            outline: none;
            transition: all 0.2s ease;
            background: #F8FAFC;
        }

        .custom-input:focus {
            border-color: var(--primary);
            background: #FFF;
            box-shadow: 0 0 0 4px rgba(74, 144, 226, 0.15);
        }

        .rules-card {
            background: var(--primary-light);
            border-radius: var(--radius-md);
            padding: 16px;
            margin-bottom: 24px;
            border-left: 5px solid var(--primary);
        }

        .rules-card h4 {
            font-size: 15px;
            color: var(--primary-dark);
            margin-bottom: 8px;
        }

        .rules-card ul {
            list-style: none;
            font-size: 13.5px;
            color: var(--text-muted);
            line-height: 1.6;
        }

        .rules-card li {
            position: relative;
            padding-left: 20px;
        }

        .rules-card li::before {
            content: "•";
            color: var(--primary);
            font-weight: bold;
            font-size: 18px;
            position: absolute;
            left: 4px;
            top: -2px;
        }

        /* Primary Button */
        .btn-primary {
            width: 100%;
            padding: 16px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            border: none;
            border-radius: var(--radius-md);
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            box-shadow: var(--shadow-btn);
            transition: all 0.2s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 16px rgba(74, 144, 226, 0.4);
        }

        .btn-primary:active {
            transform: translateY(1px);
        }

        /* Top Info Bar (Game) */
        .info-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: #F8FAFC;
            padding: 12px 18px;
            border-radius: var(--radius-md);
            margin-bottom: 16px;
            border: 1px solid #E2E8F0;
        }

        .info-item {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 14px;
            font-weight: 600;
            color: var(--text-dark);
        }

        .info-value {
            color: var(--primary-dark);
            font-size: 16px;
        }

        /* Timer Bar */
        .timer-container {
            margin-bottom: 20px;
        }

        .timer-header {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            font-weight: 600;
            margin-bottom: 6px;
            color: var(--text-muted);
        }

        .timer-bar-bg {
            width: 100%;
            height: 12px;
            background: #E2E8F0;
            border-radius: 10px;
            overflow: hidden;
            position: relative;
        }

        .timer-bar-fill {
            height: 100%;
            width: 100%;
            background: linear-gradient(90deg, #00B894 0%, #00CEC9 100%);
            border-radius: 10px;
            transition: width 0.3s linear, background 0.3s ease;
        }

        .timer-warning {
            background: linear-gradient(90deg, #FF7675 0%, #D63031 100%) !important;
            animation: pulse 0.8s infinite alternate;
        }

        @keyframes pulse {
            from { opacity: 1; }
            to { opacity: 0.7; }
        }

        /* Question Box */
        .question-box {
            background: white;
            border: 2px solid #E2E8F0;
            border-radius: var(--radius-md);
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.03);
        }

        .question-number {
            font-size: 13px;
            font-weight: 600;
            color: var(--secondary);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 6px;
        }

        .question-text {
            font-size: 17px;
            font-weight: 600;
            line-height: 1.5;
            color: var(--text-dark);
        }

        /* Options Grid */
        .options-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
            margin-bottom: 20px;
        }

        .option-btn {
            width: 100%;
            padding: 14px 18px;
            background: white;
            border: 2px solid #E2E8F0;
            border-radius: var(--radius-md);
            text-align: left;
            font-size: 15px;
            font-weight: 500;
            color: var(--text-dark);
            cursor: pointer;
            transition: all 0.2s ease;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .option-btn:hover:not(:disabled) {
            border-color: var(--primary);
            background: var(--primary-light);
            transform: translateY(-2px);
        }

        .option-btn.correct {
            background: #E6FFFA !important;
            border-color: var(--success) !important;
            color: #00695C !important;
            font-weight: 600;
        }

        .option-btn.wrong {
            background: #FFE3E3 !important;
            border-color: var(--accent) !important;
            color: #C53030 !important;
            font-weight: 600;
        }

        .option-btn:disabled {
            cursor: default;
        }

        /* Feedback Message */
        .feedback-box {
            min-height: 48px;
            border-radius: var(--radius-sm);
            padding: 10px 14px;
            font-size: 14px;
            font-weight: 500;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            opacity: 0;
            transition: opacity 0.2s ease;
            margin-bottom: 16px;
        }

        .feedback-box.show {
            opacity: 1;
        }

        .feedback-box.correct {
            background: #D4EDDA;
            color: #155724;
            border: 1px solid #C3E6CB;
        }

        .feedback-box.wrong {
            background: #F8D7DA;
            color: #721C24;
            border: 1px solid #F5C6CB;
        }

        /* Game Over Screen */
        .result-card {
            text-align: center;
            padding: 20px 0;
        }

        .trophy-icon {
            font-size: 64px;
            margin-bottom: 12px;
            animation: bounce 1s ease infinite alternate;
        }

        @keyframes bounce {
            from { transform: translateY(0); }
            to { transform: translateY(-10px); }
        }

        .score-display {
            font-size: 42px;
            font-weight: 700;
            color: var(--primary-dark);
            margin: 10px 0;
        }

        .result-details {
            background: #F8FAFC;
            border-radius: var(--radius-md);
            padding: 16px;
            margin: 20px 0;
            border: 1px solid #E2E8F0;
        }

        .detail-row {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px dashed #E2E8F0;
            font-size: 14px;
        }

        .detail-row:last-child {
            border-bottom: none;
        }

        .detail-label {
            color: var(--text-muted);
        }

        .detail-value {
            font-weight: 600;
            color: var(--text-dark);
        }

        /* Floating Animation Elements */
        .floating-add-time {
            position: absolute;
            color: var(--success);
            font-weight: bold;
            font-size: 20px;
            pointer-events: none;
            animation: floatUp 0.8s ease-out forwards;
        }

        @keyframes floatUp {
            0% { opacity: 1; transform: translateY(0); }
            100% { opacity: 0; transform: translateY(-30px); }
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- APP HEADER -->
        <h1 class="app-title">💰 FinanceQuest</h1>
        <p class="app-subtitle">ผจญภัยคลังหลวง • แบบทดสอบการคลังของรัฐ</p>

        <!-- SCREEN 1: LOGIN / START -->
        <div id="screen-login" class="screen active">
            <div class="input-group">
                <label class="input-label" for="student-id">👤 กรุณากรอกรหัสนักเรียน</label>
                <input type="text" id="student-id" class="custom-input" placeholder="เช่น 6601001" maxlength="15" autocomplete="off">
            </div>

            <div class="rules-card">
                <h4>กติการะหว่างเล่น 🎯</h4>
                <ul>
                    <li>คำถามทั้งหมด 10 ข้อ สลับโจทย์และตัวเลือกทุกครั้ง</li>
                    <li>เวลาเริ่มต้น <b>150 วินาที</b></li>
                    <li>ตอบถูก: <b>+1 คะแนน</b> และได้ <b>+10 วินาที</b> เพิ่มในเวลา</li>
                    <li>ตอบผิด: ได้รับเฉลยทันที (ไม่ได้คะแนน)</li>
                </ul>
            </div>

            <button class="btn-primary" onclick="startGame()">
                🚀 เริ่มเล่นเกม
            </button>
        </div>

        <!-- SCREEN 2: GAMEPLAY -->
        <div id="screen-game" class="screen">
            <!-- Top Info -->
            <div class="info-bar">
                <div class="info-item">
                    <span>👤</span>
                    <span id="display-student-id" class="info-value">-</span>
                </div>
                <div class="info-item">
                    <span>⭐ คะแนน:</span>
                    <span id="display-score" class="info-value">0</span>
                </div>
            </div>

            <!-- Timer Bar -->
            <div class="timer-container">
                <div class="timer-header">
                    <span>⏱️ เวลาที่เหลือ</span>
                    <span id="timer-text">150 วินาที</span>
                </div>
                <div class="timer-bar-bg">
                    <div id="timer-bar" class="timer-bar-fill"></div>
                </div>
            </div>

            <!-- Question Box -->
            <div class="question-box">
                <div id="question-num" class="question-number">ข้อที่ 1 / 10</div>
                <div id="question-text" class="question-text">กำลังโหลดคำถาม...</div>
            </div>

            <!-- Options -->
            <div id="options-grid" class="options-grid">
                <!-- Option Buttons Generated Dynamically -->
            </div>

            <!-- Feedback -->
            <div id="feedback-box" class="feedback-box"></div>
        </div>

        <!-- SCREEN 3: GAME OVER -->
        <div id="screen-result" class="screen">
            <div class="result-card">
                <div class="trophy-icon" id="result-icon">🏆</div>
                <h2>สรุปผลการทดสอบ</h2>
                <div class="score-display" id="final-score">0 / 10</div>
                <p id="score-comment" style="color: var(--text-muted); font-size: 15px;">ยอดเยี่ยมมาก!</p>

                <div class="result-details">
                    <div class="detail-row">
                        <span class="detail-label">รหัสนักเรียน</span>
                        <span class="detail-value" id="res-student-id">-</span>
                    </div>
                    <div class="detail-row">
                        <span class="detail-label">ตอบถูกต้อง</span>
                        <span class="detail-value" id="res-correct">0 ข้อ</span>
                    </div>
                    <div class="detail-row">
                        <span class="detail-label">เวลาที่ใช้ไป</span>
                        <span class="detail-value" id="res-time-used">0 วินาที</span>
                    </div>
                </div>

                <button class="btn-primary" onclick="resetToLogin()">
                    🔄 เล่นใหม่อีกครั้ง
                </button>
            </div>
        </div>
    </div>

    <script>
        // --- AUDIO SYNTHESIZER (Web Audio API) ---
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

        function playSound(type) {
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.connect(gain);
            gain.connect(audioCtx.destination);

            const now = audioCtx.currentTime;

            if (type === 'click') {
                osc.frequency.setValueAtTime(400, now);
                gain.gain.setValueAtTime(0.1, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.05);
                osc.start(now);
                osc.stop(now + 0.05);
            } else if (type === 'correct') {
                osc.frequency.setValueAtTime(523.25, now); // C5
                osc.frequency.setValueAtTime(659.25, now + 0.08); // E5
                osc.frequency.setValueAtTime(783.99, now + 0.16); // G5
                gain.gain.setValueAtTime(0.15, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.3);
                osc.start(now);
                osc.stop(now + 0.3);
            } else if (type === 'wrong') {
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(220, now); // A3
                osc.frequency.setValueAtTime(174.61, now + 0.1); // F3
                gain.gain.setValueAtTime(0.15, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.25);
                osc.start(now);
                osc.stop(now + 0.25);
            } else if (type === 'gameover') {
                osc.frequency.setValueAtTime(300, now);
                osc.frequency.linearRampToValueAtTime(150, now + 0.4);
                gain.gain.setValueAtTime(0.2, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.4);
                osc.start(now);
                osc.stop(now + 0.4);
            }
        }

        // --- QUESTION BANK ---
        const baseQuestions = [
            {
                q: "ภาษีประเภทใดถือเป็น 'ภาษีทางตรง' (Direct Tax)?",
                options: ["ภาษีมูลค่าเพิ่ม (VAT)", "ภาษีเงินได้บุคคลธรรมดา", "ภาษีสรรพสามิต", "ภาษีศุลกากร"],
                answer: 1
            },
            {
                q: "งบประมาณแผ่นดินของประเทศไทยโดยปกติเริ่มนับปีงบประมาณตั้งแต่วันใด?",
                options: ["1 มกราคม", "1 เมษายน", "1 กรกฎาคม", "1 ตุลาคม"],
                answer: 3
            },
            {
                q: "หน่วยงานใดมีหน้าที่จัดเก็บ 'ภาษีเงินได้' และ 'ภาษีมูลค่าเพิ่ม'?",
                options: ["กรมสรรพากร", "กรมสรรพสามิต", "กรมศุลกากร", "ธนาคารแห่งประเทศไทย"],
                answer: 0
            },
            {
                q: "กรณีที่รัฐบาลมีรายได้น้อยกว่ารายจ่าย เรียกว่าภาวะใด?",
                options: ["งบประมาณเกินพด", "งบประมาณสมดุล", "งบประมาณขาดพด", "งบประมาณสำรอง"],
                answer: 2
            },
            {
                q: "นโยบายการคลัง (Fiscal Policy) อยู่ภายใต้การดูแลของหน่วยงานใดหลัก?",
                options: ["ธนาคารแห่งประเทศไทย", "กระทรวงการคลัง", "ตลาดหลักทรัพย์แห่งประเทศไทย", "สภาการกสิกรไทย"],
                answer: 1
            },
            {
                q: "ภาษีสรรพสามิต (Excise Tax) มักจัดเก็บจากสินค้าประเภทใด?",
                options: ["สินค้าเกษตรพื้นบ้าน", "สินค้าเฉพาะ เช่น สุรา น้ำมัน รถยนต์", "สินค้าส่งออกต่างประเทศ", "บริการการศึกษา"],
                answer: 1
            },
            {
                q: "หนี้ที่รัฐบาลกู้ยืมเพื่อนำมาใช้จ่ายเมื่อรายได้ไม่พอ เรียกว่าอะไร?",
                options: ["หนี้ครัวเรือน", "หนี้สาธารณะ", "หนี้การค้า", "หนี้ส่วนบุคคล"],
                answer: 1
            },
            {
                q: "วัตถุประสงค์สำคัญที่สุดของการเก็บภาษีอากรคืออะไร?",
                options: ["เพื่อทำให้ประชาชนมีรายได้ลดลง", "เพื่อนำเงินมาพัฒนาประเทศและจัดบริการสาธารณะ", "เพื่อเก็บสะสมไว้ในคลังโดยไม่ใช้", "เพื่อแข่งขันกับต่างประเทศ"],
                answer: 1
            },
            {
                q: "เครื่องมือหลักของ 'นโยบายการคลัง' ประกอบด้วยสิ่งใดบ้าง?",
                options: ["อัตราดอกเบี้ย และ อัตราแลกเปลี่ยน", "รายได้รัฐบาล (ภาษี) และ รายจ่ายรัฐบาล", "ปริมาณเงินในระบบ และ อัตราเงินเฟ้อ", "การซื้อขายหุ้น และ พันธบัตรเอกชน"],
                answer: 1
            },
            {
                q: "อัตราภาษีมูลค่าเพิ่ม (VAT) มาตรฐานปัจจุบันที่จัดเก็บจริงในประเทศไทยคือเท่าใด?",
                options: ["5%", "7%", "10%", "12%"],
                answer: 1
            }
        ];

        // --- GAME STATE ---
        let studentId = "";
        let currentQuestions = [];
        let currentQIndex = 0;
        let score = 0;
        let timer = 150;
        let maxTime = 150;
        let timerInterval = null;
        let isAnswering = false;

        // --- UTILS ---
        function shuffleArray(array) {
            let arr = [...array];
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }

        function switchScreen(screenId) {
            document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
            document.getElementById(screenId).classList.add('active');
        }

        // --- GAME LOGIC ---
        function startGame() {
            const input = document.getElementById('student-id').value.trim();
            if (!input) {
                alert('กรุณากรอกรหัสนักเรียนก่อนเริ่มเกมครับ!');
                return;
            }

            playSound('click');
            studentId = input;
            score = 0;
            currentQIndex = 0;
            timer = 150;
            maxTime = 150;
            isAnswering = false;

            // Prepare randomized questions & options
            currentQuestions = shuffleArray(baseQuestions).map(q => {
                const choices = q.options.map((opt, idx) => ({ text: opt, isCorrect: idx === q.answer }));
                const shuffledChoices = shuffleArray(choices);
                return {
                    question: q.q,
                    choices: shuffledChoices
                };
            });

            // UI Updates
            document.getElementById('display-student-id').innerText = studentId;
            document.getElementById('display-score').innerText = score;

            switchScreen('screen-game');
            startTimer();
            loadQuestion();
        }

        function startTimer() {
            clearInterval(timerInterval);
            updateTimerUI();

            timerInterval = setInterval(() => {
                timer--;
                updateTimerUI();

                if (timer <= 0) {
                    clearInterval(timerInterval);
                    endGame(false); // Time out
                }
            }, 1000);
        }

        function updateTimerUI() {
            const timerText = document.getElementById('timer-text');
            const timerBar = document.getElementById('timer-bar');

            timerText.innerText = `${timer} วินาที`;
            const percentage = Math.max(0, Math.min(100, (timer / maxTime) * 100));
            timerBar.style.width = `${percentage}%`;

            if (timer <= 20) {
                timerBar.classList.add('timer-warning');
            } else {
                timerBar.classList.remove('timer-warning');
            }
        }

        function loadQuestion() {
            if (currentQIndex >= currentQuestions.length) {
                endGame(true); // Completed all
                return;
            }

            isAnswering = false;
            const qData = currentQuestions[currentQIndex];

            document.getElementById('question-num').innerText = `ข้อที่ ${currentQIndex + 1} / ${currentQuestions.length}`;
            document.getElementById('question-text').innerText = qData.question;

            const feedbackBox = document.getElementById('feedback-box');
            feedbackBox.className = 'feedback-box';
            feedbackBox.innerText = '';

            const grid = document.getElementById('options-grid');
            grid.innerHTML = '';

            qData.choices.forEach((choice, index) => {
                const btn = document.createElement('button');
                btn.className = 'option-btn';
                btn.innerHTML = `<span>${index + 1}. ${choice.text}</span>`;
                btn.onclick = () => selectOption(index, choice.isCorrect);
                grid.appendChild(btn);
            });
        }

        function selectOption(selectedIndex, isCorrect) {
            if (isAnswering) return;
            isAnswering = true;

            const qData = currentQuestions[currentQIndex];
            const buttons = document.querySelectorAll('.option-btn');
            const feedbackBox = document.getElementById('feedback-box');

            // Disable all buttons
            buttons.forEach(btn => btn.disabled = true);

            if (isCorrect) {
                playSound('correct');
                score++;
                timer += 10; // +10 Seconds
                if (timer > maxTime) maxTime = timer; // expand max if exceeds

                buttons[selectedIndex].classList.add('correct');
                buttons[selectedIndex].innerHTML += ` <span>✨ +10s</span>`;

                feedbackBox.className = 'feedback-box correct show';
                feedbackBox.innerText = '🎉 ถูกต้อง! (+1 คะแนน, +10 วินาที)';

                document.getElementById('display-score').innerText = score;
                showFloatingTime();
            } else {
                playSound('wrong');
                buttons[selectedIndex].classList.add('wrong');

                // Highlight correct option
                const correctIdx = qData.choices.findIndex(c => c.isCorrect);
                if (correctIdx !== -1) {
                    buttons[correctIdx].classList.add('correct');
                }

                feedbackBox.className = 'feedback-box wrong show';
                feedbackBox.innerText = `❌ ตอบผิด! เฉลย: ${qData.choices[correctIdx].text}`;
            }

            updateTimerUI();

            // Delay before next question
            setTimeout(() => {
                currentQIndex++;
                loadQuestion();
            }, 1800);
        }

        function showFloatingTime() {
            const timerContainer = document.querySelector('.timer-container');
            const floatElem = document.createElement('div');
            floatElem.className = 'floating-add-time';
            floatElem.innerText = '+10s ⏳';
            floatElem.style.right = '20px';
            floatElem.style.top = '0px';

            timerContainer.style.position = 'relative';
            timerContainer.appendChild(floatElem);

            setTimeout(() => floatElem.remove(), 800);
        }

        function endGame(completed) {
            clearInterval(timerInterval);
            playSound('gameover');

            const timeUsed = 150 - Math.max(0, timer);

            document.getElementById('final-score').innerText = `${score} / ${currentQuestions.length}`;
            document.getElementById('res-student-id').innerText = studentId;
            document.getElementById('res-correct').innerText = `${score} ข้อ`;
            document.getElementById('res-time-used').innerText = `${Math.max(1, timeUsed)} วินาที`;

            const iconElem = document.getElementById('result-icon');
            const commentElem = document.getElementById('score-comment');

            if (score >= 8) {
                iconElem.innerText = '🏆';
                commentElem.innerText = 'เก่งมาก! คุณคือผู้เชี่ยวชาญด้านการคลังหลวง';
            } else if (score >= 5) {
                iconElem.innerText = '🌟';
                commentElem.innerText = 'ทำได้ดี! ความรู้การคลังของคุณอยู่ในระดับเกณฑ์ดี';
            } else {
                iconElem.innerText = '💪';
                commentElem.innerText = 'พยายามอีกนิด! ลองทบทวนแล้วมาเล่นใหม่อีกรอบนะ';
            }

            switchScreen('screen-result');
        }

        function resetToLogin() {
            playSound('click');
            document.getElementById('student-id').value = '';
            switchScreen('screen-login');
        }
    </script>
</body>
</html>
