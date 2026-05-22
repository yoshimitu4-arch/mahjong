<!doctype html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>麻雀 ポイント計算</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #111827;
      --line: #374151;
      --text: #e5e7eb;
      --muted: #9ca3af;
      --accent: #22c55e;
      --danger: #ef4444;
      --info: #38bdf8;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: linear-gradient(180deg, #0f172a 0%, #111827 100%);
      color: var(--text);
    }
    .container {
      max-width: 980px;
      margin: 0 auto;
      padding: 24px 16px 48px;
    }
    h1 {
      margin: 0 0 8px;
      font-size: 28px;
    }
    .lead {
      margin: 0 0 20px;
      color: var(--muted);
      line-height: 1.7;
    }
    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin-bottom: 16px;
    }
    @media (max-width: 860px) {
      .grid { grid-template-columns: 1fr; }
    }
    .card {
      background: rgba(17, 24, 39, 0.96);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.25);
    }
    .card h2 {
      margin: 0 0 12px;
      font-size: 18px;
    }
    .row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 12px;
    }
    @media (max-width: 860px) {
      .row { grid-template-columns: 1fr; }
    }
    label {
      display: block;
      font-size: 13px;
      color: var(--muted);
      margin-bottom: 6px;
    }
    input, select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--line);
      background: #0b1220;
      color: var(--text);
      font-size: 14px;
    }
    .checkbox-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-top: 12px;
      margin-bottom: 8px;
    }
    .checkbox-wrap input {
      width: auto;
    }
    .actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 8px;
    }
    button {
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      font-size: 14px;
      cursor: pointer;
    }
    .primary {
      background: var(--accent);
      color: #052e16;
      font-weight: 700;
    }
    .secondary {
      background: #334155;
      color: var(--text);
    }
    .danger {
      background: var(--danger);
      color: white;
    }
    .note, .error, .success {
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 12px;
      font-size: 14px;
      line-height: 1.6;
    }
    .note {
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.35);
      color: #bae6fd;
    }
    .error {
      background: rgba(239, 68, 68, 0.12);
      border: 1px solid rgba(239, 68, 68, 0.35);
      color: #fecaca;
    }
    .success {
      background: rgba(34, 197, 94, 0.12);
      border: 1px solid rgba(34, 197, 94, 0.35);
      color: #bbf7d0;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
    }
    th, td {
      padding: 10px 8px;
      border-bottom: 1px solid var(--line);
      text-align: right;
      font-size: 14px;
    }
    th:first-child, td:first-child,
    th:nth-child(2), td:nth-child(2) {
      text-align: left;
    }
    .muted { color: var(--muted); }
    .small { font-size: 12px; }
    .rank-1 { color: #facc15; font-weight: 700; }
    .rank-4 { color: #f87171; }
    .footer {
      margin-top: 18px;
      color: var(--muted);
      font-size: 12px;
      line-height: 1.6;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>麻雀 ポイント計算</h1>
    <p class="lead">
      2〜4位の名前と点数を入力すると、五捨六入・30000点返し・順位点・飛び賞込みで結果を表示します。<br>
      1位はポイントのみ自動計算します。GitHub Pages にそのまま置ける HTML 単体版です。
    </p>

    <div class="grid">
      <section class="card">
        <h2>固定ルール</h2>
        <div class="muted" style="line-height: 1.8; font-size: 14px;">
          ・持ち点 25,000 点<br>
          ・30,000 点返し<br>
          ・五捨六入（例：37,500 → 37,000 / 37,600 → 38,000）<br>
          ・2位 +10 / 3位 -10 / 4位 -20<br>
          ・1位は最後に残りポイントで計算<br>
        </div>
        <div class="checkbox-wrap">
          <input id="tobiEnabled" type="checkbox" />
          <label for="tobiEnabled" style="margin:0;color:var(--text);">飛び賞を使う</label>
        </div>
        <div id="tobiFields" style="display:none;">
          <div class="row">
            <div>
              <label for="tobiWinner">飛ばした人</label>
              <select id="tobiWinner">
                <option value="">選択してください</option>
                <option value="1">1位</option>
                <option value="2">2位</option>
                <option value="3">3位</option>
              </select>
            </div>
            <div>
              <label for="tobiLoser">飛ばされた人</label>
              <select id="tobiLoser">
                <option value="">選択してください</option>
                <option value="2">2位</option>
                <option value="3">3位</option>
                <option value="4">4位</option>
              </select>
            </div>
          </div>
        </div>
        <div class="note">
          2〜4位を先に個別計算し、1位は <strong>4人合計が 0 になる残り</strong> で自動確定します。
        </div>
      </section>

      <section class="card">
        <h2>使い方</h2>
        <div class="muted" style="line-height: 1.8; font-size: 14px;">
          ・1位は名前だけ入力します。<br>
          ・2位〜4位は名前と最終点数を入力します。<br>
          ・「計算する」でポイントを表示します。<br>
          ・飛び賞を使う場合だけ対象者を選びます。<br>
        </div>
      </section>
    </div>

    <section class="card">
      <h2>入力</h2>
      <div class="row">
        <div>
          <label for="name1">1位の名前</label>
          <input id="name1" type="text" placeholder="1位の名前" />
        </div>
        <div>
          <label>1位の点数</label>
          <input type="text" value="自動計算しません" disabled />
        </div>
      </div>
      <div class="row">
        <div>
          <label for="name2">2位の名前</label>
          <input id="name2" type="text" placeholder="2位の名前" />
        </div>
        <div>
          <label for="score2">2位の点数</label>
          <input id="score2" type="number" placeholder="30000" />
        </div>
      </div>
      <div class="row">
        <div>
          <label for="name3">3位の名前</label>
          <input id="name3" type="text" placeholder="3位の名前" />
        </div>
        <div>
          <label for="score3">3位の点数</label>
          <input id="score3" type="number" placeholder="20000" />
        </div>
      </div>
      <div class="row">
        <div>
          <label for="name4">4位の名前</label>
          <input id="name4" type="text" placeholder="4位の名前" />
        </div>
        <div>
          <label for="score4">4位の点数</label>
          <input id="score4" type="number" placeholder="13000" />
        </div>
      </div>

      <div class="actions">
        <button class="primary" id="calcBtn">計算する</button>
        <button class="secondary" id="sampleBtn">サンプル</button>
        <button class="danger" id="resetBtn">リセット</button>
      </div>

      <div id="message"></div>
      <div id="result"></div>
    </section>

    <div class="footer">
      GitHub Pages では、このファイル名を <strong>index.html</strong> にしてください。
    </div>
  </div>

  <script>
    const el = (id) => document.getElementById(id);

    function roundMahjong(score) {
      const base = Math.floor(score / 1000) * 1000;
      const hundreds = score % 1000;
      return hundreds <= 500 ? base : base + 1000;
    }

    function formatSigned(num) {
      return num > 0 ? `+${num}` : `${num}`;
    }

    function getTobiAdjust(rank) {
      const enabled = el('tobiEnabled').checked;
      if (!enabled) return 0;
      const winner = Number(el('tobiWinner').value || 0);
      const loser = Number(el('tobiLoser').value || 0);
      let value = 0;
      if (rank === winner) value += 10;
      if (rank === loser) value -= 10;
      return value;
    }

    function validateTobi() {
      if (!el('tobiEnabled').checked) return '';
      const winner = Number(el('tobiWinner').value || 0);
      const loser = Number(el('tobiLoser').value || 0);
      if (!winner || !loser) return '飛び賞を使う場合は、飛ばした人と飛ばされた人を選択してください。';
      if (winner === loser) return '飛ばした人と飛ばされた人に同じ順位は選べません。';
      return '';
    }

    function calculate() {
      const name1 = el('name1').value.trim() || '1位';
      const name2 = el('name2').value.trim() || '2位';
      const name3 = el('name3').value.trim() || '3位';
      const name4 = el('name4').value.trim() || '4位';
      const score2 = Number(el('score2').value);
      const score3 = Number(el('score3').value);
      const score4 = Number(el('score4').value);
      const message = el('message');
      const result = el('result');
      message.innerHTML = '';
      result.innerHTML = '';

      if ([score2, score3, score4].some((v) => Number.isNaN(v))) {
        message.innerHTML = '<div class="error">2位〜4位の点数をすべて入力してください。</div>';
        return;
      }

      const tobiError = validateTobi();
      if (tobiError) {
        message.innerHTML = `<div class="error">${tobiError}</div>`;
        return;
      }

      const p2Rounded = roundMahjong(score2);
      const p3Rounded = roundMahjong(score3);
      const p4Rounded = roundMahjong(score4);

      const p2Base = (p2Rounded - 30000) / 1000;
      const p3Base = (p3Rounded - 30000) / 1000;
      const p4Base = (p4Rounded - 30000) / 1000;

      const p2 = p2Base + 10 + getTobiAdjust(2);
      const p3 = p3Base - 10 + getTobiAdjust(3);
      const p4 = p4Base - 20 + getTobiAdjust(4);
      const p1 = -(p2 + p3 + p4);

      const total = p1 + p2 + p3 + p4;
      const rows = [
        { rank: 1, name: name1, score: '—', rounded: '—', base: '—', bonus: '+20ではなく残り', tobi: formatSigned(getTobiAdjust(1)), point: p1 },
        { rank: 2, name: name2, score: score2.toLocaleString(), rounded: p2Rounded.toLocaleString(), base: formatSigned(p2Base), bonus: '+10', tobi: formatSigned(getTobiAdjust(2)), point: p2 },
        { rank: 3, name: name3, score: score3.toLocaleString(), rounded: p3Rounded.toLocaleString(), base: formatSigned(p3Base), bonus: '-10', tobi: formatSigned(getTobiAdjust(3)), point: p3 },
        { rank: 4, name: name4, score: score4.toLocaleString(), rounded: p4Rounded.toLocaleString(), base: formatSigned(p4Base), bonus: '-20', tobi: formatSigned(getTobiAdjust(4)), point: p4 },
      ];

      message.innerHTML = '<div class="success">計算しました。</div>';
      result.innerHTML = `
        <table>
          <thead>
            <tr>
              <th>順位</th>
              <th>名前</th>
              <th>入力点数</th>
              <th>丸め後</th>
              <th>返し差</th>
              <th>順位補正</th>
              <th>飛び賞</th>
              <th>ポイント</th>
            </tr>
          </thead>
          <tbody>
            ${rows.map((row) => `
              <tr>
                <td class="${row.rank === 1 ? 'rank-1' : row.rank === 4 ? 'rank-4' : ''}">${row.rank}位</td>
                <td>${row.name}</td>
                <td>${row.score}</td>
                <td>${row.rounded}</td>
                <td>${row.base}</td>
                <td>${row.bonus}</td>
                <td>${row.tobi}</td>
                <td><strong>${formatSigned(row.point)}</strong></td>
              </tr>
            `).join('')}
          </tbody>
        </table>
        <div class="note small">
          2〜4位を先に計算し、1位は残りポイントで確定しています。<br>
          合計確認: ${formatSigned(total)}
        </div>
      `;
    }

    function setSample() {
      el('name1').value = '佐藤';
      el('name2').value = '鈴木';
      el('name3').value = '高橋';
      el('name4').value = '田中';
      el('score2').value = 30000;
      el('score3').value = 20000;
      el('score4').value = 13000;
      el('tobiEnabled').checked = false;
      el('tobiWinner').value = '';
      el('tobiLoser').value = '';
      toggleTobi();
      calculate();
    }

    function resetAll() {
      el('name1').value = '';
      el('name2').value = '';
      el('name3').value = '';
      el('name4').value = '';
      el('score2').value = '';
      el('score3').value = '';
      el('score4').value = '';
      el('tobiEnabled').checked = false;
      el('tobiWinner').value = '';
      el('tobiLoser').value = '';
      toggleTobi();
      el('message').innerHTML = '';
      el('result').innerHTML = '';
    }

    function toggleTobi() {
      el('tobiFields').style.display = el('tobiEnabled').checked ? 'block' : 'none';
    }

    el('calcBtn').addEventListener('click', calculate);
    el('sampleBtn').addEventListener('click', setSample);
    el('resetBtn').addEventListener('click', resetAll);
    el('tobiEnabled').addEventListener('change', toggleTobi);
  </script>
</body>
</html>
