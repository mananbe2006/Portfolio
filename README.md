# Portfolio
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>
  
  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
  
  <!-- Bootstrap Icons -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons/font/bootstrap-icons.css" rel="stylesheet">
  
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }
    .hero {
      background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)),
                  url("https://via.placeholder.com/1500x700") center/cover no-repeat;
      color: white;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
    }
    .hero h1 {
      font-size: 3rem;
      font-weight: bold;
    }
    .hero p {
      font-size: 1.3rem;
    }
    .about img {
      max-width: 200px;
      border-radius: 50%;
    }
    .footer {
      background: #222;
      color: #bbb;
      padding: 20px 0;
    }
  </style>
</head>
<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top">
  <div class="container">
    <a class="navbar-brand" href="#">MyPortfolio</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
        <li class="nav-item"><a class="nav-link" href="#skills">Skills</a></li>
        <li class="nav-item"><a class="nav-link" href="#projects">Projects</a></li>
        <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
      </ul>
    </div>
  </div>
</nav>

<!-- Hero Section -->
<section id="home" class="hero">
  <div class="container">
    <h1>Hello, I'm John Doe</h1>
    <p>Aspiring Web Developer & Designer</p>
    <a href="#" class="btn btn-primary btn-lg mt-3">Download Resume</a>
  </div>
</section>

<!-- About Section -->
<section id="about" class="about py-5">
  <div class="container text-center">
    <h2 class="mb-4">About Me</h2>
    <img src="https://via.placeholder.com/200" alt="Profile Picture" class="mb-3">
    <p class="lead">I am a passionate web developer with a background in front-end and back-end technologies. I love creating clean, modern, and responsive websites.</p>
  </div>
</section>

<!-- Skills Section -->
<section id="skills" class="py-5 bg-light">
  <div class="container">
    <h2 class="text-center mb-4">My Skills</h2>
    <div class="row">
      <div class="col-md-6">
        <h5>HTML</h5>
        <div class="progress mb-3">
          <div class="progress-bar bg-success" style="width: 90%;">90%</div>
        </div>
        <h5>CSS</h5>
        <div class="progress mb-3">
          <div class="progress-bar bg-info" style="width: 85%;">85%</div>
        </div>
        <h5>JavaScript</h5>
        <div class="progress mb-3">
          <div class="progress-bar bg-warning" style="width: 75%;">75%</div>
        </div>
      </div>
      <div class="col-md-6">
        <h5>Bootstrap</h5>
        <div class="progress mb-3">
          <div class="progress-bar bg-primary" style="width: 80%;">80%</div>
        </div>
        <h5>Python</h5>
        <div class="progress mb-3">
          <div class="progress-bar bg-danger" style="width: 70%;">70%</div>
        </div>
        <h5>React</h5>
        <div class="progress mb-3">
          <div class="progress-bar bg-secondary" style="width: 60%;">60%</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Projects Section -->
<section id="projects" class="py-5">
  <div class="container">
    <h2 class="text-center mb-4">My Projects</h2>
    <div class="row g-4">
      <!-- Project Card 1 -->
      <div class="col-md-4">
        <div class="card">
          <img src="https://via.placeholder.com/400x250" class="card-img-top" alt="Project 1">
          <div class="card-body">
            <h5 class="card-title">Project One</h5>
            <p class="card-text">A short description about project one.</p>
            <a href="#" class="btn btn-sm btn-primary">Live Demo</a>
            <a href="#" class="btn btn-sm btn-outline-dark">GitHub</a>
          </div>
        </div>
      </div>
      <!-- Project Card 2 -->
      <div class="col-md-4">
        <div class="card">
          <img src="https://via.placeholder.com/400x250" class="card-img-top" alt="Project 2">
          <div class="card-body">
            <h5 class="card-title">Project Two</h5>
            <p class="card-text">A short description about project two.</p>
            <a href="#" class="btn btn-sm btn-primary">Live Demo</a>
            <a href="#" class="btn btn-sm btn-outline-dark">GitHub</a>
          </div>
        </div>
      </div>
      <!-- Project Card 3 -->
      <div class="col-md-4">
        <div class="card">
          <img src="https://via.placeholder.com/400x250" class="card-img-top" alt="Project 3">
          <div class="card-body">
            <h5 class="card-title">Project Three</h5>
            <p class="card-text">A short description about project three.</p>
            <a href="#" class="btn btn-sm btn-primary">Live Demo</a>
            <a href="#" class="btn btn-sm btn-outline-dark">GitHub</a>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Contact Section -->
<section id="contact" class="py-5 bg-light">
  <div class="container">
    <h2 class="text-center mb-4">Contact Me</h2>
    <div class="row">
      <div class="col-md-6">
        <form>
          <div class="mb-3">
            <label class="form-label">Name</label>
            <input type="text" class="form-control" placeholder="Enter your name">
          </div>
          <div class="mb-3">
            <label class="form-label">Email</label>
            <input type="email" class="form-control" placeholder="Enter your email">
          </div>
          <div class="mb-3">
            <label class="form-label">Message</label>
            <textarea class="form-control" rows="4" placeholder="Enter your message"></textarea>
          </div>
          <button type="submit" class="btn btn-primary">Send Message</button>
        </form>
      </div>
      <div class="col-md-6 text-center">
        <p><i class="bi bi-envelope-fill"></i> email@example.com</p>
        <p><i class="bi bi-phone-fill"></i> +91 9876543210</p>
        <div>
          <a href="#" class="text-dark me-3"><i class="bi bi-github fs-3"></i></a>
          <a href="#" class="text-primary me-3"><i class="bi bi-linkedin fs-3"></i></a>
          <a href="#" class="text-danger"><i class="bi bi-instagram fs-3"></i></a>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Footer -->
<footer class="footer text-center">
  <div class="container">
    <p>&copy; 2025 John Doe. All rights reserved.</p>
  </div>
</footer>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
