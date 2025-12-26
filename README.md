# VectorShift Frontend Technical Assessment

## Project Overview
This project implements a node-based pipeline editor using React Flow and FastAPI, fulfilling the requirements of the VectorShift Technical Assessment.

### Features
1.  **Node Abstraction**: A reusable `BaseNode` architecture for all node types.
2.  **Custom Nodes**: `Input`, `Output`, `Text`, `LLM` refactored, plus 5 new nodes: `Database`, `File`, `Translation`, `Note`, `API`.
3.  **Styling**: Premium dark mode design with glassmorphism UI.
4.  **Text Node Logic**: Auto-resizing text area and dynamic `{{ variable }}` handle creation.
5.  **Backend Integration**: Pipeline analysis (node/edge count, DAG detection) via a FastAPI backend.

## Verification Screenshots

### 1. Application Loaded
*The application interface showing the toolbar, canvas, and glassmorphism design.*
![Application Loaded](screenshots/application_loaded.png)

### 2. Pipeline Analysis Result
*The modal displaying the analysis results after submitting a pipeline.*
![Pipeline Analysis Result](screenshots/pipeline_analysis.png)

## Getting Started

### Prerequisites
*   Node.js (Frontend)
*   Python 3.8+ (Backend)

### Installation & Running

1.  **Frontend**
    ```bash
    cd frontend
    npm install
    npm start
    ```
    Runs on `http://localhost:3000`

2.  **Backend**
    ```bash
    cd backend
    pip install -r requirements.txt
    python -m uvicorn main:app --reload --port 8000
    ```
    Runs on `http://localhost:8000`
