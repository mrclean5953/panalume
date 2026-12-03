<script module>
  export const meta = {
    type: 'gauge', name: 'Gauge', icon: 'mdi:gauge', category: 'Info',
    size: { w: 200, h: 180 }, tap: 'more-info',
    defaults: { entity: '', min: 0, max: 100, trend_hours: 24 },
    fields: [
      { key: 'entity', label: 'Entity', type: 'entity' },
      { key: 'name', label: 'Name', type: 'text' },
      { key: 'value', label: 'Value (override/template)', type: 'text' },
      { key: 'unit', label: 'Unit', type: 'text' },
      { key: 'min', label: 'Min', type: 'text' },
      { key: 'max', label: 'Max', type: 'text' },
      { key: 'green', label: 'Green from', type: 'text' },
      { key: 'yellow', label: 'Yellow from', type: 'text' },
      { key: 'red', label: 'Red from', type: 'text' },
      { key: 'bands', label: 'Colour bands (instead of green / yellow / red)', type: 'text', placeholder: '0 red, 20 orange, 40 green', hint: 'Each colour applies from its number up to the next one, so low can be red (fuel, battery) and a range can be green in the middle, e.g. 0 red, 75 yellow, 77 green, 81 yellow, 83 red. Colour names or #hex; template ok.' },
      { key: 'color', label: 'Colour (fixed/template)', type: 'color' },
      { key: 'band_min', label: 'Target band from', type: 'text', hint: 'A pale band on the ring showing the healthy range, e.g. 40. Leave both band fields empty for none.' },
      { key: 'band_max', label: 'Target band to', type: 'text' },
      { key: 'trend', label: 'Show the last-24h trend', type: 'bool' },
      { key: 'trend_hours', label: 'Trend hours', type: 'text' },
    ],
  };
</script>

<script>
  import { t, ent } from '../lib/tpl.js';
  import { name, formatNumber } from '../lib/entity.js';
  import { useHistory } from '../lib/history.svelte.js';
  import { STATUS, countUp } from '../lib/design.svelte.js';

  let { props } = $props();
  const e = $derived(ent(props.entity));
  const v = $derived(Number(props.value ? t(props.value) : e?.state));
  const min = $derived(Number(t(props.min)) || 0);
  const max = $derived(Number(t(props.max)) || 100);
  const span = $derived(max - min || 1);
  const frac = $derived(Number.isNaN(v) ? 0 : Math.min(1, Math.max(0, (v - min) / span)));
  const pct = (x) => Math.min(1, Math.max(0, (x - min) / span));

  const num = (k) => (props[k] === '' || props[k] == null ? null : Number(t(props[k])));
  // Colour-blind pass (item 25): good is BLUE. Green against red is the one pair
  // a deuteranope cannot separate, and a gauge is exactly where that matters.
  // Bands (0.42): "0 red, 20 orange, 40 green" — from each number upwards, lowest first.
  const SHADE = { red: '#ff6b6b', orange: '#ff9a3c', amber: '#ffc861', yellow: '#ffc861', green: '#5bd88f', blue: '#4fb4ff' };
  const bands = $derived(String(t(props.bands) ?? '').split(',').map((b) => b.trim().match(/^(-?\d+(?:[.,]\d+)?)\s+(.+)$/)).filter(Boolean)
    .map((m) => ({ from: Number(m[1].replace(',', '.')), color: SHADE[m[2].trim().toLowerCase()] || m[2].trim() })).sort((a, b) => a.from - b.from));
  const color = $derived.by(() => {
    if (props.color) return t(props.color);
    if (bands.length) return Number.isNaN(v) ? 'var(--accent)' : [...bands].reverse().find((b) => v >= b.from)?.color || bands[0].color;
    const r = num('red'), y = num('yellow');
    if (r != null && v >= r) return STATUS.bad;
    if (y != null && v >= y) return STATUS.warn;
    return STATUS.good;
  });
</script>

<div class="gauge" class:trend={!!trend}>
  <svg viewBox="0 0 100 74" class="dial">
    <!-- target band (item 28) -->
    {#if band}
      <path d={arc(band.from, band.to)} fill="none" stroke="rgba(255,255,255,.16)" stroke-width="11" stroke-linecap="butt" />
    {/if}
    <!-- tick marks -->
    {#each TICKS as k, i}
      <line x1={k.x1} y1={k.y1} x2={k.x2} y2={k.y2} stroke="rgba(255,255,255,{k.major ? .34 : .16})" stroke-width={k.major ? 1.4 : 1} stroke-linecap="round" />
    {/each}
    <!-- track + value (item 58: the sweep is a CSS dashoffset transition) -->
    <path d={arc(0, 1)} fill="none" stroke="rgba(255,255,255,.09)" stroke-width="7" stroke-linecap="round" />
    <path d={arc(0, 1)} fill="none" stroke-width="7" stroke-linecap="round" class="fill"
      style="stroke:{color};--p:{frac}" pathLength="100" stroke-dasharray="100" stroke-dashoffset={100 - frac * 100} />
  </svg>
  <div class="val num grad-num" style="--grad-a:#fff;--grad-b:{color}">{display}<small>{t(props.unit) || e?.attributes.unit_of_measurement || ''}</small></div>
  <div class="name">{t(props.name) || name(e)}</div>
  {#if trend}
    <svg viewBox="0 0 100 30" class="trendline" preserveAspectRatio="none" aria-hidden="true">
      <polyline points={trend.path} fill="none" stroke={color} stroke-width="1.6" stroke-linejoin="round" stroke-linecap="round" opacity=".75" />
    </svg>
  {/if}
  {#if !e && !props.value}<div class="empty microcaps">Pick a sensor</div>{/if}
</div>

<style>
  .gauge {
    position: relative; height: 100%; container-type: size;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
  }
  .dial { width: 100%; flex: 1 1 auto; min-height: 0; max-height: 82cqh; overflow: visible; }
  .fill { transition: stroke-dashoffset 600ms cubic-bezier(.2,.8,.25,1), stroke 300ms linear; }
  .val {
    position: absolute; left: 0; right: 0; top: 34%;
    display: flex; align-items: baseline; justify-content: center; gap: 2px;
    font-size: min(2.1em, 30cqh); font-weight: 700; letter-spacing: -.02em; line-height: 1;
    pointer-events: none;
  }
  .trend .val { top: 26%; font-size: min(1.9em, 26cqh); }
  small { font-size: .42em; font-weight: 600; opacity: .8; margin-left: 1px; -webkit-text-fill-color: currentColor; color: var(--muted); }
  .name { color: var(--muted); font-size: .86em; margin-top: 2px; text-align: center; max-width: 96%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .trend .name { margin-top: 0; }
  /* Item 27: the 24h shape under the dial. */
  .trendline { position: absolute; left: 8%; right: 8%; bottom: 4%; height: 22cqh; min-height: 18px; opacity: .9; }
  .trend .dial { max-height: 70cqh; }
  .empty { position: absolute; bottom: 6px; }
</style>
