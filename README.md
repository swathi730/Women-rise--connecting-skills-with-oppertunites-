<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#7c3aed">
  <meta name="description" content="WomenRise connects women with free learning, work opportunities, financial knowledge and mentors.">
  <title>WomenRise – Skills to Opportunities</title>
  <link rel="manifest" href="manifest.json">
  <link rel="icon" href="icons/icon-192.png">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="topbar">
    <a class="brand" href="#home" aria-label="WomenRise home"><span class="brand-mark">W</span><span>WomenRise</span></a>
    <button class="menu-btn" id="menuBtn" aria-label="Open menu">☰</button>
    <nav id="nav">
      <a href="#learn">Learn</a><a href="#jobs">Jobs</a><a href="#marketplace">Marketplace</a>
      <a href="#finance">Finance</a><a href="#mentors">Mentors</a><a href="#dashboard">Dashboard</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-copy">
        <span class="eyebrow">SKILLS • OPPORTUNITIES • CONFIDENCE</span>
        <h1>Your skills can create <em>new opportunities.</em></h1>
        <p>Learn useful skills, explore work opportunities, showcase handmade products and build financial confidence — all in one place.</p>
        <div class="hero-actions"><a class="btn primary" href="#learn">Start learning</a><a class="btn light" href="#about">Explore WomenRise</a></div>
        <p class="small-note">A free educational prototype inspired by SDG 1 – No Poverty.</p>
      </div>
      <div class="hero-card">
        <div class="circle">✿</div><h2>Learn. Grow. Rise.</h2>
        <p>Small steps today can open doors tomorrow.</p>
        <div class="mini-stats"><div><b>5</b><span>Free courses</span></div><div><b>6</b><span>Support areas</span></div></div>
      </div>
    </section>

    <section class="section intro" id="about">
      <span class="eyebrow">ABOUT WOMENRISE</span><h2>One simple place for your next step.</h2>
      <p class="lead">WomenRise is a women-focused learning and opportunity platform. It brings together skills, jobs, selling, financial awareness and mentoring.</p>
      <div class="feature-grid">
        <article class="feature"><span>📚</span><h3>Learn new skills</h3><p>Start with beginner-friendly lessons and track your progress.</p></article>
        <article class="feature"><span>💼</span><h3>Explore jobs</h3><p>Discover sample opportunities and prepare to apply.</p></article>
        <article class="feature"><span>🧵</span><h3>Showcase products</h3><p>Display handmade products and local creations.</p></article>
        <article class="feature"><span>💡</span><h3>Money knowledge</h3><p>Understand budgeting, saving and planning.</p></article>
        <article class="feature"><span>🤝</span><h3>Find guidance</h3><p>Learn how mentors can support your goals.</p></article>
        <article class="feature"><span>📈</span><h3>Track progress</h3><p>See your learning activity in one dashboard.</p></article>
      </div>
    </section>

    <section class="section tinted" id="learn">
      <span class="eyebrow">LEARN</span><h2>Free skill courses</h2><p class="lead">Choose a course and mark lessons as completed. Your progress is saved on this device.</p>
      <div class="course-grid" id="courseGrid"></div>
    </section>

    <section class="section" id="jobs">
      <span class="eyebrow">OPPORTUNITIES</span><h2>Explore sample jobs</h2><p class="lead">These are demonstration listings for the project prototype, not verified vacancies.</p>
      <div class="job-list" id="jobList"></div>
    </section>

    <section class="section tinted" id="marketplace">
      <span class="eyebrow">MARKETPLACE</span><h2>Share handmade creations</h2><p class="lead">Add a sample product to see how a simple marketplace could work.</p>
      <form class="product-form" id="productForm">
        <label>Product name<input id="productName" required maxlength="50" placeholder="Example: Handmade notebook"></label>
        <label>Short description<input id="productDesc" required maxlength="100" placeholder="Describe your product"></label>
        <label>Price (₹)<input id="productPrice" type="number" min="1" max="100000" required placeholder="250"></label>
        <button class="btn primary" type="submit">Add product</button>
      </form>
      <div class="product-grid" id="productGrid"></div>
    </section>

    <section class="section" id="finance">
      <span class="eyebrow">FINANCIAL AWARENESS</span><h2>Simple money tips</h2>
      <div class="tip-grid">
        <article class="tip"><b>01</b><h3>Plan a budget</h3><p>Write down money coming in and regular expenses. Review the plan every week.</p></article>
        <article class="tip"><b>02</b><h3>Save regularly</h3><p>When possible, set aside a small amount for future needs and emergencies.</p></article>
        <article class="tip"><b>03</b><h3>Think before spending</h3><p>Compare needs and wants before making a purchase.</p></article>
      </div>
      <p class="notice">Learning content only. This prototype does not provide personal financial advice or handle payments.</p>
    </section>

    <section class="section tinted" id="mentors">
      <span class="eyebrow">MENTOR SUPPORT</span><h2>Guidance makes a difference</h2>
      <p class="lead">A mentor can help you set goals, build confidence and plan your next learning step.</p>
      <div class="mentor-card"><div class="mentor-icon">🤝</div><div><h3>Mentor connection – demo</h3><p>In a live version, this section can connect learners with verified mentors through a safe, moderated process.</p><span class="tag">Prototype feature</span></div></div>
    </section>

    <section class="section dashboard" id="dashboard">
      <span class="eyebrow">YOUR DASHBOARD</span><h2>Your learning overview</h2>
      <div class="profile-box"><label for="userName">Your display name (optional)</label><div class="profile-row"><input id="userName" maxlength="30" placeholder="Enter a name"><button class="btn primary" id="saveName">Save</button></div><p class="small-note">Demo information stays in this browser on this device. Do not enter passwords or sensitive personal information.</p></div>
      <div class="dashboard-grid"><div class="dash-stat"><b id="completedCount">0</b><span>Lessons completed</span></div><div class="dash-stat"><b id="productCount">0</b><span>Products added</span></div><div class="dash-stat"><b id="appliedCount">0</b><span>Sample jobs selected</span></div></div>
      <p id="welcomeText" class="welcome">Keep learning — every step counts!</p>
    </section>
  </main>

  <footer><a class="brand" href="#home"><span class="brand-mark">W</span><span>WomenRise</span></a><p>Connecting Skills with Opportunities</p><p class="small-note">Student prototype • SDG 1: No Poverty • Demo only</p></footer>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <script src="app.js"></script>
</body>
</html>
