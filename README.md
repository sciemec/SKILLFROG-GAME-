
diff --git a/index.html b/index.html
index 73772fd4cd7d1ae025fe5fda09ce02570c642dd3..7e1ac94629fc6aad69950a3affe46622860f63e3 100644
--- a/index.html
+++ b/index.html
@@ -1,405 +1,804 @@
-<!DOCTYPE html>
-<html lang="en">
-<head>
-    <meta charset="UTF-8">
-    <meta name="viewport" content="width=device-width, initial-scale=1.0">
-    <title>SkillForge: The Future-Ready Science & Engineering RPG</title>
-    <style>
-        /* Base Styles - Start of the CSS */
-        body {
-            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
-            background-color: #f0f2f5;
-            color: #333;
-            margin: 0;
-            padding: 0;
-            display: flex;
-            justify-content: center;
-            align-items: flex-start;
-            min-height: 100vh;
-        }
-
-        .container {
-            width: 95%;
-            max-width: 1200px;
-            margin: 20px auto;
-            background: #fff;
-            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
-            border-radius: 12px;
-            padding: 25px;
-        }
-
-        header {
-            display: flex;
-            justify-content: space-between;
-            align-items: center;
-            padding-bottom: 20px;
-            border-bottom: 3px solid #0056b3;
-            margin-bottom: 20px;
-        }
-
-        h1 {
-            color: #0056b3;
-            font-size: 2em;
-            margin: 0;
-            display: flex;
-            align-items: center;
-        }
-
-        .logo {
-            height: 40px;
-            margin-right: 15px;
-        }
-
-        .profile-bar {
-            display: flex;
-            gap: 15px;
-            align-items: center;
-            font-weight: bold;
-            font-size: 1.1em;
-        }
-
-        .xp-bar {
-            background: #ddd;
-            border-radius: 15px;
-            width: 150px;
-            height: 20px;
-            overflow: hidden;
-            border: 1px solid #ccc;
-        }
-
-        .xp-fill {
-            height: 100%;
-            background-color: #ff9900;
-            transition: width 0.5s ease-in-out;
-            text-align: center;
-            color: white;
-            font-size: 0.8em;
-            line-height: 20px;
-        }
-
-        .game-grid {
-            display: grid;
-            grid-template-columns: 3fr 1fr; /* Main content and sidebar */
-            gap: 20px;
-        }
-
-        .mission-area {
-            display: grid;
-            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
-            gap: 20px;
-        }
-
-        .mission-card {
-            background: #f9f9f9;
-            border: 2px solid #ddd;
-            border-radius: 10px;
-            padding: 15px;
-            transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s;
-            position: relative;
-        }
-
-        .mission-card:hover {
-            transform: translateY(-3px);
-            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
-        }
-
-        .mission-card.career-focus {
-            border-color: #0056b3; /* Highlight for chosen career */
-            box-shadow: 0 0 15px rgba(0, 86, 179, 0.3);
-        }
-
-        .mission-card h3 {
-            color: #0056b3;
-            margin-top: 0;
-            border-bottom: 1px dashed #ccc;
-            padding-bottom: 10px;
-        }
-
-        .mission-card p {
-            font-size: 0.9em;
-            color: #555;
-            margin-bottom: 15px;
-        }
-
-        .status-badge {
-            display: inline-block;
-            padding: 4px 8px;
-            border-radius: 5px;
-            font-size: 0.75em;
-            font-weight: bold;
-            margin-bottom: 10px;
-        }
-
-        .status-locked { background-color: #f44336; color: white; }
-        .status-available { background-color: #4caf50; color: white; }
-        .status-completed { background-color: #9e9e9e; color: white; }
-
-        .progress-indicator {
-            background-color: #2196f3;
-            color: white;
-            text-align: center;
-            padding: 8px 0;
-            border-radius: 5px;
-            margin-top: 10px;
-            font-weight: bold;
-        }
-
-        .mission-rewards {
-            margin-top: 10px;
-            padding-top: 10px;
-            border-top: 1px dashed #eee;
-            font-size: 0.85em;
-            color: #777;
-        }
-
-        button {
-            background-color: #0056b3;
-            color: white;
-            border: none;
-            padding: 10px 15px;
-            border-radius: 5px;
-            cursor: pointer;
-            font-size: 1em;
-            transition: background-color 0.2s;
-            width: 100%;
-            margin-top: 10px;
-        }
-
-        button:hover:not(:disabled) {
-            background-color: #004494;
-        }
-
-        button:disabled {
-            background-color: #ccc;
-            cursor: not-allowed;
-        }
-
-        /* Sidebar and Career Selector */
-        .sidebar {
-            background: #f0f2f5;
-            padding: 20px;
-            border-radius: 10px;
-            box-shadow: inset 0 0 10px rgba(0, 0, 0, 0.05);
-        }
-
-        .career-selector, .gemini-config {
-            margin-bottom: 25px;
-            padding-bottom: 15px;
-            border-bottom: 1px solid #ddd;
-        }
-
-        .career-selector h2, .gemini-config h2 {
-            color: #0056b3;
-            margin-top: 0;
-            font-size: 1.4em;
-        }
-
-        .career-selector select, .gemini-config input {
-            width: 100%;
-            padding: 10px;
-            margin-top: 8px;
-            border: 1px solid #ccc;
-            border-radius: 5px;
-            box-sizing: border-box;
-        }
-
-        /* Knowledge Terminal Styles */
-        .knowledge-terminal {
-            margin-top: 15px;
-            padding: 10px;
-            border-top: 1px solid #ddd;
-        }
-        .knowledge-terminal h4 {
-            color: #ff9900;
-            margin-top: 0;
-            margin-bottom: 10px;
-            font-size: 1em;
-        }
-        .ai-result-box {
-            background: #eef7ff;
-            border: 1px solid #0056b3;
-            padding: 10px;
-            border-radius: 5px;
-            white-space: pre-wrap;
-            font-size: 0.9em;
-            min-height: 50px;
-            margin-top: 10px;
-        }
-        .ai-action-btn {
-            background-color: #4CAF50;
-            margin-top: 5px;
-            padding: 8px;
-        }
-        .ai-action-btn:hover:not(:disabled) {
-            background-color: #388e3c;
-        }
-
-        /* Timer in-progress mode */
-        .mission-card.in-progress {
-            border-color: #ff9900;
-            box-shadow: 0 0 15px rgba(255, 153, 0, 0.3);
-            background: #fff8ee;
-        }
-
-        /* Footer/Disclaimer */
-        footer {
-            margin-top: 25px;
-            padding-top: 20px;
-            border-top: 1px solid #ddd;
-            font-size: 0.8em;
-            color: #777;
-            text-align: center;
-        }
-        .lec-biotec-contact {
-            margin-top: 10px;
-            font-weight: bold;
-            color: #0056b3;
-        }
-
-        /* New Styles for Start Screen */
-        #start-screen {
-            position: fixed;
-            top: 0;
-            left: 0;
-            width: 100%;
-            height: 100%;
-            background: rgba(0, 0, 0, 0.8);
-            display: flex;
-            justify-content: center;
-            align-items: center;
-            z-index: 100;
-        }
-
-        .start-form {
-            background: #fff;
-            padding: 40px;
-            border-radius: 10px;
-            text-align: center;
-            width: 90%;
-            max-width: 400px;
-            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
-        }
-
-        .start-form h2 {
-            color: #0056b3;
-            margin-top: 0;
-        }
-
-        .start-form label {
-            display: block;
-            text-align: left;
-            margin: 15px 0 5px;
-            font-weight: bold;
-        }
-
-        .start-form input {
-            width: 100%;
-            padding: 12px;
-            border: 2px solid #ccc;
-            border-radius: 5px;
-            box-sizing: border-box;
-            font-size: 1em;
-        }
-        
-        .start-form button {
-            margin-top: 25px;
-        }
-
-        /* New Styles for Leaderboard */
-        #leaderboard-section {
-            margin-top: 30px;
-            padding-top: 20px;
-            border-top: 1px solid #ddd;
-        }
-
-        #leaderboard-section h2 {
-            color: #ff9900;
-            font-size: 1.4em;
-            margin-bottom: 15px;
-        }
-
-        #leaderboard-list {
-            list-style: none;
-            padding: 0;
-            margin: 0;
-        }
-
-        #leaderboard-list li {
-            display: flex;
-            justify-content: space-between;
-            padding: 10px 5px;
-            border-bottom: 1px dashed #eee;
-            font-weight: 500;
-        }
-
-        #leaderboard-list li:first-child {
-            background: #0056b3;
-            color: white;
-            border-radius: 5px 5px 0 0;
-            font-weight: bold;
-            padding: 10px;
-        }
-        
-        #leaderboard-list li:nth-child(2) {
-            background: #fff3e0;
-        }
-        #leaderboard-list li:nth-child(3) {
-            background: #fbe9e7;
-        }
-        #leaderboard-list li:nth-child(4) {
-            background: #e3f2fd;
-            border-bottom: none;
-        }
-
-        .player-score {
-            font-weight: bold;
-            color: #0056b3;
-        }
-        .player-rank {
-            width: 30px;
-            text-align: center;
-        }
-
-        /* End of CSS */
-    </style>
-</head>
-<body>
-
-    <div id="start-screen">
-        <div class="start-form">
-            <img src="https://i.ibb.co/68Hn1x7/lec-biotec-logo.png" alt="LEC Biotec Logo" class="logo" style="height: 50px; margin-bottom: 20px;">
-            <h2>Welcome to SkillForge: The Future-Ready RPG</h2>
-            <p>Enter your player name to begin your journey and join the leaderboard!</p>
-            <label for="playerName">Player Name:</label>
-            <input type="text" id="playerName" placeholder="e.g., ScienceShasha, TheInnovator" required>
-            <button onclick="setupPlayer()">Start Mission</button>
-        </div>
-    </div>
-    <div class="container" id="game-container" style="display: none;">
-        <header>
-            <h1>
-                <img src="https://i.ibb.co/68Hn1x7/lec-biotec-logo.png" alt="LEC Biotec Logo" class="logo">
-                SkillForge: The Future-Ready RPG
-            </h1>
-            <div class="profile-bar">
-                <span id="player-name-display">Player: New Scientist</span>
-                <span id="player-level-display">Level 1</span>
-                <div class="xp-bar">
-                    <div class="xp-fill" id="xp-fill" style="width: 0%;">0/100 XP</div>
-                </div>
-            </div>
-        </header>
-
-        <div class="game-grid">
-            <div class="mission-area" id="mission-area">
-                </div>
-
-            <div class="sidebar">
-                <div class="career-selector">
-                    <h2>Choose Your Career Path</h2>
-                    <select id="career-select" onchange="updateCareer()">
-                        <option value="none" disabled selected>-- Select Career --</option>
-                        <optgroup label="Science Stream">
-                            <option value="Agri-Scientist">Agri-Scientist (Animal/Plant Science)</option>
-                            <option value="Medical-Doctor">Medical Doctor (Biology/Chemistry)</option>
-                            <option value="General-Scientist">General Scientist (
\ No newline at end of file
+<!DOCTYPE html>
+<html lang="en">
+<head>
+  <meta charset="UTF-8" />
+  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
+  <title>SkillForge: The Future-Ready Science & Engineering RPG</title>
+  <style>
+    :root {
+      --primary: #0056b3;
+      --accent: #ff9900;
+      --muted: #eef7ff;
+    }
+
+    body {
+      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
+      background-color: #f0f2f5;
+      color: #333;
+      margin: 0;
+      padding: 0;
+      display: flex;
+      justify-content: center;
+      align-items: flex-start;
+      min-height: 100vh;
+    }
+
+    .container {
+      width: 95%;
+      max-width: 1200px;
+      margin: 20px auto;
+      background: #fff;
+      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
+      border-radius: 12px;
+      padding: 25px;
+    }
+
+    header {
+      display: flex;
+      justify-content: space-between;
+      align-items: center;
+      padding-bottom: 20px;
+      border-bottom: 3px solid var(--primary);
+      margin-bottom: 20px;
+      gap: 10px;
+      flex-wrap: wrap;
+    }
+
+    h1 {
+      color: var(--primary);
+      font-size: 2em;
+      margin: 0;
+      display: flex;
+      align-items: center;
+      gap: 12px;
+    }
+
+    .logo {
+      height: 40px;
+    }
+
+    .profile-bar {
+      display: flex;
+      gap: 15px;
+      align-items: center;
+      font-weight: bold;
+      font-size: 1.1em;
+      flex-wrap: wrap;
+      justify-content: flex-end;
+    }
+
+    .xp-bar {
+      background: #ddd;
+      border-radius: 15px;
+      width: 180px;
+      height: 20px;
+      overflow: hidden;
+      border: 1px solid #ccc;
+    }
+
+    .xp-fill {
+      height: 100%;
+      background-color: var(--accent);
+      transition: width 0.4s ease-in-out;
+      text-align: center;
+      color: white;
+      font-size: 0.8em;
+      line-height: 20px;
+      white-space: nowrap;
+    }
+
+    .game-grid {
+      display: grid;
+      grid-template-columns: 3fr 1fr;
+      gap: 20px;
+    }
+
+    .mission-area {
+      display: grid;
+      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
+      gap: 20px;
+    }
+
+    .mission-card {
+      background: #f9f9f9;
+      border: 2px solid #ddd;
+      border-radius: 10px;
+      padding: 15px;
+      transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s;
+      position: relative;
+    }
+
+    .mission-card:hover {
+      transform: translateY(-3px);
+      box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
+    }
+
+    .mission-card.career-focus {
+      border-color: var(--primary);
+      box-shadow: 0 0 15px rgba(0, 86, 179, 0.3);
+    }
+
+    .mission-card.in-progress {
+      border-color: var(--accent);
+      box-shadow: 0 0 15px rgba(255, 153, 0, 0.3);
+      background: #fff8ee;
+    }
+
+    .mission-card h3 {
+      color: var(--primary);
+      margin-top: 0;
+      border-bottom: 1px dashed #ccc;
+      padding-bottom: 10px;
+    }
+
+    .mission-card p {
+      font-size: 0.95em;
+      color: #555;
+      margin-bottom: 10px;
+    }
+
+    .status-badge {
+      display: inline-block;
+      padding: 4px 8px;
+      border-radius: 5px;
+      font-size: 0.75em;
+      font-weight: bold;
+      margin-bottom: 10px;
+    }
+
+    .status-locked {
+      background-color: #f44336;
+      color: white;
+    }
+
+    .status-available {
+      background-color: #4caf50;
+      color: white;
+    }
+
+    .status-completed {
+      background-color: #9e9e9e;
+      color: white;
+    }
+
+    .progress-indicator {
+      background-color: #2196f3;
+      color: white;
+      text-align: center;
+      padding: 8px 0;
+      border-radius: 5px;
+      margin-top: 10px;
+      font-weight: bold;
+    }
+
+    .mission-rewards {
+      margin-top: 10px;
+      padding-top: 10px;
+      border-top: 1px dashed #eee;
+      font-size: 0.85em;
+      color: #777;
+    }
+
+    button {
+      background-color: var(--primary);
+      color: white;
+      border: none;
+      padding: 10px 15px;
+      border-radius: 5px;
+      cursor: pointer;
+      font-size: 1em;
+      transition: background-color 0.2s;
+      width: 100%;
+      margin-top: 10px;
+    }
+
+    button:hover:not(:disabled) {
+      background-color: #004494;
+    }
+
+    button:disabled {
+      background-color: #ccc;
+      cursor: not-allowed;
+    }
+
+    .sidebar {
+      background: #f0f2f5;
+      padding: 20px;
+      border-radius: 10px;
+      box-shadow: inset 0 0 10px rgba(0, 0, 0, 0.05);
+      height: fit-content;
+    }
+
+    .sidebar-section {
+      margin-bottom: 25px;
+      padding-bottom: 15px;
+      border-bottom: 1px solid #ddd;
+    }
+
+    .sidebar h2 {
+      color: var(--primary);
+      margin-top: 0;
+      font-size: 1.2em;
+    }
+
+    .sidebar select,
+    .sidebar input {
+      width: 100%;
+      padding: 10px;
+      margin-top: 8px;
+      border: 1px solid #ccc;
+      border-radius: 5px;
+      box-sizing: border-box;
+    }
+
+    .knowledge-terminal {
+      margin-top: 10px;
+      padding: 10px;
+      border-top: 1px solid #ddd;
+    }
+
+    .knowledge-terminal h4 {
+      color: var(--accent);
+      margin: 0 0 8px;
+      font-size: 1em;
+    }
+
+    .ai-result-box {
+      background: var(--muted);
+      border: 1px solid var(--primary);
+      padding: 10px;
+      border-radius: 5px;
+      white-space: pre-wrap;
+      font-size: 0.9em;
+      min-height: 60px;
+      margin-top: 8px;
+    }
+
+    .ai-action-btn {
+      background-color: #4caf50;
+      margin-top: 5px;
+      padding: 8px;
+    }
+
+    .ai-action-btn:hover:not(:disabled) {
+      background-color: #388e3c;
+    }
+
+    footer {
+      margin-top: 25px;
+      padding-top: 20px;
+      border-top: 1px solid #ddd;
+      font-size: 0.85em;
+      color: #777;
+      text-align: center;
+    }
+
+    /* Start screen */
+    #start-screen {
+      position: fixed;
+      inset: 0;
+      background: rgba(0, 0, 0, 0.8);
+      display: flex;
+      justify-content: center;
+      align-items: center;
+      z-index: 100;
+    }
+
+    .start-form {
+      background: #fff;
+      padding: 40px;
+      border-radius: 10px;
+      text-align: center;
+      width: 90%;
+      max-width: 420px;
+      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
+    }
+
+    .start-form h2 {
+      color: var(--primary);
+      margin-top: 0;
+    }
+
+    .start-form label {
+      display: block;
+      text-align: left;
+      margin: 15px 0 5px;
+      font-weight: bold;
+    }
+
+    .start-form input {
+      width: 100%;
+      padding: 12px;
+      border: 2px solid #ccc;
+      border-radius: 5px;
+      box-sizing: border-box;
+      font-size: 1em;
+    }
+
+    /* Leaderboard */
+    #leaderboard-section {
+      margin-top: 20px;
+    }
+
+    #leaderboard-list {
+      list-style: none;
+      padding: 0;
+      margin: 0;
+    }
+
+    #leaderboard-list li {
+      display: flex;
+      justify-content: space-between;
+      padding: 10px 5px;
+      border-bottom: 1px dashed #eee;
+      font-weight: 500;
+    }
+
+    #leaderboard-list li:first-child {
+      background: var(--primary);
+      color: white;
+      border-radius: 5px 5px 0 0;
+      font-weight: bold;
+      padding: 10px;
+    }
+
+    #leaderboard-list li:nth-child(2) {
+      background: #fff3e0;
+    }
+
+    #leaderboard-list li:nth-child(3) {
+      background: #fbe9e7;
+    }
+
+    #leaderboard-list li:nth-child(4) {
+      background: #e3f2fd;
+      border-bottom: none;
+    }
+
+    .player-score {
+      font-weight: bold;
+      color: var(--primary);
+    }
+
+    @media (max-width: 900px) {
+      .game-grid {
+        grid-template-columns: 1fr;
+      }
+    }
+  </style>
+</head>
+<body>
+  <div id="start-screen">
+    <div class="start-form">
+      <img src="https://i.ibb.co/68Hn1x7/lec-biotec-logo.png" alt="LEC Biotec Logo" class="logo" style="height: 50px; margin-bottom: 20px;" />
+      <h2>Welcome to SkillForge: The Future-Ready RPG</h2>
+      <p>Enter your player name to begin your journey and join the leaderboard!</p>
+      <label for="playerName">Player Name:</label>
+      <input type="text" id="playerName" placeholder="e.g., ScienceShasha, TheInnovator" required />
+      <button onclick="setupPlayer()">Start Mission</button>
+    </div>
+  </div>
+
+  <div class="container" id="game-container" style="display: none;">
+    <header>
+      <h1>
+        <img src="https://i.ibb.co/68Hn1x7/lec-biotec-logo.png" alt="LEC Biotec Logo" class="logo" />
+        SkillForge: The Future-Ready RPG
+      </h1>
+      <div class="profile-bar">
+        <span id="player-name-display">Player: New Scientist</span>
+        <span id="player-level-display">Level 1</span>
+        <div class="xp-bar">
+          <div class="xp-fill" id="xp-fill" style="width: 0%">0/100 XP</div>
+        </div>
+        <span id="player-gold-display">Gold: 0</span>
+      </div>
+    </header>
+
+    <div class="game-grid">
+      <div class="mission-area" id="mission-area"></div>
+
+      <div class="sidebar">
+        <div class="sidebar-section">
+          <h2>Choose Your Career Path</h2>
+          <select id="career-select" onchange="updateCareer()">
+            <option value="none" disabled selected>-- Select Career --</option>
+            <optgroup label="Science Stream">
+              <option value="Agri-Scientist">Agri-Scientist</option>
+              <option value="Medical-Doctor">Medical Doctor</option>
+              <option value="General-Scientist">General Scientist</option>
+            </optgroup>
+            <optgroup label="Engineering Stream">
+              <option value="Robotics-Engineer">Robotics Engineer</option>
+              <option value="Future-Engineer">Future Engineer (Foundations)</option>
+              <option value="Space-Engineer">Space Engineer</option>
+            </optgroup>
+          </select>
+        </div>
+
+        <div class="sidebar-section" id="leaderboard-section">
+          <h2>Leaderboard</h2>
+          <ul id="leaderboard-list"></ul>
+        </div>
+
+        <div class="sidebar-section">
+          <h2>Gemini / AI Settings</h2>
+          <p style="margin: 0; color: #555;">Use the built-in generator to craft briefs and quizzes for completed missions.</p>
+        </div>
+      </div>
+    </div>
+
+    <footer>
+      SkillForge is an educational prototype that rewards curiosity, rapid experimentation, and hands-on science adventures.
+    </footer>
+  </div>
+
+  <script>
+    const MISSIONS = [
+      {
+        id: 'agri-1',
+        title: 'Soil Health Basics',
+        concept: 'Agronomy & Chemistry',
+        description: 'Collect soil samples, classify them, and identify nutrient gaps to plan a fertilizer mix.',
+        requiredLevel: 1,
+        xpReward: 80,
+        goldReward: 40,
+        targetTime: 20,
+        careerTopic: 'Agri-Scientist',
+      },
+      {
+        id: 'med-1',
+        title: 'Biology of Immunity',
+        concept: 'Biology & Health',
+        description: 'Sketch the immune response after a vaccine dose and explain how memory cells speed up defense.',
+        requiredLevel: 1,
+        xpReward: 80,
+        goldReward: 35,
+        targetTime: 20,
+        careerTopic: 'Medical-Doctor',
+      },
+      {
+        id: 'gen-1',
+        title: 'Scientific Method Sprint',
+        concept: 'Science Foundations',
+        description: 'Design a mini experiment, define independent/dependent variables, and predict outcomes.',
+        requiredLevel: 2,
+        xpReward: 120,
+        goldReward: 50,
+        targetTime: 25,
+        careerTopic: 'General-Scientist',
+      },
+      {
+        id: 'rob-1',
+        title: 'Build a Line Follower',
+        concept: 'Robotics & Control',
+        description: 'Assemble a simple line-following robot and tune the sensor thresholds for stable turns.',
+        requiredLevel: 2,
+        xpReward: 140,
+        goldReward: 60,
+        targetTime: 30,
+        careerTopic: 'Robotics-Engineer',
+      },
+      {
+        id: 'future-1',
+        title: 'Physics for Makers',
+        concept: 'Mechanics Fundamentals',
+        description: 'Simulate force, mass, and acceleration on a virtual cart to see how Newton’s laws feel.',
+        requiredLevel: 3,
+        xpReward: 180,
+        goldReward: 80,
+        targetTime: 35,
+        careerTopic: 'Future-Engineer',
+      },
+      {
+        id: 'space-1',
+        title: 'Low-Orbit Mission Plan',
+        concept: 'Space Systems',
+        description: 'Draft a checklist for a cubesat launch: power budget, comms window, and thermal protections.',
+        requiredLevel: 4,
+        xpReward: 220,
+        goldReward: 100,
+        targetTime: 40,
+        careerTopic: 'Space-Engineer',
+      },
+    ];
+
+    const STORAGE_KEYS = {
+      PLAYER: 'skillforge-player',
+      LEADERBOARD: 'skillforge-leaderboard',
+    };
+
+    let player = loadPlayer();
+    let currentMissionId = null;
+    let missionStartTime = null;
+    let timerInterval = null;
+
+    function loadPlayer() {
+      const saved = localStorage.getItem(STORAGE_KEYS.PLAYER);
+      if (saved) {
+        try {
+          return JSON.parse(saved);
+        } catch (e) {
+          console.warn('Failed to parse player, using defaults');
+        }
+      }
+      return {
+        name: 'New Scientist',
+        level: 1,
+        xp: 0,
+        xpToLevel: 100,
+        gold: 0,
+        career: 'none',
+        completedMissions: [],
+      };
+    }
+
+    function savePlayer() {
+      localStorage.setItem(STORAGE_KEYS.PLAYER, JSON.stringify(player));
+      syncLeaderboard();
+    }
+
+    function setupPlayer() {
+      const nameInput = document.getElementById('playerName');
+      const trimmedName = nameInput.value.trim();
+      if (!trimmedName) {
+        alert('Please enter a player name to start.');
+        nameInput.focus();
+        return;
+      }
+
+      player = {
+        name: trimmedName,
+        level: 1,
+        xp: 0,
+        xpToLevel: 100,
+        gold: 0,
+        career: 'none',
+        completedMissions: [],
+      };
+      savePlayer();
+      initializeUI();
+    }
+
+    function initializeUI() {
+      document.getElementById('start-screen').style.display = 'none';
+      document.getElementById('game-container').style.display = 'block';
+      document.getElementById('playerName').value = '';
+      document.getElementById('career-select').value = player.career;
+      renderProfile();
+      renderMissionCards();
+      renderLeaderboard();
+    }
+
+    function renderProfile() {
+      document.getElementById('player-name-display').textContent = `Player: ${player.name}`;
+      document.getElementById('player-level-display').textContent = `Level ${player.level}`;
+      document.getElementById('player-gold-display').textContent = `Gold: ${player.gold}`;
+      const xpPercent = Math.min(100, Math.round((player.xp / player.xpToLevel) * 100));
+      const xpFill = document.getElementById('xp-fill');
+      xpFill.style.width = `${xpPercent}%`;
+      xpFill.textContent = `${player.xp}/${player.xpToLevel} XP`;
+    }
+
+    function renderMissionCards() {
+      const container = document.getElementById('mission-area');
+      container.innerHTML = '';
+
+      MISSIONS.forEach((mission) => {
+        const isCompleted = player.completedMissions.includes(mission.id);
+        const isLocked = mission.requiredLevel > player.level;
+        const isDisabled = isLocked || (currentMissionId && currentMissionId !== mission.id);
+
+        const playerCareerStream = player.career.split('-')[0];
+        const missionCareerStream = mission.careerTopic.split('-')[0];
+        const isCareerFocus =
+          player.career !== 'none' &&
+          (player.career === mission.careerTopic || (playerCareerStream === 'Future' && missionCareerStream === 'Future'));
+
+        const statusText = isLocked ? 'LOCKED' : isCompleted ? 'COMPLETED' : 'AVAILABLE';
+        const statusClass = isLocked ? 'status-locked' : isCompleted ? 'status-completed' : 'status-available';
+
+        const card = document.createElement('div');
+        card.className = `mission-card ${isCareerFocus ? 'career-focus' : ''} ${currentMissionId === mission.id ? 'in-progress' : ''}`;
+        card.innerHTML = `
+          <span class="status-badge ${statusClass}">${statusText} (Lvl ${mission.requiredLevel})</span>
+          <h3>${mission.title}</h3>
+          <p><strong>Concept:</strong> ${mission.concept} | <strong>Career Alignment:</strong> ${mission.careerTopic}</p>
+          <p>${mission.description}</p>
+          <div class="mission-rewards">
+            <p>Reward: ${mission.xpReward} XP + ${mission.goldReward} Gold. Target Time: ${mission.targetTime}s</p>
+          </div>
+          ${currentMissionId === mission.id ? `<div class="progress-indicator" id="timer-${mission.id}">Time Left: ${mission.targetTime}s</div>` : ''}
+          <button id="btn-${mission.id}" ${isDisabled ? 'disabled' : ''} onclick="startMission('${mission.id}')">
+            ${isCompleted ? 'REVISIT' : currentMissionId === mission.id ? 'FINISH STUDY' : 'START LESSON'}
+          </button>
+          ${isCompleted ? `
+            <div class="knowledge-terminal">
+              <h4>Knowledge Terminal</h4>
+              <button class="ai-action-btn" onclick="generateLessonBriefing('${mission.id}', 'briefing')">✨ AI Lesson Briefing</button>
+              <div class="ai-result-box" id="ai-briefing-${mission.id}">Ready to generate.</div>
+              <button class="ai-action-btn" onclick="generateLessonBriefing('${mission.id}', 'quiz')">✨ Generate Test (Quiz)</button>
+              <div class="ai-result-box" id="ai-quiz-${mission.id}">Ready to generate.</div>
+            </div>
+          ` : ''}
+        `;
+
+        container.appendChild(card);
+      });
+    }
+
+    function updateCareer() {
+      player.career = document.getElementById('career-select').value;
+      savePlayer();
+      renderMissionCards();
+    }
+
+    function startMission(missionId) {
+      const mission = MISSIONS.find((m) => m.id === missionId);
+      if (!mission || mission.requiredLevel > player.level) {
+        alert('This mission is locked until you reach the required level.');
+        return;
+      }
+
+      if (currentMissionId === missionId) {
+        finishMission(missionId, mission.targetTime);
+        return;
+      }
+
+      currentMissionId = missionId;
+      missionStartTime = Date.now();
+
+      document.querySelectorAll('.mission-card button').forEach((btn) => {
+        if (btn.id !== `btn-${missionId}`) btn.disabled = true;
+      });
+
+      renderMissionCards();
+      startTimer(missionId, mission.targetTime);
+    }
+
+    function startTimer(missionId, targetTime) {
+      const timerDisplay = document.getElementById(`timer-${missionId}`);
+      let timeLeft = targetTime;
+      clearInterval(timerInterval);
+
+      timerInterval = setInterval(() => {
+        timeLeft -= 1;
+        if (timerDisplay) {
+          timerDisplay.textContent = `Time Left: ${Math.max(0, timeLeft)}s`;
+        }
+
+        if (timeLeft <= 0) {
+          clearInterval(timerInterval);
+          finishMission(missionId, targetTime, true);
+        }
+      }, 1000);
+    }
+
+    function finishMission(missionId, targetTime, timeRanOut = false) {
+      clearInterval(timerInterval);
+      const mission = MISSIONS.find((m) => m.id === missionId);
+      const timeSpent = Math.floor((Date.now() - missionStartTime) / 1000);
+      currentMissionId = null;
+
+      if (!mission) {
+        renderMissionCards();
+        return;
+      }
+
+      if (timeRanOut) {
+        alert(`Time is up! You spent ${timeSpent}s on "${mission.title}". Try again to earn rewards.`);
+        renderMissionCards();
+        document.querySelectorAll('.mission-card button').forEach((btn) => (btn.disabled = false));
+        return;
+      }
+
+      const isRepeat = player.completedMissions.includes(missionId);
+      if (!isRepeat) {
+        player.completedMissions.push(missionId);
+      }
+
+      player.gold += mission.goldReward;
+      player.xp += mission.xpReward;
+      levelUpIfNeeded();
+      savePlayer();
+
+      alert(`Mission complete! You earned ${mission.xpReward} XP and ${mission.goldReward} gold in ${timeSpent}s.`);
+      renderProfile();
+      renderMissionCards();
+      document.querySelectorAll('.mission-card button').forEach((btn) => (btn.disabled = false));
+    }
+
+    function levelUpIfNeeded() {
+      let leveledUp = false;
+      while (player.xp >= player.xpToLevel) {
+        player.xp -= player.xpToLevel;
+        player.level += 1;
+        player.xpToLevel = Math.round(player.xpToLevel * 1.25);
+        leveledUp = true;
+      }
+      if (leveledUp) {
+        alert(`Level up! You are now Level ${player.level}.`);
+      }
+    }
+
+    function generateLessonBriefing(missionId, type) {
+      const mission = MISSIONS.find((m) => m.id === missionId);
+      if (!mission) return;
+
+      const target = document.getElementById(`ai-${type}-${missionId}`);
+      if (!target) return;
+
+      const starters = {
+        briefing: [
+          'Key outcomes: ',
+          'Hands-on checkpoints: ',
+          'Vocabulary to master: ',
+        ],
+        quiz: [
+          'Quick quiz (answer in 1-2 sentences): ',
+          'Challenge question: ',
+          'Speed drill: ',
+        ],
+      };
+
+      const detail = type === 'quiz'
+        ? `${mission.title} (${mission.concept}) — explain one real-life application and one safety consideration.`
+        : `${mission.description} Think about tools, teammates, and success signals.`;
+
+      const output = starters[type]
+        .map((prefix, idx) => `${idx + 1}. ${prefix}${detail}`)
+        .join('\n');
+
+      target.textContent = output;
+    }
+
+    function syncLeaderboard() {
+      const saved = localStorage.getItem(STORAGE_KEYS.LEADERBOARD);
+      const leaderboard = saved ? JSON.parse(saved) : [];
+      const existingIndex = leaderboard.findIndex((entry) => entry.name === player.name);
+      const payload = {
+        name: player.name,
+        level: player.level,
+        xp: player.xp,
+        gold: player.gold,
+      };
+
+      if (existingIndex >= 0) {
+        leaderboard[existingIndex] = payload;
+      } else {
+        leaderboard.push(payload);
+      }
+
+      leaderboard.sort((a, b) => b.level - a.level || b.xp - a.xp);
+      localStorage.setItem(STORAGE_KEYS.LEADERBOARD, JSON.stringify(leaderboard.slice(0, 10)));
+      renderLeaderboard();
+    }
+
+    function renderLeaderboard() {
+      const saved = localStorage.getItem(STORAGE_KEYS.LEADERBOARD);
+      const leaderboard = saved ? JSON.parse(saved) : [];
+      const list = document.getElementById('leaderboard-list');
+      list.innerHTML = '';
+
+      if (leaderboard.length === 0) {
+        list.innerHTML = '<li>No heroes yet. Finish a mission to claim the top spot!</li>';
+        return;
+      }
+
+      leaderboard.forEach((entry, idx) => {
+        const li = document.createElement('li');
+        li.innerHTML = `<span class="player-rank">#${idx + 1}</span> <span>${entry.name}</span> <span class="player-score">Lvl ${entry.level} · ${entry.xp} XP</span>`;
+        list.appendChild(li);
+      });
+    }
+
+    // Bootstrapping
+    window.onload = () => {
+      const hasExistingPlayer = localStorage.getItem(STORAGE_KEYS.PLAYER);
+      if (hasExistingPlayer) {
+        initializeUI();
+      }
+    };
+  </script>
+</body>
+</html>
