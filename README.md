# Ex.No:06 JavaScript Calculator
## Date:
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>
    <style>
        body {
            text-align: center;
            font-family: Arial;
            margin-top: 50px;
        }

        .calculator {
            width: 250px;
            margin: auto;
            padding: 15px;
            background: rgb(43, 33, 33);
            border-radius: 10px;
        }

        input {
            width: 95%;
            height: 40px;
            font-size: 20px;
            margin-bottom: 10px;
        }

        button {
            width: 50px;
            height: 45px;
            margin: 3px;
            font-size: 18px;
            cursor: pointer;
        }
    </style>
</head>
<body>

<h2>Simple Calculator</h2>

<div class="calculator">
    <input type="text" id="display" readonly>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="deleteLast()">DEL</button>
    <button onclick="add('/')">÷</button>
    <button onclick="add('*')">×</button>

    <br>

    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button onclick="add('-')">-</button>

    <br>

    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button onclick="add('+')">+</button>

    <br>

    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button onclick="add('.')">.</button>

    <br>

    <button onclick="add('0')">0</button>
    <button onclick="calculate()">=</button>
</div>

<script>
    function add(value) {
        document.getElementById("display").value += value;
    }

    function clearDisplay() {
        document.getElementById("display").value = "";
    }

    function deleteLast() {
        let display = document.getElementById("display");
        display.value = display.value.slice(0, -1);
    }

    function calculate() {
        let display = document.getElementById("display");

        try {
            let result = Function(
                '"use strict"; return (' + display.value + ')'
            )();

            if (!Number.isFinite(result)) {
                display.value = "Error";
            } else {
                display.value = result;
            }
        } catch {
            display.value = "Error";
        }
    }
</script>

</body>
</html>
```



## OUTPUT
<img width="838" height="415" alt="webexp6 2" src="https://github.com/user-attachments/assets/3cac4ac1-723f-41b9-a7f8-e60e67a56db9" />



## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


