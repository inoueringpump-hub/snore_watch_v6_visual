let zoom = 1;
let offset = 0;
let lastTouchDistance = 0;

function fmtTime(d) {
  return d ? d.toLocaleTimeString('ja-JP', { hour: '2-digit', minute: '2-digit', second: '2-digit' }) : '--';
}
function clockAt(sec) {
  if (!rec.startTime) return '--';
  return fmtTime(new Date(rec.startTime.getTime() + sec * 1000));
}
function colorForDb(db) {
  if (db >= 90) return '#ff284e';   // red
  if (db >= 78) return '#ff9f1c';   // orange
  if (db >= 62) return '#ffd23f';   // yellow
  return '#48e58b';                 // green
}
function bandForDb(db) {
  if (db >= 90) return '重要';
  if (db >= 78) return '大きい';
  if (db >= 62) return 'やや大きい';
  return '通常';
}

function drawTimeline() {
  const c = timeline;
  const ctx = c.getContext('2d');
  const W = c.width;
  const H = c.height;
  const padTop = 34;
  const padBottom = 78;
  const graphBottom = H - padBottom;
  const graphHeight = graphBottom - padTop;
  const heatTop = H - 52;
  const heatHeight = 24;

  ctx.clearRect(0, 0, W, H);
  ctx.fillStyle = '#060914';
  ctx.fillRect(0, 0, W, H);

  // Background panels
  ctx.fillStyle = '#070d1d';
  roundRect(ctx, 0, padTop - 18, W, graphHeight + 28, 16, true, false);
  ctx.fillStyle = '#07101d';
  roundRect(ctx, 0, heatTop - 6, W, heatHeight + 12, 12, true, false);

  // dB guide lines
  ctx.font = '20px system-ui, sans-serif';
  ctx.lineWidth = 1;
  [30, 60, 75, 90].forEach(db => {
    const y = graphBottom - (db / 110) * graphHeight;
    ctx.strokeStyle = db >= 90 ? 'rgba(255,40,78,.55)' : db >= 75 ? 'rgba(255,159,28,.38)' : 'rgba(130,165,230,.25)';
    ctx.setLineDash(db >= 90 ? [8, 5] : [4, 6]);
    ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke();
    ctx.setLineDash([]);
    ctx.fillStyle = db >= 90 ? '#ff7a92' : '#8da7df';
    ctx.fillText(db + 'dB', 8, y - 5);
  });

  if (!rec.samples.length) {
    ctx.fillStyle = '#91a9dd';
    ctx.font = '22px system-ui, sans-serif';
    ctx.fillText('録音すると色付き波形とヒートマップが出ます', 30, H / 2);
    ctx.fillStyle = '#496182';
    ctx.fillText('緑=通常 / 黄=やや大きい / 橙=大きい / 赤=重要', 30, H / 2 + 34);
    zoomLabel.textContent = '全体';
    return;
  }

  const total = Math.max(60, rec.samples[rec.samples.length - 1].t);
  const span = total / zoom;
  offset = Math.max(0, Math.min(offset, Math.max(0, total - span)));
  const start = offset, end = offset + span;
  zoomLabel.textContent = `${clockAt(start)}〜${clockAt(end)}`;

  // Time grid
  ctx.font = '18px system-ui, sans-serif';
  for (let i = 0; i <= 4; i++) {
    const x = W * i / 4;
    ctx.strokeStyle = 'rgba(150,185,255,.20)';
    ctx.beginPath(); ctx.moveTo(x, padTop - 12); ctx.lineTo(x, graphBottom + 6); ctx.stroke();
    ctx.fillStyle = '#b8c9f4';
    ctx.fillText(clockAt(start + span * i / 4), Math.min(W - 105, x + 5), 22);
  }

  // Colored waveform: segment color follows dB
  const scale = +waveScale.value;
  let prev = null;
  ctx.lineWidth = 3;
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';
  for (const p of rec.samples) {
    if (p.t < start || p.t > end) continue;
    const x = (p.t - start) / span * W;
    const normalized = Math.min(1, (p.db / 110) * scale / 2.1);
    const y = graphBottom - normalized * graphHeight;
    if (prev) {
      ctx.strokeStyle = colorForDb(Math.max(prev.db, p.db));
      ctx.beginPath(); ctx.moveTo(prev.x, prev.y); ctx.lineTo(x, y); ctx.stroke();
    }
    prev = { x, y, db: p.db };
  }

  // Peak glow bars for high volume moments
  for (const p of rec.samples) {
    if (p.t < start || p.t > end || p.db < 62) continue;
    const x = (p.t - start) / span * W;
    const alpha = Math.min(.32, (p.db - 55) / 160);
    ctx.fillStyle = colorForDb(p.db).replace(')', `,${alpha})`).replace('#ff284e', `rgba(255,40,78,${alpha})`).replace('#ff9f1c', `rgba(255,159,28,${alpha})`).replace('#ffd23f', `rgba(255,210,63,${alpha})`).replace('#48e58b', `rgba(72,229,139,${alpha})`);
    ctx.fillRect(x - 1, padTop - 12, 2, graphHeight + 24);
  }

  // Heatmap strip at the bottom
  const buckets = Math.min(W, 220);
  const bucketSpan = span / buckets;
  for (let i = 0; i < buckets; i++) {
    const bs = start + i * bucketSpan;
    const be = bs + bucketSpan;
    let maxDb = 0;
    for (const p of rec.samples) if (p.t >= bs && p.t < be) maxDb = Math.max(maxDb, p.db);
    ctx.fillStyle = maxDb ? colorForDb(maxDb) : '#172036';
    const x = i / buckets * W;
    ctx.globalAlpha = maxDb ? Math.min(1, .35 + maxDb / 130) : .55;
    ctx.fillRect(x, heatTop, Math.ceil(W / buckets) + 1, heatHeight);
  }
  ctx.globalAlpha = 1;
  ctx.strokeStyle = 'rgba(255,255,255,.18)';
  ctx.strokeRect(0, heatTop, W, heatHeight);
  ctx.fillStyle = '#aebfec';
  ctx.font = '16px system-ui, sans-serif';
  ctx.fillText('音量ヒートマップ', 8, heatTop - 10);

  // Important event markers
  for (const e of rec.events) {
    if (e.t < start || e.t > end) continue;
    const x = (e.t - start) / span * W;
    const col = e.rank === 'red' ? '#ff284e' : e.rank === 'orange' ? '#ff9f1c' : e.rank === 'blue' ? '#52a8ff' : '#ffd23f';
    ctx.strokeStyle = col;
    ctx.lineWidth = e.rank === 'red' ? 5 : 3;
    ctx.beginPath(); ctx.moveTo(x, padTop - 16); ctx.lineTo(x, graphBottom + 10); ctx.stroke();
    ctx.fillStyle = col;
    ctx.beginPath(); ctx.arc(x, padTop - 10, 7, 0, Math.PI * 2); ctx.fill();
  }

  // Current view label
  ctx.fillStyle = '#dce7ff';
  ctx.font = '18px system-ui, sans-serif';
  ctx.fillText(`表示: ${clockAt(start)} 〜 ${clockAt(end)}`, 8, H - 8);
}

function roundRect(ctx, x, y, w, h, r, fill, stroke) {
  if (w < 2 * r) r = w / 2;
  if (h < 2 * r) r = h / 2;
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.arcTo(x + w, y, x + w, y + h, r);
  ctx.arcTo(x + w, y + h, x, y + h, r);
  ctx.arcTo(x, y + h, x, y, r);
  ctx.arcTo(x, y, x + w, y, r);
  ctx.closePath();
  if (fill) ctx.fill();
  if (stroke) ctx.stroke();
}

timeline.addEventListener('click', e => {
  if (!rec.blob || !rec.samples.length) return;
  const r = timeline.getBoundingClientRect();
  const total = rec.samples[rec.samples.length - 1].t;
  const span = total / zoom;
  const start = offset;
  const sec = start + ((e.clientX - r.left) / r.width) * span;
  player.currentTime = Math.max(0, sec - 5);
  player.play();
});

timeline.addEventListener('touchstart', e => {
  if (e.touches.length === 2) {
    lastTouchDistance = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
  }
}, { passive: true });

timeline.addEventListener('touchmove', e => {
  if (e.touches.length === 2 && lastTouchDistance) {
    const d = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
    if (Math.abs(d - lastTouchDistance) > 16) {
      zoom = d > lastTouchDistance ? Math.min(64, zoom * 1.12) : Math.max(1, zoom / 1.12);
      lastTouchDistance = d;
      drawTimeline();
    }
  }
}, { passive: true });
