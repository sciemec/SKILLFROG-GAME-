<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SkillForge: The Future-Ready Science & Engineering RPG</title>
    <style>
        /* Base Styles - Start of the CSS */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f2f5;
            color: #333;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
        }

        .container {
            width: 95%;
            max-width: 1200px;
            margin: 20px auto;
            background: #fff;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            border-radius: 12px;
            padding: 25px;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-bottom: 20px;
            border-bottom: 3px solid #0056b3;
            margin-bottom: 20px;
        }

        h1 {
            color: #0056b3;
            font-size: 2em;
            margin: 0;
            display: flex;
            align-items: center;
        }

        .logo {
            height: 40px;
            margin-right: 15px;
        }

        .profile-bar {
            display: flex;
            gap: 15px;
            align-items: center;
            font-weight: bold;
            font-size: 1.1em;
        }

        .xp-bar {
            background: #ddd;
            border-radius: 15px;
            width: 150px;
            height: 20px;
            overflow: hidden;
            border: 1px solid #ccc;
        }

        .xp-fill {
            height: 100%;
            background-color: #ff9900;
            transition: width 0.5s ease-in-out;
            text-align: center;
            color: white;
            font-size: 0.8em;
            line-height: 20px;
        }

        .game-grid {
            display: grid;
            grid-template-columns: 3fr 1fr; /* Main content and sidebar */
            gap: 20px;
        }

        .mission-area {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .mission-card {
            background: #f9f9f9;
            border: 2px solid #ddd;
            border-radius: 10px;
            padding: 15px;
            transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s;
            position: relative;
        }

        .mission-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
        }

        .mission-card.career-focus {
            border-color: #0056b3; /* Highlight for chosen career */
            box-shadow: 0 0 15px rgba(0, 86, 179, 0.3);
        }

        .mission-card h3 {
            color: #0056b3;
            margin-top: 0;
            border-bottom: 1px dashed #ccc;
            padding-bottom: 10px;
        }

        .mission-card p {
            font-size: 0.9em;
            color: #555;
            margin-bottom: 15px;
        }

        .status-badge {
            display: inline-block;
            padding: 4px 8px;
            border-radius: 5px;
            font-size: 0.75em;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .status-locked { background-color: #f44336; color: white; }
        .status-available { background-color: #4caf50; color: white; }
        .status-completed { background-color: #9e9e9e; color: white; }

        .progress-indicator {
            background-color: #2196f3;
            color: white;
            text-align: center;
            padding: 8px 0;
            border-radius: 5px;
            margin-top: 10px;
            font-weight: bold;
        }

        .mission-rewards {
            margin-top: 10px;
            padding-top: 10px;
            border-top: 1px dashed #eee;
            font-size: 0.85em;
            color: #777;
        }

        button {
            background-color: #0056b3;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s;
            width: 100%;
            margin-top: 10px;
        }

        button:hover:not(:disabled) {
            background-color: #004494;
        }

        button:disabled {
            background-color: #ccc;
            cursor: not-allowed;
        }

        /* Sidebar and Career Selector */
        .sidebar {
            background: #f0f2f5;
            padding: 20px;
            border-radius: 10px;
            box-shadow: inset 0 0 10px rgba(0, 0, 0, 0.05);
        }

        .career-selector, .gemini-config {
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 1px solid #ddd;
        }

        .career-selector h2, .gemini-config h2 {
            color: #0056b3;
            margin-top: 0;
            font-size: 1.4em;
        }

        .career-selector select, .gemini-config input {
            width: 100%;
            padding: 10px;
            margin-top: 8px;
            border: 1px solid #ccc;
            border-radius: 5px;
            box-sizing: border-box;
        }

        /* Knowledge Terminal Styles */
        .knowledge-terminal {
            margin-top: 15px;
            padding: 10px;
            border-top: 1px solid #ddd;
        }
        .knowledge-terminal h4 {
            color: #ff9900;
            margin-top: 0;
            margin-bottom: 10px;
            font-size: 1em;
        }
        .ai-result-box {
            background: #eef7ff;
            border: 1px solid #0056b3;
            padding: 10px;
            border-radius: 5px;
            white-space: pre-wrap;
            font-size: 0.9em;
            min-height: 50px;
            margin-top: 10px;
        }
        .ai-action-btn {
            background-color: #4CAF50;
            margin-top: 5px;
            padding: 8px;
        }
        .ai-action-btn:hover:not(:disabled) {
            background-color: #388e3c;
        }

        /* Timer in-progress mode */
        .mission-card.in-progress {
            border-color: #ff9900;
            box-shadow: 0 0 15px rgba(255, 153, 0, 0.3);
            background: #fff8ee;
        }

        /* Footer/Disclaimer */
        footer {
            margin-top: 25px;
            padding-top: 20px;
            border-top: 1px solid #ddd;
            font-size: 0.8em;
            color: #777;
            text-align: center;
        }
        .lec-biotec-contact {
            margin-top: 10px;
            font-weight: bold;
            color: #0056b3;
        }

        /* New Styles for Start Screen */
        #start-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 100;
        }

        .start-form {
            background: #fff;
            padding: 40px;
            border-radius: 10px;
            text-align: center;
            width: 90%;
            max-width: 400px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }

        .start-form h2 {
            color: #0056b3;
            margin-top: 0;
        }

        .start-form label {
            display: block;
            text-align: left;
            margin: 15px 0 5px;
            font-weight: bold;
        }

        .start-form input {
            width: 100%;
            padding: 12px;
            border: 2px solid #ccc;
            border-radius: 5px;
            box-sizing: border-box;
            font-size: 1em;
        }
        
        .start-form button {
            margin-top: 25px;
        }

        /* New Styles for Leaderboard */
        #leaderboard-section {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid #ddd;
        }

        #leaderboard-section h2 {
            color: #ff9900;
            font-size: 1.4em;
            margin-bottom: 15px;
        }

        #leaderboard-list {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        #leaderboard-list li {
            display: flex;
            justify-content: space-between;
            padding: 10px 5px;
            border-bottom: 1px dashed #eee;
            font-weight: 500;
        }

        #leaderboard-list li:first-child {
            background: #0056b3;
            color: white;
            border-radius: 5px 5px 0 0;
            font-weight: bold;
            padding: 10px;
        }
        
        #leaderboard-list li:nth-child(2) {
            background: #fff3e0;
        }
        #leaderboard-list li:nth-child(3) {
            background: #fbe9e7;
        }
        #leaderboard-list li:nth-child(4) {
            background: #e3f2fd;
            border-bottom: none;
        }

        .player-score {
            font-weight: bold;
            color: #0056b3;
        }
        .player-rank {
            width: 30px;
            text-align: center;
        }

        /* End of CSS */
    </style>
</head>
<body>

    <div id="start-screen">
        <div class="start-form">
            <img src="https://i.ibb.co/68Hn1x7/lec-biotec-logo.png" alt="LEC Biotec Logo" class="logo" style="height: 50px; margin-bottom: 20px;">
            <h2>Welcome to SkillForge: The Future-Ready RPG</h2>
            <p>Enter your player name to begin your journey and join the leaderboard!</p>
            <label for="playerName">Player Name:</label>
            <input type="text" id="playerName" placeholder="e.g., ScienceShasha, TheInnovator" required>
            <button onclick="setupPlayer()">Start Mission</button>
        </div>
    </div>
    <div class="container" id="game-container" style="display: none;">
        <header>
            <h1>
                <img src="https://i.ibb.co/68Hn1x7/lec-biotec-logo.png" alt="LEC Biotec Logo" class="logo">
                SkillForge: The Future-Ready RPG
            </h1>
            <div class="profile-bar">
                <span id="player-name-display">Player: New Scientist</span>
                <span id="player-level-display">Level 1</span>
                <div class="xp-bar">
                    <div class="xp-fill" id="xp-fill" style="width: 0%;">0/100 XP</div>
                </div>
            </div>
        </header>

        <div class="game-grid">
            <div class="mission-area" id="mission-area">
                </div>

            <div class="sidebar">
                <div class="career-selector">
                    <h2>Choose Your Career Path</h2>
                    <select id="career-select" onchange="updateCareer()">
                        <option value="none" disabled>-- Select Career --</option> 
                        <optgroup label="Science Stream">
                            <option value="Agri-Scientist">Agri-Scientist (Animal/Plant Science)</option>
                            <option value="Medical-Doctor">Medical Doctor (Biology/Chemistry)</option>
                            <option value="General-Scientist">General Scientist (Physics/Chemistry)</option>
                        </optgroup>
                        <optgroup label="Engineering Stream">
                            <option value="Future-Engineer">Future Engineer (Foundational ICT, Data, Robotics)</option>
                        </optgroup>
                    </select>
                    <p style="font-size:0.9em; color:#777; margin-top: 10px;">Your chosen career path will highlight relevant missions!</p>
                </div>

                <div class="gemini-config">
                    <h2>Knowledge Terminal Setup</h2>
                    <input type="password" id="gemini-api-key" placeholder="Enter Gemini API Key">
                    <button id="connect-terminal-btn" onclick="connectTerminal()">Connect Terminal</button>
                </div>
                
                <div id="leaderboard-section">
                    <h2>🏆 Global Leaderboard</h2>
                    <ul id="leaderboard-list">
                        <li>
                            <span class="player-rank">Rank</span>
                            <span>Player</span>
                            <span class="player-score">Level/XP</span>
                        </li>
                        </ul>
                    <button onclick="fetchLeaderboard(true)">Refresh Leaderboard</button>
                </div>
                </div>
        </div>

        <footer>
            <p>Disclaimer: This is a gamified learning platform prototype. Scientific information is based on the ZIMSEC Junior Science & Technology Curriculum but should be verified by a teacher.</p>
            <div class="lec-biotec-contact">
                Powered by LEC Biotec | Innovating Science Education. | Contact: <a href="mailto:info@lecbiotec.co.zw" style="color: #0056b3;">info@lecbiotec.co.zw</a>
            </div>
        </footer>
    </div>

    <script>
        // --- Core Game Data ---
        let player = {
            id: '', // Will be a unique ID for Firebase/Leaderboard
            name: 'New Scientist',
            level: 1,
            xp: 0,
            xpToNextLevel: 100,
            completedMissions: [],
            career: 'none'
        };

        const MISSIONS = [
            // --- SCIENCE STREAM MISSIONS ---
            {
                id: 'S001',
                title: 'Build a Simple Circuit',
                concept: 'Electric Circuits',
                description: 'Understand the components and function of a closed electric circuit (Grade 6).',
                xpReward: 30,
                goldReward: 5,
                targetTime: 60, // seconds
                requiredLevel: 1,
                careerTopic: 'General-Scientist', // Physics
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'S002',
                title: 'The Leaf Factory',
                concept: 'Photosynthesis',
                description: 'Identify the role of chlorophyll and sunlight in the production of food (Grade 7).',
                xpReward: 40,
                goldReward: 7,
                targetTime: 90,
                requiredLevel: 1,
                careerTopic: 'Agri-Scientist', // Biology
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'S003',
                title: 'Testing for Starch',
                concept: 'Food Testing',
                description: 'Perform the Iodine test to confirm the presence of starch in various food items (Grade 7).',
                xpReward: 45,
                goldReward: 8,
                targetTime: 75,
                requiredLevel: 2,
                careerTopic: 'Medical-Doctor', // Chemistry/Biology
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'S004',
                title: 'Simple Filtration',
                concept: 'Separating Mixtures',
                description: 'Design and execute a filtration experiment to separate sand from water (Grade 6).',
                xpReward: 20,
                goldReward: 3,
                targetTime: 45,
                requiredLevel: 1,
                careerTopic: 'General-Scientist', // Chemistry
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'S005',
                title: 'Planting and Germination',
                concept: 'Plant Growth',
                description: 'Set up an experiment to observe the conditions necessary for a seed to germinate (Grade 4).',
                xpReward: 25,
                goldReward: 4,
                targetTime: 50,
                requiredLevel: 1,
                careerTopic: 'Agri-Scientist', // Biology
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'S006',
                title: 'States of Matter',
                concept: 'Properties of Matter',
                description: 'Describe and give examples of solids, liquids, and gases (Grade 4).',
                xpReward: 20,
                goldReward: 3,
                targetTime: 40,
                requiredLevel: 1,
                careerTopic: 'General-Scientist', // Physics/Chemistry
                aiResult: '',
                aiQuiz: ''
            },

            // --- ENGINEERING STREAM MISSIONS (NEW) ---
            {
                id: 'E001',
                title: 'Introduction to Algorithms',
                concept: 'Basic Logic & ICT',
                description: 'Understand the concept of algorithms and design a simple step-by-step instruction set (Grade 7 - ICT focus).',
                xpReward: 35,
                goldReward: 6,
                targetTime: 70,
                requiredLevel: 1,
                careerTopic: 'Future-Engineer', // Foundational ICT/Data Science
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'E002',
                title: 'Data Collection Methods',
                concept: 'Data Science Basics',
                description: 'Identify different ways to collect data for a scientific investigation (Grade 6 - Data focus).',
                xpReward: 25,
                goldReward: 4,
                targetTime: 55,
                requiredLevel: 1,
                careerTopic: 'Future-Engineer', // Foundational Data Science
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'E003',
                title: 'Simple Machines & Levers',
                concept: 'Mechanical Principles',
                description: 'Explore the function of levers and simple machines to lift objects (Grade 5 - Physics/Mechanical).',
                xpReward: 30,
                goldReward: 5,
                targetTime: 65,
                requiredLevel: 2,
                careerTopic: 'Future-Engineer', // Foundational Mechanical
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'E004',
                title: 'Binary Numbers',
                concept: 'Digital Systems',
                description: 'Convert simple decimal numbers to binary and vice-versa (Grade 7 - ICT/AI focus).',
                xpReward: 40,
                goldReward: 7,
                targetTime: 80,
                requiredLevel: 3,
                careerTopic: 'Future-Engineer', // Foundational AI/Robotics/ICT
                aiResult: '',
                aiQuiz: ''
            },
            {
                id: 'E005',
                title: 'Energy Sources for Homes',
                concept: 'Renewable Energy Introduction',
                description: 'Identify common energy sources used in homes and introduce renewable options like solar (Grade 6 - Solar focus).',
                xpReward: 30,
                goldReward: 5,
                targetTime: 60,
                requiredLevel: 2,
                careerTopic: 'Future-Engineer', // Foundational Electrical/Solar
                aiResult: '',
                aiQuiz: ''
            },
            // You can add more missions here, both Science and Engineering
        ];

        // --- Firebase/API Configuration ---
        let geminiAPIKey = '';
        let isTerminalConnected = false;
        
        // --- Game State Variables ---
        let currentMissionId = null;
        let missionStartTime = null;
        
        // --- Player Setup Logic ---

        // This function attempts to load player data from localStorage on game start.
        // It's called by window.onload
        function loadPlayer() {
            const savedPlayer = localStorage.getItem('skillForgePlayer');
            if (savedPlayer) {
                player = JSON.parse(savedPlayer);
                // If a player name exists, skip the start screen
                if (player.name && player.id) {
                    document.getElementById('start-screen').style.display = 'none';
                    document.getElementById('game-container').style.display = 'block';
                    renderGame();
                    fetchLeaderboard(); // Load leaderboard when game starts
                }
            }
        }

        // Saves the current player state to localStorage
        function savePlayer() {
            localStorage.setItem('skillForgePlayer', JSON.stringify(player));
        }

        // The core function to set up and start the player's game session
        function setupPlayer() {
            // 1. Get the player's name
            const playerNameInput = document.getElementById('playerName').value.trim();

            // Validate the player's name
            if (playerNameInput.length < 3) {
                alert('Please enter a name of at least 3 characters.');
                return;
            }

            // 2. Initialize the player (or load if returning)
            const savedPlayer = localStorage.getItem('skillForgePlayer');
            if (savedPlayer) {
                let tempPlayer = JSON.parse(savedPlayer);
                // Only update mutable parts, keep progress if returning
                player.id = tempPlayer.id; // Keep existing ID
                player.name = playerNameInput; // Allow name change
                player.level = tempPlayer.level;
                player.xp = tempPlayer.xp;
                player.xpToNextLevel = tempPlayer.xpToNextLevel;
                player.completedMissions = tempPlayer.completedMissions;
                player.career = tempPlayer.career; // Keep existing career
            } else {
                // New player initialization
                player.id = 'user_' + Date.now(); // Simple unique ID for now
                player.name = playerNameInput;
                player.level = 1;
                player.xp = 0;
                player.xpToNextLevel = 100;
                player.completedMissions = [];
                player.career = 'none'; // Default for new player
            }
            
            savePlayer(); // Save the (updated or new) player profile

            // 3. Hide the start screen
            document.getElementById('start-screen').style.display = 'none';

            // 4. Show the game container
            document.getElementById('game-container').style.display = 'block';
            
            // 5. Begin the Game
            renderGame(); // Renders missions and updates profile bar
            fetchLeaderboard(); // Loads and displays the leaderboard
            
            // --- FIREBASE INTEGRATION POINT ---
            // If using Firebase, this is where you'd typically either:
            // a) Create a new user profile in Firestore if player.id is new.
            // b) Update an existing user profile in Firestore with current player data.
            console.log('Player profile setup completed. (ID:', player.id, ', Name:', player.name, ')');
        }


        // --- UI Rendering ---

        function renderGame() {
            updateProfileBar();
            renderMissionCards();
            // Ensure the career select box shows the player's current career, if set
            // If player.career is 'none', it will default to the first non-disabled option
            document.getElementById('career-select').value = player.career;
        }

        function updateProfileBar() {
            document.getElementById('player-name-display').textContent = `Player: ${player.name}`;
            document.getElementById('player-level-display').textContent = `Level ${player.level}`;
            const xpFill = document.getElementById('xp-fill');
            const percentage = (player.xp / player.xpToNextLevel) * 100;
            xpFill.style.width = `${Math.min(percentage, 100)}%`;
            xpFill.textContent = `${player.xp}/${player.xpToNextLevel} XP`;
        }

        function renderMissionCards() {
            const container = document.getElementById('mission-area');
            container.innerHTML = ''; // Clear existing cards

            MISSIONS.forEach(mission => {
                const isCompleted = player.completedMissions.includes(mission.id);
                const isLocked = mission.requiredLevel > player.level;
                const isDisabled = isLocked || isCompleted;
                
                // Enhanced career focus logic
                let isCareerFocus = false;
                if (player.career !== 'none') {
                    // Split career by '-' to get the main "stream" if it's "Future-Engineer"
                    const playerCareerStream = player.career.split('-')[0]; 
                    const missionCareerStream = mission.careerTopic.split('-')[0];

                    // Check for exact match or if player is a 'Future-Engineer' and mission is also a foundational engineering mission
                    isCareerFocus = (player.career === mission.careerTopic) || 
                                    (playerCareerStream === 'Future' && missionCareerStream === 'Future');
                }
                
                let statusText = isLocked ? 'LOCKED' : (isCompleted ? 'COMPLETED' : 'AVAILABLE');
                let statusClass = isLocked ? 'status-locked' : (isCompleted ? 'status-completed' : 'status-available');

                const card = document.createElement('div');
                card.className = `mission-card ${isCareerFocus ? 'career-focus' : ''} ${currentMissionId === mission.id ? 'in-progress' : ''}`;
                card.innerHTML = `
                    <span class="status-badge ${statusClass}">${statusText} (Lvl ${mission.requiredLevel})</span>
                    <h3>${mission.title}</h3>
                    <p><strong>Concept:</strong> ${mission.concept} | <strong>Career Alignment:</strong> ${mission.careerTopic}</p>
                    <p>${mission.description}</p>
                    <div class="mission-rewards">
                        <p>Reward: ${mission.xpReward} XP + ${mission.goldReward} Gold. Target Time: ${mission.targetTime}s</p>
                    </div>
                    ${currentMissionId === mission.id ? `<div class="progress-indicator" id="timer-${mission.id}">Time Left: ${mission.targetTime}s</div>` : ''}
                    <button 
                        id="btn-${mission.id}" 
                        onclick="startMission('${mission.id}')" 
                        ${isDisabled ? 'disabled' : ''}
                    >
                        ${isCompleted ? 'REVISIT' : (currentMissionId === mission.id ? 'FINISH STUDY' : 'START LESSON')}
                    </button>
                    ${isCompleted ? `
                        <div class="knowledge-terminal">
                            <h4>Knowledge Terminal:</h4>
                            <button class="ai-action-btn" onclick="generateLessonBriefing('${mission.id}', 'briefing')">✨ AI Lesson Briefing</button>
                            <div class="ai-result-box" id="ai-briefing-${mission.id}">Ready to generate.</div>
                            <button class="ai-action-btn" onclick="generateLessonBriefing('${mission.id}', 'quiz')">✨ Generate Test (Quiz)</button>
                            <div class="ai-result-box" id="ai-quiz-${mission.id}">Ready to generate.</div>
                        </div>
                    ` : ''}
                `;
                container.appendChild(card);
            });

            // Re-enable all buttons if a mission was just finished
            if (currentMissionId === null) {
                document.querySelectorAll('.mission-card button').forEach(btn => btn.disabled = false);
            }
        }
        
        // --- Game Logic ---

        function updateCareer() {
            player.career = document.getElementById('career-select').value;
            savePlayer();
            renderMissionCards();
        }

        function startMission(missionId) {
            const mission = MISSIONS.find(m => m.id === missionId);
            const button = document.getElementById(`btn-${missionId}`);

            if (currentMissionId === missionId) {
                // If the mission is already running, finish it
                finishMission(missionId, mission.targetTime);
            } else {
                // Start the new mission
                currentMissionId = missionId;
                missionStartTime = Date.now();
                button.textContent = 'FINISH STUDY';
                
                // Disable all other mission buttons
                document.querySelectorAll('.mission-card button').forEach(btn => {
                    if (btn.id !== `btn-${missionId}`) {
                        btn.disabled = true;
                    }
                });

                // Start the timer
                startTimer(missionId, mission.targetTime);
                
                // Re-render to show the in-progress state
                renderMissionCards(); 
            }
        }

        let timerInterval;

        function startTimer(missionId, targetTime) {
            const timerDisplay = document.getElementById(`timer-${missionId}`);
            let timeLeft = targetTime;

            clearInterval(timerInterval); // Clear any old timer
            
            timerInterval = setInterval(() => {
                timeLeft--;
                timerDisplay.textContent = `Time Left: ${timeLeft}s`;
                
                if (timeLeft <= 0) {
                    clearInterval(timerInterval);
                    finishMission(missionId, targetTime, true); // Force-fail if time runs out
                }
            }, 1000);
        }

        function finishMission(missionId, targetTime, timeRanOut = false) {
            clearInterval(timerInterval);
            const mission = MISSIONS.find(m => m.id === missionId);
            const totalTimeSpent = Math.floor((Date.now() - missionStartTime) / 100
