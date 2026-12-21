<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Hassan Muhammad Baba | Portfolio</title><style>

/* GENERAL SETTINGS */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #080d18;
    color: white;
    font-family: Arial, sans-serif;
    line-height: 1.7;
}

/* NAVIGATION */

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 8%;
    background: #101827;
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: #00e5a0;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 18px;
    font-size: 14px;
}

nav a:hover {
    color: #00e5a0;
}

/* HERO SECTION */

.hero {
    min-height: 90vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 50px 20px;
}

.profile-picture {
    width: 190px;
    height: 190px;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid #00e5a0;
    margin-bottom: 25px;
    box-shadow: 0 0 30px rgba(0,229,160,0.3);
}

.badge {
    color: #00e5a0;
    border: 1px solid #00e5a0;
    padding: 8px 18px;
    border-radius: 30px;
    display: inline-block;
    margin-bottom: 15px;
}

.hero h1 {
    font-size: 42px;
    margin: 15px 0;
}

.hero h1 span {
    color: #00e5a0;
}

.hero p {
    color: #b8c2d1;
    max-width: 650px;
    margin: auto;
}

/* BUTTONS */

.btn {
    display: inline-block;
    background: #00e5a0;
    color: #08111b;
    padding: 12px 25px;
    border-radius: 8px;
    margin-top: 25px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.btn:hover {
    background: white;
    transform: translateY(-3px);
}

/* GENERAL SECTIONS */

section:not(.hero) {
    padding: 65px 10%;
    margin: 25px 5%;
    background: #101827;
    border-radius: 15px;
}

h2 {
    color: #00e5a0;
    font-size: 30px;
    margin-bottom: 25px;
}

/* ABOUT */

.about p {
    color: #c4ccd8;
}

/* SKILLS AND PROJECTS */

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}

.card {
    background: #1b2738;
    padding: 25px;
    border-radius: 12px;
    border: 1px solid #29384c;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
    border-color: #00e5a0;
}

.card h3 {
    color: #00e5a0;
    margin-bottom: 10px;
}

.card p {
    color: #b8c2d1;
    font-size: 14px;
}

/* CONTACT */

.contact p {
    color: #c4ccd8;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 30px;
    color: #8995a5;
    font-size: 13px;
}

/* MOBILE RESPONSIVENESS */

@media(max-width: 600px) {

    header {
        flex-direction: column;
        gap: 12px;
    }

    nav a {
        margin: 0 6px;
        font-size: 12px;
    }

    .hero h1 {
        font-size: 30px;
    }

    .profile-picture {
        width: 150px;
        height: 150px;
    }

    section:not(.hero) {
        padding: 45px 7%;
    }
}

</style></head><body><!-- NAVIGATION --><header><div class="logo">HMB.</div>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
</nav>

</header><!-- HOME SECTION --><section class="hero" id="home"><div>

    <!-- YOUR PROFILE PICTURE -->
    <!-- Replace hassan.jpg with your picture filename -->

    <img
        src="hassan.jpg"
        alt="Hassan Muhammad Baba"
        class="profile-picture"
    >

    <br>

    <span class="badge">
        Welcome to my personal portfolio
    </span>

    <h1>
        Hi, I'm <span>Hassan Muhammad Baba</span>
    </h1>

    <p>
        A Computer Science student at Federal University Gashua,
        Nigeria. Passionate about technology, programming,
        web development and digital innovation.
    </p>

    <a href="#about" class="btn">
        Explore My Portfolio
    </a>

</div>

</section><!-- ABOUT SECTION --><section class="about" id="about"><h2>About Me</h2>

<p>
    My name is Hassan Muhammad Baba. I am a Computer Science
    student at Federal University Gashua, Nigeria.

    I have an interest in software development, web technologies
    and learning how technology can solve real-world problems.

    I believe in continuous learning, discipline and personal growth.
</p>

</section><!-- SKILLS SECTION --><section class="skills" id="skills"><h2>My Skills & Interests</h2>

<div class="grid">

    <div class="card">
        <h3>HTML</h3>
        <p>
            Building the structure of modern websites.
        </p>
    </div>

    <div class="card">
        <h3>CSS</h3>
        <p>
            Creating beautiful and responsive website designs.
        </p>
    </div>

    <div class="card">
        <h3>JavaScript</h3>
        <p>
            Learning interactive web development.
        </p>
    </div>

    <div class="card">
        <h3>C++</h3>
        <p>
            Learning programming and problem solving.
        </p>
    </div>

</div>

</section><!-- PROJECTS SECTION --><section class="projects" id="projects"><h2>My Projects</h2>

<div class="grid">

    <div class="card">

        <h3>Personal Portfolio</h3>

        <p>
            My personal website developed using HTML and CSS.
        </p>

    </div>

    <div class="card">

        <h3>Web Development</h3>

        <p>
            Exploring website design and frontend development.
        </p>

    </div>

    <div class="card">

        <h3>Programming</h3>

        <p>
            Practising programming concepts and problem solving.
        </p>

    </div>

</div>

</section><!-- CONTACT SECTION --><section class="contact" id="09063240574"><h2>Contact Me</h2>

<p>
    Thank you for visiting my personal portfolio.
    Feel free to connect with me.
</p>

<!-- Replace with your WhatsApp number -->

<a
    class="btn"
    href="https://wa.me/234YOURNUMBER"
    target="_blank"
>
    Contact Me on WhatsApp
</a>

</section><!-- FOOTER --><footer><p>
    © 2026 Hassan Muhammad Baba.
    All Rights Reserved.
</p>

<p>
    Designed with passion and dedication.
</p>

</footer></body>
</html>
