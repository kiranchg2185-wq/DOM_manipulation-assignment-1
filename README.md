let heading
undefined
heading.textContent
VM894:1 Uncaught TypeError: Cannot read properties of undefined (reading 'textContent')
    at <anonymous>:1:9
document.title = "DOM manipulation"
'DOM manipulation'
let heading = document.createElement("h1")
undefined
heading.textContent = "Welcome to my dynamic web page !!"
'Welcome to my dynamic web page !!'
heading.style.color = "green"
'green'
heading.style.fontSize = "2.5rem"
'2.5rem'
heading.style.textAlign = "center"
'center'
heading.style.marginTop = "20px"
'20px'
document.body.appendChild(heading)
<h1 style=​"color:​ green;​ font-size:​ 2.5rem;​ text-align:​ center;​ margin-top:​ 20px;​">​Welcome to my dynamic web page !!​</h1>​
let para = "This page is completely created using Javascript in the console..."
undefined
para.style.color = "#FFFF00"
VM2013:1 Uncaught TypeError: Cannot set properties of undefined (setting 'color')
    at <anonymous>:1:18
console.log(para)
VM2302:1 This page is completely created using Javascript in the console...
undefined
let para = document.createElemet('p')
VM2633:1 Uncaught TypeError: document.createElemet is not a function
    at <anonymous>:1:21
let para = document.createElement('p')
undefined
console.log(para)
VM2698:1 <p>​</p>​
undefined
para.textContent = "This page is completely created using Javascript in the console...
"
VM2784:1 Uncaught SyntaxError: Invalid or unexpected token (at VM2784:1:20)
para.textContent = "This page is completely created using Javascript in the console..."
'This page is completely created using Javascript in the console...'
para.style.color = "#FFFF00"
'#FFFF00'
para.style.fontSize = "1.2rem"
'1.2rem'
para.style.textAlign = "center"
'center'
para.style.maxWidth = "600px"
'600px'
para.style.margin = "20px auto"
'20px auto'
para.style.lineHeight = "1.6"
'1.6'
document.body.appendChild(para)
<p style=​"color:​ rgb(255, 255, 0)​;​ font-size:​ 1.2rem;​ text-align:​ center;​ max-width:​ 600px;​ margin:​ 20px auto;​ line-height:​ 1.6;​">​This page is completely created using Javascript in the console...​</p>​
let button = document.createElement("button)
VM3663:1 Uncaught SyntaxError: Invalid or unexpected token (at VM3663:1:37)
let button = document.createElement("button")
undefined
console.log(button)
VM3738:1 <button>​</button>​
undefined
button.textContent = "Click Me"
'Click Me'
button.style.display = "block"
'block'
button.style.margin = "20px auto"
'20px auto'
button.style.padding = "12px 24px"
'12px 24px'
button.style.fontSize = "1.2rem"
'1.2rem'
button.style.border = "none"
'none'
button.style.borderRadius = "8px"
'8px'
button.style.cursor = "pointer"
'pointer'
button.style.backgroundColor = "ff9800"
'ff9800'
button.style.color = "white"
'white'
button.style.boxShadow = "2px 2px 10px rgba(0,0,0,0.3)"
'2px 2px 10px rgba(0,0,0,0.3)'
document.body.appendChild(button)
<button style=​"display:​ block;​ margin:​ 20px auto;​ padding:​ 12px 24px;​ font-size:​ 1.2rem;​ border-width:​ medium;​ border-style:​ none;​ border-color:​ currentcolor;​ border-image:​ none;​ border-radius:​ 8px;​ cursor:​ pointer;​ background-color:​ rgb(255, 152, 0)​;​ color:​ white;​ box-shadow:​ rgba(0, 0, 0, 0.3)​ 2px 2px 10px;​">​Click Me​</button>​
button.addEventListener("mouseover",function(){
    button.style.backgroundColor = "e65100"
})
undefined
button.addEventListener("mouseout",function(){
    button.style.backgroundColor = "ff9800"
})
undefined
let img = document.createElement("img")
undefined
img.src = "https://media.istockphoto.com/id/517188688/photo/mountain-landscape.jpg?s=612x612&w=0&k=20&c=A63koPKaCyIwQWOTFBRWXj_PwCrR4cEoOw2S9Q7yVl8="
'https://media.istockphoto.com/id/517188688/photo/mountain-landscape.jpg?s=612x612&w=0&k=20&c=A63koPKaCyIwQWOTFBRWXj_PwCrR4cEoOw2S9Q7yVl8='
img.style.Width = "100vw"
'100vw'
img.height = "50vh"
'50vh'
img.style.objectFit = "cover"
'cover'
img.style.display = "block"
'block'
img.style.margin = "0 auto"
'0 auto'
document.body.appendChild(img)

img.style.height = "50vh"
'50vh'
let input = document.createElement("input")
undefined
input.type = "file"
'file'
input.accept = "image/*"
'image/*'
document.body.appendChild(input)

input.onchange = function() {
    let file = input.files[0];
    if (!file) return;
    let reader = new FileReader() {
VM7182:4 Uncaught SyntaxError: Unexpected token '{' (at VM7182:4:35)
input.onchange = function() {
    let file = input.files[0];
    if (!file) return;
    let reader = new FileReader()
    reader.onload = function () {
        let img = document.createElement("img");
        
VM7380:7 Uncaught SyntaxError: Unexpected end of input (at VM7380:7:9)
input.onchange = function() {
    let file = input.files[0];
    if (!file) return;
    let reader = new FileReader();
    reader.onload = function () {
        let img = document.createElement("img");
        
VM7384:7 Uncaught SyntaxError: Unexpected end of input (at VM7384:7:9)
input.onchange = function() {
    let file = input.files[0];
    if (!file) return;
    let reader = new FileReader()
    reader.onload = function () {
        let img = document.createElement("img");
        
VM7389:7 Uncaught SyntaxError: Unexpected end of input (at VM7389:7:9)
input.onchange = function() {
    let file = input.files[0];
    if (!file) return;
    let reader = new FileReader();
    reader.onload = function () {
        let img = document.createElement("img");
        
VM7394:7 Uncaught SyntaxError: Unexpected end of input (at VM7394:7:9)
input.onchange = function() {
    let file = input.files[0];
    if (!file) return;
    let reader = new FileReader();
    reader.onload = function () {
        let img = document.createElement("img");
        img.src = read.result;
        img.style.width = "100vw";
        img.style.height = "50vh";
        img.style.objectFit = "cover";
        img.style.display = "block";
        document.body.appendChild(img);
        console.log("image loaded using Base64 data URL");
        console.log("reader.result");
    };
    reader.readAsDataURL(file);
};
ƒ () {
    let file = input.files[0];
    if (!file) return;
    let reader = new FileReader();
    reader.onload = function () {
        let img = document.createElement("img");
        img.src = read…
let card = document.createElement("div")
undefined
card.style.width = "300px"
'300px'
card.style.margin = "20px auto"
'20px auto'
card.style.padding = "20px"
'20px'
card.style.borderRadius = "12px"
'12px'
card.style.boxShadow = "0 5px 15px rgba(0,0,0,0.2)"
'0 5px 15px rgba(0,0,0,0.2)'
card.style.backgroundColor = "#333"
'#333'
card.style.textAlign = "center"
'center'
document.body.appendChild(card)

let cardTitle = document.createElement("h2")
undefined
cardTitle.textContent = "JavaScript Rocks !"
'JavaScript Rocks !'
cardTitle.style.color = "#ff9800"
'#ff9800'
card.appendChild(cardTitle)

let cardText = document.createElement("p")
undefined
cardText.textContent = "This card was created using JavaScript.."
'This card was created using JavaScript..'
cardText.style.color = "white"
'white'
cardText.style.fontSize = "1rem"
'1rem'
cardText.style.marginTop = "10px"
'10px'
card.appendChild(cardText)

document.body.style.display = "flex"
'flex'
document.body.style.flexDirection = "column"
'column'
document.body.style.alignItems = "center"
'center'
document.body.style.justifyContent = "center"
'center'
document.body.style.height = "100vh"
'100vh'
document.body.style.fontFamily = "Arial, sans-serif"
'Arial, sans-serif'
