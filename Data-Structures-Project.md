{% include navigation.html %}

# Data Structures & Programming

<p style="text-align: center;">
  Developed in Replit •
  <a href="https://github.com/Danny4w/csp-tri3/tree/main"
     target="_blank" rel="noopener noreferrer">Link to Main</a>
</p>

## Learning Timeline

<style>
.learning-timeline {
  position: relative;
  margin: 25px 0 25px 12px;
  padding-left: 24px;
}

/* Vertical timeline */
.learning-timeline::before {
  content: "";
  position: absolute;
  left: 0;
  top: 12px;
  bottom: 0;
  width: 2px;
  background: #b9a69d;
  transform-origin: top;
}

/* Timeline entries */
.learning-timeline .timeline-entry {
  position: relative;
  margin-bottom: 24px;
  color: #40362e;
  line-height: 1.5;
}

.learning-timeline .timeline-entry:last-child {
  margin-bottom: 0;
}

/* Numbered circles */
.learning-timeline .timeline-number {
  position: absolute;
  left: -35px;
  top: 0;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #783249;
  color: #ffffff;
  text-align: center;
  font: bold 14px/24px Arial, sans-serif;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

/* Circle hover effect */
.learning-timeline .timeline-entry:hover .timeline-number {
  transform: scale(1.18);
  box-shadow: 0 0 10px rgba(120, 50, 73, 0.25);
}

/* Week labels */
.learning-timeline .timeline-week {
  font-family: Arial, sans-serif;
  font-size: 14px;
  font-weight: bold;
  letter-spacing: 1px;
  color: #783249;
  margin-bottom: 4px;
}

/* Topic titles */
.learning-timeline .timeline-title {
  color: #40362e;
  font-size: 16px;
  font-weight: bold;
}

/* Topic descriptions */
.learning-timeline .timeline-description {
  color: #40362e;
  font-size: 15px;
}

/* Prepare scroll animation */
.learning-timeline.timeline-pending::before {
  transform: scaleY(0);
}

.learning-timeline.timeline-pending .timeline-entry {
  opacity: 0;
}

/* Activate animations */
.learning-timeline.timeline-visible::before {
  animation: learningLineDraw 1.6s ease both;
}

.learning-timeline.timeline-visible .timeline-entry {
  animation: learningEntryReveal 0.65s ease both;
  animation-delay: var(--delay);
}

/* Draw vertical line */
@keyframes learningLineDraw {
  from {
    transform: scaleY(0);
  }
  to {
    transform: scaleY(1);
  }
}

/* Fade and slide entries into view */
@keyframes learningEntryReveal {
  from {
    opacity: 0;
    transform: translateX(12px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

/* Accessibility */
@media (prefers-reduced-motion: reduce) {
  .learning-timeline::before,
  .learning-timeline .timeline-entry {
    animation: none !important;
    opacity: 1 !important;
    transform: none !important;
  }

  .learning-timeline .timeline-number {
    transition: none;
  }
}
</style>

<div class="learning-timeline" id="learning-timeline">

  <!-- Week 0 -->
  <div class="timeline-entry" style="--delay: 0.15s;">
    <span class="timeline-number">0</span>
    <div class="timeline-week">WEEK 0</div>
    <div class="timeline-title">
      Programming Fundamentals
    </div>
    <div class="timeline-description">
      Java classes and interactive Python menu implementation.
    </div>
  </div>

  <!-- Week 1 -->
  <div class="timeline-entry" style="--delay: 0.65s;">
    <span class="timeline-number">1</span>
    <div class="timeline-week">WEEK 1</div>
    <div class="timeline-title">
      Fibonacci, Lists &amp; Loops
    </div>
    <div class="timeline-description">
      Recursive Fibonacci and an “About Me” exercise incorporating lists and loops.
    </div>
  </div>

  <!-- Week 2 -->
  <div class="timeline-entry" style="--delay: 1.15s;">
    <span class="timeline-number">2</span>
    <div class="timeline-week">WEEK 2</div>
    <div class="timeline-title">
      Math Functions &amp; Object-Oriented Programming
    </div>
    <div class="timeline-description">
      Factorial calculator, min/max/average functions, and object-oriented palindrome checker.
    </div>
  </div>

</div>

<script>
(function () {
  const timeline = document.getElementById("learning-timeline");

  if (!timeline || !("IntersectionObserver" in window)) return;

  const observer = new IntersectionObserver(function (entries) {
    entries.forEach(function (entry) {
      if (entry.isIntersecting) {
        timeline.classList.remove("timeline-pending");
        timeline.classList.add("timeline-visible");
        observer.unobserve(timeline);
      }
    });
  }, {
    threshold: 0.15
  });

  timeline.classList.add("timeline-pending");
  observer.observe(timeline);
})();
</script>
