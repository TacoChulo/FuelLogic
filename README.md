# ⛽ Fuel Logic: The Reasoning Logistics Agent

> **Global Gemini 3 Hackathon Submission** > *Built with Google Gemini 3 Flash & Vibe Coding*

![Project Status](https://img.shields.io/badge/Status-Prototype-blue)
![AI Model](https://img.shields.io/badge/Model-Gemini%203%20Flash-gemini)
![Method](https://img.shields.io/badge/Built%20With-Vibe%20Coding-purple)

## 💡 Inspiration
We've all done it: driving 20 minutes out of our way to save a few cents on gas, only to realize later that we wasted more money on time and vehicle wear than we saved. 

**Fuel Logic** stops this irrational behavior. It isn't just a map; it's a **financial decision-support agent** that uses the reasoning capabilities of Gemini 3 to determine if a "cheaper" gas station is actually a "False Economy."

## 🚀 Key Features

-   **Smart Logistics Engine:** Calculates the *real* cost of a trip by factoring in distance, vehicle MPG, and fuel price.
-   **The Gemini Verdict:** Instead of boring notifications, the AI acts as a witty financial coach. It analyzes the math and gives you a sharp, personalized recommendation (e.g., *"Don't value your time at $0.50/hour just to save pennies"*).
-   **Real-Time Comparison:** Instantly compares "Close & Expensive" vs. "Far & Cheap" options.
-   **Imperial Unit Optimization:** Fully calibrated for the US market (Gallons/Miles/USD).

## 🛠️ How It Was Built: "Vibe Coding"

This project was created using **Google AI Studio** and the **Gemini 3** model through a process known as **"Vibe Coding"**. 

As a student developer, I acted as the **Architect**, while Gemini 3 acted as the **Full-Stack Engineer**.
1.  **System Prompting:** I designed a robust System Instruction that forces the model to perform multi-step mathematical reasoning before generating a response.
2.  **Iterative Design:** I used natural language to refine the UI from a simple chat to a full React-based dashboard.
3.  **Persona Tuning:** We tweaked the AI's personality from "Rude" to "Smart & Witty" to maximize user engagement without causing friction.

## 🧠 The Logic (System Prompt)

The core of the application relies on this reasoning loop:

1.  **Calculate Gross Savings:** `(Local Price - Far Price) * Volume`
2.  **Calculate Trip Overhead:** `(Round Trip Distance / Car MPG) * Avg Gas Price`
3.  **The Verdict:** If `Trip Overhead > Gross Savings`, the AI flags the trip as a financial loss and generates a warning.

## 📦 Tech Stack

* **Core Intelligence:** Google Gemini 3 Flash
* **Platform:** Google AI Studio
* **Frontend Generation:** React (via AI prompting)
* **Styling:** CSS / Tailwind (via AI prompting)

## 🏁 Getting Started

Since this project was built within Google AI Studio:
1.  Open the prompt file (included in repo).
2.  Run the prototype in a React environment or import the System Instructions into your own Gemini API instance.

## 🤝 Contributing

This is a hackathon prototype, but suggestions are welcome! Feel free to open an issue if you find a logic bug in the financial calculations.

---
*Created by [TacoChulo] for the Gemini 3 Developer Competition.*
