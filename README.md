<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Thailand Schools Statistics — Infographic</title>

  <!-- Chart.js for charts -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
  <!-- html2canvas to export infographic as image -->
  <script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>

  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --muted:#9aa5b1;
      --accent1:#1fb6ff;
      --accent2:#7c3aed;
      --accent3:#ff7ab6;
      --glass: rgba(255,255,255,0.03);
      --radius:14px;
    }
    *{box-sizing:border-box;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial}
    body{
      margin:0;
      background: linear-gradient(180deg,#071226 0%, #081826 100%);
      color:#e6eef6;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      padding:28px;
    }

    .container{
      max-width:1100px;
      margin:0 auto;
    }

    header{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:16px;
      margin-bottom:20px;
    }
    header h1{
      margin:0;
      font-size:20px;
      letter-spacing:0.2px;
    }
    header p{margin:0;color:var(--muted);font-size:13px}

    .infographic{
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:var(--radius);
      padding:20px;
      box-shadow: 0 8px 30px rgba(2,6,23,0.6);
      display:grid;
      grid-template-columns: 360px 1fr;
      gap:18px;
    }

    /* left column: big summary */
    .summary{
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:12px;
      padding:18px;
      display:flex;
      flex-direction:column;
      gap:12px;
      min-height:380px;
    }

    .title{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:8px;
    }
    .title h2{margin:0;font-size:16px}
    .meta{color:var(--muted);font-size:13px}

    .big-number{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:8px;
    }
    .tot{
      font-size:44px;
      font-weight:700;
      color:#fff;
      letter-spacing:-1px;
    }
    .tot-small{color:var(--muted);font-size:13px}

    .stats-grid{
      display:grid;
      grid-template-columns:repeat(1,1fr);
      gap:10px;
      margin-top:4px;
    }

    .stat-card{
      background:var(--card);
      border-radius:10px;
      padding:10px;
      display:flex;
      align-items:center;
      gap:12px;
    }
    .stat-icon{
      width:44px;height:44px;border-radius:10px;
      display:grid;place-items:center;color:#fff;font-weight:700;
      flex-shrink:0;
    }
    .s-public{background:linear-gradient(135deg,var(--accent1),#2dd4bf)}
    .s-private{background:linear-gradient(135deg,var(--accent2),#4f46e5)}
    .s-intl{background:linear-gradient(135deg,var(--accent3),#ffb86b)}

    .stat-body{flex:1}
    .stat-title{font-size:13px;margin:0}
    .stat-value{font-size:18px;font-weight:700;margin:2px 0;color:#fff}

    /* right column: charts and controls */
    .right{
      display:flex;
      flex-direction:column;
      gap:12px;
    }

    .charts{
      background:var(--glass);
      border-radius:12px;
      padding:12px;
      display:grid;
      grid-template-columns:1fr 1fr;
      gap:12px;
      align-items:stretch;
    }

    .chart-card{
      background:transparent;
      border-radius:8px;
      padding:8px;
      display:flex;
      flex-direction:column;
      gap:8px;
      align-items:stretch;
    }
    .chart-card h3{margin:0;font-size:13px}
    canvas{max-height:260px !important}

    .controls{
      background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.00));
      border-radius:12px;padding:12px;display:flex;gap:12px;align-items:center;flex-wrap:wrap;
    }
    .input{
      background:rgba(255,255,255,0.02);padding:10px;border-radius:8px;min-width:160px;color:#fff;
      display:flex;flex-direction:column;gap:6px;font-size:13px;
    }
    .input label{color:var(--muted);font-size:12px}
    .input input{
      background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px;border-radius:8px;color:#fff;font-size:14px;
    }

    .actions{
      margin-left:auto;display:flex;gap:8px;align-items:center;
    }
    button{
      background:linear-gradient(90deg,#2563eb,#7c3aed);border:0;color:white;padding:10px 12px;border-radius:10px;cursor:pointer;font-weight:600;
    }
    .muted-btn{
      background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);padding:10px 12px;border-radius:10px;
    }

    footer{margin-top:12px;color:var(--muted);font-size:13px;text-align:center}

    /* responsive
