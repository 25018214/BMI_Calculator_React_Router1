# BMI_Calculator_React_Router1

## Ex06 BMI Calculator
## Date: 2/12/2026
## Name: Akash A
## REG NO: 212225230008
## AIM
To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS
# STEP 1: Initialize React Project
Create a new React app using create-react-app.
Install React Router using:
npm install react-router-dom
# STEP 2: Set Up Routing
Create routing structure with react-router-dom:

Home route (/) – Intro or Navigation
BMI Calculator route (/bmi)
Result route (/result)
# STEP 3: Design the BMI Form Page
Create a form to accept Height (in cm or m) and Weight (in kg).
On form submit, navigate to the result page with entered values via URL query params or context/state.
# STEP 4: Handle Input Validation
Check if height and weight are valid numbers.
Optionally, show error messages for invalid inputs.
# STEP 5: Perform BMI Calculation
In the result component:
Extract height and weight from the route (URL or passed state).
Apply the BMI formula:
image​

Convert height from cm to m if needed.
# STEP 6: Display Result
Show calculated BMI.
Show category based on BMI range:
Underweight, Normal, Overweight, Obese, etc.
# STEP 7: Navigation Options
Provide a button to go back to the BMI form to calculate again.
# STEP 8: Enhancements
Add styling using CSS or Tailwind.
## PROGRAM
# main.jsx:
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./App.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
# app.jsx:
import { useState } from "react";
import "./App.css";

function App() {
  const [height, setHeight] = useState("");
  const [weight, setWeight] = useState("");
  const [bmi, setBmi] = useState(null);
  const [status, setStatus] = useState("");

  const calculateBMI = () => {
    if (!height || !weight) {
      alert("Please enter height and weight");
      return;
    }

    const heightInMeters = height / 100;
    const bmiValue = (
      weight /
      (heightInMeters * heightInMeters)
    ).toFixed(1);

    setBmi(bmiValue);

    if (bmiValue < 18.5) {
      setStatus("Underweight");
    } else if (bmiValue < 25) {
      setStatus("Normal Weight");
    } else if (bmiValue < 30) {
      setStatus("Overweight");
    } else {
      setStatus("Obese");
    }
  };

  const resetFields = () => {
    setHeight("");
    setWeight("");
    setBmi(null);
    setStatus("");
  };

  return (
    <div className="container">
      <div className="card">
        <h1>BMI Calculator</h1>

        <div className="input-group">
          <label>Height (cm)</label>
          <input
            type="number"
            placeholder="Enter height"
            value={height}
            onChange={(e) => setHeight(e.target.value)}
          />
        </div>

        <div className="input-group">
          <label>Weight (kg)</label>
          <input
            type="number"
            placeholder="Enter weight"
            value={weight}
            onChange={(e) => setWeight(e.target.value)}
          />
        </div>

        <div className="buttons">
          <button onClick={calculateBMI}>
            Calculate BMI
          </button>

          <button className="reset" onClick={resetFields}>
            Reset
          </button>
        </div>

        {bmi && (
          <div className="result">
            <h2>Your BMI: {bmi}</h2>
            <p>Status: {status}</p>
          </div>
        )}
      </div>
    </div>
  );
}

export default App;
# app.css:
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Poppins", sans-serif;
}

body {
  min-height: 100vh;
  background: linear-gradient(
    135deg,
    #4f46e5,
    #7c3aed,
    #9333ea
  );
}

.container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
}

.card {
  width: 400px;
  max-width: 100%;
  background: white;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 8px 25px rgba(0,0,0,0.2);
}

.card h1 {
  text-align: center;
  margin-bottom: 25px;
  color: #4f46e5;
}

.input-group {
  margin-bottom: 18px;
}

.input-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
}

.input-group input {
  width: 100%;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 10px;
  font-size: 16px;
}

.input-group input:focus {
  outline: none;
  border-color: #4f46e5;
}

.buttons {
  display: flex;
  gap: 10px;
}

button {
  flex: 1;
  padding: 12px;
  border: none;
  cursor: pointer;
  border-radius: 10px;
  font-size: 16px;
  color: white;
  background: #4f46e5;
  transition: 0.3s;
}

button:hover {
  transform: translateY(-2px);
}

.reset {
  background: #ef4444;
}

.result {
  margin-top: 25px;
  text-align: center;
  padding: 20px;
  border-radius: 12px;
  background: #f3f4f6;
}

.result h2 {
  color: #4f46e5;
  margin-bottom: 10px;
}

.result p {
  font-size: 18px;
  font-weight: 600;
}

@media (max-width: 500px) {
  .buttons {
    flex-direction: column;
  }

  .card {
    padding: 20px;
  }
}
## OUTPUT


![alt text](<Screenshot 2026-12-02 140839.png>)


<img width="704" height="604" alt="Screenshot 2026-12-02 141613" src="https://github.com/user-attachments/assets/9cdb589c-0188-4c10-93b6-0740cde7c62f" />



## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.
