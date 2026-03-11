# AI-Powered Research Assistant

An AI-based research assistant that automatically gathers information from the internet and generates structured research summaries using a local Large Language Model (Llama3).

## Overview

This project helps users quickly perform research on any topic.
The system retrieves information from the internet using DuckDuckGo search and processes the data using a local LLM to generate meaningful insights.

The assistant produces:

* A short summary
* Key points
* Applications
* Conclusion

## Features

* Automated internet research
* AI-generated summaries
* Key point extraction
* Application analysis
* Local LLM processing (no external API required)

## Technologies Used

* Python
* LangChain
* Ollama
* Llama3 (Local Large Language Model)
* DuckDuckGo Search API

## Project Structure

AI-Research-Assistant
│
├── research_assistant.py
├── README.md
└── requirements.txt

## Installation

1. Clone the repository

git clone https://github.com/yourusername/AI-Research-Assistant.git

2. Navigate to the project folder

cd AI-Research-Assistant

3. Install required dependencies

pip install -r requirements.txt

## Setup Ollama

Install Ollama from:
https://ollama.com

Then download the Llama3 model:

ollama pull llama3

## Run the Project

python research_assistant.py

Enter a research topic and the system will generate structured research output.

## Example Input

Machine Learning Applications in Healthcare

## Example Output

* Summary
* Key Points
* Applications
* Conclusion

## Future Improvements

* Web interface using Streamlit
* Multi-agent research system
* Automatic PDF report generation
* Research paper summarization

## Author

Anusri Katta
