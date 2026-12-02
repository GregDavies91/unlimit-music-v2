<template>
  <div class="scene">
    <div class="corkboard">
      <div class="notice notice--pinned notice--logo">
        <img src="/logo.svg" alt="Unlimit Music" />
        <span class="pin"></span>
      </div>

      <a href="/chords/" target="_blank" rel="noopener" class="notice notice--songwriting">
        <div class="notice-paper">
          <span class="notice-pin"></span>
          <div class="notice-head">
            <span class="notice-title">Songwriting Tool</span>
            <span class="notice-cue">the next song starts here</span>
          </div>
          <div class="notice-foot">
            <span class="songwriting-tag">← tap the tool, tap any chord</span>
          </div>
        </div>
      </a>

      <div class="notice notice--paper" style="left: 7%; top: 21%; transform: rotate(2.4deg);">
        <span class="notice-pin"></span>
        Indie Rock Trip Hop
      </div>

      <div class="notice notice--paper" style="left: 16%; top: 45%; transform: rotate(-2.3deg);">
        <span class="notice-pin"></span>
        info@unlimitmusic.com
      </div>

      <div class="notice notice--paper" style="left: 25%; top: 58%; transform: rotate(1.7deg);">
        <span class="notice-pin"></span>
        New demo out now
      </div>

      <div class="notice notice--paper" style="left: 11%; top: 72%; transform: rotate(-2.1deg);">
        <span class="notice-pin"></span>
        Brooklyn Sessions
      </div>

      <div class="notice notice--paper" style="left: 18%; top: 84%; transform: rotate(2.4deg);">
        <span class="notice-pin"></span>
        demos@unlimitmusic.com
      </div>
    </div>

    <a href="/simplisticscientists/" target="_blank" rel="noopener" class="door-link">
      <div class="doorway">
        <div class="doorway-backdrop"></div>
        <div class="doorframe">
          <div class="doorframe-jamb doorframe-jamb--left"></div>
          <div class="doorframe-jamb doorframe-jamb--right"></div>
          <div class="doorframe-head"></div>
          <div class="door">
            <div class="door-sign">
              <div class="door-sign-paper">
                <span class="door-sign-text">Studio</span>
                <span class="door-sign-pin"></span>
              </div>
            </div>
            <div class="door-handle"></div>
            <div class="door-chips"></div>
          </div>
          <div class="doorstep">
            <div class="lamp"></div>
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
  --paper: #faf6ec;
  --paper-edge: #d8c99a;
  --ink-paper: #3a3324;
  --cork: #8a6a44;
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

/* ================= corkboard ================= */
.corkboard {
  position: relative;
  display: grid;
  justify-content: center;
  align-content: center;
  height: 100%;
  padding: 24px 30px 40px;
  background-color: var(--cork);
  background-image:
    radial-gradient(circle at 15% 22%, #6f4d28 0, #7a5c34 24%, #906d3c 48%, #7a5c34 76%, #5e4120 100%),
    radial-gradient(circle at 72% 78%, #6f4d28 0, #7a5c34 22%, #967b44 46%, #7a5c34 66%, #6b4d24 100%),
    radial-gradient(circle at 88% 34%, rgba(0,0,0,.16) 0, transparent 26%),
    radial-gradient(circle at 14% 86%, rgba(0,0,0,.15) 0, transparent 26%),
    radial-gradient(circle at 64% 16%, rgba(0,0,0,.16) 0, transparent 24%),
    radial-gradient(circle at 38% 76%, rgba(0,0,0,.15) 0, transparent 26%),
    radial-gradient(circle at 90% 66%, rgba(0,0,0,.15) 0, transparent 26%),
    radial-gradient(circle at 22% 46%, rgba(0,0,0,.15) 0, transparent 26%),
    radial-gradient(circle at 52% 92%, rgba(0,0,0,.14) 0, transparent 26%),
    radial-gradient(circle at 4% 40%, rgba(0,0,0,.16) 0, transparent 26%),
    repeating-linear-gradient(45deg, rgba(60,40,20,.16) 0 2px, transparent 2px 7px),
    repeating-linear-gradient(45deg, rgba(60,40,20,.10) 0 1px, transparent 1px 6px),
    repeating-linear-gradient(0deg, rgba(0,0,0,.03) 0 1px, transparent 1px 4px),
    repeating-linear-gradient(90deg, rgba(0,0,0,.03) 0 1px, transparent 1px 4px);
  border: 1px solid #5a3f1f;
  border-radius: 5px;
  box-shadow: 0 14px 36px rgba(40, 30, 12, .45), 0 0 0 1px rgba(255,255,255,.08) inset;
  overflow: hidden;
}

.notice {
  position: absolute;
  color: var(--ink-paper);
  text-align: center;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 12.5px;
  line-height: 1.45;
  box-shadow:
    0 6px 14px rgba(40, 30, 12, .42),
    0 1px 2px rgba(0,0,0,.22),
    inset 0 1px 0 rgba(255,255,255,.6);
  border-radius: 2px;
  overflow: hidden;
  pointer-events: auto;
  z-index: 2;
}
.notice-pin {
  position: absolute;
  top: -9px;
  left: 50%;
  width: 5px;
  height: 15px;
  transform: translateX(-50%) rotate(-38deg);
  background: linear-gradient(180deg, rgba(0,0,0,.20), rgba(0,0,0,.45));
  border-radius: 2px;
}
.notice-pin::after {
  content: "";
  position: absolute;
  top: -15px;
  left: 50%;
  width: 6px;
  height: 14px;
  margin-left: -3px;
  background: rgba(0,0,0,.55);
  border-radius: 50%;
}
.notice--pinned { pointer-events: none; }
.notice--logo {
  top: 7%;
  left: 14%;
  padding: 8px 12px 7px;
  transform: rotate(1.6deg);
  width: 24%;
  z-index: 3;
}
.notice--logo img { display: block; height: 26px; margin: 0 auto; filter: grayscale(.15); }
.notice--songwriting {
  top: 43%;
  left: 50%;
  width: 56%;
  padding: 17px 18px 15px;
  transform: translateX(-50%) rotate(-1.4deg);
  border: 1px solid rgba(180,150,60,.5);
  background:
    linear-gradient(180deg, #fffdf2 0%, #f7ecd0 55%, #ece0bf 100%),
    radial-gradient(circle at 50% 0%, rgba(255,240,175,.18) 0%, transparent 55%);
  box-shadow:
    0 7px 16px rgba(40,30,12,.4),
    0 0 0 1.5px rgba(180,150,60,.4),
    inset 0 1px 0 rgba(255,255,255,.55);
  z-index: 4;
  overflow: visible;
}
.notice--songwriting .notice-pin { top: -13px; }
.notice--songwriting .notice-head { display: flex; align-items: center; justify-content: center; gap: 12px; }
.notice--songwriting .notice-title {
  font-size: 19px;
  letter-spacing: .03em;
  color: #6b4a0a;
  text-transform: uppercase;
  line-height: 1.2;
}
.notice--songwriting .notice-cue {
  font-size: 12.5px;
  color: #8a6b12;
  font-style: italic;
  letter-spacing: .01em;
}
.notice--songwriting .notice-foot {
  margin-top: 10px;
  text-align: center;
}
.songwriting-tag {
  display: inline-block;
  background: linear-gradient(180deg, #f6e3a8, #e8c97a);
  border: 1px solid #d4a82b;
  border-radius: 3px;
  padding: 5px 11px;
  font-size: 10.5px;
  color: #6b4a0a;
  font-family: Georgia, serif;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: .07em;
  box-shadow: 0 2px 5px rgba(40,30,12,.3);
}
.notice--paper {
  padding: 11px 14px 10px;
  width: 32%;
  transform: rotate(var(--rot, 0deg));
}
.notice--paper .notice-pin { top: -11px; }

/* ================= doorway ================= */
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
  background-color: #c8c2b2;
  background-image:
    repeating-linear-gradient(90deg, rgba(0,0,0,.09) 0 28px, transparent 28px 29px),
    repeating-linear-gradient(0deg, rgba(0,0,0,.09) 0 15px, transparent 15px 16px);
  background-size: 56px 30px;
}
.doorway-vignette {
  position: absolute;
  inset: 0;
  z-index: 1;
  background: radial-gradient(55% 45% at 50% 108%, rgba(0,0,0,.30) 0%, rgba(0,0,0,.65) 100%);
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
  background:
    linear-gradient(180deg, #4a3528, #2e2115 45%, #1d140a 100%),
    repeating-linear-gradient(90deg, rgba(0,0,0,.14) 0 3px, transparent 3px 6px);
  box-shadow: inset 1px 0 4px rgba(0,0,0,.75);
}
.doorframe-jamb--left { left: 0; }
.doorframe-jamb--right { right: 0; left: auto; }
.doorframe-head {
  position: absolute;
  top: 0;
  left: 27%;
  right: 27%;
  height: 30%;
  background:
    linear-gradient(180deg, #4a3528, #2e2115 45%, #1d140a 100%),
    repeating-linear-gradient(90deg, rgba(0,0,0,.14) 0 3px, transparent 3px 6px);
  box-shadow: inset 0 -1px 4px rgba(0,0,0,.75);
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
  background: linear-gradient(100deg, rgba(0,0,0,.04) 48%, rgba(180,160,110,.2) 50%, rgba(0,0,0,.04) 52%);
  border-radius: 1px;
  pointer-events: none;
}
.door-sign {
  position: absolute;
  top: 10%;
  left: 8%;
  width: 32%;
}
.door-sign-paper {
  position: absolute;
  top: 0;
  left: 0;
  padding: 8px 10px 7px;
  background: #fbf6e6;
  border: 1px solid #d8c79e;
  border-top: 2px solid rgba(200,180,120,.7);
  border-radius: 2px;
  box-shadow:
    0 3px 8px rgba(0,0,0,.35),
    inset 0 1px 0 rgba(255,255,255,.6);
  transform: rotate(1.2deg);
  text-align: center;
  font-family: 'Segoe Script', 'Brush Script MT', 'Lucida Handwriting', cursive, sans-serif;
  font-size: 13px;
  color: #6b4a0a;
  line-height: 1.3;
}
.door-sign-paper::before {
  content: "";
  position: absolute;
  top: -2px;
  left: 12%;
  right: 12%;
  height: 4px;
  background: rgba(200,180,120,.45);
  border-radius: 2px;
}
.door-sign-pin {
  position: absolute;
  top: -11px;
  left: 50%;
  width: 5px;
  height: 13px;
  transform: translateX(-50%) rotate(-40deg);
  background: rgba(0,0,0,.5);
  border-radius: 2px;
}
.door-sign-pin::before {
  content: "";
  position: absolute;
  top: -13px;
  left: 50%;
  width: 5px;
  height: 13px;
  margin-left: -2.5px;
  background: rgba(0,0,0,.4);
  border-radius: 2px;
}
.door-sign-pin::after {
  content: "";
  position: absolute;
  top: -20px;
  left: 50%;
  width: 7px;
  height: 14px;
  margin-left: -3.5px;
  background: rgba(0,0,0,.6);
  border-radius: 50%;
}
.door-sign-text {
  font-size: 13px;
  line-height: 1.3;
  letter-spacing: .02em;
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
    radial-gradient(circle at 18% 12%, rgba(30, 24, 14, .4) 0%, transparent 55%),
    radial-gradient(circle at 78% 22%, rgba(30, 24, 14, .4) 0%, transparent 55%),
    radial-gradient(circle at 50% 60%, rgba(30, 24, 14, .45) 0%, transparent 50%),
    radial-gradient(circle at 12% 78%, rgba(30, 24, 14, .4) 0%, transparent 55%),
    radial-gradient(circle at 82% 72%, rgba(30, 24, 14, .4) 0%, transparent 55%),
    radial-gradient(circle at 40% 85%, rgba(30, 24, 14, .5) 0%, transparent 55%),
    radial-gradient(circle at 62% 88%, rgba(30, 24, 14, .45) 0%, transparent 55%);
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

/* dark (system) theme */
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
    --paper: #1d1a13;
    --paper-edge: #2c2518;
    --ink-paper: #d8d0bd;
    --cork: #4a3824;
  }
  .scene {
    background:
      radial-gradient(120% 76% at 50% 112%, #1a160f 0%, #0f0c08 52%, #070604 100%);
    color: #e8e2d2;
  }
  .corkboard {
    background-color: var(--cork);
    background-image:
      radial-gradient(circle at 15% 22%, #3a2c1a 0, #4a3824 24%, #5a4128 48%, #4a3824 76%, #332416 100%),
      radial-gradient(circle at 72% 78%, #3a2c1a 0, #4a3824 22%, #60482c 46%, #4a3824 66%, #332416 100%),
      radial-gradient(circle at 88% 34%, rgba(0,0,0,.30) 0, transparent 26%),
      radial-gradient(circle at 14% 86%, rgba(0,0,0,.28) 0, transparent 26%),
      radial-gradient(circle at 64% 16%, rgba(0,0,0,.30) 0, transparent 24%),
      radial-gradient(circle at 38% 76%, rgba(0,0,0,.28) 0, transparent 26%),
      radial-gradient(circle at 90% 66%, rgba(0,0,0,.28) 0, transparent 26%),
      radial-gradient(circle at 22% 46%, rgba(0,0,0,.28) 0, transparent 26%),
      radial-gradient(circle at 52% 92%, rgba(0,0,0,.26) 0, transparent 26%),
      radial-gradient(circle at 4% 40%, rgba(0,0,0,.30) 0, transparent 26%),
      repeating-linear-gradient(45deg, rgba(60,40,20,.22) 0 2px, transparent 2px 7px),
      repeating-linear-gradient(45deg, rgba(60,40,20,.16) 0 1px, transparent 1px 6px);
    border-color: #2a1f12;
    box-shadow: 0 14px 36px rgba(0, 0, 0, .7), 0 0 0 1px rgba(255,255,255,.08) inset;
  }
  .notice {
    color: var(--ink-paper);
    box-shadow:
      0 6px 14px rgba(0,0,0,.55),
      0 1px 2px rgba(0,0,0,.22),
      inset 0 1px 0 rgba(255,255,255,.25);
  }
  .notice--logo img { filter: grayscale(.35); }
  .notice--songwriting {
    background:
      linear-gradient(180deg, #2a2212 0%, #241c0c 55%, #1e1608 100%),
      radial-gradient(circle at 50% 0%, rgba(255,240,175,.14) 0%, transparent 55%);
    border-color: rgba(212,168,43,.55);
    color: #ecd8a8;
  }
  .notice--songwriting .notice-title { color: #f3e2b8; }
  .notice--songwriting .notice-cue { color: #e8c98a; }
  .songwriting-tag {
    background: linear-gradient(180deg, #9a6a1e, #7a5214);
    border-color: #d4a83e;
    color: #f3e2b8;
  }
  .notice--paper {
    background: #1d1810;
    box-shadow:
      0 6px 14px rgba(0,0,0,.6),
      0 1px 2px rgba(0,0,0,.22),
      inset 0 1px 0 rgba(255,255,255,.2);
  }
  .door {
    background:
      linear-gradient(180deg, #221d15 0%, #241c14 30%, #262016 62%, #1c1510 100%);
    box-shadow:
      inset 0 0 0 2px rgba(255, 255, 255, .12),
      inset 0 0 0 3px rgba(180, 160, 110, .2),
      inset 0 2px 6px rgba(0, 0, 0, .45),
      inset 0 -2px 6px rgba(0, 0, 0, .35),
      0 6px 16px rgba(0, 0, 0, .6);
  }
  .door-step { background: linear-gradient(180deg, #3a2c1c, #1f170e); border-top-color: #4a3a22; }
  .door-sign-paper {
    background: #241f15;
    border-color: #3a2f1c;
    border-top-color: rgba(200,180,120,.65);
    color: #e8dcc0;
  }
}
</style>
