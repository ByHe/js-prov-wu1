### JavaScript Cheat Sheet

#### Grundläggande Syntax

```javascript
// Kommentarer
// Enkelradskommentar
/* Fleradskommentar */

// Variabler
let x = 10; // Kan ändras
const y = 20; // Kan inte ändras
var z = 30; // Undvik att använda, använd let eller const istället

// Funktioner
function greet(name) {
  return `Hello, ${name}!`;
}

// Anonyma funktioner
const greet = function(name) {
  return `Hello, ${name}!`;
};

// Arrow functions
const greet = (name) => `Hello, ${name}!`;

// Villkorssatser
if (x > 5) {
  console.log("x är större än 5");
} else if (x === 5) {
  console.log("x är lika med 5");
} else {
  console.log("x är mindre än 5");
}

// Loopar
for (let i = 0; i < 5; i++) {
  console.log(i);
}

let i = 0;
while (i < 5) {
  console.log(i);
  i++;
}

// Array-metoder
let fruits = ["apple", "banana", "cherry"];
fruits.push("date"); // Lägg till i slutet
fruits.pop(); // Ta bort från slutet
fruits.shift(); // Ta bort från början
fruits.unshift("apricot"); // Lägg till i början
fruits.forEach(fruit => console.log(fruit)); // Iterera över array

// Objekt
let person = {
  firstName: "John",
  lastName: "Doe",
  age: 30,
  greet: function() {
    console.log(`Hello, my name is ${this.firstName} ${this.lastName}`);
  }
};

console.log(person.firstName); // Åtkomst till egenskap
person.greet(); // Anropa metod

// DOM-manipulation
document.getElementById("myElement").innerText = "New Text";
document.querySelector(".myClass").style.color = "red";

// Eventhantering
// Lägg till händelselyssnare med addEventListener
document.getElementById("myButton").addEventListener("click", btnClick);

// Lägg till händelselyssnare med onclick
document.getElementById("myButton").onclick = btnClick

// Funktion för händelsen
function btnClick() {
  alert("Button clicked!");
}

// Olika händelser
// click - När ett element klickas på
// mouseover - När muspekaren förs över ett element
// mouseout - När muspekaren förs bort från ett element
// keydown - När en tangent trycks ner
// keyup - När en tangent släpps upp
// submit - När ett formulär skickas in
// load - När en sida eller resurs har laddats klart
// change - När värdet i ett formulärfält ändras
// focus - När ett element får fokus
// blur - När ett element förlorar fokus

// JSON
let jsonString = JSON.stringify(obj); // Objekt till JSON-sträng
let jsonObj = JSON.parse(jsonString); // JSON-sträng till objekt

// Fetch API med async/await (för att göra HTTP-förfrågningar)
// GET-anrop
async function fetchData(){
  try {
    const response = await fetch('https://api.example.com/data');
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error('Error:', error);
  }
};

fetchData();

// POST-anrop
async function sendData() {
    const formData = new FormData();
    formData.append("key", value);

    try {
        const response = await fetch("https://api.exempel.com/data", {
            method: "POST",
            body: formData
        });
        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error("Fel:", error);
    }
}
sendData();
```

#### Vanliga Funktioner och Metoder
```javascript
// Math
Math.random(); // Slumptal mellan 0 och 1
Math.floor(4.7); // Avrunda nedåt (4)
Math.ceil(4.1); // Avrunda uppåt (5)
Math.round(4.5); // Avrunda till närmaste heltal (5)

// String
let text = "Hello, World!";
text.length; // Längd av strängen
text.toUpperCase(); // "HELLO, WORLD!"
text.toLowerCase(); // "hello, world!"
text.indexOf("World"); // 7
text.slice(0, 5); // "Hello"
text.replace("World", "JavaScript"); // "Hello, JavaScript!"
text.search("World");

```
