A stylish, modern calculator web application featuring a sleek glassmorphism design. This project is built with vanilla HTML, CSS, and JavaScript, focusing on clean code, a great user experience, and a visually appealing interface.

Features: Standard Arithmetic Operations: Supports addition, subtraction, multiplication, and division. Modern Glassmorphism UI: A beautiful, translucent interface that blurs the background content. Responsive Design: Adapts seamlessly to various screen sizes, from mobile devices to desktops. Display: Includes a screen for both the current and previous operands for clarity. Core Functions: Features "All Clear" (AC) to reset and "Delete" (DEL) to remove the last digit. Keyboard Support: Allows users to perform calculations using their physical keyboard for a faster workflow.

Technologies Used - This project is built entirely with front-end web technologies and does not rely on any external frameworks or libraries.

HTML5: For the basic structure and semantics of the calculator.

CSS: For all styling, including: CSS Grid & Flexbox: For creating the responsive layout of the calculator keys and components. CSS Custom Properties (Variables): For easy theme management and consistency in colors and styles. backdrop-filter: To achieve the core glassmorphism blur effect. JavaScript: All calculator logic is encapsulated within a Calculator class for clean, object-oriented code. Handles DOM manipulation, event handling for button clicks and keyboard input, and all mathematical computations.

APIs Used - This project is self-contained and does not use any external APIs. All the logic for the calculations is handled by client-side JavaScript.

Difficulties Faced and Solutions

Developing a calculator, while seemingly simple, presents several interesting challenges:

State Management: Difficulty: Keeping track of the currentOperand, previousOperand, and the selected operation can become complex, especially when chaining operations. Solution: The logic was encapsulated within a Calculator class. This object-oriented approach provided a clear structure to manage the calculator's state through properties (this.currentOperand, etc.) and control its behavior through methods (compute(), chooseOperation(), etc.).

Handling Edge Cases: Difficulty: Several edge cases needed to be handled gracefully, such as dividing by zero, inputting multiple decimal points in a single number, or pressing an operator key without a preceding number. Solution: Explicit checks were added within the methods. For instance, the compute() method contains a condition to prevent division by zero, and the appendNumber() method checks if a decimal point already exists before adding another.

Cross-Browser Compatibility for Styling: Difficulty: The backdrop-filter property, which is essential for the glassmorphism effect, is not supported by all older browsers. Solution: While the primary target is modern browsers, the -webkit-backdrop-filter property was included for better compatibility with Safari. For unsupported browsers, the calculator remains fully functional, albeit with a simpler transparent background instead of a blur effect.

Implementing Keyboard Support: Difficulty: Mapping various keyboard inputs (e.g., / for division, `` for multiplication, Enter for equals) to the correct calculator functions required careful event handling. Solution: A global `keydown` event listener was added to the `window`. This listener checks the `e.key` property of the event and calls the corresponding `calculator` method, effectively mapping keyboard inputs to the calculator's actions. `e.preventDefault()` was used for the "Enter" key to prevent any default browser behavior like form submission.

How to Use: To run this project, simply open the index.html file in any modern web browser.
