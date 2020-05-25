# Eloquent Javascript chapter 13

Dit zijn aantekeningen van de dingen waarbij ik dacht dit is handig om te onthouden OF waarvan ik dacht, dit snap ik niet en moet ik nog eens over lezen.

"HTTP = Hyptertext Transfer Protocol
HTTP treats the network as a streamlike device into which you can put bits and have them arrive at the correct destination in the correct order.

The listening computer = server
The connecting computer = client"

JavaScript and the Browser :: Eloquent JavaScript. (z.d.). Geraadpleegd op 12 mei 2020, van https://eloquentjavascript.net/13_browser.html

# Eloquent Javascript chapter 14

Dit zijn aantekeningen van de dingen waarbij ik dacht dit is handig om te onthouden OF waarvan ik dacht, dit snap ik niet en moet ik nog eens over lezen.

"We call a data structure a _tree_ when it has a branching structure, has no cycles, and has a single, well defined root."

The Document Object Model :: Eloquent JavaScript. (z.d.). Geraadpleegd op 12 mei 2020, van https://eloquentjavascript.net/14_dom.html

# Codeplan

### HTML
[click here to see html codeplan](https://drive.google.com/file/d/1hyXH7vVabROiDXW87KVgDpjrQmAp12NB/view?usp=sharing)

### CSS
[click here to see css codeplan](https://drive.google.com/file/d/1dPeaXIJyPShpUJsvSdA2TRZ2vw7p4Znh/view?usp=sharing)

### JS
[click here to see js codeplan](https://drive.google.com/file/d/1QRmn9lB_ASeqRaM6mfyz0d80dka23-vi/view?usp=sharing)

# Looping and higher order functions research

A higher order function is a function that takes a function as input and/or sends a function as output. 

"Higher order functions allow us to abstract over _actions_, not just values. They come in several forms. For example, we can have functions that create new functions." - Eloquent Javascript chapter 5

Loops are bits of code that are used to repeatedly run a block of code. There are a few types of loops:
- for = if the number of how often you want to loop a block of code
- while = when you want to run a code, when it has a certain condition/value.
- do while = "does" a piece of code "while" it has X of value
- for-in = iterates through properties 

Data & Object Factory, LLC.  dofactory.com. (z.d.). Javascript loops. Geraadpleegd op 25 mei 2020, van https://www.dofactory.com/error/error?aspxerrorpath=/tutorial/javascript-loops

Higher-Order Functions :: Eloquent JavaScript. (z.d.). Geraadpleegd op 25 mei 2020, van https://eloquentjavascript.net/05_higher_order.html

# Eloquent Javascript chapter 15

Polling = "Any time between a key being pressed and a program noticing that event, will cause the software to feel unresponsive. Most programmers prefer to avoid it. " - Eloquent Javascript chapter 15

An event is registered with an object such as: 
- Window (handler for the whole window)
- Button (handler for button only)

You can use multiple click events, but only one on-click event in your node.

If you have more than one event, the most specific event gets to go first. Propagate means that it will work outwards from out the most specific event. 

Mouse clicks (clicking) and motion (moving)

# Eloquent Javascript chapter 18

Fetch = interface through which browser Javascript can make HTTP requests

Calling fetch returns things as:
- status codes
- headers

Input types:
- text
- password
- checkbox
- radio
- file

Select files contain options. 

`localStorage` object can be used to store data in a way that survives page reloads.

# Hoisting and closures research

"Hoisting is the default behavior of moving all the declarations at the top of the scope before code execution...It allows us to call functions before even writing them." - Siddharth Pandey in Javascript | Hoisting

All Javascript variables belong to a local or global scope. When using closures, you can make those global variables local. You can do this by putting a variable you are using inside a function, instead of outside the function. 

Pandey, S. (2020, 8 januari). JavaScript | Hoisting. Geraadpleegd op 25 mei 2020, van https://www.geeksforgeeks.org/javascript-hoisting/

w3schools. (z.d.). JavaScript Function Closures. Geraadpleegd op 25 mei 2020, van https://www.w3schools.com/js/js_function_closures.asp