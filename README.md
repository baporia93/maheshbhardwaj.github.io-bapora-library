<!DOCTYPE html>
<html>
<head>
    <title>Bapora Hub | Vault Edition</title>
    <style>
        :root { --bg-color: #ecf0f1; --container-bg: white; --text-color: #333; }
        .dark-theme { --bg-color: #1a1a1a; --container-bg: #2d2d2d; --text-color: #f1f1f1; }

        body { font-family: 'Segoe UI', sans-serif; background: var(--bg-color); color: var(--text-color); padding: 15px; }
        .container { max-width: 600px; margin: auto; background: var(--container-bg); padding: 20px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.2); }
        
        .section-box { background: rgba(0,0,0,0.05); padding: 15px; border-radius: 10px; margin-bottom: 20px; border-left: 5px solid #2980b9; }
        
        /* Lock Screen Styling */
        #lock-screen { text-align: center; padding: 20px; background: #f8d7da; border-radius: 10px; color: #721c24; margin-bottom: 20px; }
        .hidden { display: none !important; }
        
        .btn { padding: 12px; border: none; border-radius: 5px; cursor: pointer; color: white; font-weight: bold; width: 48%; }
        .btn-plus { background: #27ae60; }
        .btn-minus { background: #e74c3c; }
        .nav-btn { background: #34495e; color: white; border: none; padding: 8px; border-radius: 5px; cursor: pointer; float: right; }
        
        input { padding: 10px; border-radius: 5px; border: 1px solid #ccc; margin: 5px 0; }
    </style>
</head>
<body onload="loadAllData()">

<div class="container">
    <button class="nav-btn" onclick="toggleDarkMode()">🌙 Mode</button>
    <h2 style="margin-top:0;">Bapora Library Hub 🏛️</h2>

    <div class="section-box" style="border-left-color: #27ae60;">
        <h3 style="margin-top:0;">🪑 Seat Availability: <span id="occ">0</span>/60</h3>
        <div style="display:flex; justify-content: space-between;">
            <button class="btn btn-plus" onclick="changeSeats(1)">+ Entry</button>
            <button class="btn btn-minus" onclick="changeSeats(-1)">- Exit</button>
        </div>
    </div>

    <div id="lock-screen">
        <p>🔒 <b>Trading Vault Locked</b></p>
        <input type="password" id="pinInput" placeholder="Enter 4-Digit PIN" style="width: 150px; text-align: center;">
        <button onclick="unlockVault()" style="padding: 10px; background: #c0392b; color: white; border: none; border-radius: 5px;">Unlock</button>
    </div>

    <div id="trading-zone" class="section-box hidden">
        <div style="display: flex; justify-content: space-between;">
            <h3 style="color: #2980b9; margin: 0;">💹 Private Trade Log</h3>
            <button onclick="lockVault()" style="background:none; border:none; color:red; cursor:pointer;">[Lock]</button>
        </div>
        <p>Monthly Profit: <b>₹<span id="prof-val">0</span></b></p>
        <input type="number" id="tradeInput" placeholder="Add P&L" style="width: 50%;">
        <button onclick="addTrade()" style="padding: 10px; background: #2980b9; color: white; border: none; border-radius: 5px;">Add</button>
    </div>
    
    <p style="text-align:center; font-size:10px; color:gray;">Bapora Library Admin Dashboard</p>
</div>

<script>
    let occupied = 0;
    let profit = 0;
    const SECRET_PIN = "1234"; // 🟢 CHANGE YOUR PIN HERE

    function unlockVault() {
        let input = document.getElementById('pinInput').value;
        if(input === SECRET_PIN) {
            document.getElementById('trading-zone').classList.remove('hidden');
            document.getElementById('lock-screen').classList.add('hidden');
            document.getElementById('pinInput').value = "";
        } else {
            alert("Incorrect PIN! Access Denied.");
        }
    }

    function lockVault() {
        document.getElementById('trading-zone').classList.add('hidden');
        document.getElementById('lock-screen').classList.remove('hidden');
    }

    function loadAllData() {
        if(localStorage.getItem('b_seats')) occupied = parseInt(localStorage.getItem('b_seats'));
        if(localStorage.getItem('b_profit')) profit = parseFloat(localStorage.getItem('b_profit'));
        updateUI();
    }

    function changeSeats(v) {
        if(occupied + v >= 0 && occupied + v <= 60) {
            occupied += v;
            localStorage.setItem('b_seats', occupied);
            updateUI();
        }
    }

    function addTrade() {
        let val = document.getElementById('tradeInput').value;
        if(val) {
            profit += parseFloat(val);
            localStorage.setItem('b_profit', profit);
            document.getElementById('tradeInput').value = "";
            updateUI();
        }
    }

    function updateUI() {
        document.getElementById('occ').innerText = occupied;
        document.getElementById('prof-val').innerText = profit;
    }

    function toggleDarkMode() {
        document.body.classList.toggle("dark-theme");
    }
</script>

</body>
</html>
