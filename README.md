# Final.github.io
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mahesh Kumar | Portfolio</title>
  <style>
    :root {
      --bg-color: #f8f9fc;
      --surface-color: #ffffff;
      --text-color: #1e293b;
      --muted-text: #475569;
      --primary: #6366f1;
      --primary-hover: #4f46e5;
      --border-color: #e2e8f0;
      --tag-bg: #eef2ff;
      --tag-text: #4338ca;
    }

    body.dark-mode {
      --bg-color: #0f172a;
      --surface-color: #1e293b;
      --text-color: #f1f5f9;
      --muted-text: #94a3b8;
      --primary: #818cf8;
      --primary-hover: #6366f1;
      --border-color: #334155;
      --tag-bg: #312e81;
      --tag-text: #c7d2fe;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-color);
      line-height: 1.6;
      transition: background-color 0.3s, color 0.3s;
    }

    header {
      background-color: var(--surface-color);
      border-bottom: 1px solid var(--border-color);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .nav-container {
      max-width: 1000px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
    }

    .logo {
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--primary);
      text-decoration: none;
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 1rem;
    }

    nav a {
      text-decoration: none;
      color: var(--text-color);
      font-weight: 500;
      padding: 0.4rem 0.6rem;
      border-radius: 6px;
    }

    nav a:hover {
      color: var(--primary);
    }

    .theme-btn {
      background-color: var(--primary);
      color: #ffffff;
      border: none;
      padding: 0.5rem 0.9rem;
      border-radius: 6px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      min-height: 40px;
    }

    .theme-btn:hover {
      background-color: var(--primary-hover);
    }

    main {
      max-width: 1000px;
      margin: 0 auto;
      padding: 2rem 1.5rem;
    }

    section {
      margin-bottom: 3.5rem;
    }

    h1 {
      font-size: 2.25rem;
      margin-bottom: 0.5rem;
    }

    h2 {
      font-size: 1.5rem;
      margin-bottom: 1rem;
      border-bottom: 2px solid var(--primary);
      display: inline-block;
      padding-bottom: 0.25rem;
    }

    p {
      color: var(--muted-text);
      margin-bottom: 1rem;
    }

    .about-card {
      background-color: var(--surface-color);
      padding: 2rem;
      border-radius: 12px;
      border: 1px solid var(--border-color);
    }

    .subtitle {
      font-size: 1.1rem;
      font-weight: 600;
      color: var(--primary);
      margin-bottom: 1rem;
    }

    .action-links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-top: 1.5rem;
    }

    .btn {
      display: inline-block;
      padding: 0.65rem 1.2rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      text-align: center;
      min-height: 44px;
    }

    .btn-primary {
      background-color: var(--primary);
      color: #ffffff;
    }

    .btn-primary:hover {
      background-color: var(--primary-hover);
    }

    .btn-outline {
      border: 1px solid var(--border-color);
      color: var(--text-color);
      background-color: transparent;
    }

    .btn-outline:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    .filter-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.5rem;
    }

    .filter-btn {
      padding: 0.5rem 1rem;
      border: 1px solid var(--border-color);
      background-color: var(--surface-color);
      color: var(--text-color);
      border-radius: 20px;
      cursor: pointer;
      font-weight: 500;
      min-height: 40px;
    }

    .filter-btn.active,
    .filter-btn:hover {
      background-color: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
    }

    .project-card {
      background-color: var(--surface-color);
      border: 1px solid var(--border-color);
      border-radius: 12px;
      padding: 1.5rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .project-card h3 {
      margin-bottom: 0.5rem;
      font-size: 1.2rem;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      margin: 0.75rem 0 1rem;
    }

    .tag {
      background-color: var(--tag-bg);
      color: var(--tag-text);
      font-size: 0.8rem;
      font-weight: 600;
      padding: 0.25rem 0.6rem;
      border-radius: 6px;
    }

    .project-links a {
      color: var(--primary);
      font-weight: 600;
      text-decoration: none;
      margin-right: 1rem;
      font-size: 0.9rem;
    }

    .project-links a:hover {
      text-decoration: underline;
    }

    footer {
      text-align: center;
      padding: 2rem 1.5rem;
      border-top: 1px solid var(--border-color);
      color: var(--muted-text);
      font-size: 0.9rem;
    }

    footer a {
      color: var(--primary);
      text-decoration: none;
    }

    @media (max-width: 600px) {
      h1 {
        font-size: 1.75rem;
      }
      .nav-container {
        flex-direction: column;
        align-items: flex-start;
      }
      .action-links .btn {
        width: 100%;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="nav-container">
      <a href="#" class="logo">Mahesh Kumar</a>
      <nav>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#source">Source Code</a>
        <button id="darkModeToggle" class="theme-btn" onclick="toggleDarkMode()">Dark Mode</button>
      </nav>
    </div>
  </header>

  <main>
    <section id="about">
      <div class="about-card">
        <h1>Hi, I'm Mahesh Kumar</h1>
        <p class="subtitle">BBA in Business Administration &amp; Information Systems Candidate | Pacific States University</p>
        <p>
          I am a third-year student based in Los Angeles with a strong interest in bridging business strategy,
          data analysis, and digital marketing. Certified in Google Ads (Search, Display, Video, Measurement, and Shopping),
          I enjoy solving operational problems using structured algorithms, Python, and data-driven marketing strategies.
        </p>

        <div class="action-links">
          <a href="Mahesh_Kumar_Resume.pdf" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
            View My Résumé
          </a>
          <a href="https://www.linkedin.com" target="_blank" rel="noopener noreferrer" class="btn btn-outline">
            LinkedIn Profile
          </a>
          <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="btn btn-outline">
            GitHub Profile
          </a>
        </div>
      </div>
    </section>

    <section id="projects">
      <h2>Projects</h2>
      <p>Filter projects by category to explore my coursework and technical work:</p>

      <div class="filter-controls" role="group" aria-label="Filter projects">
        <button class="filter-btn active" onclick="filterProjects('all', this)">All Projects</button>
        <button class="filter-btn" onclick="filterProjects('algorithms', this)">Algorithms &amp; Python</button>
        <button class="filter-btn" onclick="filterProjects('marketing', this)">Digital Marketing</button>
      </div>

      <div class="projects-grid">
        <article class="project-card" data-category="algorithms">
          <div>
            <h3>Retail Daily Sales Summary Algorithm</h3>
            <p>
              <strong>What it does:</strong> Automates end-of-day store reporting by calculating total sales,
              average transaction value, highest purchase, and transactions over $100.
            </p>
            <p>
              <strong>My Contribution:</strong> Designed the step-by-step pseudocode, flowchart, and edge-case
              test suite to replace manual spreadsheet processing.
            </p>
            <div class="tags">
              <span class="tag">Pseudocode</span>
              <span class="tag">Algorithm Design</span>
              <span class="tag">Linear Iteration</span>
            </div>
          </div>
          <div class="project-links">
            <a href="https://github.com" target="_blank" rel="noopener noreferrer">
              View Repository &rarr;
            </a>
          </div>
        </article>

        <article class="project-card" data-category="algorithms">
          <div>
            <h3>Inventory Lookup &amp; Search Efficiency Analysis</h3>
            <p>
              <strong>What it does:</strong> Compares Linear Search and Binary Search performance across
              unsorted transaction logs and sorted inventory databases.
            </p>
            <p>
              <strong>My Contribution:</strong> Traced search intervals, evaluated O(n) vs. O(log n) scaling,
              and authored technical lookup recommendations.
            </p>
            <div class="tags">
              <span class="tag">Binary Search</span>
              <span class="tag">Big-O Complexity</span>
              <span class="tag">Data Structures</span>
            </div>
          </div>
          <div class="project-links">
            <a href="https://github.com" target="_blank" rel="noopener noreferrer">
              View Repository &rarr;
            </a>
          </div>
        </article>

        <article class="project-card" data-category="marketing">
          <div>
            <h3>Paid Ad Budget &amp; Landing-Page Optimization Brief</h3>
            <p>
              <strong>What it does:</strong> Evaluates whether to reallocate a $3,000 monthly ad budget from
              Paid Social to Paid Search or run a landing-page conversion test first.
            </p>
            <p>
              <strong>My Contribution:</strong> Modeled conversion scenarios, defined KPIs, and created an
              executive briefing with risk mitigation steps.
            </p>
            <div class="tags">
              <span class="tag">Google Ads</span>
              <span class="tag">Conversion Analysis</span>
              <span class="tag">Marketing Strategy</span>
            </div>
          </div>
          <div class="project-links">
            <a href="https://github.com" target="_blank" rel="noopener noreferrer">
              View Repository &rarr;
            </a>
          </div>
        </article>
      </div>
    </section>

    <section id="source">
      <h2>Source Code</h2>
      <p>
        This website is built using semantic HTML5, responsive CSS, and vanilla JavaScript.
        You can view the full source code and deployment setup in my GitHub repository:
      </p>
      <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="btn btn-outline">
        View Website Source Code on GitHub
      </a>
    </section>
  </main>

  <footer>
    <p>
      &copy; 2026 Mahesh Kumar &bull; Los Angeles, CA &bull;
      <a href="mailto:maheshkumar.usa06@gmail.com">maheshkumar.usa06@gmail.com</a>
    </p>
  </footer>

  <script>
    function filterProjects(category, clickedButton) {
      const cards = document.querySelectorAll('.project-card');
      const buttons = document.querySelectorAll('.filter-btn');

      for (let i = 0; i < buttons.length; i++) {
        buttons[i].classList.remove('active');
      }
      clickedButton.classList.add('active');

      for (let i = 0; i < cards.length; i++) {
        const cardCategory = cards[i].getAttribute('data-category');
        if (category === 'all' || cardCategory === category) {
          cards[i].style.display = 'flex';
        } else {
          cards[i].style.display = 'none';
        }
      }
    }

    function toggleDarkMode() {
      const body = document.body;
      const toggleBtn = document.getElementById('darkModeToggle');

      body.classList.toggle('dark-mode');

      if (body.classList.contains('dark-mode')) {
        toggleBtn.textContent = 'Light Mode';
      } else {
        toggleBtn.textContent = 'Dark Mode';
      }
    }
  </script>

</body>
</html>
