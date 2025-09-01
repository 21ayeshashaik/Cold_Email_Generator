# Cold Email Generator

A Streamlit web app that automatically generates personalized cold emails based on job postings. By inputting a job URL, the app extracts job details and required skills, then crafts tailored outreach emails referencing your relevant portfolio projects.

## Features

- Input URLs for job postings or similar pages
- Automatic extraction of job details and desired skills using NLP
- Query portfolio links that match the required skills
- Generate professional, customized cold emails ready to send
- Simple, interactive Streamlit interface with real-time email previews

## Installation

1. Clone the repository:
git clone https://github.com/21ayeshashaik/Cold_Email_Generator.git
cd cold-email-generator

2. Install the required packages:
pip install -r requirements.txt


## Usage

Run the Streamlit app: streamlit run main.py

Enter a job posting URL and click "Submit" to generate cold emails tailored to the job description and your portfolio.

## Project Structure

- `main.py`: Main Streamlit app
- `chains.py`: Language model chains for job extraction and email writing
- `portfolio.py`: Manages portfolio data and queries relevant project links
- `utils.py`: Utility functions including text cleaning
- `requirements.txt`: Python dependencies

## Dependencies

- streamlit
- langchain-community
- Other dependencies as listed in `requirements.txt`

## Contributing

Feel free to submit issues or pull requests to improve this tool!

## License

MIT License

---

This README provides an overview of the project, how to run it, and its main components. Adjust the repository URL and file names as appropriate for your implementation.
