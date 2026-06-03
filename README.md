<!DOCTYPE html>
<html>
<head>
    <title>My First Web Page</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 50px;
        }
        h1 {
            color: blue;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
        }
    </style>
</head>
<body>
    <h1>Welcome to Web Development</h1>
    <p>This is a simple web page.</p>
    <button onclick="showMessage()">Click Me</button
    <script>
        function showMessage() {
            alert("Hello! Welcome to Web Development.");
        }
    </script>
</body>
</html>
