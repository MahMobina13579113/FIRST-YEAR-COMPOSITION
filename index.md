<style>
  .site-layout {
    display: flex;
    gap: 30px;
    max-width: 1100px;
    margin: 0 auto;
  }
  .site-sidebar {
    width: 220px;
    flex-shrink: 0;
    background: #f6f8fa;
    padding: 20px;
    border-radius: 8px;
    height: fit-content;
  }
  .site-sidebar h3 {
    margin-top: 0;
    font-size: 1.1em;
  }
  .site-sidebar ul {
    list-style: none;
    padding-left: 0;
    margin: 0;
  }
  .site-sidebar li {
    margin-bottom: 10px;
  }
  .site-sidebar a {
    text-decoration: none;
    color: #0969da;
  }
  .site-sidebar a:hover {
    text-decoration: underline;
  }
  .site-content {
    flex: 1;
    min-width: 0;
  }
  @media (max-width: 700px) {
    .site-layout {
      flex-direction: column;
    }
    .site-sidebar {
      width: auto;
    }
  }
</style>

<div class="site-layout">

  <div class="site-sidebar">
    <h3>Navigation</h3>
    <ul>
      <li><a href="#my-classes">Home</a></li>
      <li><a href="#course-introduction-video">Course Video</a></li>
      <li><a href="#courses">Courses</a></li>
      <li><a href="#course-documents">Course Documents</a></li>
    </ul>
  </div>

  <div class="site-content">
    <h1 id="my-classes">My Classes</h1>
    <p>Welcome to my class homepage.</p>

    <h2 id="course-introduction-video">Course Introduction Video</h2>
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

    <h2 id="course-documents">Course Documents</h2>
    <ul>
      <li>
        <a href="https://mahmobina13579113.github.io/FIRST-YEAR-COMPOSITION/ENGL_1143_102_Fall_2026_MWF_10AM_Syllabus.pdf">
          Download the Course Syllabus
        </a>
      </li>
    </ul>
  </div>

</div>

