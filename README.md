<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OVERALL Rankings</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="top-nav">
        <button class="nav-btn active"><img src="overall.svg" alt="Overall"> <span>overall</span></button>
        <button class="nav-btn"><img src="crystal.svg" alt="Crystal"> <span>uhc</span></button>
        <button class="nav-btn"><img src="netpot.svg" alt="Netpot"> <span>pot</span></button>
        <button class="nav-btn"><img src="potion.svg" alt="Potion"> <span>vanilla</span></button>
        <button class="nav-btn"><img src="heart.svg" alt="Heart"> <span>netherite</span></button>
        <button class="nav-btn"><img src="helmet.svg" alt="Helmet"> <span>smp</span></button>
        <button class="nav-btn"><img src="sword.svg" alt="Sword"> <span>sword</span></button>
        <button class="nav-btn"><img src="axe.svg" alt="Axe"> <span>axe</span></button>
        <button class="nav-btn"><img src="mace.svg" alt="Mace"> <span>mace</span></button>
    </div>

    <div class="search-container">
        <input type="text" id="playerSearch" placeholder="Search player...">
    </div>

    <div class="rankings-container">
        <h2>OVERALL Rankings</h2>
        
        <table class="rankings-table">
            <thead>
                <tr>
                    <th>#</th>
                    <th>Player</th>
                    <th>Region</th>
                    <th>Modes</th>
                </tr>
            </thead>
            <tbody id="rankingsBody">
                <tr class="player-row">
                    <td>1</td>
                    <td>
                        <a href="#" class="player-link">
                            <img src="https://minotar.net/avatar/Steve/32" class="player-head" alt="Head">
                            <span class="player-name p-gold">GAPP_LE</span>
                        </a>
                    </td>
                    <td>AS</td>
                    <td class="modes-cell">
                        <div class="mode-item"><img src="helmet.svg"><span>LT4</span></div>
                        <div class="mode-item"><img src="heart.svg"><span>HT2</span></div>
                        <div class="mode-item"><img src="netpot.svg"><span>LT3</span></div>
                        <div class="mode-item"><img src="potion.svg"><span>HT4</span></div>
                        <div class="mode-item"><img src="sword.svg"><span>LT4</span></div>
                        <div class="mode-item"><img src="mace.svg"><span>HT3</span></div>
                    </td>
                </tr>
                <tr class="player-row">
                    <td>2</td>
                    <td>
                        <a href="#" class="player-link">
                            <img src="https://minotar.net/avatar/Steve/32" class="player-head" alt="Head">
                            <span class="player-name p-red">Smitenesss</span>
                        </a>
                    </td>
                    <td>EU</td>
                    <td class="modes-cell">
                        <div class="mode-item"><img src="crystal.svg"><span>LT3</span></div>
                        <div class="mode-item"><img src="potion.svg"><span>LT3</span></div>
                        <div class="mode-item"><img src="netpot.svg"><span>LT3</span></div>
                        <div class="mode-item"><img src="sword.svg"><span>LT3</span></div>
                        <div class="mode-item"><img src="axe.svg"><span>LT3</span></div>
                    </td>
                </tr>
                <tr class="player-row">
                    <td>3</td>
                    <td>
                        <a href="#" class="player-link">
                            <img src="https://minotar.net/avatar/Steve/32" class="player-head" alt="Head">
                            <span class="player-name p-orange">SaumyaXtreme</span>
                        </a>
                    </td>
                    <td>AS</td>
                    <td class="modes-cell">
                        <div class="mode-item"><img src="crystal.svg"><span>HT4</span></div>
                        <div class="mode-item"><img src="heart.svg"><span>LT3</span></div>
                        <div class="mode-item"><img src="helmet.svg"><span>LT4</span></div>
                        <div class="mode-item"><img src="netpot.svg"><span>HT4</span></div>
                        <div class="mode-item"><img src="sword.svg"><span>HT4</span></div>
                        <div class="mode-item"><img src="mace.svg"><span>HT4</span></div>
                    </td>
                </tr>
                <tr class="player-row">
                    <td>4</td>
                    <td>
                        <a href="#" class="player-link">
                            <img src="https://minotar.net/avatar/Steve/32" class="player-head" alt="Head">
                            <span class="player-name p-teal">_BlazeNYX</span>
                        </a>
                    </td>
                    <td>as</td>
                    <td class="modes-cell">
                        <div class="mode-item"><img src="helmet.svg"><span>LT4</span></div>
                        <div class="mode-item"><img src="netpot.svg"><span>LT4</span></div>
                        <div class="mode-item"><img src="potion.svg"><span>LT4</span></div>
                        <div class="mode-item"><img src="heart.svg"><span>LT4</span></div>
                        <div class="mode-item"><img src="sword.svg"><span>LT4</span></div>
                        <div class="mode-item"><img src="mace.svg"><span>LT4</span></div>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>

    <script src="script.js"></script>
</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #0b0c10;
    color: #ffffff;
    padding: 15px;
}

/* Top Navigation Bar */
.top-nav {
    display: flex;
    gap: 8px;
    overflow-x: auto;
    padding-bottom: 10px;
    margin-bottom: 15px;
    border-bottom: 1px solid #1f2833;
}

.top-nav::-webkit-scrollbar {
    height: 4px;
}

.top-nav::-webkit-scrollbar-thumb {
    background: #1f2833;
}

.nav-btn {
    background-color: #1a1a1a;
    border: 1px solid #333;
    padding: 8px 12px;
    border-radius: 6px;
    color: #888;
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5px;
    min-width: 65px;
    font-size: 11px;
}

.nav-btn img {
    width: 20px;
    height: 20px;
}

.nav-btn.active {
    background-color: #00ffcc;
    color: #000;
    border-color: #00ffcc;
}

.nav-btn.active img {
    filter: brightness(0);
}

/* Search Box */
.search-container {
    margin-bottom: 20px;
}

#playerSearch {
    width: 100%;
    background-color: #111;
    border: 1px solid #222;
    padding: 10px;
    border-radius: 4px;
    color: #fff;
    font-size: 14px;
}

#playerSearch:focus {
    outline: 1px solid #00ffcc;
}

/* Rankings Section */
h2 {
    font-size: 18px;
    margin-bottom: 15px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.rankings-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 13px;
}

.rankings-table th {
    text-align: left;
    color: #666;
    font-weight: 500;
    padding: 10px 5px;
    border-bottom: 2px solid #1a1a1a;
}

.rankings-table td {
    padding: 12px 5px;
    border-bottom: 1px solid #121212;
    vertical-align: middle;
}

/* Row Special Highlights (Optional for Top 3) */
.player-row:nth-child(1) { background: linear-gradient(90deg, rgba(255,170,0,0.05), transparent); }
.player-row:nth-child(2) { background: linear-gradient(90deg, rgba(255,50,50,0.03), transparent); }

/* Player Name & Head Styling */
.player-link {
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
}

.player-head {
    width: 24px;
    height: 24px;
    border-radius: 4px;
    image-rendering: pixelated;
}

.player-name {
    font-weight: 600;
}

/* Name Colors matching image */
.p-gold { color: #3498db; } /* Custom Link Color */
.p-red { color: #e74c3c; }
.p-orange { color: #e67e22; }
.p-teal { color: #1abc9c; }

/* Modes Sub-Icons styling */
.modes-cell {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
}

.mode-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 2px;
}

.mode-item img {
    width: 16px;
    height: 16px;
    opacity: 0.8;
}

.mode-item span {
    font-size: 9px;
    color: #777;
}
// Search Feature Logic
document.getElementById('playerSearch').addEventListener('input', function() {
    let filter = this.value.toLowerCase();
    let rows = document.querySelectorAll('#rankingsBody .player-row');

    rows.forEach(row => {
        let playerName = row.querySelector('.player-name').textContent.toLowerCase();
        if (playerName.includes(filter)) {
            row.style.display = ""; // Show row
        } else {
            row.style.display = "none"; // Hide row
        }
    });
});
