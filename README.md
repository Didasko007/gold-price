<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<title>Gold Price</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/tabler-icons.min.css">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif;
    background: #f2f2f7;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
  }
  .container { width: 100%; max-width: 380px; }
  .header {
    text-align: center;
    margin-bottom: 1.5rem;
  }
  .header h1 {
    font-size: 18px;
    font-weight: 600;
    color: #1c1c1e;
    letter-spacing: -0.3px;
  }
  .header p {
    font-size: 13px;
    color: #8e8e93;
    margin-top: 2px;
  }
  .card {
    background: #fff;
    border-radius: 16px;
    padding: 1.25rem;
    margin-bottom: 12px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  }
  .main-label {
    font-size: 13px;
    color: #8e8e93;
    margin-bottom: 6px;
  }
  .main-price {
    font-size: 38px;
    font-weight: 600;
    color: #1c1c1e;
    letter-spacing: -1px;
    line-height: 1;
  }
  .change {
    font-size: 15px;
    font-weight: 500;
    margin-top: 8px;
  }
  .up   { color: #34c759; }
  .down { color: #ff3b30; }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 12px;
  }
  .metric {
    background: #fff;
    border-radius: 16px;
    padding: 1rem;
    box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  }
  .metric-label {
    font-size: 12px;
    color: #8e8e93;
    margin-bottom: 4px;
  }
  .metric-value {
    font-size: 22px;
    font-weight: 600;
    color: #1c1c1e;
    letter-spacing: -0.5px;
  }
  .updated {
    text-align: center;
    font-size: 12px;
    color: #8e8e93;
    margin-bottom: 12px;
    min-height: 16px;
  }
  .btn {
    width: 100%;
    padding: 14px;
    font-size: 16px;
    font-weight: 600;
    background: #B8860B;
    color: #fff;
    border: none;
    border-radius: 14px;
    cursor: pointer;
    letter-spacing: -0.2px;
  }
  .btn:active { opacity: 0.85; transform: scale(0.99); }
  .btn:disabled { opacity: 0.5; }
  .status {
    text-align: center;
    font-size: 13px;
    margin-top: 10px;
    min-height: 18px;
    color: #8e8e93;
  }
  .status.error { color: #ff3b30; }
</style>
</head>
<body>
<div class="container">

  <div class="header">
    <h1>Spot Gold</h1>
    <p>XAU/USD · Live price</p>
  </div>

  <div class="card">
    <p class="main-label">USD per troy oz</p>
    <p class="main-price" id="usd-price">—</p>
    <p class="change" id="usd-change"></p>
  </div>

  <div class="grid">
    <div class="metric">
      <p class="metric-label">GBP per oz</p>
      <p class="metric-value" id="gbp-price">—</p>
    </div>
    <div class="metric">
      <p class="metric-label">24hr change</p>
      <p class="metric-value" id="pct-change">—</p>
    </div>
  </div>

  <p class="updated" id="updated-time"></p>

  <button class="btn" id="fetch-btn" onclick="fetchGold()">
    Get live price
  </button>

  <p class="status" id="status"></p>

</div>

<script>
const GOLD_API_KEY = "goldapi-cf171b61013e8347f099b8ab664c3804-io";

async function fetchGold() {
  const btn    = document.getElementById('fetch-btn');
  const status = document.getElementById('status');
  btn.disabled = true;
  status.className = 'status';
  status.textContent = 'Fetching live price…';

  try {
    const [goldRes, fxRes] = await Promise.all([
      fetch('https://www.goldapi.io/api/XAU/USD', {
        headers: {
          'x-access-token': GOLD_API_KEY,
          'Content-Type': 'application/json'
        }
      }),
      fetch('https://api.frankfurter.app/latest?from=USD&to=GBP')
    ]);

    const gold = await goldRes.json();
    const fx   = await fxRes.json();

    if (!gold.price) throw new Error(gold.message || 'API error');

    const usd     = gold.price;
    const gbpRate = fx.rates.GBP;
    const gbp     = usd * gbpRate;
    const chg     = gold.ch  || 0;
    const chgPct  = gold.chp || 0;
    const isUp    = chg >= 0;

    document.getElementById('usd-price').textContent =
      '$' + usd.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });

    document.getElementById('gbp-price').textContent =
      '£' + gbp.toLocaleString('en-GB', { minimumFractionDigits: 2, maximumFractionDigits: 2 });

    const pctEl = document.getElementById('pct-change');
    pctEl.textContent = (isUp ? '+' : '') + chgPct.toFixed(2) + '%';
    pctEl.className   = 'metric-value ' + (isUp ? 'up' : 'down');

    const chgEl = document.getElementById('usd-change');
    chgEl.textContent = (isUp ? '▲' : '▼') + ' $' + Math.abs(chg).toFixed(2) + ' vs prior close';
    chgEl.className   = 'change ' + (isUp ? 'up' : 'down');

    const now = new Date();
    document.getElementById('updated-time').textContent =
      'Updated ' + now.toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' });

    status.textContent = '';

  } catch(e) {
    status.className = 'status error';
    status.textContent = 'Could not fetch price. Check connection.';
    console.error(e);
  }

  btn.disabled = false;
}
</script>
</body>
</html>
