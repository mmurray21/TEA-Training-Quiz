<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TEA Framework Quiz Game</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            overflow: hidden;
            min-height: 80vh;
        }
        
        .header {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }
        
        .header h1 {
            font-size: 2.2em;
            margin-bottom: 10px;
            font-weight: 300;
        }
        
        .content {
            padding: 30px;
        }
        
        .screen {
            display: none;
        }
        
        .screen.active {
            display: block;
        }
        
        /* Home Screen */
        .player-setup {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 10px;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .form-group {
            margin: 20px 0;
        }
        
        .form-group input {
            padding: 12px 20px;
            border: 2px solid #e1e5e9;
            border-radius: 25px;
            font-size: 16px;
            min-width: 200px;
            margin-right: 10px;
        }
        
        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 16px;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        
        .btn-success {
            background: linear-gradient(135deg, #00b894 0%, #00a085 100%);
            color: white;
        }
        
        .btn-danger {
            background: linear-gradient(135deg, #e17055 0%, #d63031 100%);
            color: white;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }
        
        .welcome-message {
            display: none;
            background: #d5f4e6;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
            text-align: center;
            color: #2c3e50;
        }
        
        .start-game-btn {
            background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
            color: white;
            padding: 20px 40px;
            border-radius: 15px;
            font-size: 18px;
            border: none;
            cursor: pointer;
            transition: transform 0.3s;
        }
        
        .start-game-btn:hover {
            transform: translateY(-3px);
        }
        
        /* Game Screen */
        .game-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .player-info {
            background: linear-gradient(135deg, #fd79a8 0%, #e84393 100%);
            color: white;
            padding: 15px 25px;
            border-radius: 25px;
            font-weight: 600;
        }
        
        .score-info {
            background: linear-gradient(135deg, #00b894 0%, #00a085 100%);
            color: white;
            padding: 15px 25px;
            border-radius: 25px;
            font-weight: 600;
        }
        
        .progress-container {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .progress-bar {
            background: #ecf0f1;
            border-radius: 10px;
            height: 20px;
            margin: 15px 0;
            overflow: hidden;
        }
        
        .progress-fill {
            background: linear-gradient(135deg, #00b894 0%, #00a085 100%);
            height: 100%;
            transition: width 0.3s;
            border-radius: 10px;
            width: 0%;
        }
        
        .question-container {
            background: white;
            border: 2px solid #e1e5e9;
            border-radius: 10px;
            padding: 30px;
            margin-bottom: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        .question-title {
            font-size: 1.3em;
            color: #2c3e50;
            margin-bottom: 20px;
            font-weight: 600;
        }
        
        .question-text {
            font-size: 1.1em;
            color: #2d3436;
            margin-bottom: 25px;
            line-height: 1.5;
        }
        
        /* Matching Questions */
        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        .match-column {
            background: #f8f9fa;
            padding: 15px;
            border-radius: 8px;
        }
        
        .match-item {
            background: white;
            padding: 12px;
            margin: 8px 0;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
            font-size: 14px;
        }
        
        .match-item:hover {
            transform: translateX(3px);
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .match-item.selected {
            border-color: #3498db;
            background: #e3f2fd;
        }
        
        .match-item.correct {
            border-color: #27ae60;
            background: #d5f4e6;
        }
        
        .match-item.incorrect {
            border-color: #e74c3c;
            background: #fdeaea;
        }
        
        /* Sorting Questions */
        .sorting-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }
        
        .category-box {
            background: #f8f9fa;
            border: 2px dashed #bdc3c7;
            border-radius: 8px;
            padding: 15px;
            min-height: 100px;
            text-align: center;
        }
        
        .category-title {
            font-weight: 600;
            color: #2c3e50;
            margin-bottom: 10px;
        }
        
        .sortable-items {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: center;
            margin-bottom: 15px;
        }
        
        .sortable-item {
            background: white;
            padding: 8px 12px;
            border-radius: 15px;
            cursor: grab;
            transition: all 0.3s;
            border: 2px solid #e1e5e9;
            font-size: 13px;
        }
        
        .sortable-item:hover {
            transform: scale(1.05);
        }
        
        .sortable-item.dragging {
            opacity: 0.5;
        }
        
        /* Multiple Choice */
        .multiple-choice-container {
            display: grid;
            gap: 10px;
        }
        
        .choice-option {
            background: #f8f9fa;
            padding: 15px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
        }
        
        .choice-option:hover {
            background: #e3f2fd;
            border-color: #3498db;
        }
        
        .choice-option.selected {
            background: #e3f2fd;
            border-color: #3498db;
        }
        
        .choice-option.correct {
            background: #d5f4e6;
            border-color: #27ae60;
        }
        
        .choice-option.incorrect {
            background: #fdeaea;
            border-color: #e74c3c;
        }
        
        /* Results */
        .results-container {
            text-align: center;
        }
        
        .final-score {
            background: linear-gradient(135deg, #f39c12 0%, #e67e22 100%);
            color: white;
            padding: 30px;
            border-radius: 15px;
            margin: 20px 0;
        }
        
        .final-score h2 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }
        
        .leaderboard {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 25px;
            margin: 20px 0;
            text-align: left;
        }
        
        .leaderboard h3 {
            color: #2c3e50;
            margin-bottom: 20px;
            font-size: 1.5em;
            text-align: center;
        }
        
        .leaderboard-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            margin: 10px 0;
            background: white;
            border-radius: 8px;
            border-left: 4px solid #3498db;
        }
        
        .leaderboard-item.top-score {
            border-left-color: #f39c12;
            background: linear-gradient(135deg, #fff5e6 0%, #ffecd2 100%);
        }
        
        @media (max-width: 768px) {
            .content {
                padding: 15px;
            }
            
            .matching-container {
                grid-template-columns: 1fr;
            }
            
            .sorting-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>TEA Framework Quiz Game</h1>
            <p>15 Questions • Individual Play • Shared Leaderboard</p>
        </div>
        
        <div class="content">
            <!-- Home Screen -->
            <div id="homeScreen" class="screen active">
                <div class="player-setup">
                    <h2>Enter Your Name to Start</h2>
                    <div class="form-group">
                        <input type="text" id="playerName" placeholder="Enter your name..." maxlength="20">
                        <button class="btn btn-primary" onclick="setPlayerName()">Join Game</button>
                    </div>
                    <div id="welcomeMessage" class="welcome-message">
                        <h3>Welcome, <span id="currentPlayerName"></span>!</h3>
                        <p>Ready to test your TEA Framework knowledge?</p>
                        <br>
                        <button class="start-game-btn" onclick="startGame()">Start Quiz Game</button>
                    </div>
                    <div style="margin-top: 30px;">
                        <button class="btn btn-success" onclick="showLeaderboard()">View Leaderboard</button>
                    </div>
                </div>
            </div>
            
            <!-- Game Screen -->
            <div id="gameScreen" class="screen">
                <div class="game-header">
                    <div class="player-info">Player: <span id="gamePlayerName"></span></div>
                    <div class="score-info">Score: <span id="currentScore">0</span>/15</div>
                    <button class="btn btn-primary" onclick="goHome()">Exit Game</button>
                </div>
                
                <div class="progress-container">
                    <div>Question <span id="questionNumber">1</span> of 15</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="progressFill"></div>
                    </div>
                </div>
                
                <div id="questionContainer" class="question-container">
                    <!-- Questions will be loaded here -->
                </div>
                
                <div style="text-align: center; margin-top: 20px;">
                    <button class="btn btn-primary" id="nextBtn" onclick="nextQuestion()" style="display: none;">Next Question</button>
                    <button class="btn btn-success" id="finishBtn" onclick="finishGame()" style="display: none;">Finish Game</button>
                </div>
            </div>
            
            <!-- Results Screen -->
            <div id="resultsScreen" class="screen">
                <div class="results-container">
                    <div class="final-score">
                        <h2>Quiz Complete!</h2>
                        <div>Your Score: <span id="finalScore"></span>/15 (<span id="finalPercentage"></span>%)</div>
                    </div>
                    
                    <div class="leaderboard">
                        <h3>🏆 Global Leaderboard</h3>
                        <div style="text-align: center; margin-bottom: 15px; padding: 10px; background: #e8f4fd; border-radius: 6px; font-size: 14px; color: #2c3e50;">
                            <strong>🌍 Shared Across All Players:</strong> This leaderboard shows scores from all players worldwide. Scores update automatically every 30 seconds.
                        </div>
                        <div id="leaderboardContainer">
                            <p style="text-align: center; color: #666;">Loading leaderboard...</p>
                        </div>
                    </div>
                    
                    <div style="text-align: center; margin-top: 30px;">
                        <button class="btn btn-primary" onclick="goHome()">Play Again</button>
                        <button class="btn btn-danger" onclick="clearAllScores()">Reset All Scores</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Game Questions (15 mixed types)
        const questions = [
            // Matching Questions (5)
            {
                type: 'matching',
                question: 'Match the terms with their definitions:',
                pairs: [
                    { term: 'Academic Feedback', definition: 'Timely, accurate, and specific feedback to assess progress' },
                    { term: 'Differentiation', definition: 'Tailoring instruction to meet needs of all students' },
                    { term: 'Assessment', definition: 'Formative and summative evaluation to inform instruction' }
                ]
            },
            {
                type: 'matching',
                question: 'Match the framework areas with their focus:',
                pairs: [
                    { term: 'Quality of Training', definition: 'EPP coursework and preparation effectiveness' },
                    { term: 'Quality of Practice', definition: 'Clinical experiences and field placements' },
                    { term: 'Quality of Support', definition: 'Coaching, feedback, and candidate monitoring' }
                ]
            },
            
            // Sorting Questions (5)
            {
                type: 'sorting',
                question: 'Sort these elements into the correct framework areas:',
                categories: ['Quality of Training', 'Quality of Practice', 'Quality of Support'],
                items: [
                    { text: 'Science of Reading instruction', category: 'Quality of Training' },
                    { text: 'Clinical placement selection', category: 'Quality of Practice' },
                    { text: 'Field supervisor training', category: 'Quality of Support' },
                    { text: 'Math content pedagogy', category: 'Quality of Training' },
                    { text: 'Observation systems', category: 'Quality of Support' }
                ]
            },
            {
                type: 'sorting',
                question: 'Categorize these pedagogical skills:',
                categories: ['Instruction', 'Assessment', 'Management'],
                items: [
                    { text: 'Questioning techniques', category: 'Instruction' },
                    { text: 'Formative assessment', category: 'Assessment' },
                    { text: 'Behavior management', category: 'Management' },
                    { text: 'Student engagement', category: 'Instruction' }
                ]
            },
            
            // Multiple Choice Questions (5)
            {
                type: 'multiple',
                question: 'What does EPP stand for in the TEA Framework?',
                options: [
                    'Education Preparation Provider',
                    'Elementary Pedagogy Program', 
                    'Educational Practice Protocol',
                    'Expert Preparation Process'
                ],
                correct: 0
            },
            {
                type: 'multiple',
                question: 'Which is a key component of the Science of Reading?',
                options: [
                    'Creative writing workshops',
                    'Phonemic awareness instruction',
                    'Independent reading time',
                    'Literature circles'
                ],
                correct: 1
            },
            {
                type: 'multiple',
                question: 'What is the primary purpose of differentiated instruction?',
                options: [
                    'To make lessons easier for all students',
                    'To group students by ability level',
                    'To meet the needs of all learners',
                    'To reduce teacher workload'
                ],
                correct: 2
            },
            {
                type: 'multiple',
                question: 'High-quality clinical placements should be:',
                options: [
                    'Long in duration only',
                    'Collaboratively designed and appropriately matched',
                    'Located in high-performing schools only',
                    'Supervised by university faculty exclusively'
                ],
                correct: 1
            },
            {
                type: 'multiple',
                question: 'Effective academic feedback should be:',
                options: [
                    'Given only at the end of lessons',
                    'Focused on praise and encouragement',
                    'Timely, accurate, and specific',
                    'Reserved for struggling students'
                ],
                correct: 2
            },
            
            // Additional Mixed Questions
            {
                type: 'matching',
                question: 'Match these assessment types:',
                pairs: [
                    { term: 'Formative Assessment', definition: 'Ongoing evaluation during instruction' },
                    { term: 'Summative Assessment', definition: 'Evaluation at the end of instruction' }
                ]
            },
            {
                type: 'sorting',
                question: 'Sort by when they occur in teacher preparation:',
                categories: ['Early Preparation', 'Clinical Practice', 'Support Systems'],
                items: [
                    { text: 'Coursework content', category: 'Early Preparation' },
                    { text: 'Student teaching', category: 'Clinical Practice' },
                    { text: 'Mentor training', category: 'Support Systems' }
                ]
            },
            {
                type: 'multiple',
                question: 'What is the main goal of candidate proficiency monitoring?',
                options: [
                    'To rank candidates against each other',
                    'To ensure candidates meet performance standards',
                    'To determine graduation dates',
                    'To assign clinical placements'
                ],
                correct: 1
            },
            {
                type: 'matching',
                question: 'Match observation focus areas:',
                pairs: [
                    { term: 'Student Engagement', definition: 'Active participation in learning activities' },
                    { term: 'Questioning', definition: 'Purposeful inquiry to elicit thinking' }
                ]
            },
            {
                type: 'multiple',
                question: 'Effective cooperating teachers should:',
                options: [
                    'Have advanced degrees only',
                    'Demonstrate instructional effectiveness and program alignment',
                    'Teach for more than 10 years',
                    'Work in urban schools exclusively'
                ],
                correct: 1
            },
            {
                type: 'sorting',
                question: 'Categorize these by review focus:',
                categories: ['Candidate Skills', 'Program Systems', 'Partnership Quality'],
                items: [
                    { text: 'Teaching effectiveness', category: 'Candidate Skills' },
                    { text: 'Data monitoring', category: 'Program Systems' },
                    { text: 'P-12 collaboration', category: 'Partnership Quality' }
                ]
            }
        ];

        // Game State
        let currentPlayer = '';
        let currentQuestionIndex = 0;
        let score = 0;
        let attemptsLeft = 2;
        let gameState = {
            selectedLeft: null,
            selectedRight: null,
            selectedChoice: null,
            questionAnswered: false
        };

        // Player Setup
        function setPlayerName() {
            const name = document.getElementById('playerName').value.trim();
            if (!name) {
                alert('Please enter your name!');
                return;
            }
            currentPlayer = name;
            document.getElementById('currentPlayerName').textContent = name;
            document.getElementById('welcomeMessage').style.display = 'block';
        }

        function startGame() {
            if (!currentPlayer) {
                alert('Please enter your name first!');
                return;
            }
            currentQuestionIndex = 0;
            score = 0;
            shuffleArray(questions);
            document.getElementById('gamePlayerName').textContent = currentPlayer;
            document.getElementById('currentScore').textContent = '0';
            showScreen('gameScreen');
            loadQuestion();
        }

        function showScreen(screenId) {
            document.querySelectorAll('.screen').forEach(screen => {
                screen.classList.remove('active');
            });
            document.getElementById(screenId).classList.add('active');
        }

        function goHome() {
            showScreen('homeScreen');
        }

        // Question Loading
        function loadQuestion() {
            const question = questions[currentQuestionIndex];
            const container = document.getElementById('questionContainer');
            
            document.getElementById('questionNumber').textContent = currentQuestionIndex + 1;
            document.getElementById('progressFill').style.width = ((currentQuestionIndex + 1) / questions.length) * 100 + '%';
            
            container.innerHTML = '';
            
            if (question.type === 'matching') {
                loadMatchingQuestion(question, container);
            } else if (question.type === 'sorting') {
                loadSortingQuestion(question, container);
            } else if (question.type === 'multiple') {
                loadMultipleChoiceQuestion(question, container);
            }
            
            document.getElementById('nextBtn').style.display = 'none';
            document.getElementById('finishBtn').style.display = 'none';
            
            // Reset game state
            attemptsLeft = 2;
            gameState = {
                selectedLeft: null,
                selectedRight: null,
                selectedChoice: null,
                questionAnswered: false
            };
        }

        function loadMatchingQuestion(question, container) {
            container.innerHTML = `
                <div class="question-title">Matching Question</div>
                <div class="question-text">${question.question}</div>
                <div style="background: #e8f4fd; padding: 15px; border-radius: 8px; margin: 15px 0; border-left: 4px solid #3498db;">
                    <strong>Instructions:</strong> Click one item from the left column, then click its matching item from the right column. You have <strong>2 attempts</strong> to get each pair correct.
                </div>
                <div style="text-align: center; margin: 10px 0; font-weight: 600; color: #2c3e50;">
                    Attempts remaining: <span id="attemptsDisplay">2</span>
                </div>
                <div class="matching-container">
                    <div class="match-column">
                        <h4>Terms</h4>
                        <div id="leftColumn"></div>
                    </div>
                    <div class="match-column">
                        <h4>Definitions</h4>
                        <div id="rightColumn"></div>
                    </div>
                </div>
            `;
            
            const leftColumn = document.getElementById('leftColumn');
            const rightColumn = document.getElementById('rightColumn');
            
            const terms = [...question.pairs];
            const definitions = [...question.pairs];
            shuffleArray(terms);
            shuffleArray(definitions);
            
            terms.forEach(pair => {
                const element = document.createElement('div');
                element.className = 'match-item';
                element.textContent = pair.term;
                element.dataset.term = pair.term;
                element.onclick = () => selectLeft(element);
                leftColumn.appendChild(element);
            });
            
            definitions.forEach(pair => {
                const element = document.createElement('div');
                element.className = 'match-item';
                element.textContent = pair.definition;
                element.dataset.term = pair.term;
                element.onclick = () => selectRight(element);
                rightColumn.appendChild(element);
            });
        }

        function loadSortingQuestion(question, container) {
            container.innerHTML = `
                <div class="question-title">Sorting Question</div>
                <div class="question-text">${question.question}</div>
                <div style="background: #e8f4fd; padding: 15px; border-radius: 8px; margin: 15px 0; border-left: 4px solid #3498db;">
                    <strong>Instructions:</strong> Drag and drop each item into the correct category box below. You can also click and move items. You have <strong>2 attempts</strong> to get the sorting correct.
                </div>
                <div style="text-align: center; margin: 10px 0; font-weight: 600; color: #2c3e50;">
                    Attempts remaining: <span id="attemptsDisplay">2</span>
                </div>
                <div class="sortable-items" id="sortableItems"></div>
                <div class="sorting-container" id="sortingContainer"></div>
                <div style="text-align: center; margin-top: 15px;">
                    <button class="btn btn-primary" onclick="checkSorting()">Check Answer</button>
                </div>
            `;
            
            const itemsContainer = document.getElementById('sortableItems');
            const sortingContainer = document.getElementById('sortingContainer');
            
            // Add items
            const items = [...question.items];
            shuffleArray(items);
            items.forEach(item => {
                const element = document.createElement('div');
                element.className = 'sortable-item';
                element.textContent = item.text;
                element.dataset.category = item.category;
                element.draggable = true;
                element.ondragstart = (e) => e.dataTransfer.setData('text', item.text);
                itemsContainer.appendChild(element);
            });
            
            // Add categories
            question.categories.forEach(category => {
                const box = document.createElement('div');
                box.className = 'category-box';
                box.innerHTML = `<div class="category-title">${category}</div>`;
                box.dataset.category = category;
                box.ondragover = (e) => e.preventDefault();
                box.ondrop = (e) => {
                    e.preventDefault();
                    const itemText = e.dataTransfer.getData('text');
                    const item = [...document.querySelectorAll('.sortable-item')].find(el => el.textContent === itemText);
                    if (item) {
                        box.appendChild(item);
                    }
                };
                sortingContainer.appendChild(box);
            });
        }

        function loadMultipleChoiceQuestion(question, container) {
            container.innerHTML = `
                <div class="question-title">Multiple Choice Question</div>
                <div class="question-text">${question.question}</div>
                <div style="background: #e8f4fd; padding: 15px; border-radius: 8px; margin: 15px 0; border-left: 4px solid #3498db;">
                    <strong>Instructions:</strong> Click on the best answer from the options below. You have <strong>2 attempts</strong> to select the correct answer.
                </div>
                <div style="text-align: center; margin: 10px 0; font-weight: 600; color: #2c3e50;">
                    Attempts remaining: <span id="attemptsDisplay">2</span>
                </div>
                <div class="multiple-choice-container" id="choicesContainer"></div>
            `;
            
            const choicesContainer = document.getElementById('choicesContainer');
            
            question.options.forEach((option, index) => {
                const element = document.createElement('div');
                element.className = 'choice-option';
                element.textContent = option;
                element.dataset.index = index;
                element.onclick = () => selectChoice(element, index);
                choicesContainer.appendChild(element);
            });
        }

        // Answer Checking
        function selectLeft(element) {
            document.querySelectorAll('#leftColumn .match-item').forEach(item => {
                item.classList.remove('selected');
            });
            element.classList.add('selected');
            gameState.selectedLeft = element.dataset.term;
            checkMatching();
        }

        function selectRight(element) {
            document.querySelectorAll('#rightColumn .match-item').forEach(item => {
                item.classList.remove('selected');
            });
            element.classList.add('selected');
            gameState.selectedRight = element.dataset.term;
            checkMatching();
        }

        function selectChoice(element, index) {
            document.querySelectorAll('.choice-option').forEach(option => {
                option.classList.remove('selected');
            });
            element.classList.add('selected');
            gameState.selectedChoice = index;
            
            setTimeout(() => {
                checkMultipleChoice();
            }, 500);
        }

        function checkMatching() {
            if (gameState.selectedLeft && gameState.selectedRight && !gameState.questionAnswered) {
                const isCorrect = gameState.selectedLeft === gameState.selectedRight;
                
                const leftElement = document.querySelector(`#leftColumn [data-term="${gameState.selectedLeft}"]`);
                const rightElement = document.querySelector(`#rightColumn [data-term="${gameState.selectedRight}"]`);
                
                if (isCorrect) {
                    leftElement.classList.add('correct');
                    rightElement.classList.add('correct');
                    leftElement.onclick = null;
                    rightElement.onclick = null;
                    score++;
                    updateScoreDisplay();
                    gameState.questionAnswered = true;
                } else {
                    leftElement.classList.add('incorrect');
                    rightElement.classList.add('incorrect');
                    attemptsLeft--;
                    
                    // Update attempts display
                    const attemptsDisplay = document.getElementById('attemptsDisplay');
                    if (attemptsDisplay) {
                        attemptsDisplay.textContent = attemptsLeft;
                    }
                    
                    if (attemptsLeft <= 0) {
                        // Show correct answer and disable further attempts
                        const question = questions[currentQuestionIndex];
                        question.pairs.forEach(pair => {
                            const leftItem = document.querySelector(`#leftColumn [data-term="${pair.term}"]`);
                            const rightItem = document.querySelector(`#rightColumn [data-term="${pair.term}"]`);
                            if (leftItem && rightItem && !leftItem.classList.contains('correct')) {
                                leftItem.style.background = '#fff3cd';
                                rightItem.style.background = '#fff3cd';
                                leftItem.style.borderColor = '#ffc107';
                                rightItem.style.borderColor = '#ffc107';
                                leftItem.onclick = null;
                                rightItem.onclick = null;
                            }
                        });
                        gameState.questionAnswered = true;
                    } else {
                        setTimeout(() => {
                            leftElement.classList.remove('incorrect', 'selected');
                            rightElement.classList.remove('incorrect', 'selected');
                        }, 1000);
                    }
                }
                
                gameState.selectedLeft = null;
                gameState.selectedRight = null;
                
                // Check if all pairs are matched or attempts exhausted
                const totalPairs = questions[currentQuestionIndex].pairs.length;
                const correctPairs = document.querySelectorAll('#leftColumn .correct').length;
                
                if (correctPairs === totalPairs || gameState.questionAnswered) {
                    setTimeout(showNextButton, 1000);
                }
            }
        }

        function checkSorting() {
            if (gameState.questionAnswered) return;
            
            const question = questions[currentQuestionIndex];
            let correct = 0;
            let allPlaced = true;
            
            // Check if all items are placed in categories
            const unplacedItems = document.querySelectorAll('#sortableItems .sortable-item');
            if (unplacedItems.length > 0) {
                alert('Please place all items in categories before checking your answer.');
                return;
            }
            
            question.categories.forEach(category => {
                const box = document.querySelector(`[data-category="${category}"]`);
                const items = box.querySelectorAll('.sortable-item');
                
                items.forEach(item => {
                    if (item.dataset.category === category) {
                        item.style.background = '#d5f4e6';
                        item.style.borderColor = '#27ae60';
                        correct++;
                    } else {
                        item.style.background = '#fdeaea';
                        item.style.borderColor = '#e74c3c';
                    }
                });
            });
            
            const isFullyCorrect = correct === question.items.length;
            
            if (isFullyCorrect) {
                score++;
                updateScoreDisplay();
                gameState.questionAnswered = true;
                setTimeout(showNextButton, 1500);
            } else {
                attemptsLeft--;
                
                // Update attempts display
                const attemptsDisplay = document.getElementById('attemptsDisplay');
                if (attemptsDisplay) {
                    attemptsDisplay.textContent = attemptsLeft;
                }
                
                if (attemptsLeft <= 0) {
                    // Show correct answers and disable further attempts
                    question.items.forEach(item => {
                        const element = document.querySelector(`[data-category] .sortable-item`);
                        const elements = [...document.querySelectorAll('.sortable-item')];
                        const targetElement = elements.find(el => el.textContent === item.text);
                        if (targetElement && targetElement.dataset.category !== item.category) {
                            targetElement.style.background = '#fff3cd';
                            targetElement.style.borderColor = '#ffc107';
                        }
                    });
                    gameState.questionAnswered = true;
                    document.querySelector('.btn').disabled = true;
                    setTimeout(showNextButton, 1500);
                } else {
                    // Reset for next attempt
                    setTimeout(() => {
                        question.items.forEach(item => {
                            const elements = [...document.querySelectorAll('.sortable-item')];
                            const element = elements.find(el => el.textContent === item.text);
                            if (element) {
                                element.style.background = 'white';
                                element.style.borderColor = '#e1e5e9';
                                // Move back to sortable items area
                                document.getElementById('sortableItems').appendChild(element);
                            }
                        });
                    }, 2000);
                }
            }
        }

        function checkMultipleChoice() {
            const question = questions[currentQuestionIndex];
            const isCorrect = gameState.selectedChoice === question.correct;
            
            document.querySelectorAll('.choice-option').forEach((option, index) => {
                if (index === question.correct) {
                    option.classList.add('correct');
                } else if (index === gameState.selectedChoice && !isCorrect) {
                    option.classList.add('incorrect');
                }
                option.onclick = null;
            });
            
            if (isCorrect) {
                score++;
                updateScoreDisplay();
            }
            
            setTimeout(showNextButton, 1500);
        }

        function updateScoreDisplay() {
            document.getElementById('currentScore').textContent = score;
        }

        function showNextButton() {
            if (currentQuestionIndex < questions.length - 1) {
                document.getElementById('nextBtn').style.display = 'inline-block';
            } else {
                document.getElementById('finishBtn').style.display = 'inline-block';
            }
        }

        function nextQuestion() {
            currentQuestionIndex++;
            loadQuestion();
        }

        function finishGame() {
            const percentage = Math.round((score / questions.length) * 100);
            
            document.getElementById('finalScore').textContent = score;
            document.getElementById('finalPercentage').textContent = percentage;
            
            // Save score to leaderboard
            saveScore(currentPlayer, score, percentage);
            
            showScreen('resultsScreen');
            displayLeaderboard();
        }

        // Database configuration for shared leaderboard
        const DATABASE_URL = 'https://api.jsonbin.io/v3/b/6897dc8e43b1c97be91a9747'; // Your JSONBin.io bin ID
        const API_KEY = '$2a$10$GuRQpdlSCdg3oMwXd.tBmuLpKlF/2lpojcMCL13eC5E3Bw4qHu0ee'; // Your JSONBin.io API key

        function saveScore(playerName, finalScore, percentage) {
            // Save locally as backup
            let localScores = JSON.parse(localStorage.getItem('teaQuizScores') || '[]');
            const newScore = {
                name: playerName,
                score: finalScore,
                percentage: percentage,
                date: new Date().toLocaleDateString(),
                timestamp: Date.now(),
                id: Math.random().toString(36).substr(2, 9)
            };
            
            localScores.push(newScore);
            localScores.sort((a, b) => b.score - a.score);
            localStorage.setItem('teaQuizScores', JSON.stringify(localScores));
            
            // Save to shared database
            saveToSharedDatabase(newScore);
        }

        async function saveToSharedDatabase(scoreEntry) {
            try {
                // First, get current scores
                const currentScores = await fetchSharedScores();
                
                // Add new score
                currentScores.push(scoreEntry);
                
                // Remove duplicates by same player (keep highest score)
                const playerScores = {};
                currentScores.forEach(score => {
                    if (!playerScores[score.name] || playerScores[score.name].score < score.score) {
                        playerScores[score.name] = score;
                    }
                });
                
                // Convert back to array and sort
                const updatedScores = Object.values(playerScores);
                updatedScores.sort((a, b) => b.score - a.score);
                
                // Save back to database
                const response = await fetch(DATABASE_URL, {
                    method: 'PUT',
                    headers: {
                        'Content-Type': 'application/json',
                        'X-Master-Key': API_KEY
                    },
                    body: JSON.stringify({ scores: updatedScores })
                });
                
                if (response.ok) {
                    console.log('Score saved to shared database');
                    // Update local display
                    displaySharedScores(updatedScores);
                } else {
                    throw new Error('Failed to save to database');
                }
            } catch (error) {
                console.log('Could not save to shared database, using local storage only:', error);
                displayLeaderboard();
            }
        }

        async function fetchSharedScores() {
            try {
                const response = await fetch(DATABASE_URL + '/latest', {
                    headers: {
                        'X-Master-Key': API_KEY
                    }
                });
                
                if (response.ok) {
                    const data = await response.json();
                    return data.record.scores || [];
                } else {
                    throw new Error('Failed to fetch scores');
                }
            } catch (error) {
                console.log('Could not fetch shared scores, using local storage:', error);
                return JSON.parse(localStorage.getItem('teaQuizScores') || '[]');
            }
        }

        function displaySharedScores(scores) {
            const container = document.getElementById('leaderboardContainer');
            
            if (scores.length === 0) {
                container.innerHTML = '<p style="text-align: center; color: #666;">No scores yet. Be the first to play!</p>';
                return;
            }
            
            container.innerHTML = '';
            
            scores.slice(0, 10).forEach((scoreEntry, index) => {
                const item = document.createElement('div');
                item.className = 'leaderboard-item';
                if (index === 0) {
                    item.classList.add('top-score');
                }
                
                item.innerHTML = `
                    <div>
                        <strong>${index + 1}. ${scoreEntry.name}</strong>
                        <div style="font-size: 0.9em; color: #666;">${scoreEntry.date}</div>
                    </div>
                    <div>
                        <strong>${scoreEntry.score}/15 (${scoreEntry.percentage}%)</strong>
                    </div>
                `;
                
                container.appendChild(item);
            });
        }

        async function displayLeaderboard() {
            try {
                // Show loading message
                const container = document.getElementById('leaderboardContainer');
                container.innerHTML = '<p style="text-align: center; color: #666;">Loading shared leaderboard...</p>';
                
                // Fetch and display shared scores
                const sharedScores = await fetchSharedScores();
                displaySharedScores(sharedScores);
            } catch (error) {
                // Fall back to local scores
                const localScores = JSON.parse(localStorage.getItem('teaQuizScores') || '[]');
                displaySharedScores(localScores);
            }
        }

        function showLeaderboard() {
            displayLeaderboard();
            showScreen('resultsScreen');
            
            // Hide the final score section when viewing leaderboard from home
            document.querySelector('.final-score').style.display = 'none';
            
            // Show it again when finishing a game
            setTimeout(() => {
                document.querySelector('.final-score').style.display = 'block';
            }, 100);
        }

        async function clearAllScores() {
            if (confirm('Are you sure you want to clear all scores from the shared leaderboard?')) {
                try {
                    // Clear shared database
                    const response = await fetch(DATABASE_URL, {
                        method: 'PUT',
                        headers: {
                            'Content-Type': 'application/json',
                            'X-Master-Key': API_KEY
                        },
                        body: JSON.stringify({ scores: [] })
                    });
                    
                    if (response.ok) {
                        console.log('Shared leaderboard cleared');
                    }
                } catch (error) {
                    console.log('Could not clear shared database:', error);
                }
                
                // Also clear local storage
                localStorage.removeItem('teaQuizScores');
                displayLeaderboard();
            }
        }

        // Auto-refresh leaderboard every 30 seconds to show new scores from other players
        setInterval(async () => {
            if (document.getElementById('resultsScreen').classList.contains('active')) {
                const sharedScores = await fetchSharedScores();
                displaySharedScores(sharedScores);
            }
        }, 30000);

        // Utility function to shuffle array
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
        }

        // Add Enter key support for player name input
        document.getElementById('playerName').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                setPlayerName();
            }
        });

        // Initialize leaderboard display on page load
        document.addEventListener('DOMContentLoaded', function() {
            displayLeaderboard();
        });
    </script>
</body>
</html># TEA-Training-Quiz
