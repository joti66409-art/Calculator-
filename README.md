calculator {
    padding: 18px;
  }
  button {
    min-height: 58px;
  }
}
Create copilot-worktrees/Calculator-/script.js
Diff line change
const display = document.querySelector("#display");
const keys = document.querySelector(".keys");
let currentInput = "0";
let storedValue = null;
let pendingOperation = null;
let shouldStartNewInput = false;
const operations = {
  add: (left, right) => left + right,
  subtract: (left, right) => left - right,
  multiply: (left, right) => left * right,
  divide: (left, right) => left / right,
};
function render() {
  display.textContent = currentInput;
}
function formatResult(value) {
  if (!Number.isFinite(value)) return "Error";
  return String(Number(value.toPrecision(10)));
}
function enterDigit(digit) {
  if (currentInput === "Error" || shouldStartNewInput) {
    currentInput = digit;
    shouldStartNewInput = false;
  } else if (currentInput === "0") {
    currentInput = digit;
  } else if (currentInput.length < 14) {
    currentInput += digit;
  }
  render();
}
function enterDecimal() {
  if (currentInput === "Error" || shouldStartNewInput) {
    currentInput = "0.";
    shouldStartNewInput = false;
  } else if (!currentInput.includes(".")) {
    currentInput += ".";
  }
  render();
}
function calculate() {
  if (pendingOperation === null || storedValue === null) return;
  const result = operations[pendingOperation](storedValue, Number(currentInput));
  currentInput = formatResult(result);
  storedValue = null;
  pendingOperation = null;
  shouldStartNewInput = true;
  render();
}
function chooseOperation(operation) {
  if (currentInput === "Error") return;
  if (pendingOperation !== null && !shouldStartNewInput) calculate();
  storedValue = Number(currentInput);
  pendingOperation = operation;
  shouldStartNewInput = true;
}
function clear() {
  currentInput = "0";
  storedValue = null;
  pendingOperation = null;
  shouldStartNewInput = false;
  render();
}
function deleteDigit() {
  if (currentInput === "Error" || shouldStartNewInput) {
    currentInput = "0";
    shouldStartNewInput = false;
  } else {
    currentInput = currentInput.length > 1 ? currentInput.slice(0, -1) : "0";
    if (currentInput === "-") currentInput = "0";
  }
  render();
}
keys.addEventListener("click", (event) => {
  const button = event.target.closest("button");
  if (!button) return;
  if (button.dataset.digit !== undefined) enterDigit(button.dataset.digit);
  else if (button.dataset.operation) chooseOperation(button.dataset.operation);
  else if (button.dataset.action === "decimal") enterDecimal();
  else if (button.dataset.action === "equals") calculate();
  else if (button.dataset.action === "clear") clear();
  else if (button.dataset.action === "delete") deleteDigit();
});
document.addEventListener("keydown", (event) => {
  if (/^\d$/.test(event.key)) enterDigit(event.key);
  else if (event.key === ".") enterDecimal();
  else if (event.key === "+") chooseOperation("add");
  else if (event.key === "-") chooseOperation("subtract");
  else if (event.key === "*") chooseOperation("multiply");
  else if (event.key === "/") {
    event.preventDefault();
    chooseOperation("divide");
  } else if (event.key === "Enter" || event.key === "=") calculate();
  else if (event.key === "Backspace") deleteDigit();
  else if (event.key === "Escape") clear();
});
render();
