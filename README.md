# Calculator
Ex.No:06 JavaScript Calculator
Date:
AIM
To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

ALGORITHM
Create an HTML page to design the calculator interface.
Create a display field to show the numbers and calculation results.
Create buttons for digits from 0 to 9 and arithmetic operators.
Use CSS to arrange and style the calculator buttons and display.
Write JavaScript functions to handle button clicks.
Store the entered numbers and operators in the calculator display.
Use JavaScript to evaluate the arithmetic expression.
Display the calculated result on the calculator screen.
Provide a clear button to reset the calculator.
Test the calculator with different arithmetic operations.


PROGRAM
```
let expression = "";
let justCalculated = false;
 
const result = document.getElementById("result");
const previous = document.getElementById("previous");
 
// Display numbers
function appendNumber(number) {
   if (justCalculated) {
       expression = "";
       justCalculated = false;
   }
 
   expression += number;
   updateDisplay();
}
 
// Display operators
function appendOperator(operator) {
   if (justCalculated) {
       justCalculated = false;
   }
 
   if (expression === "" && operator !== "-") {
       return;
   }
 
   if (/[+\-*/%]$/.test(expression)) {
       expression = expression.slice(0, -1);
   }
 
   expression += operator;
   updateDisplay();
}
 
// Add decimal point
function appendDecimal() {
   if (justCalculated) {
       expression = "";
       justCalculated = false;
   }
 
   const currentNumber = expression.split(/[+\-*/%]/).pop();
 
   if (!currentNumber.includes(".")) {
       expression += currentNumber === "" ? "0." : ".";
   }
 
   updateDisplay();
}
 
// Update calculator screen
function updateDisplay() {
   result.value = expression || "0";
}
 
// Clear calculator
function clearDisplay() {
   expression = "";
   previous.textContent = "";
   justCalculated = false;
   updateDisplay();
}
 
// Delete last character
function deleteLast() {
   if (justCalculated) {
       clearDisplay();
       return;
   }
 
   expression = expression.slice(0, -1);
   updateDisplay();
}
 
// Calculate result
function calculate() {
   if (expression === "") return;
 
   try {
       if (!/^[0-9+\-*/%.() ]+$/.test(expression)) {
           throw new Error("Invalid expression");
       }
 
       if (/[+\-*/%.]$/.test(expression)) {
           throw new Error("Incomplete expression");
       }
 
       const answer = Function(
           '"use strict"; return (' + expression + ')'
       )();
 
       if (!Number.isFinite(answer)) {
           throw new Error("Cannot divide by zero");
       }
 
       previous.textContent = expression + " =";
 
       expression = String(
           Number.parseFloat(answer.toPrecision(12))
       );
 
       result.value = expression;
       justCalculated = true;
 
   } catch (error) {
       result.value = error.message === "Cannot divide by zero"
           ? "Cannot divide by 0"
           : "Invalid Input";
 
       expression = "";
       justCalculated = true;
   }
}
 
// Keyboard support
document.addEventListener("keydown", function(event) {
   const key = event.key;
 
   if (/^[0-9]$/.test(key)) {
       appendNumber(key);
   }
   else if (["+", "-", "*", "/", "%"].includes(key)) {
       appendOperator(key);
   }
   else if (key === ".") {
       appendDecimal();
   }
   else if (key === "Enter" || key === "=") {
       calculate();
   }
   else if (key === "Backspace") {
       deleteLast();
   }
   else if (key === "Escape") {
       clearDisplay();
   }
});
```
OUTPUT

![alt text](<Screenshot 2026-12-05 113547.png>)

RESULT
Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
