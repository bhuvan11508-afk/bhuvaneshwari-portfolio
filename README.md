

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bhuvaneshwari | Portfolio</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}
body{font-family:Arial,sans-serif;background:#fff;color:#111;line-height:1.7}
header{background:#000;color:#fff;padding:20px 8%;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap}
.logo{font-size:22px;font-weight:bold}
nav a{color:#fff;text-decoration:none;margin-left:20px;font-size:14px}
nav a:hover{color:#aaa}
.hero{min-height:85vh;background:#080808;color:white;display:flex;flex-direction:column;justify-content:center;padding:70px 10%}
.hero p{color:#aaa;letter-spacing:3px;text-transform:uppercase}
.hero h1{font-size:clamp(42px,8vw,76px);line-height:1.1;margin:20px 0}
.hero h1 span{color:#aaa}
.hero h3{font-weight:normal;color:#ccc}
.btn{display:inline-block;margin-top:28px;padding:12px 26px;border:1px solid white;color:white;text-decoration:none;width:fit-content}
.btn:hover{background:white;color:black}
section{padding:75px 10%}
.section-title{font-size:32px;margin-bottom:25px}
.about{background:#f4f4f4}
.skills{display:flex;gap:12px;flex-wrap:wrap}
.skills span{border:1px solid #222;padding:10px 20px}
.project{border:1px solid #ddd;padding:25px;margin-top:15px}
.project h3{margin-bottom:8px}
.contact{background:#080808;color:white}
.contact p{color:#ccc}
footer{text-align:center;background:#000;color:#aaa;padding:20px;font-size:13px}
@media(max-width:600px){
header{gap:15px}
nav a{margin:0 10px 0 0}
section{padding:55px 7%}
.hero{padding:60px 7%}
}
</style>
</head>
<body>

<header>
<div class="logo">B.</div>
<nav>
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#skills">Skills</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>
</nav>
</header>

<div class="hero" id="home">
<p>Hello, welcome to my portfolio</p>
<h1>I'm <span>Bhuvaneshwari.</span></h1>
<h3>Aspiring Web Developer | Student | Passionate Learner</h3>
<a class="btn" href="#about">Explore More →</a>
</div>

<section class="about" id="about">
<h2 class="section-title">About Me.</h2>
<p>I'm Bhuvaneshwari, a college student passionate about web development and technology. I'm continuously learning new skills and exploring creative ways to build websites. My goal is to become a skilled web developer.</p>
</section>

<section id="skills">
<h2 class="section-title">My Skills.</h2>
<div class="skills">
<span>HTML</span>
<span>CSS</span>
<span>JavaScript - Learning</span>
<span>Web Design</span>
<span>Communication</span>
</div>
</section>

<section class="about" id="projects">
<h2 class="section-title">My Projects.</h2>
<div class="project">
<h3>Personal Portfolio Website</h3>
<p>A simple personal website created to showcase my profile, learning journey and web development interests.</p>
</div>
</section>

<section class="contact" id="contact">
<h2 class="section-title">Let's Connect.</h2>
<p>Thank you for visiting my portfolio!</p>
<p>GitHub: github.com/bhuvan11508-afk</p>
<p>Email: Add your email address here</p>
</section>

<footer>
© 2026 Bhuvaneshwari. All rights reserved.
</footer>

</body>
</html>
