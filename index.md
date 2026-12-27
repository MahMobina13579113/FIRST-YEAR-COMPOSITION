<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>First-Year Composition</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      display: flex;
      min-height: 100vh;
      color: #24292f;
      background: #ffffff;
    }
    .sidebar {
      width: 250px;
      background: #24292f;
      color: #ffffff;
      padding: 30px 20px;
      position: sticky;
      top: 0;
      height: 100vh;
      flex-shrink: 0;
    }
    .sidebar h2 {
      font-size: 1.2rem;
      margin-bottom: 25px;
      color: #ffffff;
      border-bottom: 1px solid #444c56;
      padding-bottom: 12px;
    }
    .sidebar ul {
      list-style: none;
    }
    .sidebar li {
      margin-bottom: 8px;
    }
    .sidebar a {
      color: #c9d1d9;
      text-decoration: none;
      display: block;
      padding: 8px 12px;
      border-radius: 6px;
      font-size: 0.95rem;
    }
    .sidebar a:hover {
      background: #444c56;
      color: #ffffff;
    }
    .main-content {
      flex: 1;
      padding: 40px 60px;
      max-width: 900px;
    }
    .main-content h1 {
      font-size: 2rem;
      margin-bottom: 15px;
    }
    .main-content h2 {
      font-size: 1.4rem;
      margin-top: 30px;
      margin-bottom: 12px;
      border-bottom: 1px solid #eaecef;
      padding-bottom: 6px;
    }
    .main-content p {
      margin-bottom: 15px;
      line-height: 1.6;
    }
    .main-content ul {
      margin-left: 20px;
      margin-bottom: 15px;
    }
    .main-content li {
      margin-bottom: 6px;
    }
    .main-content iframe {
      max-width: 100%;
      border-radius: 8px;
      margin: 10px 0;
    }
    @media (max-width: 768px) {
      body { flex-direction: column; }
      .sidebar { width: 100%; height: auto; position: static; }
      .main-content { padding: 25px 20px; }
    }
  </style>
</head>
<body>

  <nav class="sidebar">
    <h2>Menu</h2>
    <ul>
      <li><a href="#home">🏠 Home</a></li>
      <li><a href="#video">🎬 Course Video</a></li>
      <li><a href="#courses">📚 Courses</a></li>
      <li><a href="#documents">📄 Course Documents</a></li>
    </ul>
  </nav>

  <main class="main-content">
    <h1 id="home">My Classes</h1>
    <p>Welcome to my class homepage.</p>

    <h2 id="video">Course Introduction Video</h2>
    <iframe width="560" height="315"
      src="https://www.youtube.com/embed/2pavXsCCzR0?start=305"
      title="YouTube video player"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen>
    </iframe>

    <h2 id="courses">Courses</h2>
    <ul>
      <li>Critical Thinking</li>
      <li>Air Pollution</li>
    </ul>

    <h2 id="documents">Course Documents</h2>
    <ul>
      <li>
        <a href="https://mahmobina13579113.github.io/FIRST-YEAR-COMPOSITION/ENGL_1143_102_Fall_2026_MWF_10AM_Syllabus.pdf">
          Download the Course Syllabus
        </a>
      </li>
    </ul>
  </main>

</body>
</html>

