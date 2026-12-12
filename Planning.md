{% include navigation.html %}

# College Board Topics 

<style>
.web-browser {
  border: 1px solid #c8bfb0;
  border-radius: 10px;
  overflow: hidden;
  background: #f5f1e6;
  margin: 24px 0;
}

.web-browser .browser-toolbar {
  display: flex;
  align-items: center;
  gap: 6px;
  background: #d8d2c5;
  padding: 12px;
}

.web-browser .browser-dot {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  flex-shrink: 0;
}

.web-browser .browser-address {
  flex: 1;
  background: #f5f1e6;
  border-radius: 4px;
  padding: 6px;
  margin-left: 8px;
  text-align: center;
  font-family: monospace;
  font-size: 11px;
  color: #75695e;
}

.web-browser .browser-tabs {
  display: flex;
  gap: 4px;
  padding: 8px 8px 0;
  background: #e4ded2;
}

.web-browser .browser-tab {
  flex: 1;
  padding: 12px 8px;
  border: none;
  border-radius: 7px 7px 0 0;
  background: #d8d2c5;
  color: #75695e;
  font-family: inherit;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
}

.web-browser .browser-tab:hover {
  background: #eee8dc;
  color: #783249;
}

.web-browser .browser-tab.active {
  background: #f5f1e6;
  color: #783249;
}

.web-browser .browser-content {
  padding: 24px 20px;
}

.web-browser .browser-topic {
  display: none;
}

.web-browser .browser-topic.active {
  display: block;
  animation: apTopicFade 0.35s ease;
}

@keyframes apTopicFade {
  from {
    opacity: 0;
    transform: translateY(5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.web-browser .browser-week {
  color: #783249;
  font-family: Arial, sans-serif;
  font-size: 12px;
  font-weight: bold;
  letter-spacing: 1.5px;
  margin-bottom: 5px;
}

.web-browser .browser-topic-title {
  font-size: 20px;
  font-weight: bold;
  color: #40362e;
}

.web-browser .browser-illustration {
  background-color: #eee8db;
  background-image:
    linear-gradient(#d9d0bf55 1px, transparent 1px),
    linear-gradient(90deg, #d9d0bf55 1px, transparent 1px);
  background-size: 20px 20px;
  border: 1px solid #d8cebd;
  border-radius: 7px;
  margin: 20px 0;
  overflow: hidden;
}

.web-browser .browser-illustration svg {
  display: block;
  width: 100%;
  height: auto;
}

.web-browser .art-float {
  animation: apArtFloat 3s ease-in-out infinite;
}

.web-browser .art-dash {
  stroke-dasharray: 5 6;
  animation: apArtMove 1.2s linear infinite;
}

.web-browser .art-pulse {
  animation: apArtPulse 2s ease-in-out infinite;
}

@keyframes apArtFloat {
  50% {
    transform: translateY(-5px);
  }
}

@keyframes apArtMove {
  to {
    stroke-dashoffset: -22;
  }
}

@keyframes apArtPulse {
  50% {
    opacity: 0.4;
  }
}

.web-browser .browser-review {
  display: block;
  border-top: 1px solid #d8d2c5;
  padding-top: 15px;
  color: #35677e;
  text-decoration: none;
  transition: color 0.2s;
}

.web-browser .browser-review:hover {
  color: #783249;
}

.web-browser .browser-status {
  display: flex;
  justify-content: space-between;
  background: #e4ded2;
  padding: 8px 12px;
  color: #75695e;
  font-family: monospace;
  font-size: 11px;
}

.web-browser .browser-ready {
  color: #658561;
}

@media (prefers-reduced-motion: reduce) {
  .web-browser * {
    animation: none !important;
    transition: none !important;
  }
}
</style>

<div class="web-browser" id="ap-prep-browser">

  <!-- Browser Toolbar -->
  <div class="browser-toolbar">
    <span class="browser-dot" style="background:#df7279;"></span>
    <span class="browser-dot" style="background:#e5ba68;"></span>
    <span class="browser-dot" style="background:#8eaa88;"></span>
    <div class="browser-address">
      web-design/week-5
    </div>
  </div>

  <!-- Browser Tabs -->
  <div class="browser-tabs">
    <button type="button" class="browser-tab active" data-week="5">Week 5</button>
    <button type="button" class="browser-tab" data-week="6">Week 6</button>
    <button type="button" class="browser-tab" data-week="7">Week 7</button>
  </div>

  <div class="browser-content">

    <!-- WEEK 5: CREATIVE DEVELOPMENT & DATA -->

    <div class="browser-topic active" data-topic="5">
      <div class="browser-week">WEEK 5</div>
      <div class="browser-topic-title">Creative Development & Data</div>

      <div class="browser-illustration">
        <svg viewBox="0 0 400 175"
             xmlns="http://www.w3.org/2000/svg"
             fill="none"
             stroke="#783249"
             stroke-width="1.7"
             stroke-linecap="round"
             stroke-linejoin="round">

          <!-- Lightbulb -->
          <g class="art-float">
            <path d="M75 90c-30-22-13-55 10-55s40 33 10 55v10H75Z" fill="#e8d6b3"/>
            <path d="M76 107h18m-14 6h10"/>
            <path d="M85 24v-8M52 38l-7-7M118 38l7-7"/>
            <path d="M85 99V75l-8-8m8 8 8-8"/>
          </g>

          <!-- Animated Connection -->
          <path class="art-dash" d="M126 76H157"/>
          <path d="M151 71l6 5-6 5"/>

          <!-- Wireframe -->
          <rect x="169" y="38" width="72" height="75" rx="4" fill="#f5f1e6"/>
          <path d="M179 52h52v17h-52z"/>
          <path d="M179 78h23v24h-23z"/>
          <path d="M210 78h21m-21 8h21m-21 8h14"/>

          <!-- Animated Connection -->
          <path class="art-dash" d="M252 76h31"/>
          <path d="M277 71l6 5-6 5"/>

          <!-- Code Window -->
          <rect x="292" y="40" width="79" height="70" rx="5" fill="#f5f1e6"/>
          <path d="M292 54h79"/>
          <path d="M316 70l-10 10 10 10"/>
          <path d="M346 70l10 10-10 10"/>
          <path d="M336 66l-10 28"/>
          <circle cx="301" cy="47" r="1"/>
          <circle cx="308" cy="47" r="1"/>

          <!-- Labels -->
          <g fill="#75695e" stroke="none"
             font-family="monospace" font-size="11"
             text-anchor="middle">
            <text x="85" y="143">IDEA</text>
            <text x="205" y="143">DESIGN</text>
            <text x="332" y="143">DEVELOP</text>
          </g>

        </svg>
      </div>

      <a class="browser-review"
         href="https://github.com/GavinYWu/kylies-disciples2/issues/7#issue-1209094038"
         target="_blank"
         rel="noopener noreferrer">
        Review Ticket / Score ↗
      </a>
    </div>

    <!-- WEEK 6: COMPUTER SYSTEMS & NETWORKS -->

    <div class="browser-topic" data-topic="6">
      <div class="browser-week">WEEK 6</div>
      <div class="browser-topic-title">Computer Systems &amp; Networks</div>

      <div class="browser-illustration">
        <svg viewBox="0 0 400 175"
             xmlns="http://www.w3.org/2000/svg"
             fill="none"
             stroke="#783249"
             stroke-width="1.7"
             stroke-linecap="round"
             stroke-linejoin="round">

          <!-- Animated Network Connections -->
          <g stroke="#8eaa88" class="art-dash">
            <path d="M75 55L200 87 325 55"/>
            <path d="M75 125L200 87 325 125"/>
          </g>

          <!-- Central Server -->
          <rect x="175" y="66" width="50" height="42" rx="5" fill="#e1d0c4"/>
          <path d="M184 79h32m-32 9h32m-32 9h32"/>
          <circle class="art-pulse" cx="211" cy="79" r="2" fill="#658561" stroke="none"/>
          <circle class="art-pulse" cx="211" cy="88" r="2" fill="#658561" stroke="none"/>

          <!-- Computer 1 -->
          <g transform="translate(45 25)">
            <rect width="60" height="35" rx="3" fill="#f5f1e6"/>
            <path d="M30 35v8m-13 0h26"/>
            <path d="M8 8h44v19H8z" stroke="#b8aa99"/>
          </g>

          <!-- Computer 2 -->
          <g transform="translate(295 25)">
            <rect width="60" height="35" rx="3" fill="#f5f1e6"/>
            <path d="M30 35v8m-13 0h26"/>
            <path d="M8 8h44v19H8z" stroke="#b8aa99"/>
          </g>

          <!-- Computer 3 -->
          <g transform="translate(45 105)">
            <rect width="60" height="35" rx="3" fill="#f5f1e6"/>
            <path d="M30 35v8m-13 0h26"/>
            <path d="M8 8h44v19H8z" stroke="#b8aa99"/>
          </g>

          <!-- Computer 4 -->
          <g transform="translate(295 105)">
            <rect width="60" height="35" rx="3" fill="#f5f1e6"/>
            <path d="M30 35v8m-13 0h26"/>
            <path d="M8 8h44v19H8z" stroke="#b8aa99"/>
          </g>

          <text x="200" y="135"
                text-anchor="middle"
                fill="#75695e"
                stroke="none"
                font-family="monospace"
                font-size="11">
            CONNECTED NETWORK
          </text>

        </svg>
      </div>

      <a class="browser-review"
         href="https://github.com/GavinYWu/kylies-disciples2/issues/7#issuecomment-1104340873"
         target="_blank"
         rel="noopener noreferrer">
        Review Ticket / Score ↗
      </a>
    </div>

    <!-- WEEK 7: IMPACT OF COMPUTING -->

    <div class="browser-topic" data-topic="7">
      <div class="browser-week">WEEK 7</div>
      <div class="browser-topic-title">Impact of Computing</div>

      <div class="browser-illustration">
        <svg viewBox="0 0 400 175"
             xmlns="http://www.w3.org/2000/svg"
             fill="none"
             stroke="#783249"
             stroke-width="1.7"
             stroke-linecap="round"
             stroke-linejoin="round">

          <!-- Globe -->
          <circle cx="200" cy="85" r="51" fill="#e3e6d7"/>
          <ellipse cx="200" cy="85" rx="24" ry="51"/>
          <path d="M149 85h102M159 55h82M159 115h82"/>

          <!-- Orbital Connection -->
          <ellipse cx="200" cy="85" rx="116" ry="67"
                   stroke="#b4a08d" stroke-dasharray="4 5"/>

          <!-- Communication -->
          <g class="art-float">
            <rect x="58" y="39" width="54" height="35" rx="5" fill="#f5f1e6"/>
            <path d="M68 50h34M68 58h24"/>
            <path d="M75 74v9l12-9"/>
          </g>

          <!-- Security -->
          <g class="art-float">
            <path d="M302 37l23 9v18q0 18-23 29-23-11-23-29V46Z" fill="#f5f1e6"/>
            <path d="M291 63l8 8 15-18"/>
          </g>

          <!-- Data -->
          <g>
            <rect x="75" y="113" width="40" height="28" rx="3" fill="#f5f1e6"/>
            <path d="M83 133v-7m8 7v-14m8 14v-10m8 10v-17"/>
          </g>

          <!-- Innovation -->
          <g class="art-pulse">
            <circle cx="308" cy="127" r="19" fill="#f5f1e6"/>
            <path d="M299 127h18m-9-9v18"/>
          </g>

          <text x="200" y="164"
                text-anchor="middle"
                fill="#75695e"
                stroke="none"
                font-family="monospace"
                font-size="11">
            TECHNOLOGY &amp; SOCIETY
          </text>

        </svg>
      </div>

      <a class="browser-review"
         href="https://github.com/GavinYWu/kylies-disciples2/issues/7#issuecomment-1104341057"
         target="_blank"
         rel="noopener noreferrer">
        Review Ticket / Score ↗
      </a>
    </div>

  </div>

  <!-- Browser Status Bar -->
  <div class="browser-status">
    <span><span class="browser-ready">●</span> Ready</span>
    <span class="browser-counter">1 of 3 topics</span>
  </div>

</div>

<script>
(function () {
  const browser = document.getElementById("ap-prep-browser");

  if (!browser) return;

  const tabs = browser.querySelectorAll(".browser-tab");
  const topics = browser.querySelectorAll(".browser-topic");
  const address = browser.querySelector(".browser-address");
  const counter = browser.querySelector(".browser-counter");

  tabs.forEach(function (button) {
    button.addEventListener("click", function () {
      const week = button.dataset.week;

      tabs.forEach(function (tab) {
        tab.classList.remove("active");
      });

      topics.forEach(function (topic) {
        topic.classList.toggle(
          "active",
          topic.dataset.topic === week
        );
      });

      button.classList.add("active");

      address.textContent = "web-design/week-" + week;
      counter.textContent = (Number(week) - 4) + " of 3 topics";
    });
  });
})();
</script>

<p align="center">
  <img src="https://github.com/user-attachments/assets/685d9328-885d-4935-a768-11e044aff279"
       alt="Web Design and Development"
       style="width: 100%; height: auto; border-radius: 6px;" />
</p>


