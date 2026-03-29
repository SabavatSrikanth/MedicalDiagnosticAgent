# Multi-Agent Medical Diagnosis System

[cite_start]This project is an AI-driven medical analysis tool that uses a **Multidisciplinary Team** of virtual specialists to analyze medical reports[cite: 1, 2, 3]. [cite_start]By leveraging concurrent agent execution, the system simulates a consultation between a Cardiologist, Psychologist, and Pulmonologist to provide a comprehensive final diagnosis[cite: 1, 2, 3].

## 🚀 Features

* [cite_start]**Concurrent Agent Execution:** Uses `ThreadPoolExecutor` to run multiple specialist agents simultaneously for faster processing[cite: 1, 2, 3].
* [cite_start]**Specialized Analysis:** Individual agents for Cardiology, Psychology, and Pulmonology analyze specific aspects of the patient's report[cite: 1, 2, 3].
* [cite_start]**Synthesis Logic:** A "Multidisciplinary Team" agent synthesizes reports from all specialists into a cohesive final diagnosis[cite: 1, 2, 3].
* [cite_start]**Gemini AI Integration:** Designed to be powered by Google Gemini (transitioning from OpenAI) for high-quality, cost-effective medical reasoning[cite: 1, 2, 3].

## 🛠️ Tech Stack

* [cite_start]**Language:** Python [cite: 1, 2, 3]
* [cite_start]**Framework:** LangChain / LangChain-Community [cite: 1, 2, 3]
* [cite_start]**LLM:** Google Gemini API (via `langchain-google-genai`) [cite: 1, 2, 3]
* [cite_start]**Concurrency:** Python `concurrent.futures` [cite: 1, 2, 3]
* [cite_start]**Environment Management:** `python-dotenv` [cite: 1, 2, 3]

## 📋 Prerequisites

Before running the project, ensure you have:
1.  Python 3.9+ installed.
2.  A **Gemini API Key** (obtainable for free from [Google AI Studio](https://aistudio.google.com/)).

## ⚙️ Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/medical-agent-system.git](https://github.com/your-username/medical-agent-system.git)
    cd medical-agent-system
    ```

2.  **Create a Virtual Environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment Variables:**
    [cite_start]Create a `.env` file in the root directory (this file is ignored by git for security)[cite: 1, 2, 3]:
    ```env
    GOOGLE_API_KEY=your_gemini_api_key_here
    ```

## 📂 Project Structure

* [cite_start]`main.py`: The entry point that orchestrates agent execution and saves results[cite: 1, 2, 3].
* [cite_start]`Utils/Agents.py`: Contains the logic for the specialized agents (Cardiologist, etc.)[cite: 1, 2, 3].
* [cite_start]`Medical Reports/`: Directory for input medical report text files[cite: 1, 2, 3].
* [cite_start]`results/`: Directory where the final `final_diagnosis.txt` is generated[cite: 1, 2, 3].
* [cite_start]`.gitignore`: Prevents sensitive files like `.env` and `__pycache__` from being uploaded[cite: 1, 2, 3].

## 🚦 How to Use

1.  [cite_start]Place your medical report (in `.txt` format) inside the `Medical Reports/` folder[cite: 1, 2, 3].
2.  [cite_start]Ensure the file path in `main.py` matches your report's name[cite: 1, 2, 3].
3.  Run the application:
    ```bash
    python main.py
    ```
4.  [cite_start]The final consolidated report will be generated in `results/final_diagnosis.txt`[cite: 1, 2, 3].

## 🛡️ Disclaimer

*This tool is for educational and research purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. Always seek the advice of a qualified healthcare provider with any questions regarding a medical condition.*
