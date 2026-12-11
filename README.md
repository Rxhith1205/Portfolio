# Ex01 Portfolio
## Date: 08/12/2026

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
### Index.html
```.html


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ROHITH - Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background-color: #f8f5fc;
            color: #302744;
        }

        header {
            background: linear-gradient(135deg, #302044, #76528f);
            color: white;
            text-align: center;
            padding: 75px 20px;
        }

        header h1 {
            font-size: 42px;
            margin-bottom: 10px;
        }

        header h3 {
            color: #e8c9f5;
            margin-bottom: 12px;
        }

        nav {
            background-color: #241832;
            padding: 18px;
            text-align: center;
            position: sticky;
            top: 0;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: 500;
            transition: 0.3s;
        }

        nav a:hover {
            color: #e8a8d5;
        }

        section {
            background-color: white;
            margin: 30px auto;
            padding: 35px;
            width: 85%;
            max-width: 1000px;
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(48, 32, 68, 0.08);
        }

        h2 {
            color: #76528f;
            margin-bottom: 20px;
            border-bottom: 2px solid #e8c9f5;
            padding-bottom: 10px;
        }

        section p {
            line-height: 1.8;
        }

        ul {
            padding-left: 25px;
            line-height: 2;
        }

        .project {
            background-color: #f3edf8;
            padding: 20px;
            margin: 15px 0;
            border-radius: 10px;
            transition: 0.3s;
        }

        .project:hover {
            transform: translateY(-5px);
            background-color: #eadcf4;
        }

        .project h3 {
            color: #68427f;
            margin-bottom: 8px;
        }

        footer {
            background-color: #241832;
            color: white;
            text-align: center;
            padding: 22px;
            margin-top: 40px;
        }

        footer p {
            color: #e8c9f5;
        }

        a {
            transition: 0.3s;
        }

        @media (max-width: 600px) {
            header h1 {
                font-size: 32px;
            }

            nav a {
                display: inline-block;
                margin: 8px;
            }

            section {
                width: 92%;
                padding: 22px;
            }
        }
    </style>
</head>

<body>

    <header>
        <h1>ROHITH</h1>
        <h3>Engineering Student | Technology Enthusiast</h3>
        <p>Exploring Technology, Creativity and Innovation</p>
    </header>

    <nav>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#experience">Experience</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>

    <section id="about">
        <h2>About Me</h2>
        <p>
            Hello! I am ROHITH, an engineering student at
            Saveetha Engineering College. I am passionate about
            technology, innovation and continuous learning.
            I enjoy exploring new technologies, researching
            interesting topics, reading books and discovering
            the world of literature. I also love working on
            creative ideas, collaborating with people and
            learning new skills.
        </p>
    </section>

    <section id="education">
        <h2>Education</h2>

        <h3>Engineering</h3>
        <p>Saveetha Engineering College</p>
        <p>Interested in technology, computing and emerging innovations.</p>
    </section>

    <section id="skills">
        <h2>My Skills & Interests</h2>

        <ul>
            <li>Cloud Computing</li>
            <li>Artificial Intelligence</li>
            <li>Python Programming</li>
            <li>HTML and CSS</li>
            <li>Technology and Research</li>
            <li>Communication Skills</li>
            <li>Leadership and Teamwork</li>
            <li>Event Management</li>
            <li>Creative Thinking</li>
        </ul>
    </section>

    <section id="experience">
        <h2>Leadership & Experience</h2>

        <div class="project">
            <h3>Event Management Lead</h3>
            <p>AWS Student Builder Group - Saveetha Engineering College</p>
            <p>
                Responsible for organizing and coordinating events,
                managing teams and creating opportunities for students
                to learn and explore cloud technologies.
            </p>
        </div>

        <div class="project">
            <h3>Workshop Organizer</h3>
            <p>AWS Cloud Computing Workshops</p>
            <p>
                Involved in organizing beginner-friendly cloud
                computing workshops and hands-on learning sessions
                to introduce students to AWS technologies.
            </p>
        </div>
    </section>

    <section id="projects">
        <h2>My Projects & Ideas</h2>

        <div class="project">
            <h3>Meme Pulse</h3>
            <p>
                A hackathon concept focused on analyzing brand
                sentiment through memes, text and audience interactions.
            </p>
        </div>

        <div class="project">
            <h3>Cloud Computing Workshops</h3>
            <p>
                Organized learning sessions introducing students
                to cloud computing concepts and practical demonstrations.
            </p>
        </div>
    </section>

    <section id="contact">
        <h2>Contact Me</h2>

        <p>Email: Your Email Address</p>
        <p>LinkedIn: Your LinkedIn Profile</p>
        <p>GitHub: Your GitHub Profile</p>
    </section>

    <footer>
        <p>&copy; 2026 ROHITH | All Rights Reserved</p>
        <p>Designed with creativity and curiosity.</p>
    </footer>

</body>
</html>


```

## OUTPUT
<img width="1744" height="901" alt="Rohith Hariharan M Portfolio Website" src="https://github.com/user-attachments/assets/1fd92ce9-a5b8-48d7-a0b2-29b124e02b74" />



## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
