{% include navigation.html %}

<h1 style="text-align: center;">Learning Timeline</h1>

<p style="text-align: center;">
  Developed in Replit •
  <a href="https://github.com/Danny4w/csp-tri3/tree/main"
     target="_blank" rel="noopener noreferrer">Link to Main</a>
</p>

<style>
.learning-timeline {
  position: relative;
  margin: 30px 0 30px 12px;
  padding-left: 24px;
}

/* Animated vertical line */
.learning-timeline::before {
  content: "";
  position: absolute;
  left: 0;
  top: 12px;
  bottom: 0;
  width: 2px;
  background: #b9a69d;
  transform-origin: top;
  animation: learningLineDraw 2s ease both;
}

/* Timeline entries */
.learning-timeline .timeline-entry {
  position: relative;
  margin-bottom: 24px;
  color: #40362e;
  line-height: 1.5;
  animation: learningEntryReveal 0.8s ease both;
  animation-delay: var(--delay);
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

/* Draw timeline */
@keyframes learningLineDraw {
  from {
    transform: scaleY(0);
  }
  to {
    transform: scaleY(1);
  }
}

/* Reveal each week */
@keyframes learningEntryReveal {
  from {
    opacity: 0;
    transform: translateX(15px);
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

<div class="learning-timeline">

  <!-- Week 0 -->
  <div class="timeline-entry" style="--delay: 0.2s;">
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
  <div class="timeline-entry" style="--delay: 0.8s;">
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
  <div class="timeline-entry" style="--delay: 1.4s;">
    <span class="timeline-number">2</span>
    <div class="timeline-week">WEEK 2</div>
    <div class="timeline-title">
      Math Functions &amp; Object-Oriented Programming
    </div>
    <div class="timeline-description">
      Factorial calculator, min/max/average functions, and object-oriented palindrome checker.
    </div>
  </div>

  <!-- Week 3 -->
  <div class="timeline-entry" style="--delay: 2.0s;">
    <span class="timeline-number">3</span>
    <div class="timeline-week">WEEK 3</div>
    <div class="timeline-title">
      Crossover Collaboration
    </div>
    <div class="timeline-description">
      Hands-on programming in classmates’ Replit projects, suggesting improvements and contributing code.
    </div>
  </div>

</div>

<h2 style="text-align: center; margin-top: 35px; margin-bottom: 20px;">
  Code Examples
</h2>

<!-- Object-Oriented Programming -->

<p align="center">
  <a href="https://github.com/user-attachments/assets/1bad996d-a833-474b-8273-cb4adb4d05aa">
    <img src="https://github.com/user-attachments/assets/1bad996d-a833-474b-8273-cb4adb4d05aa"
         alt="Object-Oriented Palindrome Checker"
         style="width: 100%; height: auto;">
  </a>
  <br>
  <em>Object-oriented palindrome implementation</em>
</p>

<!-- Fibonacci Calculator and Output -->

<div style="display: flex; gap: 12px; align-items: flex-start; margin-top: 25px;">

  <div style="flex: 595; min-width: 0; text-align: center;">
    <a href="https://github.com/user-attachments/assets/4e677b44-8de6-4018-b5ed-606e74095de3">
      <img src="https://github.com/user-attachments/assets/4e677b44-8de6-4018-b5ed-606e74095de3"
           alt="Recursive Fibonacci Calculator"
           style="width: 100%; height: auto;">
    </a>
    <br>
    <em>Fibonacci Snippet</em>
  </div>

  <div style="flex: 400; min-width: 0; text-align: center;">
    <a href="https://github.com/user-attachments/assets/bdbf429d-78fe-44c8-b30e-44cb7ea0a962">
      <img src="https://github.com/user-attachments/assets/bdbf429d-78fe-44c8-b30e-44cb7ea0a962"
           alt="Fibonacci Calculator Output"
           style="width: 100%; height: auto;">
    </a>
    <br>
    <em>Console Output</em>
  </div>

</div>
