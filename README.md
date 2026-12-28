<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 320" width="1200" height="320" role="img" aria-label="Yash Toraskar. Curious about data, building with AI.">
<style>
  text { font-family: 'Segoe UI', Helvetica, Arial, sans-serif; text-anchor: middle; }
  .left { animation: left 8s ease-out infinite; }
  .right { animation: right 8s ease-out infinite; }
  @keyframes left { 0% { transform: translateX(-90px); opacity: 0 } 15%,70%,80%,94% { transform: none; opacity: 1 } 75% { opacity: .4 } 100% { opacity: 0 } }
  @keyframes right { 0% { transform: translateX(90px); opacity: 0 } 15%,70%,80%,94% { transform: none; opacity: 1 } 75% { opacity: .4 } 100% { opacity: 0 } }
  .bubble { fill: none; stroke: #7DD3FC; stroke-width: 2; opacity: 0; animation: rise 5s ease-in infinite; }
  @keyframes rise { 20% { opacity: .7 } 100% { transform: translateY(-190px); opacity: 0 } }
  .wave { animation: flow 8s linear infinite; }
  .slow { animation-duration: 12s; }
  @keyframes flow { to { transform: translateX(-600px) } }
  .drop { fill: #5EEAD4; opacity: 0; animation: splash 2s ease-out infinite; }
  @keyframes splash {
    0% { transform: translate(0,0); opacity: 0 }
    15% { opacity: 1 }
    50% { transform: translate(var(--x), var(--y)); opacity: .9 }
    100% { transform: translate(calc(var(--x) * 1.8), 10px); opacity: 0 }
  }
  @media (prefers-reduced-motion: reduce) { * { animation: none !important } }
</style>
<defs>
  <linearGradient id="bg" x1="0" y1="0" x2="0" y2="1">
    <stop offset="0" stop-color="#0B1E3A"/>
    <stop offset="1" stop-color="#12507A"/>
  </linearGradient>
</defs>
<rect width="1200" height="320" rx="16" fill="url(#bg)"/>

<g class="left">
  <text x="600" y="100" font-size="64" font-weight="700" fill="#FFFFFF">Yash Toraskar</text>
  <rect x="380" y="118" width="220" height="4" rx="2" fill="#5EEAD4"/>
</g>
<g class="right">
  <rect x="600" y="118" width="220" height="4" rx="2" fill="#7DD3FC"/>
  <text x="600" y="165" font-size="26" fill="#BAE6FD">Curious about data, building with AI.</text>
</g>

<circle class="bubble" cx="60" cy="270" r="6" style="animation-delay:0s"/>
<circle class="bubble" cx="240" cy="270" r="4" style="animation-delay:1.5s"/>
<circle class="bubble" cx="320" cy="270" r="7" style="animation-delay:3s"/>
<circle class="bubble" cx="880" cy="270" r="5" style="animation-delay:2s"/>
<circle class="bubble" cx="960" cy="270" r="7" style="animation-delay:0.7s"/>
<circle class="bubble" cx="1140" cy="270" r="5" style="animation-delay:3.6s"/>

<path class="wave slow" fill="#0E7490" d="M0 250 q150 -35 300 0 t300 0 t300 0 t300 0 t300 0 t300 0 V320 H0 Z"/>
<path class="wave" fill="#5EEAD4" opacity=".75" d="M0 275 q150 30 300 0 t300 0 t300 0 t300 0 t300 0 t300 0 V320 H0 Z"/>

<g transform="translate(150 255)">
  <circle class="drop" r="7" style="--x:-50px;--y:-75px"/>
  <circle class="drop" r="5" style="--x:-18px;--y:-105px;animation-delay:.1s"/>
  <circle class="drop" r="6" style="--x:22px;--y:-95px;animation-delay:.05s"/>
  <circle class="drop" r="4" style="--x:52px;--y:-65px;animation-delay:.15s"/>
</g>
<g transform="translate(1050 255)">
  <circle class="drop" r="4" style="--x:-52px;--y:-65px;animation-delay:1.15s"/>
  <circle class="drop" r="6" style="--x:-22px;--y:-95px;animation-delay:1.05s"/>
  <circle class="drop" r="5" style="--x:18px;--y:-105px;animation-delay:1.1s"/>
  <circle class="drop" r="7" style="--x:50px;--y:-75px;animation-delay:1s"/>
</g>
</svg>
