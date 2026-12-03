# Ex.No:06 JavaScript Calculator
## Date:3.12.2026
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
index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple Calculator</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background: linear-gradient(135deg, #0f172a, #1e293b);
    }

    .calculator {
      background-color: #1e293b;
      border: 1px solid #334155;
      border-radius: 20px;
      padding: 24px;
      width: 350px;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.5);
    }

    /* Calculator Title Header */
    .calculator-title {
      color: #94a3b8;
      font-size: 0.9rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-bottom: 12px;
      text-align: left;
      padding-left: 4px;
    }

    /* Dual-Line Display */
    .display {
      background-color: #0b0f19;
      border: 1px solid #1e293b;
      border-radius: 14px;
      padding: 16px 20px;
      margin-bottom: 20px;
      text-align: right;
      word-wrap: break-word;
      word-break: break-all;
      min-height: 95px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .previous-operand {
      color: #94a3b8;
      font-size: 1.1rem;
      min-height: 24px;
      font-weight: 400;
    }

    .current-operand {
      color: #f8fafc;
      font-size: 2.3rem;
      font-weight: 600;
    }

    /* Button Grid */
    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    button {
      background-color: #334155;
      color: #f8fafc;
      border: none;
      border-radius: 12px;
      font-size: 1.25rem;
      font-weight: 500;
      padding: 18px;
      cursor: pointer;
      transition: background-color 0.15s ease, transform 0.08s ease;
    }

    button:hover {
      background-color: #475569;
    }

    button:active {
      transform: scale(0.95);
    }

    .span-two {
      grid-column: span 2;
    }

    .btn-control {
      background-color: #ef4444;
      color: #ffffff;
    }

    .btn-control:hover {
      background-color: #dc2626;
    }

    .btn-operator {
      background-color: #3b82f6;
      color: #ffffff;
      font-size: 1.3rem;
    }

    .btn-operator:hover {
      background-color: #2563eb;
    }

    .btn-equals {
      background-color: #10b981;
      color: #ffffff;
      font-size: 1.4rem;
    }

    .btn-equals:hover {
      background-color: #059669;
    }
  </style>
</head>
<body>

  <div class="calculator">
    <div class="calculator-title">Calculator</div>
    <div class="display">
      <div id="previous-operand" class="previous-operand"></div>
      <div id="current-operand" class="current-operand">0</div>
    </div>
    <div class="buttons">
      <button class="btn-control span-two" onclick="clearAll()">C</button>
      <button class="btn-control" onclick="deleteDigit()">DEL</button>
      <button class="btn-operator" onclick="chooseOperation('÷')">÷</button>

      <button onclick="appendNumber('7')">7</button>
      <button onclick="appendNumber('8')">8</button>
      <button onclick="appendNumber('9')">9</button>
      <button class="btn-operator" onclick="chooseOperation('×')">×</button>

      <button onclick="appendNumber('4')">4</button>
      <button onclick="appendNumber('5')">5</button>
      <button onclick="appendNumber('6')">6</button>
      <button class="btn-operator" onclick="chooseOperation('−')">−</button>

      <button onclick="appendNumber('1')">1</button>
      <button onclick="appendNumber('2')">2</button>
      <button onclick="appendNumber('3')">3</button>
      <button class="btn-operator" onclick="chooseOperation('+')">+</button>

      <button class="span-two" onclick="appendNumber('0')">0</button>
      <button onclick="appendNumber('.')">.</button>
      <button class="btn-equals" onclick="compute()">=</button>
    </div>
  </div>

  <script>
    const previousOperandText = document.getElementById('previous-operand');
    const currentOperandText = document.getElementById('current-operand');

    let currentOperand = '0';
    let previousOperand = '';
    let operation = undefined;
    let resetScreen = false;

    function updateDisplay() {
      currentOperandText.innerText = currentOperand;
      if (operation != null) {
        previousOperandText.innerText = `${previousOperand} ${operation}`;
      } else {
        previousOperandText.innerText = '';
      }
    }

    function appendNumber(number) {
      if (currentOperand === 'Cannot divide by 0' || currentOperand === 'Error') {
        currentOperand = '0';
      }
      if (resetScreen) {
        currentOperand = '';
        resetScreen = false;
      }
      if (number === '.' && currentOperand.includes('.')) return;
      if (currentOperand === '0' && number !== '.') {
        currentOperand = number;
      } else {
        currentOperand += number;
      }
      updateDisplay();
    }

    function chooseOperation(op) {
      if (currentOperand === 'Cannot divide by 0') return;
      
      // If we already have a previous operand and user types another operator, compute intermediate result first
      if (previousOperand !== '' && !resetScreen) {
        compute();
      }
      
      operation = op;
      previousOperand = currentOperand;
      resetScreen = true;
      
      // Immediately show the expression line (e.g., "25 +")
      previousOperandText.innerText = `${previousOperand} ${operation}`;
    }

    function compute() {
      let computation;
      const prev = parseFloat(previousOperand);
      const current = parseFloat(currentOperand);

      if (isNaN(prev) || isNaN(current)) return;

      // Keep the full expression on top before showing the answer below
      const expressionToDisplay = `${previousOperand} ${operation} ${current}`;

      switch (operation) {
        case '+':
          computation = prev + current;
          break;
        case '−':
          computation = prev - current;
          break;
        case '×':
          computation = prev * current;
          break;
        case '÷':
          if (current === 0) {
            previousOperandText.innerText = expressionToDisplay;
            currentOperand = 'Cannot divide by 0';
            previousOperand = '';
            operation = undefined;
            resetScreen = true;
            currentOperandText.innerText = currentOperand;
            return;
          }
          computation = prev / current;
          break;
        default:
          return;
      }

      // Show expression on top, calculated result below
      previousOperandText.innerText = expressionToDisplay;
      currentOperand = (Math.round(computation * 100000000) / 100000000).toString();
      operation = undefined;
      previousOperand = '';
      resetScreen = true;
      currentOperandText.innerText = currentOperand;
    }

    function clearAll() {
      currentOperand = '0';
      previousOperand = '';
      operation = undefined;
      resetScreen = false;
      updateDisplay();
    }

    function deleteDigit() {
      if (resetScreen || currentOperand === 'Cannot divide by 0') {
        clearAll();
        return;
      }
      currentOperand = currentOperand.toString().slice(0, -1);
      if (currentOperand === '' || currentOperand === '-') {
        currentOperand = '0';
      }
      updateDisplay();
    }

    // Keyboard support
    window.addEventListener('keydown', (e) => {
      if ((e.key >= '0' && e.key <= '9') || e.key === '.') appendNumber(e.key);
      if (e.key === '+') chooseOperation('+');
      if (e.key === '-') chooseOperation('−');
      if (e.key === '*') chooseOperation('×');
      if (e.key === '/') {
        e.preventDefault();
        chooseOperation('÷');
      }
      if (e.key === 'Enter' || e.key === '=') {
        e.preventDefault();
        compute();
      }
      if (e.key === 'Backspace') deleteDigit();
      if (e.key === 'Escape' || e.key.toLowerCase() === 'c') clearAll();
    });
  </script>

</body>
</html>
```


## OUTPUT

![alt text](<Screenshot 2026-12-03 103842.png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


