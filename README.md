
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Portfolio of Yashaswini Gandla, AI and Machine Learning student, developer and problem solver.">
<title>Yashaswini Gandla | Portfolio</title>

<style>
:root {
  --bg: #f5f2eb;
  --card: #fffdf8;
  --dark: #252820;
  --muted: #77786f;
  --accent: #b56d43;
  --line: #e5dfd4;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--dark);
  font-family: Arial, sans-serif;
  line-height: 1.7;
}

.container {
  width: min(900px, 90%);
  margin: auto;
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 0;
  border-bottom: 1px solid var(--line);
}

.logo {
  font-weight: bold;
  font-size: 22px;
  color: var(--accent);
}

nav a {
  color: var(--dark);
  text-decoration: none;
  font-size: 13px;
  margin-left: 12px;
}

nav a:hover {
  color: var(--accent);
}

.hero {
  padding: 75px 0 65px;
}

.eyebrow {
  color: var(--accent);
  font-weight: bold;
  letter-spacing: 2px;
  font-size: 12px;
}

h1 {
  font-size: clamp(38px, 8vw, 65px);
  line-height: 1.1;
  margin: 15px 0;
}

.hero p {
  color: var(--muted);
  max-width: 580px;
  font-size: 17px;
}

.btn {
  display: inline-block;
  background: var(--dark);
  color: white;
  padding: 11px 20px;
  text-decoration: none;
  border-radius: 7px;
  margin: 12px 8px 0 0;
  font-size: 14px;
}

.btn.secondary {
  background: transparent;
  border: 1px solid var(--dark);
  color: var(--dark);
}

section {
  padding: 35px 0;
}

h2 {
  font-size: 26px;
  margin-bottom: 18px;
}

.card {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: 22px;
  margin-bottom: 15px;
}

.muted {
  color: var(--muted);
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
}

.tag {
  background: #eee8dc;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 13px;
}

.project-title {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
}

.project-title h3 {
  margin: 0;
}

.status {
  color: var(--accent);
  font-size: 12px;
  font-weight: bold;
}

a {
  color: var(--accent);
}

.contact-links a {
  text-decoration: none;
  font-weight: 600;
}

.contact-links a:hover {
  text-decoration: underline;
}

footer {
  border-top: 1px solid var(--line);
  padding: 25px 0;
  text-align: center;
  color: var(--muted);
  font-size: 13px;
}

@media(max-width:600px) {
  nav {
    align-items: flex-start;
    gap: 10px;
  }

  nav div:last-child {
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    max-width: 70%;
    gap: 8px;
  }

  nav a {
    margin: 0;
  }

  .hero {
    padding: 55px 0 40px;
  }

  section {
    padding: 25px 0;
  }

  .card {
    padding: 17px;
  }
}
</style>
</head>

<body>

<div class="container">

<!-- NAVIGATION -->
<nav>
  <div class="logo">YG.</div>

  <div>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- HERO SECTION -->
<header class="hero">
  <div class="eyebrow">
    AI & MACHINE LEARNING STUDENT
  </div>

  <h1>
    Hi, I'm<br>
    Yashaswini Gandla.
  </h1>

  <p>
    A passionate AIML student interested in building
    intelligent solutions, exploring emerging technologies
    and solving real-world problems through code.
  </p>

  <a class="btn" href="#projects">
    Explore My Work
  </a>

  <a class="btn secondary" href="#contact">
    Contact Me
  </a>
</header>

<!-- ABOUT SECTION -->
<section id="about">
  <h2>About Me</h2>

  <div class="card">
    <p>
      I am a third-year B.Tech student specializing in
      Artificial Intelligence and Machine Learning at
      Mohan Babu University. I have strong programming
      and problem-solving skills in Java, with a growing
      interest in Python, Machine Learning and Generative AI.
      I enjoy collaborating with others and transforming
      ideas into practical technology solutions.
    </p>
  </div>
</section>

<!-- SKILLS SECTION -->
<section id="skills">
  <h2>Technical Skills</h2>

  <div class="card">

    <h3>Programming</h3>
    <div class="tags">
      <span class="tag">Java</span>
      <span class="tag">Python</span>
      <span class="tag">C++</span>
    </div>

    <h3>AI & Data</h3>
    <div class="tags">
      <span class="tag">Machine Learning</span>
      <span class="tag">Generative AI</span>
      <span class="tag">NumPy</span>
      <span class="tag">Pandas</span>
      <span class="tag">Matplotlib</span>
    </div>

    <h3>Databases & Tools</h3>
    <div class="tags">
      <span class="tag">MySQL</span>
      <span class="tag">MongoDB</span>
      <span class="tag">SQLite</span>
      <span class="tag">GitHub</span>
      <span class="tag">Streamlit</span>
    </div>

    <h3>Core Strengths</h3>
    <div class="tags">
      <span class="tag">Data Structures & Algorithms</span>
      <span class="tag">Problem Solving</span>
      <span class="tag">Teamwork</span>
    </div>

  </div>
</section>

<!-- PROJECTS SECTION -->
<section id="projects">
  <h2>Featured Projects</h2>

  <div class="card">
    <div class="project-title">
      <h3>DriftWatch</h3>
      <span class="status">Project Concept</span>
    </div>

    <p class="muted">
      AI-powered concept drift detection system that
      monitors changes in student learning patterns
      using performance and engagement indicators.
    </p>

    <span class="tag">Machine Learning</span>
  </div>

  <div class="card">
    <div class="project-title">
      <h3>AI Smart Campus Assistant</h3>
      <span class="status">In Progress</span>
    </div>

    <p class="muted">
      An intelligent campus assistant designed to answer
      student queries about academic information and
      college facilities using NLP and machine learning.
    </p>

    <span class="tag">Python</span>
    <span class="tag">Streamlit</span>
    <span class="tag">NLP</span>
  </div>

  <div class="card">
    <div class="project-title">
      <h3>MBU Connect Ride</h3>
      <span class="status">Project Concept</span>
    </div>

    <p class="muted">
      A student-focused ride coordination concept
      connecting commuters with available drivers
      to improve accessibility and fare transparency.
    </p>

    <span class="tag">AI</span>
    <span class="tag">Smart Mobility</span>
  </div>
</section>

<!-- EDUCATION SECTION -->
<section id="education">
  <h2>Education</h2>

  <div class="card">
    <h3>
      B.Tech – Artificial Intelligence & Machine Learning
    </h3>

    <p class="muted">
      Mohan Babu University<br>
      2024 – 2028
    </p>
  </div>
</section>

<!-- ACHIEVEMENTS SECTION -->
<section id="achievements">
  <h2>Achievements & Leadership</h2>

  <div class="card">
    <ul>
      <li>First Prize Winner – CodeRush 2K25</li>
      <li>Coding Club Coordinator at MBU</li>
      <li>Completed professional learning certifications
      through Coursera and LTIMindtree</li>
    </ul>
  </div>
</section>

<!-- CONTACT SECTION -->
<section id="contact">
  <h2>Let's Connect</h2>

  <div class="card contact-links">

    <p>
      I'm open to learning opportunities, hackathons,
      collaboration and innovative projects.
    </p>

    <p>
      LinkedIn:
      <a href="https://www.linkedin.com/in/yashaswini-gandla-1378062a7/"
      target="_blank" rel="noopener noreferrer">
        Yashaswini Gandla
      </a>
    </p>

    <p>
      GitHub:
      <a href="https://github.com/YashaswiniGandla"
      target="_blank" rel="noopener noreferrer">
        YashaswiniAmmu
      </a>
    </p>

    <p>
      Email:
      <a href="mailto:yashaswinigandla5@gmail.com">
        yashaswinigandla5@gmail.com
      </a>
    </p>

  </div>
</section>

<!-- FOOTER -->
<footer>
  © 2026 Yashaswini Gandla | Built with passion and code.
</footer>

</div>
</body>
</html>
