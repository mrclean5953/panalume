<script>
  // Lightweight SVG line/area chart. series: [{ points: [[t, v]], color, curve? }]
  // curve: 'smooth' | 'straight' | 'step' (each series can differ; default from `smooth`).
  let { series = [], hours = 24, fill = true, smooth = true, showAxis = false, strokeWidth = 2.5, min: fixedMin, max: fixedMax, mirror = false } = $props();
  let w = $state(300), h = $state(100);
  const uid = Math.random().toString(36).slice(2, 8);
  const end = $derived(series.length >= 0 ? Date.now() : 0);
  const start = $derived(end - hours * 3600e3);
  const range = $derived.by(() => {
    let lo = Infinity, hi = -Infinity;
    for (const s of series) for (const [, v] of s.points) { if (v < lo) lo = v; if (v > hi) hi = v; }
    if (fixedMin !== undefined && fixedMin !== '') lo = Number(fixedMin);
    if (fixedMax !== undefined && fixedMax !== '') hi = Number(fixedMax);
    if (!isFinite(lo)) return [0, 1];
    if (lo === hi) { lo -= 1; hi += 1; }
    const pad = (hi - lo) * 0.08;
    return [lo - pad, hi + pad];
  });
  const X = (t) => ((t - start) / (end - start)) * w;
  const Y = (v) => h - ((v - range[0]) / (range[1] - range[0])) * h;
  // Mirror mode: a bi-directional centreline waveform. Series 0 reads upward (RX),
  // series 1 reads downward (TX), both on one shared 0..peak scale.
  const mmax = $derived.by(() => {
    let m = 0;
    for (const s of series) for (const [, v] of s.points) if (v > m) m = v;
    if (fixedMax !== undefined && fixedMax !== '') m = Number(fixedMax);
    if (!(m > 0)) m = 1;
    return m * 1.08;
  });
  // Log1p on the shared scale so ordinary traffic stays visible while big spikes still headroom to the edge.
  const YM = (v, i) => h / 2 + (i % 2 === 0 ? -1 : 1) * (Math.log1p(Math.max(0, v)) / Math.log1p(mmax)) * (h / 2);
  const fmtAxis = (v) => v.toFixed(v < 10 ? 1 : 0);

  function path(points, curve, yfn = Y) {
    // Step-hold then (optionally) smooth; downsample to ~1 point per 2px.
    const pts = [];
    let lastX = -Infinity;
    for (const [t, v] of points) {
      if (t < start) { pts[0] = [0, yfn(v)]; continue; }
      const x = X(t);
      // Points under 2px after the last one kept replace it; only a kept point moves lastX
      // (else a sensor that updates often collapses into a single point: a flat line).
      if (x - lastX < 2 && pts.length) pts[pts.length - 1] = [x, yfn(v)];
      else { pts.push([x, yfn(v)]); lastX = x; }
    }
    if (pts.length === 1) pts.push([w, pts[0][1]]);
    if (!pts.length) return '';
    let d = `M${pts[0][0].toFixed(1)},${pts[0][1].toFixed(1)}`;
    for (let i = 1; i < pts.length; i++) {
      const [x, y] = pts[i];
      const [px, py] = pts[i - 1];
      if (curve === 'step') d += `L${x.toFixed(1)},${py.toFixed(1)}L${x.toFixed(1)},${y.toFixed(1)}`;
      else if (curve === 'smooth') {
        const cx = (px + x) / 2;
        d += `C${cx.toFixed(1)},${py.toFixed(1)} ${cx.toFixed(1)},${y.toFixed(1)} ${x.toFixed(1)},${y.toFixed(1)}`;
      } else d += `L${x.toFixed(1)},${y.toFixed(1)}`;
    }
    return d;
  }
</script>

<div class="chart" bind:clientWidth={w} bind:clientHeight={h}>
  <svg width={w} height={h} viewBox="0 0 {w} {h}" preserveAspectRatio="none">
    <defs>
      {#each series as s, i}
        <linearGradient id="g{uid}{i}" x1="0" x2="0" y1={mirror && i % 2 ? 1 : 0} y2={mirror && i % 2 ? 0 : 1}>
          <stop offset="0" style="stop-color:{s.color};stop-opacity:.35" />
          <stop offset="1" style="stop-color:{s.color};stop-opacity:0" />
        </linearGradient>
      {/each}
    </defs>
    {#if mirror}
      <line x1="0" x2={w} y1={h / 2} y2={h / 2} stroke="rgba(255,255,255,.12)" stroke-width="1" stroke-dasharray="3 4" />
    {/if}
    {#each series as s, i}
      {@const d = path(s.points, s.curve || (smooth ? 'smooth' : 'straight'), mirror ? (v) => YM(v, i) : Y)}
      {#if d}
        {#if fill}<path d={mirror ? `${d}L${w},${h / 2}L0,${h / 2}Z` : `${d}L${w},${h}L0,${h}Z`} fill="url(#g{uid}{i})" />{/if}
        <path {d} fill="none" style="stroke:{s.color}" stroke-width={strokeWidth} stroke-linejoin="round" stroke-linecap="round" vector-effect="non-scaling-stroke" />
      {/if}
    {/each}
    {#if mirror}
      <text x="2" y={h / 2 + 13} text-anchor="start">24h</text>
      <text x={w * 0.5} y={h / 2 + 13} text-anchor="middle">12h</text>
      <text x={w * 0.75} y={h / 2 + 13} text-anchor="middle">6h</text>
      <text x={w - 2} y={h / 2 + 13} text-anchor="end">Now</text>
    {/if}
  </svg>
  {#if showAxis}
    {#if mirror}
      <span class="ax top">{fmtAxis(mmax)}</span>
      <span class="ax bot">-{fmtAxis(mmax)}</span>
    {:else}
      <span class="ax top">{range[1].toFixed(range[1] - range[0] < 10 ? 1 : 0)}</span>
      <span class="ax bot">{range[0].toFixed(range[1] - range[0] < 10 ? 1 : 0)}</span>
    {/if}
  {/if}
</div>

<style>
  .chart { position: relative; width: 100%; height: 100%; min-height: 20px; }
  svg { position: absolute; inset: 0; overflow: visible; }
  .ax { position: absolute; right: 0; font-size: 10px; color: var(--muted); }
  .top { top: 0; } .bot { bottom: 0; }
  .chart text { font-size: 9.5px; fill: rgba(255,255,255,.6); font-weight: 600; letter-spacing: .04em; pointer-events: none; paint-order: stroke; stroke: rgba(4,9,16,.85); stroke-width: 3px; }
</style>
