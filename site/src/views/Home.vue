<template>
  <div class="scene">
    <div class="poster-wall">
      <div class="poster logo-poster"><img src="/logo.svg" alt="Unlimit Music" /></div>
      <a href="/chords/" target="_blank" rel="noopener" class="poster songwriting">Songwriting Tool</a>
      <div class="poster">Indie Rock Trip Hop</div>
      <div class="poster">info@unlimitmusic.com</div>
      <div class="poster">demos@unlimitmusic.com</div>
    </div>

    <a href="/simplisticscientists/" target="_blank" rel="noopener" class="door-link">
      <div class="doorway">
        <div class="doorway-backdrop"></div>
        <div class="doorframe">
          <div class="doorframe-jamb doorframe-jamb--left"></div>
          <div class="doorframe-jamb doorframe-jamb--right"></div>
          <div class="doorframe-head"></div>
          <div class="door">
            <div class="door-slabs">
              <div class="door-plaque">
                <span class="door-plaque-text">Studio</span>
              </div>
              <div class="door-handle"></div>
              <div class="door-chips"></div>
            </div>
            <div class="doorstep">
              <div class="lamp"></div>
            </div>
          </div>
        </div>
        <div class="doorway-vignette"></div>
      </div>
    </a>
  </div>
</template>

<script setup>
const _v = 'v8'
</script>

<style scoped>
:root {
  --wall: #ece4c9;
  --wall-edge: #d8ceb4;
  --ink: #1c1a15;
  --ink-2: #2a241c;
  --walnut: #4a3528;
  --walnut-deep: #2e2115;
  --walnut-light: #5c4733;
  --brass: #c8972f;
  --brass-dim: #9c842a;
  --brass-screw: #4a3a1c;
}

.scene {
  height: 100vh;
  width: 100%;
  display: grid;
  grid-template-columns: 2fr 1fr;
  align-items: center;
  justify-content: center;
  gap: 4rem;
  padding: 2rem;
  box-sizing: border-box;
  margin: 0;
  background:
    radial-gradient(120% 76% at 50% 112%, #28231b 0%, #1d1a15 52%, #0f0d09 100%);
  color: #1b1a15;
}

/* ---------- poster wall ---------- */
.poster-wall {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  padding: 22px;
  background:
    radial-gradient(120% 90% at 85% 100%, #f4eee1 0%, var(--wall) 45%, var(--wall-edge) 100%);
  border: 1px solid var(--wall-edge);
  border-radius: 6px;
  box-shadow: 0 12px 34px rgba(40, 30, 12, 0.35);
}
.poster { background: #fdfbf4; padding: 9px; border: 1px solid #d8c9a3; border-radius: 4px; box-shadow: 0 3px 8px rgba(40, 30, 12, 0.4); text-align: center; font-family: Georgia, "Times New Roman", serif; font-size: 11px; min-height: 84px; display: flex; align-items: center; justify-content: center; color: #3a3326; text-transform: uppercase; letter-spacing: .06em; text-decoration: none; }
.poster.logo-poster { grid-column: 1 / -1; }
.poster.logo-poster img { height: 34px; }
.poster.songwriting { background: linear-gradient(180deg, #ffe4b0, #ffd1a8); border-color: #e09a2b; color: #8a5a00; font-weight: 600; box-shadow: 0 3px 8px rgba(40, 30, 12, 0.4), inset 0 1px 0 rgba(255, 255, 255, 0.5); }
.poster.songwriting:hover { background: linear-gradient(180deg, #ffd6b8, #ffcb9c); }

/* ---------- doorway ---------- */
.door-link { display: block; width: 100%; height: 100%; }
.doorway {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100%;
  width: 100%;
}
.doorway-backdrop {
  position: absolute;
  inset: 0;
  z-index: 0;
  background:
    radial-gradient(130% 70% at 50% 118%, #2d2114 0%, #1a1209 55%, #090704 100%);
}
.doorway-vignette {
  position: absolute;
  inset: 0;
  z-index: 1;
  background: radial-gradient(60% 50% at 50% 105%, rgba(0, 0, 0, 0.35) 0%, rgba(0, 0, 0, 0.7) 100%);
}

.doorframe {
  position: relative;
  width: 100%;
  height: 100%;
  z-index: 1;
}
.doorframe-jamb--left,
.doorframe-jamb--right {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 27%;
  background: linear-gradient(180deg, #3c2b1a, #261b0f);
  box-shadow: inset 1px 0 4px rgba(0, 0, 0, 0.75);
}
.doorframe-jamb--left { left: 0; }
.doorframe-jamb--right { right: 0; left: auto; }
.doorframe-head {
  position: absolute;
  top: 0;
  left: 27%;
  right: 27%;
  height: 30%;
  background: linear-gradient(180deg, #473420, #2a1f12);
  box-shadow: inset 0 -1px 4px rgba(0, 0, 0, 0.75);
}

.door {
  position: absolute;
  left: 28.5%;
  top: 38%;
  width: 40%;
  height: 50%;
  transform: rotate(-11deg);
  transform-origin: left center;
  z-index: 2;
  background:
    linear-gradient(180deg, #f2e8d4 0%, #e9dca0 30%, #e0cda4 62%, #cbb292 100%);
  box-shadow:
    inset 0 0 0 2px rgba(255, 255, 255, 0.55),
    inset 0 0 0 3px rgba(180, 160, 110, 0.35),
    inset 0 2px 6px rgba(0, 0, 0, 0.28),
    inset 0 -2px 6px rgba(0, 0, 0, 0.22),
    0 6px 16px rgba(0, 0, 0, 0.4);
  border-radius: 3px;
}
.door::before {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  top: -6%;
  height: 7%;
  background: linear-gradient(90deg, #b89b3c33, #9c842a55, #b89b3c33);
  border-radius: 1px;
  pointer-events: none;
}
.door::after {
  content: "";
  position: absolute;
  left: 6%;
  right: 6%;
  top: 6%;
  height: 12%;
  background: linear-gradient(100deg, rgba(0, 0, 0, 0.04) 48%, rgba(180, 160, 110, 0.2) 50%, rgba(0, 0, 0, 0.04) 52%);
  border-radius: 1px;
  pointer-events: none;
}
.door-plaque {
  position: absolute;
  top: 14%;
  left: 6%;
  right: 6%;
  text-align: center;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 11px;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: rgba(200, 188, 140, 0.55);
  font-weight: normal;
}
.door-handle {
  position: absolute;
  bottom: 20%;
  left: 50%;
  width: 26px;
  height: 26px;
  transform: translateX(-50%);
  border-radius: 50%;
  background: radial-gradient(circle at 33% 33%, #d8a93c, #a07c24 60%, #7a5e18);
  box-shadow:
    0 2px 5px rgba(0, 0, 0, 0.45),
    inset 0 -2px 3px rgba(0, 0, 0, 0.35),
    inset 0 2px 2px rgba(255, 220, 140, 0.4);
  border: 1px solid rgba(0, 0, 0, 0.4);
  cursor: pointer;
}
.door-handle::after {
  content: "";
  position: absolute;
  top: 50%;
  left: 50%;
  width: 6px;
  height: 6px;
  margin: -3px 0 0 -3px;
  border-radius: 50%;
  background: rgba(0, 0, 0, 0.5);
}
.door-chips {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 18% 12%, rgba(30, 24, 14, 0.4) 0%, transparent 55%),
    radial-gradient(circle at 78% 22%, rgba(30, 24, 14, 0.4) 0%, transparent 55%),
    radial-gradient(circle at 50% 60%, rgba(30, 24, 14, 0.45) 0%, transparent 50%),
    radial-gradient(circle at 12% 78%, rgba(30, 24, 14, 0.4) 0%, transparent 55%),
    radial-gradient(circle at 82% 72%, rgba(30, 24, 14, 0.4) 0%, transparent 55%),
    radial-gradient(circle at 40% 85%, rgba(30, 24, 14, 0.5) 0%, transparent 55%),
    radial-gradient(circle at 62% 88%, rgba(30, 24, 14, 0.45) 0%, transparent 55%);
  pointer-events: none;
  border-radius: 2px;
}
.doorstep {
  position: absolute;
  bottom: 0;
  left: 29%;
  right: 29%;
  height: 10%;
  z-index: 2;
  background: linear-gradient(180deg, #5a4330, #3d2e1f);
  border-top: 2px solid #6b5438;
  box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.45);
}
.doorstep::before {
  content: "";
  position: absolute;
  left: 6%;
  right: 6%;
  top: -3px;
  height: 6px;
  background: linear-gradient(90deg, #b89b3c, #8a6e22);
  border-radius: 2px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.4);
}

/* warm threshold lamp - the one living light in the door */
.doorstep .lamp {
  position: absolute;
  bottom: 2px;
  left: 50%;
  transform: translateX(-50%);
  width: 18px;
  height: 5px;
  border-radius: 50%;
  background: radial-gradient(circle at 45% 40%, #ffd27a, #f2a43a 60%, #c67a1a);
  box-shadow: 0 0 14px rgba(255, 180, 80, 0.55), 0 0 34px rgba(255, 176, 80, 0.25);
}

/* ---------- dark (system) theme ---------- */
@media (prefers-color-scheme: dark) {
  :root {
    --wall: #1f1d18;
    --wall-edge: #2c261e;
    --ink: #0d0b08;
    --ink-2: #14110c;
    --walnut: #3a2e20;
    --walnut-deep: #170f08;
    --walnut-light: #4a3a26;
    --brass: #d4a83e;
    --brass-dim: #a8842e;
    --brass-screw: #5a4a2a;
  }
  .scene {
    background:
      radial-gradient(120% 76% at 50% 112%, #1a160f 0%, #0f0c08 52%, #070604 100%);
    color: #e8e2d2;
  }
  .poster-wall {
    background:
      radial-gradient(120% 90% at 85% 100%, #2a241b 0%, var(--wall) 45%, var(--wall-edge) 100%);
    border-color: var(--wall-edge);
    box-shadow: 0 12px 34px rgba(0, 0, 0, 0.6);
  }
  .poster {
    background: #211d15;
    border-color: #3a3322;
    color: #d8d0bd;
  }
  .poster.songwriting {
    background: linear-gradient(180deg, #b8863e, #a06f22);
    border-color: #d4a83e;
    color: #f3e2b8;
  }
  .poster.songwriting:hover { background: linear-gradient(180deg, #c89a3e, #b07a2a); }
  .door {
    background:
      linear-gradient(180deg, #1d1a14 0%, #201c14 30%, #221d14 62%, #1a1510 100%);
    box-shadow:
      inset 0 0 0 2px rgba(255, 255, 255, 0.12),
      inset 0 0 0 3px rgba(180, 160, 110, 0.2),
      inset 0 2px 6px rgba(0, 0, 0, 0.45),
      inset 0 -2px 6px rgba(0, 0, 0, 0.35),
      0 6px 16px rgba(0, 0, 0, 0.6);
  }
  .door-plaque {
    color: rgba(220, 200, 150, 0.45);
  }
  .doorstep {
    background: linear-gradient(180deg, #3a2c1c, #1f170e);
    border-top-color: #4a3a22;
  }
  .doorstep::before { background: linear-gradient(90deg, #b89b3c, #8a6e22); }
}
</style>
