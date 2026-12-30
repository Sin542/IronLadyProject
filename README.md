# Iron Lady Project – Chatbot & To-Do List

A Flask web app with an FAQ chatbot and a to-do list, both opened from a home page.

## Features
- **Chatbot:** answers questions about programs, duration, mode, certificates and mentors. It can use OpenAI for questions the keywords don't match.
- **To-Do List:** add and delete tasks. Tasks are saved in the browser's local storage.
- **Navigation:** both pages have a Back to Home button.

## Technologies
Python, Flask, HTML, CSS, JavaScript and the OpenAI API (optional)

## Project Structure
```
IronLadyProject/
├── app.py            # Flask server and chatbot logic
├── faq_data.json     # Questions, answers and keywords
├── requirements.txt  # Python packages
└── templates/        # Home, chatbot and to-do pages
```

## How to Run
```bash
git clone https://github.com/Sin542/IronLadyProject.git
cd IronLadyProject
pip install -r requirements.txt
python app.py
```
Then open http://127.0.0.1:5000 in your browser.

To turn on AI answers, set the `OPENAI_API_KEY` environment variable before running. Never put the key in the code.
