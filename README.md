### 6. Answer the following questions clearly:

1. What is the difference between **getElementById, getElementsByClassName, and querySelector / querySelectorAll**? <br>
    Ans: Basically, getElementById, getElementsByClassName, querySelector, and querySelectorAll are JavaScript methods used to select and retrieve HTML elements from the Document Object Model (DOM). The differences between them are given below:-
    1. getElementById : By using this methos we can select a HTML element using its unique id. We can select only single HTML element from DOM using that Javascript method. But It must have a unique id.

    2. getElementsByClassName : We are known about class in CSS. We can use a specific class in multiple HTML elements. By using this method we can select all of them with that class name. It returns a HTMLCollection.

    3. querySelector : This method used to select a first element that matches a given CSS selector. We can target any element by targeting its l id-name, class-name also tag name. If we use a single class name in a several element. From these elements That method select only first element.

    4. querySelectorAll : It select all elements that matches a given CSS selector or tag name. Basically it returns a static NodeList.**

2. How do you **create and insert a new element into the DOM**?
    We can create a new element by using createElement() method in Javascipt file. Then we insert this element in DOM to use appendChild() method. Now I am showing what does it look like:-
    ```
    <!DOCTYPE html>
        <html lang="en">
        <head>
            <meta charset="UTF-8">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <title>Creating Element</title>
        </head>
        <body>
            
            <script>
                const title = document.createElement("h3");
                title.innerText = "Hello Pragramming Hero";
                document.body.appendChild(title);
            </script>
        </body>
        </html>
    ```
3. What is **Event Bubbling** and how does it work?
4. What is **Event Delegation** in JavaScript? Why is it useful?
5. What is the difference between **preventDefault() and stopPropagation()** methods?
