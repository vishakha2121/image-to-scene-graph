# Image to Scene Graph
### AI-Powered Image-to-Structured World Representation Using Gemini Vision, Python, FastAPI and React

<p align="center">

**Transform Images and Video Frames into Structured, Machine-Readable Scene Graphs**

An AI-powered full-stack application that understands visual scenes, identifies objects, extracts their attributes, detects spatial relationships, and converts visual information into structured JSON representations.

</p>

---

## Table of Contents

1. Project Overview
2. Problem Statement
3. Project Objectives
4. Key Features
5. System Architecture
6. Technology Stack
7. Complete Project Workflow
8. Scene Graph Representation
9. Backend Architecture
10. Frontend Architecture
11. Database Design
12. Gemini Vision Integration
13. Video Processing Pipeline
14. API Documentation
15. Project Folder Structure
16. Installation and Setup
17. Environment Configuration
18. Running the Application
19. User Interface
20. Example Output
21. Error Handling and Validation
22. Testing
23. Performance Considerations
24. Security Considerations
25. Future Enhancements
26. Learning Outcomes
27. Interview Discussion Points
28. Troubleshooting
29. License
30. Author

---

# 1. Project Overview

**Image to Scene Graph** is an AI-powered visual understanding application designed to transform unstructured visual information into structured representations of the real world.

Traditional image-processing applications generally focus on identifying objects or classifying images. However, understanding a visual scene requires more than simply recognizing individual objects.

For example, when analyzing an image containing a person, a table, a laptop, and a coffee cup, an intelligent system should understand:

- Which objects are present?
- What are their visual characteristics?
- Where are they located?
- How are they positioned relative to one another?
- What spatial relationships exist between them?
- How can this information be represented in a structured format?

This project addresses these questions by using Google's Gemini Vision API to analyze images and video frames and generate structured scene graphs.

The application provides a complete workflow:

**Image/Video Upload → Visual Understanding → Object Detection and Description → Attribute Extraction → Spatial Relationship Identification → Scene Graph Generation → Interactive Visualization → Database Storage**

The generated information is presented through a modern React-based interface, allowing users to inspect visual objects, explore their attributes, understand spatial relationships, and examine the complete JSON representation.

The project uses a cloud-based AI model, making it suitable for development on CPU-only computers without requiring a dedicated GPU.

## 2. Problem Statement

Images and videos contain large amounts of visual information, but this information is not naturally available in a structured format.

A computer can store an image as pixels, but applications that need to reason about the contents of an image require a more meaningful representation.

Consider a photograph containing:

- One person
- One laptop
- One wooden table
- One chair
- One coffee cup

Simply identifying these objects does not provide a complete understanding of the scene.

The application must also identify relationships such as:

- The laptop is ON the table.
- The coffee cup is NEXT TO the laptop.
- The person is BEHIND the table.
- The chair is NEAR the table.

The objective of this project is to develop a system that converts visual information into structured scene graphs containing objects, attributes, and relationships.

## 3. Project Objectives

The primary objectives are:

1. Develop an image-upload interface for visual scene analysis.
2. Support video uploads and frame extraction.
3. Integrate Gemini Vision API for visual understanding.
4. Identify multiple objects within a visual scene.
5. Extract object-level attributes.
6. Identify spatial relationships between objects.
7. Generate structured JSON scene graphs.
8. Store image metadata and analysis results in SQLite.
9. Visualize scene graphs using interactive graph components.
10. Provide historical access to previously analyzed images.
11. Build a clean, responsive React user interface.
12. Develop a complete Python-based backend using FastAPI.

## 4. Key Features

### 4.1 Image Upload and Analysis

Users can upload images for automated scene understanding.

Supported capabilities include:

- Image file selection.
- Drag-and-drop uploading.
- Image preview.
- File validation.
- Upload progress indication.
- Gemini-powered visual analysis.
- Structured scene graph generation.

### 4.2 Video Upload and Frame Extraction

The application also supports video-based scene analysis.

The video-processing module uses OpenCV to extract representative frames from uploaded videos.

Features include:

- Video file uploading.
- Video metadata extraction.
- Frame extraction.
- Frame-by-frame analysis.
- Individual scene graph generation for extracted frames.
- Timestamp-based frame identification.

### 4.3 Object Identification

The AI analyzes visual content and identifies objects present in the scene.

Example:

- Person
- Car
- Dog
- Tree
- Laptop
- Table
- Chair
- Building
- Road

Each object receives a unique identifier within its scene graph.

### 4.4 Object Attribute Extraction

The system extracts descriptive attributes for identified objects.

Possible attributes include:

| Attribute | Description |
|---|---|
| Color | Visual color of an object |
| Size | Estimated relative size |
| Shape | General visual shape |
| Material | Apparent material |
| Position | Approximate image location |
| State | Visible condition or state |
| Category | Object classification |

These attributes are generated from visual interpretation and should not be considered guaranteed physical measurements.

### 4.5 Spatial Relationship Detection

The system identifies relationships between objects.

Examples:

- LEFT_OF
- RIGHT_OF
- ABOVE
- BELOW
- ON
- UNDER
- NEXT_TO
- IN_FRONT_OF
- BEHIND
- INSIDE
- NEAR

Each relationship connects two objects through a descriptive predicate.

### 4.6 Interactive Scene Graph Visualization

The frontend provides a visual representation of generated scene graphs.

Users can explore:

- Object nodes.
- Relationship edges.
- Object identifiers.
- Object attributes.
- Relationship labels.
- Graph connections.

React Flow is used for interactive graph visualization.

### 4.7 Analysis History

Previously analyzed images and videos are stored in the database.

Users can:

- View previous analyses.
- Open saved scene graphs.
- Review extracted objects.
- Inspect relationships.
- Access previous JSON results.
- Delete analysis records.

### 4.8 JSON Export and Inspection

The generated scene graph is available in structured JSON format.

Users can inspect and reuse the output for other applications, experiments, or research workflows.

---

# 5. System Architecture

The application follows a modular full-stack architecture.

## High-Level Architecture

```text
                 USER
                   |
                   v
          REACT FRONTEND
                   |
          Image / Video Upload
                   |
                   v
             FASTAPI
              BACKEND
                   |
          File Validation
                   |
             +-----+-----+
             |           |
             v           v
        IMAGE SERVICE  VIDEO SERVICE
             |           |
             |       OpenCV Frame
             |        Extraction
             |           |
             +-----+-----+
                   |
                   v
           GEMINI VISION API
                   |
           Visual Understanding
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Objects  Attributes Relationships
          |        |        |
          +--------+--------+
                   |
                   v
            GRAPH BUILDER
                   |
           JSON NORMALIZATION
                   |
             +-----+-----+
             |           |
             v           v
         SQLITE DB   API RESPONSE
                         |
                         v
                   REACT FRONTEND
                         |
              +----------+----------+
              |          |          |
              v          v          v
           Object     Graph      JSON
           Viewer   Visualization Export
```

## Architecture Components

**Frontend:** Responsible for user interaction, file uploading, analysis results, and graph visualization.

**Backend:** Handles API requests, file validation, image and video processing, AI integration, and database operations.

**Gemini Vision API:** Analyzes visual inputs and generates structured scene information.

**Graph Builder:** Validates and normalizes AI-generated output into the application's scene graph format.

**SQLite:** Stores uploaded-file metadata, scene graph records, objects, and relationships.

---

# 6. Technology Stack

## Frontend Technologies

| Technology | Purpose |
|---|---|
| React.js | User interface |
| Vite | Frontend development environment |
| JavaScript | Application logic |
| Tailwind CSS | UI styling |
| Axios | Backend API communication |
| React Router DOM | Application navigation |
| React Flow | Interactive graph visualization |
| Lucide React | Icons |

## Backend Technologies

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API framework |
| Uvicorn | ASGI application server |
| Pydantic | Data validation |
| SQLAlchemy | Database ORM |
| Python Multipart | File uploads |
| Pillow | Image processing |
| OpenCV | Video frame extraction |
| Google Gen AI SDK | Gemini API integration |
| Python Dotenv | Environment configuration |

## Database

**SQLite**

SQLite is used because it is lightweight, file-based, and does not require a separate database server.

## AI Technology

**Google Gemini Vision API**

Gemini is responsible for understanding images and extracting:

- Objects.
- Attributes.
- Spatial relationships.
- Scene descriptions.
- Structured scene graph information.

The application uses cloud-based AI inference instead of running large vision models locally.

---

# 7. Complete Project Workflow

The application follows a sequence of processing stages.

### Stage 1: Upload

The user uploads an image or video through the React interface.

### Stage 2: Validation

The backend validates:

- File extension.
- MIME type.
- File size.
- File readability.
- Supported media format.

### Stage 3: Media Processing

For images, the backend prepares the uploaded image for Gemini analysis.

For videos, OpenCV extracts selected frames.

### Stage 4: AI Analysis

The backend sends the image or extracted frame to Gemini Vision API with a structured prompt.

The model analyzes the scene and generates information about objects, attributes, and relationships.

### Stage 5: Graph Construction

The graph builder processes the model response.

It performs:

- JSON parsing.
- Required-field validation.
- Object identifier normalization.
- Relationship reference validation.
- Attribute normalization.
- Output structure validation.

### Stage 6: Database Storage

The system stores:

- Uploaded file information.
- Analysis metadata.
- Scene graph JSON.
- Detected objects.
- Spatial relationships.

### Stage 7: Frontend Visualization

The frontend receives the structured response and displays the results through object cards, graph visualization, and JSON inspection.

---

# 8. Scene Graph Representation

A scene graph represents a visual scene through interconnected objects.

It contains three primary components.

## 8.1 Objects

Objects represent entities identified within the image.

Example:

```json
{
  "id": 1,
  "label": "laptop",
  "confidence": null,
  "attributes": {
    "color": "silver",
    "material": "metal",
    "position": "center"
  },
  "bbox": null
}
```

## 8.2 Relationships

Relationships describe how two objects are spatially connected.

Example:

```json
{
  "subject": 1,
  "predicate": "ON",
  "object": 2
}
```

This indicates that object 1 is positioned on object 2.

## 8.3 Complete Scene Graph

Example output:

```json
{
  "scene_description": "A person working on a laptop at a table.",
  "objects": [
    {
      "id": 1,
      "label": "person",
      "confidence": null,
      "attributes": {
        "position": "left",
        "clothing": "blue shirt"
      },
      "bbox": null
    },
    {
      "id": 2,
      "label": "laptop",
      "confidence": null,
      "attributes": {
        "color": "silver",
        "position": "center"
      },
      "bbox": null
    },
    {
      "id": 3,
      "label": "table",
      "confidence": null,
      "attributes": {
        "material": "wood"
      },
      "bbox": null
    }
  ],
  "relationships": [
    {
      "subject": 1,
      "predicate": "IN_FRONT_OF",
      "object": 3
    },
    {
      "subject": 2,
      "predicate": "ON",
      "object": 3
    }
  ]
}
```

**Note:** This is an illustrative representation. Confidence scores and bounding boxes should only be populated when the model or a separate detection component actually provides them. The relationship labels are semantic interpretations, not guaranteed geometric measurements.

---

# 9. Backend Architecture

The backend is developed using Python and FastAPI.

Its responsibilities include:

- API management.
- File uploading.
- File validation.
- Gemini integration.
- Image processing.
- Video processing.
- Scene graph generation.
- Database operations.
- Error handling.
- Response serialization.

## Backend Modules

### main.py

The main application entry point.

Responsibilities:

- Initialize FastAPI.
- Register API routers.
- Configure CORS.
- Initialize application components.
- Expose the application health endpoint.

### config.py

Manages application configuration.

Responsibilities:

- Load environment variables.
- Read Gemini API credentials.
- Configure database paths.
- Define upload directories.
- Manage application settings.

### database.py

Handles SQLite database connectivity using SQLAlchemy.

### models/db_models.py

Defines the database entities.

### models/schemas.py

Defines Pydantic request and response schemas.

### routers/upload.py

Handles image and video uploading and initiates the analysis workflow.

### routers/scene_graph.py

Provides endpoints for retrieving and managing generated scene graphs.

### routers/health.py

Provides application health information.

### services/gemini_service.py

Responsible for communication with Gemini Vision API.

### services/video_service.py

Uses OpenCV to extract frames from video files.

### services/graph_builder.py

Converts AI-generated responses into validated scene graph structures.

### services/image_service.py

Handles image storage, loading, and thumbnail generation.

### utils/file_utils.py

Contains reusable file validation and file-management utilities.

### utils/prompt_templates.py

Contains prompts used for structured scene graph extraction.

### utils/logger.py

Provides application logging.

---

# 10. Frontend Architecture

The frontend is developed using React and Vite.

It provides a modern, responsive interface for uploading media, analyzing scenes, exploring graph structures, and accessing historical results.

## Main Application Pages

### Home Page

The landing page introduces the application and provides the primary upload interface.

Features:

- Application overview.
- Image upload.
- Video upload.
- Drag-and-drop interaction.
- Supported file information.
- Recent analysis information.

### Analyze Page

Displays the results of the visual analysis.

Features:

- Uploaded image preview.
- Scene description.
- Total detected objects.
- Total relationships.
- Object attribute cards.
- Interactive scene graph.
- JSON viewer.

### History Page

Displays previously analyzed media.

Features:

- Analysis history.
- Upload timestamps.
- File information.
- Analysis status.
- Open previous results.
- Delete analysis records.

### Components

**ImageUploader.jsx:** Handles image selection and drag-and-drop uploading.

**VideoUploader.jsx:** Handles video uploads.

**UploadProgress.jsx:** Displays upload and processing progress.

**SceneGraphViewer.jsx:** Displays the complete graph.

**ObjectNode.jsx:** Represents an individual object.

**RelationshipEdge.jsx:** Represents a relationship between objects.

**AttributeBadge.jsx:** Displays object attributes.

**GraphCanvas.jsx:** Provides interactive graph rendering.

---

# 11. Database Design

The project uses SQLite to persist application data.

The database contains four primary tables.

## 11.1 Images Table

Stores information about uploaded media.

| Column | Description |
|---|---|
| id | Primary key |
| filename | Uploaded filename |
| path | Stored file path |
| type | Image or video |
| uploaded_at | Upload timestamp |

## 11.2 Scene Graphs Table

Stores generated scene graph information.

| Column | Description |
|---|---|
| id | Primary key |
| image_id | Associated media ID |
| raw_json | Generated scene graph |
| created_at | Analysis timestamp |

## 11.3 Objects Table

Stores objects identified in scene graphs.

| Column | Description |
|---|---|
| id | Primary key |
| graph_id | Associated graph |
| label | Object name |
| confidence | Optional confidence value |
| bbox | Optional bounding box |

## 11.4 Relationships Table

Stores relationships between identified objects.

| Column | Description |
|---|---|
| id | Primary key |
| graph_id | Associated graph |
| subject_id | Source object |
| predicate | Relationship type |
| object_id | Target object |

The database uses relational references to connect media, graphs, objects, and relationships.

---

# 12. Gemini Vision Integration

Gemini Vision API is the primary AI component of this project.

It enables the application to understand visual content without requiring local GPU-based inference.

## AI Processing Responsibilities

1. Understand the uploaded image.
2. Identify visible objects.
3. Describe object characteristics.
4. Estimate object positions.
5. Identify spatial relationships.
6. Generate a scene description.
7. Return structured information.

## Structured Prompting

The backend sends a carefully designed prompt instructing Gemini to return valid JSON.

The expected response follows a defined schema containing:

- Scene description.
- Object identifiers.
- Object labels.
- Object attributes.
- Spatial relationships.
- Optional bounding boxes.
- Optional confidence information.

The backend must validate the returned structure before saving it.

## Why Gemini?

- Cloud-based inference.
- No dedicated GPU requirement.
- Multimodal capabilities.
- Natural-language visual understanding.
- Structured response generation.
- Easy integration with Python.

API availability, model names, request limits, and pricing depend on Google's current Gemini API offerings.

---

# 13. Video Processing Pipeline

The video-processing component uses OpenCV.

Instead of processing every video frame, the application extracts a limited number of representative frames.

This reduces unnecessary API requests and processing overhead.

## Processing Steps

1. Receive video file.
2. Validate video format.
3. Open video using OpenCV.
4. Extract video metadata.
5. Calculate selected frame positions.
6. Extract representative frames.
7. Save extracted frames.
8. Send frames to Gemini.
9. Generate individual scene graphs.
10. Associate each graph with its frame timestamp.

## Example Video Analysis

For a video containing a person entering a room:

- Frame 1: The room is empty.
- Frame 2: A person enters.
- Frame 3: The person stands near a table.
- Frame 4: The person sits on a chair.

The application can generate scene graphs for these selected frames.

This provides a frame-based representation of how the visible scene changes over time.

The project does not claim full object tracking or continuous temporal reasoning unless those capabilities are implemented separately.

---

# 14. API Documentation

The backend exposes REST API endpoints through FastAPI.

## Health API

**GET /health**

Checks whether the backend application is running.

Example response:

```json
{
  "status": "healthy",
  "message": "Image to Scene Graph API is running"
}
```

## Upload Image API

**POST /upload-image**

Uploads and analyzes an image.

Request:

- Content-Type: multipart/form-data
- File: Image file

Response:

- Upload information.
- Analysis status.
- Scene graph.
- Identified objects.
- Spatial relationships.

## Upload Video API

**POST /upload-video**

Uploads a video and starts frame-based scene analysis.

Request:

- Content-Type: multipart/form-data
- File: Video file

Response:

- Video information.
- Extracted frame information.
- Frame-level scene graphs.

## Get Scene Graph API

**GET /scene-graph/{id}**

Retrieves a previously generated scene graph.

## Get All Scene Graphs API

**GET /scene-graphs**

Returns previously stored analysis records.

## Delete Scene Graph API

**DELETE /scene-graph/{id}**

Deletes a selected scene graph record.

The exact response schemas and additional pagination parameters depend on the backend implementation.

## Interactive API Documentation

FastAPI automatically provides interactive API documentation.

After starting the backend, visit:

`http://localhost:8000/docs`

Alternative documentation:

`http://localhost:8000/redoc`

---

# 15. Project Folder Structure

The complete application is organized into separate frontend, backend, database, and documentation directories.

```text
image-to-scene-graph/
│
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│   ├── requirements.txt
│   ├── .env
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── db_models.py
│   │   └── schemas.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── upload.py
│   │   ├── scene_graph.py
│   │   └── health.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── gemini_service.py
│   │   ├── video_service.py
│   │   ├── graph_builder.py
│   │   └── image_service.py
│   │
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── file_utils.py
│   │   ├── prompt_templates.py
│   │   └── logger.py
│   │
│   ├── static/
│   │   └── uploads/
│   │       ├── images/
│   │       └── frames/
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_upload.py
│       ├── test_gemini_service.py
│       └── test_scene_graph.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   ├── .env
│   ├── eslint.config.js
│   │
│   ├── public/
│   │   └── favicon.svg
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   ├── client.js
│       │   ├── uploadApi.js
│       │   └── sceneGraphApi.js
│       │
│       ├── components/
│       │   ├── layout/
│       │   │   ├── Navbar.jsx
│       │   │   ├── Sidebar.jsx
│       │   │   └── Footer.jsx
│       │   │
│       │   ├── upload/
│       │   │   ├── ImageUploader.jsx
│       │   │   ├── VideoUploader.jsx
│       │   │   └── UploadProgress.jsx
│       │   │
│       │   ├── graph/
│       │   │   ├── SceneGraphViewer.jsx
│       │   │   ├── ObjectNode.jsx
│       │   │   ├── RelationshipEdge.jsx
│       │   │   ├── AttributeBadge.jsx
│       │   │   └── GraphCanvas.jsx
│       │   │
│       │   ├── history/
│       │   │   ├── HistoryList.jsx
│       │   │   └── HistoryCard.jsx
│       │   │
│       │   └── ui/
│       │       ├── Button.jsx
│       │       ├── Card.jsx
│       │       ├── Spinner.jsx
│       │       ├── Modal.jsx
│       │       ├── Toast.jsx
│       │       └── EmptyState.jsx
│       │
│       ├── pages/
│       │   ├── HomePage.jsx
│       │   ├── AnalyzePage.jsx
│       │   ├── HistoryPage.jsx
│       │   └── NotFoundPage.jsx
│       │
│       ├── hooks/
│       │   ├── useUpload.js
│       │   ├── useSceneGraph.js
│       │   └── useToast.js
│       │
│       ├── context/
│       │   └── AppContext.jsx
│       │
│       ├── utils/
│       │   ├── formatters.js
│       │   ├── graphLayout.js
│       │   └── constants.js
│       │
│       └── assets/
│           ├── styles/
│           │   └── theme.css
│           └── icons/
│
├── database/
│   ├── scene_graph.db
│   ├── schema.sql
│   └── seed.sql
│
└── docs/
    ├── API_DOCUMENTATION.md
    ├── ARCHITECTURE.md
    ├── SETUP_GUIDE.md
    └── screenshots/
```

---

# 16. Installation and Setup

Follow these instructions to set up the project locally.

## Prerequisites

Install the following software:

- Python 3.11 or newer.
- Node.js 20 or newer.
- npm.
- Git.
- Visual Studio Code.
- Google Gemini API key.

SQLite is included through the Python ecosystem and does not require a separate database server.

## Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/image-to-scene-graph.git

cd image-to-scene-graph
```

Replace YOUR_USERNAME with your GitHub username.

## Backend Installation

Navigate to the backend directory.

```bash
cd backend
```

Create a virtual environment.

```bash
python -m venv venv
```

Activate it on Windows PowerShell.

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies.

```bash
pip install -r requirements.txt
```

## Frontend Installation

Open another terminal.

```bash
cd frontend
```

Install Node.js dependencies.

```bash
npm install
```

---

# 17. Environment Configuration

The application requires a Gemini API key.

Create a `.env` file inside the backend directory.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key

DATABASE_URL=sqlite:///../database/scene_graph.db

UPLOAD_DIR=static/uploads

MAX_UPLOAD_SIZE=10485760

FRONTEND_URL=http://localhost:5173
```

Replace the placeholder with your actual API key.

Obtain an API key through:

https://aistudio.google.com/

Never upload your real API key to GitHub.

For the frontend, create an `.env` file:

```env
VITE_API_BASE_URL=http://localhost:8000
```

---

# 18. Running the Application

The backend and frontend run independently.

## Start Backend

Open a terminal inside the backend directory.

Activate the virtual environment and execute:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Backend URL:

http://localhost:8000

API documentation:

http://localhost:8000/docs

## Start Frontend

Open another terminal inside the frontend directory.

Execute:

```bash
npm run dev
```

Frontend URL:

http://localhost:5173

The React application communicates with FastAPI through HTTP requests.

---

# 19. User Interface

The application is designed to provide an attractive and easy-to-use visual experience.

## Dashboard

The dashboard provides a central location for accessing the application's features.

Expected interface elements:

- Application branding.
- Navigation sidebar.
- Dashboard statistics.
- Upload section.
- Recent analyses.
- Quick navigation.

## Upload Interface

The upload interface supports:

- Drag-and-drop interaction.
- Image selection.
- Video selection.
- File preview.
- Upload status.
- Analysis progress.

## Scene Analysis Interface

The analysis page presents the visual understanding results.

It includes:

- Original image preview.
- AI-generated scene description.
- Detected object cards.
- Attribute information.
- Relationship information.
- Interactive scene graph.

## Graph Visualization

The graph interface represents objects as nodes and relationships as connecting edges.

Users can interact with the graph to understand how different objects are connected.

## JSON Viewer

A dedicated JSON panel displays the complete structured scene graph.

The interface can also provide a copy or download option for the generated JSON.

## History Interface

The history page allows users to revisit earlier image and video analyses.

---

# 20. Example Output

Consider an image containing a person sitting at a table and using a laptop.

The application may generate:

**Scene Description:**

A person is sitting at a table while using a laptop. A coffee cup is placed beside the laptop.

**Detected Objects:**

1. Person
2. Laptop
3. Table
4. Coffee cup
5. Chair

**Detected Relationships:**

| Subject | Relationship | Object |
|---|---|---|
| Laptop | ON | Table |
| Coffee cup | NEXT_TO | Laptop |
| Person | SITTING_ON | Chair |
| Person | IN_FRONT_OF | Laptop |

The application converts this information into structured JSON and displays it through the graph visualization interface.

---

# 21. Error Handling and Validation

The application should handle errors gracefully.

Important validation scenarios include:

- Unsupported file format.
- File exceeds maximum allowed size.
- Empty upload.
- Corrupted image.
- Invalid video.
- Gemini API authentication failure.
- Gemini API rate limits.
- Network connectivity issues.
- Invalid AI-generated JSON.
- Missing required scene graph fields.
- Database operation failures.

The backend should return appropriate HTTP status codes and meaningful error messages.

The frontend should display user-friendly notifications rather than exposing internal stack traces.

---

# 22. Testing

Testing is important to verify that the application works correctly.

The project includes backend tests using pytest.

## Backend Testing

Test cases should cover:

- Health endpoint.
- Image upload validation.
- Video upload validation.
- Gemini service response handling.
- Scene graph JSON validation.
- Object extraction.
- Relationship extraction.
- Database persistence.
- Scene graph retrieval.
- Scene graph deletion.

Run backend tests:

```bash
pytest
```

## Frontend Testing

Verify:

- Application navigation.
- Image upload.
- Video upload.
- Preview rendering.
- Loading states.
- Error notifications.
- Scene graph visualization.
- History retrieval.
- Responsive layouts.

## End-to-End Testing

The complete workflow should be tested:

1. Start the backend.
2. Start the frontend.
3. Upload a valid image.
4. Wait for Gemini analysis.
5. Verify detected objects.
6. Verify object attributes.
7. Inspect spatial relationships.
8. Open the scene graph.
9. Verify JSON output.
10. Refresh the application.
11. Confirm that the analysis remains available in history.

---

# 23. Performance Considerations

The application is designed to run on CPU-only development machines.

The AI inference workload is handled through Gemini's cloud API.

Local processing is limited primarily to file handling, image preparation, database operations, and video frame extraction.

Performance considerations include:

- Avoid unnecessary image copies.
- Resize large images when appropriate.
- Limit video frame extraction.
- Avoid sending redundant frames to the API.
- Use efficient database queries.
- Validate files before processing.
- Handle API timeouts.
- Avoid excessive concurrent API requests.

Gemini response time depends on network connectivity, model availability, image complexity, and API limits.

---

# 24. Security Considerations

Although this project is intended for learning and experimentation, basic security practices should be followed.

- Keep API credentials in environment variables.
- Never commit `.env` files.
- Validate uploaded file types.
- Restrict upload sizes.
- Generate safe filenames.
- Avoid trusting user-supplied file paths.
- Validate AI-generated JSON.
- Handle exceptions safely.
- Configure CORS for the intended frontend origin.
- Avoid exposing sensitive server information in API responses.

The application is a local development and practice project, not a hardened production deployment.

---

# 25. Future Enhancements

The project provides a foundation for more advanced computer vision and visual reasoning applications.

Potential future enhancements include:

### 1. Advanced Object Detection

Integrate dedicated object detection models to obtain more precise object locations and bounding boxes.

### 2. Object Tracking

Track objects across consecutive video frames.

### 3. Temporal Scene Graphs

Represent how objects and relationships change over time.

### 4. Graph Export

Support exporting scene graphs into additional formats such as GraphML.

### 5. Natural Language Scene Queries

Allow users to ask questions such as:

- How many people are present?
- Which objects are on the table?
- Is there a vehicle near the building?
- What is located to the left of the person?

### 6. Multiple Image Analysis

Analyze multiple images and compare their scene structures.

### 7. Advanced Graph Analytics

Provide graph-based insights such as object connectivity and relationship distribution.

### 8. Scene Comparison

Compare scene graphs from different images to identify changes.

### 9. Improved Video Understanding

Introduce temporal reasoning and cross-frame object identity tracking.

### 10. Additional AI Model Support

Explore other multimodal models and compare their scene understanding performance.

---

# 26. Learning Outcomes

This project provides practical experience in multiple areas of software engineering and artificial intelligence.

## Artificial Intelligence

- Multimodal AI.
- Computer vision concepts.
- Visual scene understanding.
- Prompt engineering.
- Structured AI output.
- Spatial relationship extraction.

## Backend Development

- Python programming.
- FastAPI.
- REST API development.
- Pydantic validation.
- SQLAlchemy.
- File handling.
- Service-based architecture.

## Frontend Development

- React.
- Component-based architecture.
- API integration.
- State management.
- Interactive visualizations.
- Responsive UI development.

## Database Management

- SQLite.
- Relational database design.
- SQL queries.
- Database relationships.
- Persistent storage.

## Software Engineering

- Modular architecture.
- Error handling.
- Configuration management.
- Testing.
- Git and GitHub.
- Documentation.

---

# 27. Interview Discussion Points

This project demonstrates an understanding of the relationship between AI models, backend services, databases, and frontend visualization.

Important technical questions to prepare for include:

**Q1. What is a scene graph?**

A scene graph is a structured representation of a visual scene in which objects are represented as nodes and their relationships are represented as edges.

**Q2. Why is a scene graph useful?**

It converts visual information into structured semantic information that can be used for reasoning, querying, and downstream applications.

**Q3. Why did you use Gemini Vision API?**

Gemini provides cloud-based multimodal inference, allowing the application to analyze images without requiring a local GPU.

**Q4. Why did you use FastAPI?**

FastAPI provides a lightweight Python framework for building REST APIs, validating requests, and integrating AI services.

**Q5. Why did you use SQLite?**

SQLite is simple to configure, requires no separate database server, and is suitable for a local learning application.

**Q6. How do you extract relationships between objects?**

The application uses Gemini's visual understanding capabilities to identify spatial relationships and converts the returned information into subject-predicate-object triples.

**Q7. How do you process videos?**

OpenCV extracts representative frames, and the backend analyzes each selected frame independently using Gemini.

**Q8. How do you ensure valid scene graph output?**

The graph builder validates the model response against the expected schema, checks object identifiers, and verifies relationship references.

**Q9. What is the difference between object detection and scene graph generation?**

Object detection identifies objects and their locations, whereas scene graph generation also represents object attributes and relationships.

**Q10. Can the application run without a GPU?**

Yes. The application uses Gemini for cloud-based AI inference, while local processing is handled using lightweight Python services and OpenCV.

---

# 28. Troubleshooting

### Backend does not start

Check whether the virtual environment is activated and all Python dependencies are installed.

### Gemini API authentication error

Verify that the API key is correct and that the selected model is available to your API account.

### Frontend cannot connect to backend

Check the backend URL, frontend environment configuration, and CORS settings.

### Image upload fails

Verify the image format, file size, and backend upload configuration.

### Video processing fails

Verify that OpenCV is installed and that the uploaded video is supported and readable.

### Scene graph JSON is invalid

Review the Gemini prompt, inspect the raw model response, and verify the graph builder's validation logic.

### Database error

Check that the database directory exists and that the application has permission to create and access the SQLite database.

---

# 29. License

This project is developed for educational, experimentation, and learning purposes.

A suitable open-source license can be added to the repository depending on the intended distribution and reuse requirements.

---

# 30. Author

**Vishakha Katmore**

AI/ML Engineer | Generative AI | Computer Vision | Full-Stack Development

GitHub: https://github.com/vishakha2121

LinkedIn: https://www.linkedin.com/in/vishakha-katmore-402780278/

---

## Project Summary

Image to Scene Graph demonstrates how multimodal AI can transform unstructured visual information into structured representations of the world.

By combining Gemini Vision API, Python, FastAPI, React, SQLite, and interactive graph visualization, the application provides an end-to-end implementation of image-to-structured-world representation.

The project brings together visual understanding, object attributes, spatial relationships, graph construction, API development, database management, and frontend engineering in one application.

**From pixels to objects. From objects to relationships. From relationships to structured scene understanding.**

