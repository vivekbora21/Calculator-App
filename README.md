# Basic Calculator

A simple web-based calculator application built with FastAPI (Python) for the backend and HTML/CSS/JavaScript for the frontend. It performs basic arithmetic operations and includes features like operation history and keyboard support.

## Features

- **Basic Operations**: Supports addition (+), subtraction (-), multiplication (*), and division (/).
- **User Interface**: Clean, responsive design with a gradient background and styled buttons.
- **Operation History**: Displays the last 5 calculations performed.
- **Keyboard Support**: Use number keys, operators, Enter (calculate), Backspace (delete), and Escape (clear).
- **Error Handling**: Handles division by zero by returning "Infinity".
- **Input Validation**: Prevents invalid inputs like multiple operators or leading zeros.

## How It Works

### Frontend (index.html)
- The HTML file contains the calculator's user interface, including the display screen, buttons, and history section.
- JavaScript handles user interactions:
  - `appendValue()`: Appends numbers or operators to the input field.
  - `calculate()`: Sends the expression to the backend API for computation.
  - `clearResult()`: Clears the input field.
  - `deleteChar()`: Removes the last character.
  - `addToHistory()`: Updates the history list with the latest operations.
- Calculations are performed by making HTTP requests to the FastAPI backend endpoints.

### Backend (main.py)
- Built with FastAPI, a modern Python web framework.
- Serves the `index.html` file at the root URL ("/").
- Provides API endpoints for each operation:
  - `/add?a=<num>&b=<num>`: Returns the sum of a and b.
  - `/sub?a=<num>&b=<num>`: Returns the difference of a and b.
  - `/mul?a=<num>&b=<num>`: Returns the product of a and b.
  - `/div?a=<num>&b=<num>`: Returns the quotient of a and b (handles division by zero).

## Installation and Running

1. **Prerequisites**:
   - Python 3.7+ installed.
   - Install FastAPI and Uvicorn:
     ```
     pip install fastapi uvicorn
     ```

2. **Run the Application**:
   - Navigate to the `Calculator` directory.
   - Start the server:
     ```
     uvicorn main:app --reload
     ```
   - Open a web browser and go to `http://127.0.0.1:8000` to access the calculator.

## Usage

- Click the number and operator buttons to build an expression.
- Press "=" or Enter to calculate the result.
- Use "C" or Backspace to delete the last character.
- Use "Clear" or Escape to reset the input.
- View the last 5 operations in the history section below the buttons.

## Technologies Used

- **Backend**: FastAPI (Python)
- **Frontend**: HTML, CSS, JavaScript
- **Styling**: Custom CSS with gradients and shadows
- **API Communication**: Fetch API for HTTP requests

## Project Structure

```
Calculator/
├── index.html    # Frontend UI and logic
├── main.py       # Backend API server
└── README.md     # This file
