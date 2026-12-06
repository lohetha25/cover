# Ex.06 Book Front Cover Page Design
## Date:

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
<html>
<head>
    <title>The Art of Becoming</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #eeeeee;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .book {
            width: 500px;
            height: 750px;
            background-color: #00351b;
            color: #f2d58a;
            position: relative;
            text-align: center;
            padding: 50px 30px;
        }

        .top-title {
            font-size: 22px;
            letter-spacing: 8px;
            margin-top: 30px;
        }

        h1 {
            font-size: 55px;
            line-height: 1.3;
            margin-top: 150px;
        }

        .subtitle {
            font-size: 18px;
            letter-spacing: 4px;
            margin-top: 40px;
        }

        .author {
            position: absolute;
            bottom: 65px;
            left: 35px;
            text-align: left;
        }

        .author p {
            font-size: 22px;
            letter-spacing: 5px;
        }

        .author h2 {
            font-size: 38px;
            font-weight: normal;
            letter-spacing: 5px;
            margin-top: 12px;
        }

        .profile {
            position: absolute;
            width: 140px;
            height: 140px;
            bottom: 35px;
            right: 25px;
            border-radius: 50%;
            border: 4px solid #d6ad59;
            object-fit: cover;
            object-position: center;
        }

    </style>
</head>

<body>

    <div class="book">

        <div class="top-title">
            THE BESTSELLER
        </div>

        <h1>
            THE ART OF
            <br>
            BECOMING
        </h1>

        <p class="subtitle">
            A JOURNEY OF DISCOVERY
        </p>

        <div class="author">
            <p>BY</p>
            <h2>LOHETHA</h2>
        </div>

        <img src="{%}"
             alt="Lothetha"
             class="profile">

    </div>

</body>
</html>

## OUTPUT:
<img width="1600" height="791" alt="image" src="https://github.com/user-attachments/assets/53f17b58-2765-436f-847f-9521c0a06595" />


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
