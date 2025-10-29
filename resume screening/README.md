<h1 align="center">🎓 PROJECT TEAM 🎓</h1>

<div align="center">
  <h2>
    NIRANJAN C (231501111)<br>
    PHOOJITHAA J (231501116)<br>
    MONISH S (231501103)
  </h2>
</div>

<hr>

# AI Resume Screening System

An intelligent resume screening application that uses Natural Language Processing (NLP) to analyze and evaluate resumes against job descriptions. Built with Dash and leveraging modern AI technologies for accurate candidate matching.

## output
![output1](Build-and-deployment-lab\resume_screening(23150111\23150116\23150103)\resume-screening\output1.png)

![output1](Build-and-deployment-lab\resume_screening(23150111\23150116\23150103)\resume-screening\output2.png)



## 🌟 Features

- Upload and process multiple PDF resumes
- Automatic text extraction from PDF documents
- AI-powered similarity matching with job descriptions
- Modern, responsive user interface with Bootstrap styling
- Real-time analysis and results display
- Docker containerization for easy deployment

## 🔧 Technical Stack

- **Frontend Framework**: Dash with Bootstrap components
- **Backend**: Python
- **ML/NLP**: Sentence Transformers
- **PDF Processing**: PDFPlumber
- **Containerization**: Docker

## 📋 Prerequisites

- Docker and Docker Compose
- Python 3.x (for local development)

## 🚀 Quick Start

1. Clone the repository
2. Navigate to the project directory
3. Start the application using Docker Compose:
   ```bash
   docker-compose up --build
   ```
4. Access the application at `http://localhost:8050`

## 💻 Local Development Setup

1. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the application:
   ```bash
   python app.py
   ```



## 🔍 Usage

1. Access the web interface
2. Upload candidate resumes in PDF format
3. The system will automatically:
   - Extract text from the PDFs
   - Analyze the content
   - Compare with job descriptions
   - Display matching scores and relevant information

