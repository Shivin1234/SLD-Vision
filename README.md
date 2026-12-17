# SLD-Vision

## Overview
SLD-Vision is a multi-model AI API designed for object detection tasks, leveraging advanced deep learning architectures such as Faster R-CNN, RetinaNet, and RT-DETR. The application is built using FastAPI for the backend and React with Vite for the frontend, providing a responsive and efficient user interface for interacting with the detection models.

## Context-Driven Focus / Key Highlights
- **Multi-Model Support**: The API supports multiple object detection models, allowing users to choose the most suitable one for their needs.
- **Sliced Inference**: The RT-DETR model supports sliced inference, enabling efficient processing of large images.
- **User-Friendly Interface**: The frontend is designed to be intuitive, allowing users to easily upload images and view results.

## Detected Languages & Tech Stack
| Component       | Technology/Framework        |
|------------------|-----------------------------|
| Backend          | Python                      |
| Web Framework    | FastAPI                     |
| Machine Learning | PyTorch                     |
| Object Detection  | torchvision, custom models  |
| Database         | MongoDB (via Motor)        |
| Frontend         | React, Vite                 |
| Styling          | CSS                         |

## Architecture
```mermaid
flowchart TD
    A[User Interface] -->|HTTP Requests| B[FastAPI Backend]
    B -->|MongoDB Queries| C[MongoDB Atlas]
    B -->|Model Inference| D[Detection Models]
    D -->|Results| B
    B -->|HTTP Responses| A
```

### Step-by-Step Flow
1. **User Interaction**: The user interacts with the frontend interface, sending requests for image analysis.
2. **API Request**: The frontend sends an HTTP request to the FastAPI backend with the image data.
3. **Model Inference**: The backend processes the request, loading the appropriate detection model and performing inference on the provided image.
4. **Database Interaction**: The backend may store or retrieve data from MongoDB, such as inference results or historical data.
5. **Response**: The backend sends the inference results back to the frontend, which displays them to the user.

## File/Module Breakdown
| File/Module                | Responsibilities                                                                 |
|-----------------------------|----------------------------------------------------------------------------------|
| `backend/main.py`          | Main entry point for the FastAPI application, handles model loading and API routes. |
| `backend/database.py`       | MongoDB connection and data persistence helpers.                                 |
| `backend/frcnn.py`         | Implementation of the Faster R-CNN model loading and inference.                  |
| `backend/RetinaNet.py`     | Implementation of the RetinaNet model loading and inference.                     |
| `backend/Rtdetr.py`        | RT-DETR model loading and inference, including sliced inference capabilities.     |
| `backend/RTDETRV2.py`      | RT-DETRv2 model loading and inference.                                          |
| `frontend/src/App.jsx`     | Main React component, handles routing and state management for the UI.          |
| `frontend/src/App.css`     | CSS styles for the main application layout.                                      |
| `frontend/index.html`      | HTML template for the React application.                                         |

## Setup/Commands
| Command                          | Description                                  |
|----------------------------------|----------------------------------------------|
| `pip install -r requirements.txt`| Install backend dependencies.                |
| `uvicorn backend.main:app --reload` | Start the FastAPI backend server.          |
| `npm install`                   | Install frontend dependencies.               |
| `npm run dev`                   | Start the Vite development server for the frontend. |

## Environment Variables
| Variable          | Description                                   |
|-------------------|-----------------------------------------------|
| `MONGO_URI`       | MongoDB connection string.                    |
| `MONGO_DATABASE`  | Name of the MongoDB database.                 |
| `MONGO_COLLECTION`| Name of the collection in MongoDB.            |

## API/CLI Details
### API Endpoints
- **POST /api/compare-old-new/{model_id}**: Compares results from old and new models based on uploaded images.

## Entrypoints
- `backend/main.py`
- `frontend/src/main.jsx`

## Integrations
- FastAPI
- PyTorch
- MongoDB

## Health Report
| Area                          | Status  | Detail                                           |
|-------------------------------|---------|--------------------------------------------------|
| Code Structure                | ok      | Code is well-structured with clear separation of concerns. |
| Dependencies                   | ok      | All required dependencies are listed in requirements.txt. |
| Configuration                  | ok      | Environment variables are defined and used correctly. |
| API & Endpoints                | ok      | API endpoints are defined and functional.       |
| README Sync                    | ok      | README is up-to-date with the current implementation. |