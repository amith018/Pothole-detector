# Pothole Mapper System Documentation

This document provides technical details about the Pothole Mapper architecture, data flowing, AI detection logic, and API endpoints.

## 1. System Architecture

The application is built on a modern 3-tier microservice architecture:
1. **Frontend (Vite + React)**: A client-side Single Page Application (SPA). Connects directly to the Backend API via HTTP requests. Handles Map rendering (Leaflet) and image uploads.
2. **Backend (Node.js + Express)**: A RESTful Node API that acts as the primary orchestrator. It stores reports in MongoDB and forwards uploaded images to the AI Service for severity scoring.
3. **AI Service (Python + Flask)**: An isolated microservice that processes base64-encoded image payloads using OpenCV to detect potholes and assess severity.

## 2. API Endpoints (Backend)

The primary Backend API (`process.env.VITE_API_URL`) exposes the following endpoints:

### Pothole Management
- **`GET /api/potholes`**
  - **Query Params**: `severity`, `status`, `limit` (default: 500)
  - **Description**: Returns a list of pothole reports, sorted by newest first.

- **`GET /api/potholes/:id`**
  - **Description**: Returns the details of a specific pothole report.

- **`POST /api/potholes`**
  - **Content-Type**: `multipart/form-data`
  - **Payload**: `lat`, `lng`, `description`, `address`, `reportedBy`, `image` (File)
  - **Description**: Creates a new pothole report. Automatically forwards the `image` to the AI Service.

- **`PUT /api/potholes/:id`**
  - **Content-Type**: `application/json`
  - **Payload**: `status` (e.g., pending, assigned, fixed), `description`
  - **Description**: Updates the status of an existing report.

- **`DELETE /api/potholes/:id`**
  - **Description**: Deletes a report and removes the associated image from storage.

### Analytics
- **`GET /api/potholes/analytics`**
  - **Description**: Returns aggregated statistics including total counts, counts grouped by severity and status, and the top 5 high-risk geographic zones for the admin dashboard.

## 3. API Endpoints (AI Service)

The AI Microservice (`process.env.AI_SERVICE_URL`) acts internally and is accessed by the Node Backend:

- **`GET /health`**
  - **Description**: Simple health check endpoint.

- **`POST /detect`**
  - **Content-Type**: `application/json`
  - **Payload**: `{ "image": "<base64_string>", "mimeType": "image/jpeg" }`
  - **Description**: Analyzes the image and returns severity estimations.
  - **Response Structure**:
    ```json
    {
      "detected": true,
      "severity": "High",
      "confidence": 0.85,
      "contour_count": 5,
      "total_area": 12500,
      "area_ratio": 0.15
    }
    ```

## 4. AI Detection Workflow (OpenCV)

The `ai-service` applies traditional computer vision techniques to detect potholes without needing a GPU:
1. **Pre-processing**: Decodes the base64 payload into an OpenCV numpy array and converts it to Grayscale.
2. **Enhancement**: Applies CLAHE (Contrast Limited Adaptive Histogram Equalization) and Gaussian Blur to cancel out road noise.
3. **Edge Detection**: Uses `cv2.Canny` with dynamic Otsu-like thresholding based on image median intensity.
4. **Contour Analysis**: Dilates edges to close gaps, then uses `cv2.findContours`.
5. **Severity Scoring**: Analyzes the remaining contours. Large irregular contours indicate `High` severity, while smaller clusters trigger `Low` or `Medium` severity.

## 5. Storage (MongoDB)

The data model for a **Pothole** report contains the following key fields:
- `lat` & `lng` (Coordinates for the heatmap)
- `severity` (`Low`, `Medium`, `High`)
- `status` (e.g., `Pending`, `Reviewed`, `Repaired`)
- `confidence` (AI confidence score 0.0-1.0)
- `imagePath` (String URL referencing the stored image)

> *Note: By default, images are stored locally in `backend/uploads`. For production environments like Render, ephemeral storage means uploads will be lost upon restart unless a persistent disk is attached.*
