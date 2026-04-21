# Web-development-labsheet-6
Developing Static Web Pages using HTML, CSS, and JavaScript

1. Create a basic HTML webpage with proper structure.
2. Design a webpage using heading, paragraph, and formatting tags.
3. Create a webpage using ordered and unordered lists.
4. Design a webpage to insert and display images.
5. Create a webpage using hyperlinks (anchor tags).
6. Design a webpage using tables to display data.
7. Create a simple webpage layout using HTML elements.
8. Apply inline CSS to style a webpage.
9. Apply internal CSS to format webpage elements.
10. Apply external CSS to design a webpage.
11. Design a webpage using CSS colors, fonts, and backgrounds.
12. Create a webpage using CSS box model (margin, padding, border).
13. Design a responsive webpage using CSS width and alignment.
14. Create a webpage with a navigation menu using CSS.
15. Write a JavaScript program to display output using alert().
16. Write a JavaScript program to change text content on button click.
17. Write a JavaScript program to validate a simple form.
18. Write a JavaScript program to change background color dynamically.
19. Create a webpage combining HTML, CSS, and JavaScript.
20. Design a complete static website with multiple pages (mini project).

answers 

1.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Basic Webpage</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            text-align: center;
            margin: 0;
            padding: 0;
        }
        header, footer {
            background-color: #333;
            color: white;
            padding: 15px;
        }
        main {
            padding: 30px;
        }
        button {
            padding: 10px 18px;
            border: none;
            background-color: #007bff;
            color: white;
            cursor: pointer;
            border-radius: 5px;
        }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to My Basic Webpage</h1>
    </header>

    <main>
        <p>This is a simple HTML webpage with proper structure.</p>
        <button onclick="showMessage()">Click Me</button>
    </main>

    <footer>
        <p>&copy; 2026 MCA Lab Sheet</p>
    </footer>

    <script>
        function showMessage() {
            alert("This is a basic structured webpage!");
        }
    </script>
</body>
</html>

2.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formatting Tags</title>
    <style>
        body {
            font-family: Verdana, sans-serif;
            background: #eef2f7;
            padding: 20px;
            line-height: 1.8;
        }
        .container {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 8px gray;
        }
        h1, h2 {
            color: darkblue;
        }
        button {
            margin-top: 15px;
            padding: 10px 15px;
            background: green;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }
        #msg {
            margin-top: 10px;
            color: maroon;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Main Heading</h1>
        <h2>Sub Heading</h2>
        <p>This is a <b>bold</b> text.</p>
        <p>This is an <i>italic</i> text.</p>
        <p>This is an <u>underlined</u> text.</p>
        <p>This is <mark>highlighted</mark> text.</p>
        <p>This is <strong>important</strong> text.</p>
        <p>This is <em>emphasized</em> text.</p>

        <button onclick="changeText()">Show Message</button>
        <p id="msg"></p>
    </div>

    <script>
        function changeText() {
            document.getElementById("msg").innerHTML = "Formatting tags help make the webpage more attractive and meaningful.";
        }
    </script>
</body>
</html>

3.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lists in HTML</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f0fff0;
            padding: 20px;
        }
        .box {
            background: white;
            width: 60%;
            margin: auto;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px lightgray;
        }
        h2 {
            color: darkgreen;
        }
        button {
            padding: 10px 15px;
            background: teal;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        #count {
            margin-top: 10px;
            font-weight: bold;
            color: darkred;
        }
    </style>
</head>
<body>
    <div class="box">
        <h2>Ordered List</h2>
        <ol id="orderedList">
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ol>

        <h2>Unordered List</h2>
        <ul id="unorderedList">
            <li>Web Browser</li>
            <li>Text Editor</li>
            <li>Internet</li>
        </ul>

        <button onclick="countItems()">Count Total Items</button>
        <p id="count"></p>
    </div>

    <script>
        function countItems() {
            let olCount = document.querySelectorAll("#orderedList li").length;
            let ulCount = document.querySelectorAll("#unorderedList li").length;
            document.getElementById("count").innerHTML = "Total list items: " + (olCount + ulCount);
        }
    </script>
</body>
</html>

4.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Display Images</title>
    <style>
        body {
            font-family: Arial;
            background: #fff8dc;
            text-align: center;
            padding: 20px;
        }
        img {
            width: 300px;
            height: 200px;
            border: 4px solid #333;
            border-radius: 10px;
            margin-top: 20px;
        }
        button {
            margin-top: 20px;
            padding: 10px 18px;
            background: orange;
            border: none;
            color: white;
            border-radius: 6px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Image Display Webpage</h1>
    <p>Below is a sample image:</p>
    <img id="myImage" src="https://via.placeholder.com/300x200" alt="Sample Image">

    <br>
    <button onclick="changeImage()">Change Image</button>

    <script>
        function changeImage() {
            document.getElementById("myImage").src = "https://via.placeholder.com/300x200/87CEEB/000000?text=New+Image";
        }
    </script>
</body>
</html>

5.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hyperlinks</title>
    <style>
        body {
            font-family: Arial;
            background-color: #f9f9f9;
            text-align: center;
            padding: 40px;
        }
        a {
            display: block;
            margin: 15px;
            font-size: 20px;
            text-decoration: none;
            color: blue;
        }
        a:hover {
            color: red;
        }
        button {
            padding: 10px 15px;
            background: purple;
            color: white;
            border: none;
            border-radius: 5px;
        }
        #info {
            margin-top: 15px;
            color: green;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <h1>Hyperlink Example</h1>
    <a href="https://www.google.com" target="_blank">Visit Google</a>
    <a href="https://www.wikipedia.org" target="_blank">Visit Wikipedia</a>
    <a href="https://www.github.com" target="_blank">Visit GitHub</a>

    <button onclick="showLinks()">Show Total Links</button>
    <p id="info"></p>

    <script>
        function showLinks() {
            let totalLinks = document.querySelectorAll("a").length;
            document.getElementById("info").innerHTML = "Total hyperlinks on this page: " + totalLinks;
        }
    </script>
</body>
</html>

6.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Table Example</title>
    <style>
        body {
            font-family: Arial;
            background: #eef;
            text-align: center;
            padding: 20px;
        }
        table {
            margin: auto;
            border-collapse: collapse;
            width: 70%;
            background: white;
        }
        th, td {
            border: 1px solid black;
            padding: 12px;
        }
        th {
            background: navy;
            color: white;
        }
        button {
            margin-top: 20px;
            padding: 10px 15px;
            background: darkgreen;
            color: white;
            border: none;
            border-radius: 5px;
        }
        #result {
            margin-top: 10px;
            color: darkred;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <h1>Student Data Table</h1>

    <table id="studentTable">
        <tr>
            <th>Roll No</th>
            <th>Name</th>
            <th>Course</th>
        </tr>
        <tr>
            <td>101</td>
            <td>Aman</td>
            <td>MCA</td>
        </tr>
        <tr>
            <td>102</td>
            <td>Priya</td>
            <td>MCA</td>
        </tr>
        <tr>
            <td>103</td>
            <td>Rahul</td>
            <td>MCA</td>
        </tr>
    </table>

    <button onclick="countRows()">Count Students</button>
    <p id="result"></p>

    <script>
        function countRows() {
            let rows = document.querySelectorAll("#studentTable tr").length - 1;
            document.getElementById("result").innerHTML = "Total students: " + rows;
        }
    </script>
</body>
</html>

7.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Layout</title>
    <style>
        body {
            margin: 0;
            font-family: Arial;
        }
        header, footer {
            background: #222;
            color: white;
            text-align: center;
            padding: 15px;
        }
        nav {
            background: #444;
            color: white;
            text-align: center;
            padding: 10px;
        }
        section {
            padding: 20px;
            min-height: 250px;
            background: #f5f5f5;
        }
        button {
            padding: 10px 15px;
            background: crimson;
            color: white;
            border: none;
            border-radius: 5px;
        }
        #demo {
            margin-top: 12px;
            font-weight: bold;
            color: blue;
        }
    </style>
</head>
<body>
    <header>
        <h1>My Website Header</h1>
    </header>

    <nav>
        Home | About | Contact
    </nav>

    <section>
        <h2>Main Content Section</h2>
        <p>This is a simple webpage layout using semantic HTML elements.</p>
        <button onclick="displayText()">Click Here</button>
        <p id="demo"></p>
    </section>

    <footer>
        <p>Website Footer</p>
    </footer>

    <script>
        function displayText() {
            document.getElementById("demo").innerHTML = "You clicked the button inside the webpage layout.";
        }
    </script>
</body>
</html>

8.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inline CSS</title>
</head>
<body style="font-family: Arial; background-color: #f0f8ff; text-align: center; padding: 30px;">

    <h1 style="color: darkblue;">Inline CSS Example</h1>
    <p style="font-size: 20px; color: green;">This webpage is styled using inline CSS.</p>

    <button style="padding: 10px 15px; background-color: orange; color: white; border: none; border-radius: 5px;"
            onclick="document.getElementById('msg').innerHTML='Inline CSS is applied directly inside HTML tags.'">
        Click Me
    </button>

    <p id="msg" style="margin-top: 15px; font-weight: bold; color: red;"></p>

    <script>
        console.log("Inline CSS example loaded successfully.");
    </script>
</body>
</html>

9.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Internal CSS</title>
    <style>
        body {
            font-family: Georgia, serif;
            background-color: #faf0e6;
            text-align: center;
            padding: 20px;
        }
        h1 {
            color: darkred;
        }
        p {
            color: #333;
            font-size: 18px;
        }
        button {
            padding: 10px 15px;
            background: darkblue;
            color: white;
            border: none;
            border-radius: 5px;
        }
        #output {
            margin-top: 15px;
            color: green;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <h1>Internal CSS Example</h1>
    <p>This webpage uses internal CSS in the style tag.</p>
    <button onclick="showText()">Show Message</button>
    <p id="output"></p>

    <script>
        function showText() {
            document.getElementById("output").innerHTML = "Internal CSS is written inside the &lt;style&gt; tag in the head section.";
        }
    </script>
</body>
</html>

10.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>External CSS</title>
    <link rel="stylesheet" href="style10.css">
</head>
<body>
    <div class="container">
        <h1>External CSS Example</h1>
        <p>This page is styled using an external CSS file.</p>
        <button onclick="showMessage()">Click Here</button>
        <p id="msg"></p>
    </div>

    <script>
        function showMessage() {
            document.getElementById("msg").innerHTML = "External CSS is stored in a separate .css file.";
        }
    </script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    background: #e6f7ff;
    text-align: center;
    padding: 30px;
}

.container {
    background: white;
    width: 60%;
    margin: auto;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 0 10px gray;
}

h1 {
    color: navy;
}

button {
    padding: 10px 15px;
    background: teal;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

#msg {
    margin-top: 15px;
    color: darkred;
    font-weight: bold;
}

11.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Colors Fonts Backgrounds</title>
    <style>
        body {
            font-family: 'Trebuchet MS', sans-serif;
            background: linear-gradient(to right, #ffecd2, #fcb69f);
            text-align: center;
            padding: 40px;
        }
        .box {
            background-color: rgba(255,255,255,0.85);
            padding: 25px;
            border-radius: 10px;
            width: 60%;
            margin: auto;
        }
        h1 {
            color: darkmagenta;
            font-size: 36px;
        }
        p {
            color: #444;
            font-size: 20px;
        }
        button {
            background: darkorange;
            color: white;
            border: none;
            padding: 10px 18px;
            border-radius: 6px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <div class="box">
        <h1>CSS Design Example</h1>
        <p>This webpage demonstrates colors, fonts, and backgrounds using CSS.</p>
        <button onclick="document.body.style.background='lightblue'">Change Background</button>
    </div>

    <script>
        console.log("CSS colors, fonts and background example loaded.");
    </script>
</body>
</html>

12.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Box Model</title>
    <style>
        body {
            font-family: Arial;
            background: #f3f3f3;
            text-align: center;
            padding: 30px;
        }
        .box {
            width: 300px;
            margin: 30px auto;
            padding: 25px;
            border: 5px solid darkblue;
            background: white;
            border-radius: 8px;
        }
        button {
            padding: 10px 15px;
            background: darkgreen;
            color: white;
            border: none;
            border-radius: 5px;
        }
        #info {
            margin-top: 10px;
            font-weight: bold;
            color: maroon;
        }
    </style>
</head>
<body>
    <h1>CSS Box Model Example</h1>
    <div class="box">
        This box has margin, padding, and border properties.
    </div>
    <button onclick="showInfo()">Explain Box Model</button>
    <p id="info"></p>

    <script>
        function showInfo() {
            document.getElementById("info").innerHTML = "Box Model includes content, padding, border, and margin.";
        }
    </script>
</body>
</html>

13.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Webpage</title>
    <style>
        body {
            margin: 0;
            font-family: Arial;
            background: #eef;
        }
        .container {
            width: 80%;
            margin: auto;
            text-align: center;
            background: white;
            padding: 20px;
            margin-top: 30px;
            border-radius: 10px;
        }
        img {
            max-width: 100%;
            height: auto;
            border-radius: 8px;
        }
        button {
            padding: 10px 15px;
            background: #ff5722;
            color: white;
            border: none;
            border-radius: 5px;
            margin-top: 15px;
        }
        @media screen and (max-width: 768px) {
            .container {
                width: 95%;
            }
            h1 {
                font-size: 24px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Responsive Webpage</h1>
        <p>This webpage adjusts according to screen size.</p>
        <img src="https://via.placeholder.com/600x250" alt="Responsive Image">
        <br>
        <button onclick="showScreenWidth()">Check Screen Width</button>
        <p id="result"></p>
    </div>

    <script>
        function showScreenWidth() {
            document.getElementById("result").innerHTML = "Screen width is: " + window.innerWidth + "px";
        }
    </script>
</body>
</html>

14.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Navigation Menu</title>
    <style>
        body {
            font-family: Arial;
            margin: 0;
        }
        ul {
            list-style-type: none;
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #333;
        }
        li {
            float: left;
        }
        li a {
            display: block;
            color: white;
            text-align: center;
            padding: 14px 20px;
            text-decoration: none;
        }
        li a:hover {
            background-color: #111;
        }
        .content {
            padding: 20px;
            text-align: center;
        }
        button {
            padding: 10px 15px;
            background: darkcyan;
            color: white;
            border: none;
            border-radius: 5px;
        }
    </style>
</head>
<body>

    <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Services</a></li>
        <li><a href="#">Contact</a></li>
    </ul>

    <div class="content">
        <h1>Navigation Menu Example</h1>
        <p>This webpage uses CSS to create a horizontal navigation menu.</p>
        <button onclick="showMenuMessage()">Click Here</button>
        <p id="msg"></p>
    </div>

    <script>
        function showMenuMessage() {
            document.getElementById("msg").innerHTML = "Navigation menus help users move between webpage sections.";
        }
    </script>
</body>
</html>

15.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alert Example</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #fff0f5;
            padding: 40px;
        }
        button {
            padding: 12px 20px;
            background: crimson;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>JavaScript Alert Example</h1>
    <p>Click the button below to see an alert message.</p>
    <button onclick="showAlert()">Show Alert</button>

    <script>
        function showAlert() {
            alert("Hello! This is a JavaScript alert box.");
        }
    </script>
</body>
</html>

16.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Change Text</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #f0fff0;
            padding: 40px;
        }
        #text {
            font-size: 24px;
            color: darkblue;
        }
        button {
            padding: 10px 18px;
            background: green;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Text Change Example</h1>
    <p id="text">Original Text</p>
    <button onclick="changeText()">Change Text</button>

    <script>
        function changeText() {
            document.getElementById("text").innerHTML = "Text has been changed successfully!";
        }
    </script>
</body>
</html>

17.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Validation</title>
    <style>
        body {
            font-family: Arial;
            background: #eef;
            padding: 30px;
        }
        .form-box {
            width: 350px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 8px gray;
        }
        input {
            width: 100%;
            padding: 10px;
            margin-top: 10px;
            margin-bottom: 10px;
        }
        button {
            width: 100%;
            padding: 10px;
            background: navy;
            color: white;
            border: none;
            border-radius: 5px;
        }
        #error {
            color: red;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="form-box">
        <h2>Simple Form Validation</h2>
        <form onsubmit="return validateForm()">
            <input type="text" id="name" placeholder="Enter your name">
            <input type="email" id="email" placeholder="Enter your email">
            <button type="submit">Submit</button>
        </form>
        <p id="error"></p>
    </div>

    <script>
        function validateForm() {
            let name = document.getElementById("name").value.trim();
            let email = document.getElementById("email").value.trim();

            if (name === "" || email === "") {
                document.getElementById("error").innerHTML = "All fields are required.";
                return false;
            }

            document.getElementById("error").style.color = "green";
            document.getElementById("error").innerHTML = "Form submitted successfully!";
            return false;
        }
    </script>
</body>
</html>

18.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dynamic Background Color</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            padding: 50px;
            transition: background-color 0.5s ease;
        }
        button {
            padding: 12px 20px;
            margin: 10px;
            border: none;
            border-radius: 5px;
            color: white;
            cursor: pointer;
        }
        .red { background: red; }
        .green { background: green; }
        .blue { background: blue; }
        .yellow { background: orange; }
    </style>
</head>
<body>
    <h1>Change Background Color</h1>
    <p>Click any button to change the background color.</p>

    <button class="red" onclick="changeColor('red')">Red</button>
    <button class="green" onclick="changeColor('green')">Green</button>
    <button class="blue" onclick="changeColor('lightblue')">Blue</button>
    <button class="yellow" onclick="changeColor('yellow')">Yellow</button>

    <script>
        function changeColor(color) {
            document.body.style.backgroundColor = color;
        }
    </script>
</body>
</html>

19.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML CSS JavaScript Combined</title>
    <style>
        body {
            font-family: Arial;
            background: linear-gradient(to right, #dfe9f3, #ffffff);
            text-align: center;
            padding: 40px;
        }
        .card {
            width: 400px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 0 10px gray;
        }
        button {
            padding: 10px 18px;
            background: #0077cc;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        #output {
            margin-top: 15px;
            font-weight: bold;
            color: darkgreen;
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>Combined Webpage</h1>
        <p>This webpage uses HTML for structure, CSS for style, and JavaScript for interactivity.</p>
        <button onclick="showOutput()">Click Me</button>
        <p id="output"></p>
    </div>

    <script>
        function showOutput() {
            document.getElementById("output").innerHTML = "This is the result of combining HTML, CSS, and JavaScript!";
        }
    </script>
</body>
</html>

20.index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mini Website - Home</title>
    <link rel="stylesheet" href="style20.css">
</head>
<body>
    <header>
        <h1>My Mini Website</h1>
        <nav>
            <a href="index.html">Home</a>
            <a href="about.html">About</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <section class="content">
        <h2>Home Page</h2>
        <p>Welcome to the home page of the mini static website.</p>
        <button onclick="showWelcome()">Click Me</button>
        <p id="msg"></p>
    </section>

    <footer>
        <p>&copy; 2026 Mini Website</p>
    </footer>

    <script>
        function showWelcome() {
            document.getElementById("msg").innerHTML = "Welcome to the Home Page!";
        }
    </script>
</body>
</html>
about.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mini Website - About</title>
    <link rel="stylesheet" href="style20.css">
</head>
<body>
    <header>
        <h1>My Mini Website</h1>
        <nav>
            <a href="index.html">Home</a>
            <a href="about.html">About</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <section class="content">
        <h2>About Page</h2>
        <p>This website is created as a mini project for MCA Lab Sheet-06.</p>
        <button onclick="aboutMsg()">Click Me</button>
        <p id="aboutText"></p>
    </section>

    <footer>
        <p>&copy; 2026 Mini Website</p>
    </footer>

    <script>
        function aboutMsg() {
            document.getElementById("aboutText").innerHTML = "This page gives information about the website.";
        }
    </script>
</body>
</html>
contact.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mini Website - Contact</title>
    <link rel="stylesheet" href="style20.css">
</head>
<body>
    <header>
        <h1>My Mini Website</h1>
        <nav>
            <a href="index.html">Home</a>
            <a href="about.html">About</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <section class="content">
        <h2>Contact Page</h2>
        <p>Email: example@email.com</p>
        <p>Phone: +91 9876543210</p>

        <form onsubmit="return submitForm()">
            <input type="text" id="name" placeholder="Enter your name"><br><br>
            <input type="email" id="email" placeholder="Enter your email"><br><br>
            <textarea id="message" placeholder="Enter your message"></textarea><br><br>
            <button type="submit">Send</button>
        </form>

        <p id="contactMsg"></p>
    </section>

    <footer>
        <p>&copy; 2026 Mini Website</p>
    </footer>

    <script>
        function submitForm() {
            let name = document.getElementById("name").value.trim();
            let email = document.getElementById("email").value.trim();
            let message = document.getElementById("message").value.trim();

            if (name === "" || email === "" || message === "") {
                document.getElementById("contactMsg").style.color = "red";
                document.getElementById("contactMsg").innerHTML = "Please fill all fields.";
                return false;
            }

            document.getElementById("contactMsg").style.color = "green";
            document.getElementById("contactMsg").innerHTML = "Message sent successfully!";
            return false;
        }
    </script>
</body>
</html>
style.css
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f4f4;
}

header {
    background: #333;
    color: white;
    text-align: center;
    padding: 20px;
}

nav {
    margin-top: 10px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 15px;
    font-weight: bold;
}

nav a:hover {
    color: yellow;
}

.content {
    text-align: center;
    padding: 40px;
    min-height: 350px;
    background: white;
    width: 70%;
    margin: 20px auto;
    border-radius: 10px;
    box-shadow: 0 0 10px gray;
}

input, textarea {
    width: 60%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

textarea {
    height: 100px;
}

button {
    padding: 10px 18px;
    background: darkblue;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

footer {
    background: #222;
    color: white;
    text-align: center;
    padding: 15px;
}

