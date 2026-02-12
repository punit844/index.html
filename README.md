# index.html[index.html](https://github.com/user-attachments/files/25256588/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Awesome Website</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #f4f4f4; color: #333; }
        header { background-color: #4CAF50; color: white; text-align: center; padding: 1em; }
        nav { text-align: center; margin: 1em; }
        nav a { margin: 0 1em; text-decoration: none; color: #4CAF50; font-weight: bold; }
        section { max-width: 800px; margin: 2em auto; padding: 1em; background: white; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        footer { text-align: center; padding: 1em; background-color: #333; color: white; }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to My Website</h1>
        <p>A simple homepage built with HTML and CSS.</p>
    </header>
    
    <nav>
        <a href="#about">About</a>
        <a href="#portfolio">Portfolio</a>
        <a href="#contact">Contact</a>
    </nav>
    
    <section id="about">
        <h2>About Me</h2>
        <p>Hello! I'm [Your Name], a [your profession or hobby]. This is my personal website where I share my thoughts and work.</p>
    </section>
    
    <section id="portfolio">
        <h2>My Portfolio</h2>
        <p>Check out my projects:</p>
        <ul>
            <li><a href="#">Project 1</a> - Description here.</li>
            <li><a href="#">Project 2</a> - Description here.</li>
        </ul>
    </section>
    
    <section id="contact">
        <h2>Contact</h2>
        <p>Email me at: <a href="mailto:your.email@example.com">your.email@example.com</a></p>
        <form action="#" method="post">
            <label for="name">Name:</label><br>
            <input type="text" id="name" name="name"><br><br>
            <label for="message">Message:</label><br>
            <textarea id="message" name="message"></textarea><br><br>
            <input type="submit" value="Send">
        </form>
    </section>
    
    <footer>
        <p>&copy; 2023 My Website. All rights reserved.</p>
    </footer>
</body>
</html>
