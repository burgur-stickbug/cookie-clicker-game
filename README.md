It may not work but here




<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Cookie Empire - Working Reset Edition</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --click-zone: #1e293b;
            --item-bg: #1e293b;
            --accent: #f59e0b;
            --text-main: #f8fafc;
            --text-dim: #94a3b8;
            --glow-green: #22c55e;
        }

        body {
            font-family: 'Segoe UI', Roboto, sans-serif;
            text-align: center;
            background: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            overflow-x: hidden;
        }

        .stats { margin: 40px 0; }
       
        #cookie-count {
            font-size: 5.5rem;
            color: var(--accent);
            display: block;
            font-weight: 800;
            text-shadow: 0 0 20px rgba(245, 158, 11, 0.3);
            letter-spacing: -2px;
        }

        .income-rate {
            color: var(--text-dim);
            font-size: 1.1rem;
            margin-top: 10px;
        }

        .bulk-selector {
            width: 100%;
            margin-bottom: 30px;
        }

        .bulk-btn {
            display: inline-block;
            padding: 10px 24px;
            margin: 0 5px;
            background: #334155;
            color: white;
            border: 2px solid transparent;
            border-radius: 8px;
            transition: 0.3s;
            cursor: pointer;
            font-weight: 600;
        }

        .bulk-btn.active {
            background: var(--accent);
            color: #000;
        }

        .shop {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            padding: 40px 20px;
            background: rgba(0,0,0,0.2);
        }

        .item {
            background: var(--item-bg);
            border: 2px solid #334155;
            padding: 20px;
            width: 28%;
            min-width: 220px;
            border-radius: 12px;
            transition: 0.3s;
            display: flex;
            flex-direction: column;
            align-items: center;
            cursor: pointer;
            user-select: none;
        }

        .item:hover { transform: translateY(-5px); }

        .item.can-afford {
            border-color: var(--glow-green);
            box-shadow: 0 0 20px rgba(34, 197, 94, 0.2);
        }

        .item h3 { margin: 0 0 10px; color: var(--accent); }
        .item p { font-size: 0.95rem; margin: 5px 0; color: var(--text-dim); }

        .buy-button {
            width: 100%;
            padding: 12px;
            margin-top: 15px;
            background: #0f172a;
            border-radius: 6px;
            font-weight: bold;
            color: var(--text-main);
            text-transform: uppercase;
            font-size: 0.8rem;
            pointer-events: none;
        }

        .item.can-afford .buy-button {
            background: var(--glow-green);
            color: #052e16;
        }

        .cost { font-weight: bold; color: var(--text-main); font-size: 1.1rem; }

        #click-zone {
            padding: 60px 20px;
            background: var(--click-zone);
            border-bottom: 2px solid #334155;
            cursor: pointer;
            user-select: none;
        }

        #click-zone:active { background: #111827; }

        .reset-container {
            padding: 40px;
            background: #000;
        }

        .reset-btn {
            padding: 12px 24px;
            background: #ef4444;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            font-size: 1rem;
            transition: 0.2s;
        }
        .reset-btn:hover { background: #dc2626; transform: scale(1.05); }
    </style>
</head>
<body onload="loadGame()">

<div id="click-zone">
    <div class="stats">
        <h2 id="bakery-name" onclick="event.stopPropagation(); changeName()" style="cursor:pointer; color: var(--accent);">Cookie Empire</h2>
        <span id="cookie-count">0</span>
        <div class="income-rate">Generation: <span id="cps">0</span>/sec</div>
        <div class="income-rate">Click Power: <span id="cpc">1</span></div>
    </div>
    <p>(Progress auto-saves every few seconds)</p>
</div>

<div class="shop">
    <div class="bulk-selector">
        <button class="bulk-btn active" onclick="setBulk(1)">Buy 1x</button>
        <button class="bulk-btn" onclick="setBulk(10)">Buy 10x</button>
        <button class="bulk-btn" onclick="setBulk(100)">Buy 100x</button>
    </div>

    <div class="item" id="item-multi" onclick="buyMultiplier()">
        <h3>Rolling Pin</h3>
        <p>+1 per click</p>
        <p class="cost">Cost: <span id="cost-multi">15</span></p>
        <div class="buy-button">Upgrade</div>
    </div>

    <div class="item" id="item-auto1" onclick="buyAuto(1,1)">
        <h3>Grandma</h3>
        <p>+1 / sec</p>
        <p class="cost">Cost: <span id="cost-auto1">50</span></p>
        <div class="buy-button">Hire</div>
    </div>

    <div class="item" id="item-auto2" onclick="buyAuto(10,2)">
        <h3>Mega Drill</h3>
        <p>+10 / sec</p>
        <p class="cost">Cost: <span id="cost-auto2">250</span></p>
        <div class="buy-button">Purchase</div>
    </div>

    <div class="item" id="item-auto3" onclick="buyAuto(50,3)">
        <h3>Factory</h3>
        <p>+50 / sec</p>
        <p class="cost">Cost: <span id="cost-auto3">1000</span></p>
        <div class="buy-button">Construct</div>
    </div>

    <div class="item" id="item-auto4" onclick="buyAuto(100,4)">
        <h3>Bomb</h3>
        <p>+100 / sec</p>
        <p class="cost">Cost: <span id="cost-auto4">5000</span></p>
        <div class="buy-button">Deploy</div>
    </div>

    <div class="item" id="item-auto5" onclick="buyAuto(500,5)">
        <h3>Nuclear Plant</h3>
        <p>+500 / sec</p>
        <p class="cost">Cost: <span id="cost-auto5">25000</span></p>
        <div class="buy-button">Activate</div>
    </div>

    <div class="item" id="item-auto6" onclick="buyAuto(2000,6)">
        <h3>Cookie Lab</h3>
        <p>+2000 / sec</p>
        <p class="cost">Cost: <span id="cost-auto6">100000</span></p>
        <div class="buy-button">Research</div>
    </div>

    <div class="item" id="item-auto7" onclick="buyAuto(10000,7)">
        <h3>Time Machine</h3>
        <p>+10000 / sec</p>
        <p class="cost">Cost: <span id="cost-auto7">500000</span></p>
        <div class="buy-button">Warp</div>
    </div>

    <div class="item" id="item-auto8" onclick="buyAuto(50000,8)">
        <h3>Cookie Planet</h3>
        <p>+50000 / sec</p>
        <p class="cost">Cost: <span id="cost-auto8">2000000</span></p>
        <div class="buy-button">Colonize</div>
    </div>
</div>

<div class="reset-container">
    <button class="reset-btn" onclick="resetGame()">DELETE ALL PROGRESS</button>
</div>

<script>
    // The default starting state
    const defaultGame = {
        cookies: 0,
        clickValue: 1,
        autoRate: 0,
        bulkAmount: 1,
        bakeryName: "Cookie Empire",
        costs: {
            multi: 15, auto1: 50, auto2: 250, auto3: 1000,
            auto4: 5000, auto5: 25000, auto6: 100000, auto7: 500000, auto8: 2000000
        }
    };

    let game = JSON.parse(JSON.stringify(defaultGame));

    function setBulk(amount) {
        if(event) event.stopPropagation();
        game.bulkAmount = amount;
        document.querySelectorAll('.bulk-btn').forEach(btn => btn.classList.remove('active'));
        event.target.classList.add('active');
        updateUI();
    }

    function getBulkCost(baseCost, rate, amount) {
        let total = 0, temp = baseCost;
        for (let i = 0; i < amount; i++) {
            total += temp;
            temp = Math.floor(temp * rate);
        }
        return total;
    }

    function buyMultiplier() {
        let totalCost = getBulkCost(game.costs.multi, 1.5, game.bulkAmount);
        if (game.cookies >= totalCost) {
            game.cookies -= totalCost;
            game.clickValue += game.bulkAmount;
            for (let i = 0; i < game.bulkAmount; i++) { game.costs.multi = Math.floor(game.costs.multi * 1.5); }
            saveGame();
            updateUI();
        }
    }

    function buyAuto(rate, tier) {
        let key = 'auto' + tier;
        let totalCost = getBulkCost(game.costs[key], 1.3, game.bulkAmount);
        if (game.cookies >= totalCost) {
            game.cookies -= totalCost;
            game.autoRate += rate * game.bulkAmount;
            for (let i = 0; i < game.bulkAmount; i++) { game.costs[key] = Math.floor(game.costs[key] * 1.3); }
            saveGame();
            updateUI();
        }
    }

    function changeName() {
        let newName = prompt("Enter your Bakery Name:", game.bakeryName);
        if (newName) {
            game.bakeryName = newName;
            let code = newName.toLowerCase().trim();

            if (code === "jacob and austin" || code === "austin and jacob") {
                game.cookies += 50000000;
                alert("👑 +50 Million Cookies!");
            } else if (code === "austin" || code === "jacob") {
                game.cookies += 5000000;
                alert("🔥 +5 Million Cookies!");
            } else if (code === "orange") {
                game.cookies += 500000;
                alert("🍊 +500,000 Cookies!");
            } else if (code === "this game is the best") {
                game.autoRate += 50000;
                alert("🪐 Free Planet!");
            }
            saveGame();
            updateUI();
        }
    }

    document.getElementById('click-zone').addEventListener('click', () => {
        game.cookies += game.clickValue;
        updateUI();
    });

    setInterval(() => {
        game.cookies += (game.autoRate / 10);
        updateUI();
    }, 100);

    setInterval(saveGame, 5000);

    function updateUI() {
        document.getElementById('cookie-count').textContent = Math.floor(game.cookies).toLocaleString();
        document.getElementById('cps').textContent = game.autoRate.toLocaleString();
        document.getElementById('cpc').textContent = game.clickValue.toLocaleString();
        document.getElementById('bakery-name').textContent = game.bakeryName;

        // Multiplier Card
        let multiCost = getBulkCost(game.costs.multi, 1.5, game.bulkAmount);
        document.getElementById("cost-multi").textContent = multiCost.toLocaleString();
        let multiItem = document.getElementById("item-multi");
        if (game.cookies >= multiCost) multiItem.classList.add('can-afford');
        else multiItem.classList.remove('can-afford');

        // Auto Items Cards
        for (let i = 1; i <= 8; i++) {
            let cost = getBulkCost(game.costs["auto" + i], 1.3, game.bulkAmount);
            let itemDiv = document.getElementById("item-auto" + i);
            document.getElementById("cost-auto" + i).textContent = cost.toLocaleString();
            if (game.cookies >= cost) itemDiv.classList.add('can-afford');
            else itemDiv.classList.remove('can-afford');
        }
    }

    function saveGame() {
        localStorage.setItem('cookieEmpireSave', JSON.stringify(game));
    }

    function loadGame() {
        let saved = localStorage.getItem('cookieEmpireSave');
        if (saved) {
            game = JSON.parse(saved);
            updateUI();
        }
    }

    // THE FIXED RESET FUNCTION
    function resetGame() {
        if (confirm("WARNING: This will delete your entire empire forever. Are you sure?")) {
            localStorage.removeItem('cookieEmpireSave'); // Deletes the browser save
            game = JSON.parse(JSON.stringify(defaultGame)); // Resets current variables
            window.location.reload(); // Refreshes the page to start clean
        }
    }
</script>

</body>
</html>
