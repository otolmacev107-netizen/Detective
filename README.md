<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DETECTIVE 2D · OPEN WORLD</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #0a0a0a;
            font-family: 'Courier New', monospace;
            color: #e0e0e0;
            min-height: 100vh;
            background-image: radial-gradient(circle at 30% 30%, #2a2a2a 0%, #000000 100%);
        }

        .container {
            max-width: 1600px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Auth Screen */
        .auth-screen {
            max-width: 400px;
            margin: 100px auto;
            background: #0f0f0f;
            border: 2px solid #8b4513;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 0 50px rgba(139, 69, 19, 0.5);
        }

        .auth-title {
            font-size: 32px;
            color: #8b4513;
            text-align: center;
            margin-bottom: 30px;
            letter-spacing: 4px;
            text-shadow: 0 0 10px #8b4513;
        }

        .auth-input {
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            background: #1a1a1a;
            border: 1px solid #333;
            color: #fff;
            font-family: 'Courier New', monospace;
            font-size: 16px;
        }

        .auth-input:focus {
            border-color: #8b4513;
            outline: none;
        }

        .auth-button {
            width: 100%;
            padding: 15px;
            background: #8b4513;
            color: white;
            border: none;
            font-size: 18px;
            cursor: pointer;
            margin: 20px 0;
            transition: 0.3s;
        }

        .auth-button:hover {
            background: #a05a1e;
            box-shadow: 0 0 30px #8b4513;
        }

        .auth-switch {
            text-align: center;
            color: #666;
            cursor: pointer;
        }

        .auth-switch:hover {
            color: #8b4513;
        }

        /* Game UI */
        .game-screen {
            display: none;
        }

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
            border-bottom: 2px solid #8b4513;
            margin-bottom: 20px;
        }

        .logo {
            font-size: 24px;
            color: #8b4513;
            letter-spacing: 4px;
        }

        .player-info {
            display: flex;
            gap: 30px;
            align-items: center;
        }

        .city-selector {
            display: flex;
            gap: 10px;
        }

        .city-button {
            background: #1a1a1a;
            border: 1px solid #333;
            color: #ccc;
            padding: 5px 15px;
            cursor: pointer;
            font-size: 12px;
        }

        .city-button.active {
            border-color: #8b4513;
            color: #8b4513;
        }

        .case-badge {
            background: #8b4513;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 12px;
        }

        /* Main Layout */
        .main-layout {
            display: grid;
            grid-template-columns: 300px 1fr 300px;
            gap: 20px;
            height: calc(100vh - 150px);
        }

        /* Left Panel - World Map */
        .world-panel {
            background: #0f0f0f;
            border: 1px solid #333;
            border-radius: 8px;
            padding: 15px;
            overflow-y: auto;
        }

        .panel-title {
            color: #8b4513;
            font-size: 16px;
            margin-bottom: 15px;
            border-bottom: 1px solid #333;
            padding-bottom: 8px;
        }

        .district-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .district-item {
            background: #1a1a1a;
            border: 1px solid #2a2a2a;
            padding: 12px;
            cursor: pointer;
            transition: 0.2s;
        }

        .district-item:hover {
            border-color: #8b4513;
            transform: translateX(5px);
        }

        .district-item.active {
            border-color: #8b4513;
            background: #2a2a2a;
        }

        .district-name {
            font-size: 14px;
            margin-bottom: 5px;
        }

        .district-stats {
            font-size: 10px;
            color: #666;
        }

        .building-list {
            margin-top: 15px;
        }

        .building-item {
            background: #1a1a1a;
            border-left: 3px solid #8b4513;
            padding: 10px;
            margin-bottom: 8px;
            font-size: 12px;
            cursor: pointer;
        }

        .building-item:hover {
            background: #2a2a2a;
        }

        /* Center - Canvas */
        .canvas-container {
            background: #0f0f0f;
            border: 1px solid #333;
            border-radius: 8px;
            padding: 15px;
            display: flex;
            flex-direction: column;
        }

        canvas {
            width: 100%;
            height: 500px;
            background: #1a1a1a;
            border: 1px solid #2a2a2a;
            cursor: crosshair;
        }

        .canvas-controls {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }

        .control-button {
            background: #1a1a1a;
            border: 1px solid #333;
            color: white;
            padding: 8px 15px;
            cursor: pointer;
            font-size: 12px;
        }

        .control-button:hover {
            border-color: #8b4513;
        }

        .time-indicator {
            margin-left: auto;
            color: #666;
            font-size: 12px;
        }

        /* Right Panel - Active Case */
        .case-panel {
            background: #0f0f0f;
            border: 1px solid #333;
            border-radius: 8px;
            padding: 15px;
            overflow-y: auto;
        }

        .active-case {
            background: #1a1a1a;
            border-left: 4px solid #8b4513;
            padding: 15px;
            margin-bottom: 20px;
        }

        .case-title {
            font-size: 16px;
            color: #8b4513;
            margin-bottom: 10px;
        }

        .case-detail {
            font-size: 12px;
            color: #aaa;
            margin-bottom: 5px;
        }

        .npc-mini-list {
            margin-top: 15px;
        }

        .npc-mini-item {
            display: flex;
            justify-content: space-between;
            padding: 8px;
            background: #0f0f0f;
            margin-bottom: 5px;
            cursor: pointer;
        }

        .npc-mini-item:hover {
            background: #2a2a2a;
        }

        .evidence-mini-list {
            margin-top: 15px;
        }

        .evidence-mini-item {
            padding: 8px;
            background: #0f0f0f;
            border-left: 2px solid #8b4513;
            margin-bottom: 5px;
            font-size: 11px;
        }

        .progress-bar {
            width: 100%;
            height: 4px;
            background: #1a1a1a;
            margin: 10px 0;
            border-radius: 2px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: #8b4513;
            width: 0%;
            transition: width 0.3s;
        }

        /* Dialogue Modal */
        .dialogue-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.95);
            z-index: 10000;
            display: none;
            justify-content: center;
            align-items: center;
        }

        .dialogue-content {
            max-width: 600px;
            width: 90%;
            background: #0f0f0f;
            border: 2px solid #8b4513;
            padding: 30px;
            border-radius: 12px;
            animation: dialogueAppear 0.3s;
        }

        @keyframes dialogueAppear {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .dialogue-name {
            color: #8b4513;
            font-size: 24px;
            margin-bottom: 20px;
        }

        .dialogue-text {
            color: #ccc;
            font-size: 16px;
            line-height: 1.8;
            margin-bottom: 30px;
            min-height: 100px;
        }

        .dialogue-options {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .dialogue-option {
            background: #1a1a1a;
            border: 1px solid #333;
            padding: 15px;
            color: white;
            cursor: pointer;
            transition: 0.2s;
        }

        .dialogue-option:hover {
            border-color: #8b4513;
            background: #2a2a2a;
        }

        /* Case Solved Screen */
        .solved-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.98);
            z-index: 20000;
            display: none;
            justify-content: center;
            align-items: center;
        }

        .solved-content {
            max-width: 800px;
            padding: 50px;
            background: #0f0f0f;
            border: 3px solid #8b4513;
            border-radius: 20px;
            text-align: center;
        }

        .solved-title {
            font-size: 48px;
            color: #8b4513;
            margin-bottom: 30px;
        }

        .solved-case-name {
            font-size: 32px;
            margin-bottom: 20px;
        }

        .solved-stats {
            font-size: 18px;
            color: #ccc;
            margin: 30px 0;
            line-height: 2;
        }

        .new-case-button {
            padding: 20px 40px;
            background: #8b4513;
            color: white;
            border: none;
            font-size: 20px;
            cursor: pointer;
        }

        /* Notifications */
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            background: #0f0f0f;
            border: 2px solid #8b4513;
            padding: 15px 25px;
            z-index: 30000;
            animation: slideIn 0.3s;
        }

        @keyframes slideIn {
            from { right: -100%; }
            to { right: 20px; }
        }

        /* Loading */
        .loading {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #000;
            z-index: 40000;
            display: none;
            justify-content: center;
            align-items: center;
        }

        .loading-spinner {
            width: 50px;
            height: 50px;
            border: 3px solid #333;
            border-top-color: #8b4513;
            border-radius: 50%;
            animation: spin 1s infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <!-- Auth Screen -->
    <div class="auth-screen" id="authScreen">
        <div class="auth-title">DETECTIVE 2D</div>
        <input type="text" class="auth-input" id="authUsername" placeholder="enter your name">
        <input type="password" class="auth-input" id="authPassword" placeholder="badge number">
        <button class="auth-button" id="authButton">ENTER THE CITY</button>
        <div class="auth-switch" id="authSwitch">new detective? start your first case</div>
    </div>

    <!-- Game Screen -->
    <div class="game-screen" id="gameScreen">
        <div class="container">
            <!-- Header -->
            <div class="header">
                <div class="logo">DETECTIVE 2D · OPEN WORLD</div>
                <div class="player-info">
                    <div id="playerName">DETECTIVE</div>
                    <div class="city-selector" id="citySelector"></div>
                    <div class="case-badge" id="caseCount">0 ACTIVE CASES</div>
                </div>
            </div>

            <!-- Main Layout -->
            <div class="main-layout">
                <!-- Left: World Map -->
                <div class="world-panel">
                    <div class="panel-title">🗺️ BLACKWOOD CITY</div>
                    <div class="district-list" id="districtList"></div>
                    <div class="building-list" id="buildingList"></div>
                </div>

                <!-- Center: Canvas -->
                <div class="canvas-container">
                    <canvas id="gameCanvas" width="800" height="500"></canvas>
                    <div class="canvas-controls">
                        <button class="control-button" id="zoomIn">🔍 +</button>
                        <button class="control-button" id="zoomOut">🔍 -</button>
                        <button class="control-button" id="resetView">⟲ RESET</button>
                        <button class="control-button" id="fastTravel">🚗 FAST TRAVEL</button>
                        <span class="time-indicator" id="gameTime">DAY 1 · 08:00</span>
                    </div>
                </div>

                <!-- Right: Active Case -->
                <div class="case-panel">
                    <div class="panel-title">📁 ACTIVE CASE</div>
                    <div id="activeCaseDisplay"></div>
                    
                    <div class="panel-title" style="margin-top: 20px;">👥 WITNESSES</div>
                    <div class="npc-mini-list" id="npcMiniList"></div>
                    
                    <div class="panel-title" style="margin-top: 20px;">🔍 EVIDENCE</div>
                    <div class="evidence-mini-list" id="evidenceMiniList"></div>
                    
                    <div class="progress-bar">
                        <div class="progress-fill" id="caseProgress" style="width: 0%;"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Dialogue Modal -->
    <div class="dialogue-modal" id="dialogueModal">
        <div class="dialogue-content">
            <div class="dialogue-name" id="dialogueName">Witness</div>
            <div class="dialogue-text" id="dialogueText">Hello, detective...</div>
            <div class="dialogue-options" id="dialogueOptions"></div>
        </div>
    </div>

    <!-- Case Solved Screen -->
    <div class="solved-screen" id="solvedScreen">
        <div class="solved-content">
            <div class="solved-title">CASE CLOSED</div>
            <div class="solved-case-name" id="solvedCaseName">The Murder at Midnight</div>
            <div class="solved-stats" id="solvedStats"></div>
            <button class="new-case-button" id="newCaseButton">CONTINUE INVESTIGATING</button>
        </div>
    </div>

    <!-- Loading -->
    <div class="loading" id="loading">
        <div class="loading-spinner"></div>
    </div>

    <script>
        // ==================== WORLD GENERATOR ====================
        class WorldGenerator {
            constructor() {
                this.cityName = "BLACKWOOD";
                
                // 5 districts
                this.districts = [
                    {
                        name: "DOWNTOWN",
                        description: "City center, police HQ, high crime rate",
                        buildings: ["Police Headquarters", "City Hall", "Central Bank", "Grand Hotel", "Business Tower"],
                        crimeRate: 85,
                        wealth: 70
                    },
                    {
                        name: "INDUSTRIAL DISTRICT",
                        description: "Factories, warehouses, abandoned buildings",
                        buildings: ["Abandoned Factory", "Warehouse 13", "Meat Packing Plant", "Train Depot", "Chemical Plant"],
                        crimeRate: 95,
                        wealth: 20
                    },
                    {
                        name: "RIVERSIDE",
                        description: "Rich neighborhood, quiet streets",
                        buildings: ["Riverside Mansion", "Private School", "Yacht Club", "Art Gallery", "Vineyard"],
                        crimeRate: 30,
                        wealth: 95
                    },
                    {
                        name: "OLD TOWN",
                        description: "Historical district, narrow streets",
                        buildings: ["Theater Royal", "Old Library", "Cathedral", "Museum", "Antique Shop"],
                        crimeRate: 45,
                        wealth: 60
                    },
                    {
                        name: "DOCKS",
                        description: "Port, smuggling, sailors",
                        buildings: ["Harbor Master", "Fish Market", "Seaman's Bar", "Container Port", "Customs Office"],
                        crimeRate: 80,
                        wealth: 25
                    }
                ];
                
                // 20+ locations per district
                this.locations = {};
                this.districts.forEach(d => {
                    this.locations[d.name] = [];
                    for (let i = 0; i < 8; i++) {
                        this.locations[d.name].push({
                            name: d.buildings[i % d.buildings.length] + " " + (Math.floor(i/5) + 1),
                            type: ["crime scene", "residence", "business", "public"][Math.floor(Math.random() * 4)],
                            explored: false
                        });
                    }
                });
            }

            generateCity() {
                return {
                    name: this.cityName,
                    districts: this.districts,
                    locations: this.locations
                };
            }
        }

        // ==================== CASE GENERATOR ====================
        class CaseGenerator {
            constructor(world) {
                this.world = world;
                
                // Massive databases
                this.victims = [
                    "Victor Blackwood", "Eleanor Vance", "Marcus Webb", "Diana Prince",
                    "Thomas Crown", "Victoria Sterling", "Richard Castle", "Patricia Hale",
                    "Leonard Wolfe", "Catherine Cross", "Jonathan Reed", "Elizabeth Shaw",
                    "William Graves", "Margaret White", "Charles Bishop", "Rebecca Lowe",
                    "Alexander Pierce", "Isabella Ross", "Benjamin Fox", "Sophia Knight"
                ];
                
                this.murderMethods = [
                    "stabbing", "poisoning", "strangulation", "blunt force trauma",
                    "drowning", "fall from height", "gunshot", "asphyxiation",
                    "electrocution", "explosion", "hit and run", "arson",
                    "hypothermia", "starvation", "bleeding out", "crushing",
                    "dismemberment", "suffocation", "beating", "snake venom"
                ];
                
                this.firstNames = [
                    "James", "Mary", "John", "Patricia", "Robert", "Jennifer", "Michael", "Linda",
                    "William", "Elizabeth", "David", "Barbara", "Richard", "Susan", "Joseph", "Jessica",
                    "Thomas", "Sarah", "Charles", "Karen", "Christopher", "Nancy", "Daniel", "Lisa",
                    "Matthew", "Betty", "Anthony", "Margaret", "Donald", "Sandra", "Mark", "Ashley",
                    "Paul", "Kimberly", "Steven", "Donna", "Andrew", "Michelle", "Kenneth", "Dorothy"
                ];
                
                this.lastNames = [
                    "Smith", "Johnson", "Williams", "Brown", "Jones", "Garcia", "Miller", "Davis",
                    "Rodriguez", "Martinez", "Hernandez", "Lopez", "Gonzalez", "Wilson", "Anderson",
                    "Thomas", "Taylor", "Moore", "Jackson", "Martin", "Lee", "Perez", "Thompson",
                    "White", "Harris", "Sanchez", "Clark", "Ramirez", "Lewis", "Robinson", "Walker",
                    "Young", "Allen", "King", "Wright", "Scott", "Torres", "Nguyen", "Hill"
                ];
                
                this.occupations = [
                    "detective", "journalist", "lawyer", "doctor", "teacher", "artist",
                    "musician", "chef", "driver", "security guard", "nurse", "engineer",
                    "architect", "photographer", "writer", "scientist", "professor",
                    "accountant", "business owner", "student", "retired", "unemployed",
                    "bartender", "sailor", "priest", "librarian", "factory worker"
                ];
                
                this.relationships = [
                    "spouse", "ex-spouse", "lover", "sibling", "child", "parent",
                    "friend", "enemy", "colleague", "boss", "employee", "neighbor",
                    "stranger", "business partner", "rival", "accomplice", "cellmate",
                    "drug dealer", "client", "stalker", "blackmailer", "witness"
                ];
                
                this.secrets = [
                    "was having an affair with the victim",
                    "owed $50,000 to the victim",
                    "was being blackmailed by the victim",
                    "knew about the victim's illegal activities",
                    "was threatened by the victim",
                    "was in love with the victim",
                    "hated the victim for years",
                    "was jealous of the victim's success",
                    "was secretly related to the victim",
                    "witnessed the crime but hid it",
                    "was framed by the real killer",
                    "has a criminal record",
                    "is hiding something important",
                    "lied about their alibi",
                    "was seen near the crime scene",
                    "has the murder weapon",
                    "was seen arguing with victim",
                    "sent threatening messages",
                    "was seen running away",
                    "has victim's blood on clothes"
                ];
                
                this.evidenceTypes = [
                    "bloody knife", "poison bottle", "rope fibers", "broken glass",
                    "fingerprint", "footprint", "letter", "photograph", "phone record",
                    "bank statement", "diary entry", "ticket stub", "hair sample",
                    "fabric fiber", "bullet casing", "tool mark", "digital file",
                    "receipt", "key", "map", "recording", "video footage",
                    "blood sample", "poison residue", "strangulation marks",
                    "broken watch", "ring", "wallet", "bloody clothes"
                ];
            }

            // Generate a case connected to a district
            generateCase(districtName, existingNPCs = []) {
                const district = this.world.districts.find(d => d.name === districtName);
                const location = this.world.locations[districtName][Math.floor(Math.random() * this.world.locations[districtName].length)];
                
                const caseId = Math.floor(Math.random() * 10000).toString().padStart(4, '0');
                const victim = this.victims[Math.floor(Math.random() * this.victims.length)];
                const method = this.murderMethods[Math.floor(Math.random() * this.murderMethods.length)];
                
                // Generate NPCs (some may be from other districts = interconnected cases)
                const npcCount = 4 + Math.floor(Math.random() * 5);
                const npcs = [];
                const killerIndex = Math.floor(Math.random() * npcCount);
                
                // Add existing NPCs from other cases (interconnected)
                for (let i = 0; i < Math.min(2, existingNPCs.length); i++) {
                    const existing = existingNPCs[Math.floor(Math.random() * existingNPCs.length)];
                    npcs.push({
                        ...existing,
                        inThisCase: true,
                        roleInThisCase: this.relationships[Math.floor(Math.random() * this.relationships.length)]
                    });
                }
                
                // Generate new NPCs
                for (let i = npcs.length; i < npcCount; i++) {
                    const firstName = this.firstNames[Math.floor(Math.random() * this.firstNames.length)];
                    const lastName = this.lastNames[Math.floor(Math.random() * this.lastNames.length)];
                    const name = `${firstName} ${lastName}`;
                    const occupation = this.occupations[Math.floor(Math.random() * this.occupations.length)];
                    
                    // NPC's home district (some from other districts = travel)
                    const homeDistrict = Math.random() > 0.6 ? 
                        this.world.districts[Math.floor(Math.random() * this.world.districts.length)].name : 
                        districtName;
                    
                    const secretCount = 2 + Math.floor(Math.random() * 4);
                    const secrets = [];
                    for (let j = 0; j < secretCount; j++) {
                        let secret = this.secrets[Math.floor(Math.random() * this.secrets.length)];
                        if (!secrets.includes(secret)) secrets.push(secret);
                    }
                    
                    npcs.push({
                        id: `npc_${Date.now()}_${i}`,
                        name: name,
                        occupation: occupation,
                        homeDistrict: homeDistrict,
                        currentDistrict: districtName,
                        relationship: this.relationships[Math.floor(Math.random() * this.relationships.length)],
                        secrets: secrets,
                        alibi: this.generateAlibi(),
                        attitude: ["cooperative", "nervous", "hostile", "evasive", "calm", "hysterical"][Math.floor(Math.random() * 6)],
                        isKiller: i === killerIndex,
                        interrogated: false,
                        trust: 50 + Math.floor(Math.random() * 50),
                        dialogueTree: this.generateDialogueTree(i === killerIndex, victim)
                    });
                }
                
                // Generate evidence (8-12 pieces)
                const evidenceCount = 8 + Math.floor(Math.random() * 5);
                const evidence = [];
                for (let i = 0; i < evidenceCount; i++) {
                    const type = this.evidenceTypes[Math.floor(Math.random() * this.evidenceTypes.length)];
                    const linkedNPC = Math.random() > 0.4 ? npcs[Math.floor(Math.random() * npcs.length)].name : null;
                    
                    evidence.push({
                        id: i,
                        title: type.toUpperCase(),
                        description: this.generateEvidenceDescription(type, victim, method),
                        found: false,
                        location: [districtName, location.name],
                        linkedNPC: linkedNPC,
                        discovered: false,
                        importance: Math.floor(Math.random() * 10) + 1
                    });
                }
                
                return {
                    id: caseId,
                    district: districtName,
                    location: location.name,
                    victim: victim,
                    method: method,
                    timeOfDeath: `${Math.floor(Math.random() * 24)}:${Math.floor(Math.random() * 60).toString().padStart(2,'0')}`,
                    motive: this.generateMotive(),
                    notes: this.generateNotes(),
                    difficulty: Math.floor(Math.random() * 5) + 1,
                    npcs: npcs,
                    evidence: evidence,
                    startedAt: Date.now(),
                    solved: false,
                    progress: 0,
                    connectedCases: [] // Will link to other cases
                };
            }

            generateAlibi() {
                const alibis = [
                    "at home alone", "at work with colleagues", "with friends", "at a bar",
                    "walking in the park", "shopping at the market", "visiting family",
                    "at the cinema", "at the gym", "sleeping", "reading at the library",
                    "driving around", "on the phone", "at a restaurant"
                ];
                return alibis[Math.floor(Math.random() * alibis.length)];
            }

            generateEvidenceDescription(type, victim, method) {
                const desc = [
                    `Found near the body. Possibly used in the ${method}.`,
                    `Belongs to someone close to ${victim}.`,
                    `Has fingerprints. Needs analysis.`,
                    `Looks recent. Important for timeline.`,
                    `Hidden carefully. Someone didn't want this found.`,
                    `Matches description of missing item.`,
                    `Has blood stains matching victim's type.`,
                    `Contains DNA evidence.`,
                    `Shows signs of struggle.`
                ];
                return desc[Math.floor(Math.random() * desc.length)];
            }

            generateMotive() {
                const motives = [
                    "jealousy", "revenge", "money", "fear", "love", "hate",
                    "blackmail", "self-defense", "accident", "passion", "greed",
                    "protection of secret", "insanity", "ordered by someone",
                    "drug debt", "gambling debt", "inheritance", "insurance fraud"
                ];
                return motives[Math.floor(Math.random() * motives.length)];
            }

            generateNotes() {
                const notes = [
                    "Scene was disturbed. Someone was here before police.",
                    "Door was locked from inside. Impossible crime?",
                    "Window broken. Entry point?",
                    "No signs of forced entry. Killer was known to victim.",
                    "Body was moved after death.",
                    "Missing personal items. Possible robbery?",
                    "Struggle marks. Victim fought back.",
                    "Victim was posed. Symbolic.",
                    "Multiple wounds. Overkill.",
                    "Clean execution. Professional."
                ];
                return notes[Math.floor(Math.random() * notes.length)];
            }

            generateDialogueTree(isKiller, victim) {
                const tree = [
                    {
                        question: "Where were you at the time of death?",
                        answer: isKiller ? 
                            "I was... I don't remember clearly. Maybe at home?" :
                            "I was at " + ["home", "work", "a bar", "the store"][Math.floor(Math.random() * 4)] + ". " +
                            (Math.random() > 0.5 ? "Someone saw me." : "Alone though.")
                    },
                    {
                        question: `How did you know ${victim}?`,
                        answer: "We were " + ["friends", "colleagues", "neighbors", "relatives"][Math.floor(Math.random() * 4)] + "."
                    },
                    {
                        question: "Did you notice anything suspicious?",
                        answer: isKiller ?
                            "No... nothing. Everything seemed normal." :
                            "Actually, yes. I saw someone leaving in a hurry. " +
                            (Math.random() > 0.5 ? "They were wearing dark clothes." : "I couldn't see their face.")
                    },
                    {
                        question: "Do you have any enemies?",
                        answer: isKiller ?
                            "No, everyone liked me." :
                            "Not that I know of. But who knows? This city is dangerous."
                    }
                ];
                
                // Extra questions for killer
                if (isKiller) {
                    tree.push({
                        question: "Why are your fingerprints on the evidence?",
                        answer: "I... I touched it by accident. Earlier that day. I swear."
                    });
                    tree.push({
                        question: "Where were you really?",
                        answer: "Okay... I was near the scene. But I didn't do it! I saw someone else."
                    });
                }
                
                return tree;
            }
        }

        // ==================== GAME STATE ====================
        let currentPlayer = null;
        let world = null;
        let caseGen = null;
        let activeCases = [];
        let currentCase = null;
        let currentDistrict = null;
        let currentBuilding = null;
        let currentNPC = null;
        let gameTime = { day: 1, hour: 8, minute: 0 };
        
        // Canvas
        let canvas = document.getElementById('gameCanvas');
        let ctx = canvas.getContext('2d');
        let scale = 1;
        let offsetX = 0, offsetY = 0;

        // UI Elements
        const authScreen = document.getElementById('authScreen');
        const gameScreen = document.getElementById('gameScreen');
        const loading = document.getElementById('loading');

        // ==================== AUTH ====================
        document.getElementById('authButton').addEventListener('click', () => {
            const username = document.getElementById('authUsername').value.trim();
            if (!username) {
                alert('Enter your name, detective.');
                return;
            }
            
            currentPlayer = username;
            document.getElementById('playerName').textContent = username.toUpperCase();
            
            // Initialize world
            loading.style.display = 'flex';
            
            setTimeout(() => {
                world = new WorldGenerator().generateCity();
                caseGen = new CaseGenerator(world);
                
                // Generate first case
                const firstDistrict = world.districts[0].name;
                const firstCase = caseGen.generateCase(firstDistrict, []);
                activeCases.push(firstCase);
                currentCase = firstCase;
                currentDistrict = firstDistrict;
                
                // Update UI
                updateDistrictList();
                updateActiveCaseDisplay();
                updateNPCList();
                updateEvidenceList();
                
                // Hide auth, show game
                authScreen.style.display = 'none';
                gameScreen.style.display = 'block';
                loading.style.display = 'none';
                
                drawCanvas();
                startGameTimer();
                
                saveGame();
            }, 1000);
        });

        // ==================== UI UPDATES ====================
        function updateDistrictList() {
            const list = document.getElementById('districtList');
            list.innerHTML = '';
            
            world.districts.forEach(district => {
                const item = document.createElement('div');
                item.className = `district-item ${currentDistrict === district.name ? 'active' : ''}`;
                item.innerHTML = `
                    <div class="district-name">${district.name}</div>
                    <div class="district-stats">crime ${district.crimeRate}% · wealth ${district.wealth}%</div>
                `;
                item.addEventListener('click', () => {
                    currentDistrict = district.name;
                    updateDistrictList();
                    updateBuildingList();
                    drawCanvas();
                });
                list.appendChild(item);
            });
        }

        function updateBuildingList() {
            const list = document.getElementById('buildingList');
            list.innerHTML = '<div class="panel-title">🏢 LOCATIONS</div>';
            
            if (!currentDistrict) return;
            
            const locations = world.locations[currentDistrict];
            locations.forEach(loc => {
                const item = document.createElement('div');
                item.className = 'building-item';
                item.innerHTML = `
                    <div>${loc.name}</div>
                    <div style="color: #666; font-size: 9px;">${loc.type}</div>
                `;
                item.addEventListener('click', () => {
                    currentBuilding = loc;
                    
                    // Chance to find new case
                    if (Math.random() > 0.7 && activeCases.length < 5) {
                        const newCase = caseGen.generateCase(currentDistrict, 
                            activeCases.flatMap(c => c.npcs));
                        activeCases.push(newCase);
                        showNotification('NEW CASE DISCOVERED', 'Check your active cases');
                    }
                    
                    drawCanvas();
                });
                list.appendChild(item);
            });
        }

        function updateActiveCaseDisplay() {
            const display = document.getElementById('activeCaseDisplay');
            document.getElementById('caseCount').textContent = `${activeCases.length} ACTIVE CASES`;
            
            if (!currentCase) {
                display.innerHTML = '<div style="color: #666;">No active case selected</div>';
                return;
            }
            
            display.innerHTML = `
                <div class="active-case">
                    <div class="case-title">CASE #${currentCase.id}</div>
                    <div class="case-detail">📍 ${currentCase.district} · ${currentCase.location}</div>
                    <div class="case-detail">🔪 ${currentCase.method.toUpperCase()}</div>
                    <div class="case-detail">⚰️ ${currentCase.victim}</div>
                    <div class="case-detail">⏰ ${currentCase.timeOfDeath}</div>
                    <div class="case-detail">📝 ${currentCase.notes.substring(0, 50)}...</div>
                </div>
            `;
            
            // Update progress
            const discoveredEvidence = currentCase.evidence.filter(e => e.discovered).length;
            const progress = (discoveredEvidence / currentCase.evidence.length) * 100;
            document.getElementById('caseProgress').style.width = progress + '%';
        }

        function updateNPCList() {
            const list = document.getElementById('npcMiniList');
            if (!currentCase) return;
            
            list.innerHTML = '';
            currentCase.npcs.forEach(npc => {
                const item = document.createElement('div');
                item.className = 'npc-mini-item';
                item.innerHTML = `
                    <span>${npc.name}</span>
                    <span style="color: ${npc.isKiller ? '#8b0000' : '#666'}">${npc.attitude}</span>
                `;
                item.addEventListener('click', () => {
                    currentNPC = npc;
                    openDialogue(npc);
                });
                list.appendChild(item);
            });
        }

        function updateEvidenceList() {
            const list = document.getElementById('evidenceMiniList');
            if (!currentCase) return;
            
            list.innerHTML = '';
            const discovered = currentCase.evidence.filter(e => e.discovered);
            
            if (discovered.length === 0) {
                list.innerHTML = '<div style="color: #666;">No evidence found</div>';
                return;
            }
            
            discovered.forEach(ev => {
                const item = document.createElement('div');
                item.className = 'evidence-mini-item';
                item.innerHTML = `
                    <div>${ev.title}</div>
                    <div style="color: #666;">importance: ${ev.importance}/10</div>
                `;
                list.appendChild(item);
            });
        }

        // ==================== DIALOGUE ====================
        function openDialogue(npc) {
            const modal = document.getElementById('dialogueModal');
            document.getElementById('dialogueName').textContent = npc.name;
            
            let dialogueIndex = 0;
            
            function showNextQuestion() {
                if (dialogueIndex < npc.dialogueTree.length) {
                    const q = npc.dialogueTree[dialogueIndex];
                    document.getElementById('dialogueText').textContent = q.question;
                    
                    const options = document.getElementById('dialogueOptions');
                    options.innerHTML = '';
                    
                    // Ask
                    const askOpt = document.createElement('div');
                    askOpt.className = 'dialogue-option';
                    askOpt.textContent = '❓ ASK: ' + q.question;
                    askOpt.addEventListener('click', () => {
                        document.getElementById('dialogueText').textContent = q.answer;
                        dialogueIndex++;
                        
                        // Update trust
                        npc.trust += Math.random() * 10;
                        
                        // Chance for evidence
                        if (Math.random() > 0.6) {
                            const newEvidence = currentCase.evidence.find(e => !e.discovered);
                            if (newEvidence) {
                                newEvidence.discovered = true;
                                showNotification('EVIDENCE DISCOVERED', newEvidence.title);
                                updateEvidenceList();
                                updateActiveCaseDisplay();
                            }
                        }
                        
                        // Check if killer
                        if (npc.isKiller && dialogueIndex > npc.dialogueTree.length - 3) {
                            setTimeout(() => {
                                if (confirm('Accuse ' + npc.name + ' of murder?')) {
                                    solveCase(npc);
                                }
                            }, 500);
                        }
                        
                        setTimeout(showNextQuestion, 800);
                    });
                    options.appendChild(askOpt);
                    
                    // Accuse
                    const accuseOpt = document.createElement('div');
                    accuseOpt.className = 'dialogue-option';
                    accuseOpt.textContent = '⚖️ ACCUSE OF MURDER';
                    accuseOpt.addEventListener('click', () => {
                        if (npc.isKiller) {
                            solveCase(npc);
                        } else {
                            document.getElementById('dialogueText').textContent = "You're wrong! I'm innocent!";
                            npc.trust -= 30;
                        }
                    });
                    options.appendChild(accuseOpt);
                    
                    // Leave
                    const leaveOpt = document.createElement('div');
                    leaveOpt.className = 'dialogue-option';
                    leaveOpt.textContent = '🚪 END CONVERSATION';
                    leaveOpt.addEventListener('click', () => {
                        modal.classList.remove('active');
                    });
                    options.appendChild(leaveOpt);
                    
                } else {
                    document.getElementById('dialogueText').textContent = "That's all I know.";
                    const options = document.getElementById('dialogueOptions');
                    options.innerHTML = '';
                    
                    const closeOpt = document.createElement('div');
                    closeOpt.className = 'dialogue-option';
                    closeOpt.textContent = '🚪 CLOSE';
                    closeOpt.addEventListener('click', () => {
                        modal.classList.remove('active');
                    });
                    options.appendChild(closeOpt);
                }
            }
            
            showNextQuestion();
            modal.classList.add('active');
        }

        // ==================== SOLVE CASE ====================
        function solveCase(killer) {
            const solved = document.getElementById('solvedScreen');
            document.getElementById('solvedCaseName').textContent = currentCase.victim + ' CASE';
            
            const timeSpent = Math.floor((Date.now() - currentCase.startedAt) / 1000);
            const minutes = Math.floor(timeSpent / 60);
            const seconds = timeSpent % 60;
            
            document.getElementById('solvedStats').innerHTML = `
                KILLER: ${killer.name}<br>
                MOTIVE: ${currentCase.motive}<br>
                TIME: ${minutes}m ${seconds}s<br>
                EVIDENCE: ${currentCase.evidence.filter(e => e.discovered).length}/${currentCase.evidence.length}<br>
                INTERROGATIONS: ${currentCase.npcs.filter(n => n.interrogated).length}<br>
                CONNECTED CASES: ${currentCase.connectedCases.length}
            `;
            
            solved.classList.add('active');
            
            // Remove solved case
            activeCases = activeCases.filter(c => c.id !== currentCase.id);
            
            if (activeCases.length > 0) {
                currentCase = activeCases[0];
            } else {
                // Generate new case
                currentCase = caseGen.generateCase(currentDistrict, []);
                activeCases.push(currentCase);
            }
            
            updateActiveCaseDisplay();
            updateNPCList();
            updateEvidenceList();
        }

        // ==================== CANVAS ====================
        function drawCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Apply transforms
            ctx.setTransform(scale, 0, 0, scale, offsetX, offsetY);
            
            // Background
            ctx.fillStyle = '#1a1a1a';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Grid
            ctx.strokeStyle = '#2a2a2a';
            ctx.lineWidth = 1;
            for (let i = 0; i < canvas.width; i += 50) {
                ctx.beginPath();
                ctx.moveTo(i, 0);
                ctx.lineTo(i, canvas.height);
                ctx.stroke();
            }
            for (let i = 0; i < canvas.height; i += 50) {
                ctx.beginPath();
                ctx.moveTo(0, i);
                ctx.lineTo(canvas.width, i);
                ctx.stroke();
            }
            
            // Draw district info
            if (currentDistrict) {
                ctx.fillStyle = '#8b4513';
                ctx.font = 'bold 20px Courier New';
                ctx.fillText(currentDistrict, 50, 50);
            }
            
            // Draw buildings
            if (currentDistrict && world.locations[currentDistrict]) {
                world.locations[currentDistrict].forEach((loc, index) => {
                    const x = 100 + (index * 150);
                    const y = 150;
                    
                    // Building
                    ctx.fillStyle = '#2a2a2a';
                    ctx.fillRect(x, y, 80, 80);
                    
                    // Door
                    ctx.fillStyle = '#8b4513';
                    ctx.fillRect(x + 30, y + 50, 20, 30);
                    
                    // Label
                    ctx.fillStyle = '#fff';
                    ctx.font = '10px Courier New';
                    ctx.fillText(loc.name.substring(0, 8), x, y - 10);
                    
                    // Highlight current
                    if (currentBuilding === loc) {
                        ctx.strokeStyle = '#8b4513';
                        ctx.lineWidth = 3;
                        ctx.strokeRect(x - 5, y - 5, 90, 90);
                    }
                });
            }
            
            // Draw NPCs
            if (currentCase) {
                currentCase.npcs.forEach((npc, index) => {
                    const x = 200 + (index * 60);
                    const y = 350;
                    
                    ctx.fillStyle = npc.isKiller ? '#8b0000' : '#2a2a2a';
                    ctx.beginPath();
                    ctx.arc(x, y, 15, 0, Math.PI * 2);
                    ctx.fill();
                    
                    ctx.fillStyle = '#fff';
                    ctx.font = '10px Courier New';
                    ctx.fillText(npc.name[0], x - 4, y + 4);
                });
            }
            
            // Reset transform
            ctx.setTransform(1, 0, 0, 1, 0, 0);
        }

        // ==================== CONTROLS ====================
        document.getElementById('zoomIn').addEventListener('click', () => {
            scale += 0.1;
            drawCanvas();
        });

        document.getElementById('zoomOut').addEventListener('click', () => {
            scale = Math.max(0.5, scale - 0.1);
            drawCanvas();
        });

        document.getElementById('resetView').addEventListener('click', () => {
            scale = 1;
            offsetX = 0;
            offsetY = 0;
            drawCanvas();
        });

        document.getElementById('fastTravel').addEventListener('click', () => {
            if (currentDistrict) {
                // Move to random district
                const districts = world.districts;
                const random = districts[Math.floor(Math.random() * districts.length)];
                currentDistrict = random.name;
                updateDistrictList();
                updateBuildingList();
                drawCanvas();
                
                // Advance time
                gameTime.hour += 2;
                if (gameTime.hour >= 24) {
                    gameTime.hour -= 24;
                    gameTime.day++;
                }
                
                showNotification('FAST TRAVEL', `Arrived at ${currentDistrict}`);
            }
        });

        // Canvas panning
        let isDragging = false;
        let lastX, lastY;

        canvas.addEventListener('mousedown', (e) => {
            isDragging = true;
            lastX = e.offsetX;
            lastY = e.offsetY;
        });

        canvas.addEventListener('mousemove', (e) => {
            if (isDragging) {
                offsetX += (e.offsetX - lastX) / scale;
                offsetY += (e.offsetY - lastY) / scale;
                lastX = e.offsetX;
                lastY = e.offsetY;
                drawCanvas();
            }
        });

        canvas.addEventListener('mouseup', () => {
            isDragging = false;
        });

        // ==================== GAME TIMER ====================
        function startGameTimer() {
            setInterval(() => {
                gameTime.minute += 10;
                if (gameTime.minute >= 60) {
                    gameTime.minute = 0;
                    gameTime.hour++;
                    if (gameTime.hour >= 24) {
                        gameTime.hour = 0;
                        gameTime.day++;
                    }
                }
                document.getElementById('gameTime').textContent = 
                    `DAY ${gameTime.day} · ${gameTime.hour.toString().padStart(2,'0')}:${gameTime.minute.toString().padStart(2,'0')}`;
            }, 30000); // 30 seconds real time = 10 minutes game time
        }

        // ==================== NOTIFICATIONS ====================
        function showNotification(title, message) {
            const notif = document.createElement('div');
            notif.className = 'notification';
            notif.innerHTML = `<strong>${title}</strong><br>${message}`;
            document.body.appendChild(notif);
            
            setTimeout(() => {
                notif.remove();
            }, 4000);
        }

        // ==================== SAVE/LOAD ====================
        function saveGame() {
            const save = {
                player: currentPlayer,
                world: world,
                activeCases: activeCases,
                gameTime: gameTime
            };
            localStorage.setItem('detectiveSave', JSON.stringify(save));
        }

        function loadGame() {
            const save = localStorage.getItem('detectiveSave');
            if (save) {
                try {
                    const data = JSON.parse(save);
                    currentPlayer = data.player;
                    world = data.world;
                    activeCases = data.activeCases;
                    gameTime = data.gameTime;
                    
                    currentCase = activeCases[0];
                    currentDistrict = world.districts[0].name;
                    
                    document.getElementById('playerName').textContent = currentPlayer.toUpperCase();
                    
                    caseGen = new CaseGenerator(world);
                    
                    updateDistrictList();
                    updateBuildingList();
                    updateActiveCaseDisplay();
                    updateNPCList();
                    updateEvidenceList();
                    
                    authScreen.style.display = 'none';
                    gameScreen.style.display = 'block';
                    
                    drawCanvas();
                    startGameTimer();
                } catch(e) {}
            }
        }

        // Try to load
        loadGame();

        // Auto-save every 2 minutes
        setInterval(saveGame, 120000);

        // ==================== NEW CASE BUTTON ====================
        document.getElementById('newCaseButton').addEventListener('click', () => {
            document.getElementById('solvedScreen').classList.remove('active');
            
            if (activeCases.length === 0) {
                currentCase = caseGen.generateCase(currentDistrict, []);
                activeCases.push(currentCase);
                updateActiveCaseDisplay();
                updateNPCList();
                updateEvidenceList();
                drawCanvas();
            }
        });

        console.log('Detective 2D: Open World initialized');
    </script>
</body>
</html>
