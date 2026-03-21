# Pothole Severity Mapper with Live City Heatmap

A full-stack web application designed to identify, report, and map potholes across city streets. The project features a user-reporting interface, automated severity classification using Computer Vision, a live interactive heatmap, and a moderation dashboard.

## Project Structure

This project consists of three main components:

- `frontend/`: React-based user interface using Vite.
- `backend/`: Node.js + Express API server with MongoDB integration.
- `ai-service/`: Python/Flask microservice for analyzing pothole images and determining severity.

## Features

- **Interactive Map**: View a live city map displaying reported potholes. Includes clustering and heatmap visualizations using Leaflet.
- **Pothole Reporting**: Users can seamlessly report new potholes and attach images along with geographic coordinate data.
- **AI Severity Classification**: Automated analysis of uploaded images using computer vision (OpenCV) via our AI Service to determine the pothole's severity level.
- **Admin Dashboard**: A comprehensive interface to review, approve, or reject pothole reports and monitor overall analytics.

## Tech Stack

### Frontend
- React 19 (Vite)
- React Router DOM
- React Leaflet / Leaflet.js (Map, Heatmap, MarkerCluster)
- Axios for API requests
- Lucide React (Icons)
- React Hot Toast (Notifications)

### Backend
- Node.js & Express
- Mongoose (MongoDB ORM)
- Multer (File Upload Handling)
- dotenv (Environment Configuration)
- cors

### AI Service
- Python 3.x
- Flask
- OpenCV (opencv-python-headless)
- NumPy
- Pillow (Image Processing)

## Setup & Installation

Follow these steps to set up the development environment.

### Prerequisites
- Node.js (v18+ recommended)
- Python 3.8+
- MongoDB instance (local or MongoDB Atlas)

### 1. Environment Configuration

#### Backend Env (`backend/.env`)
Create a `.env` file in the `backend/` directory:
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
AI_SERVICE_URL=http://localhost:5001/analyze
```

#### AI Service Env (Optional)
By default, the Python AI Service runs on port `5001`.

### 2. Backend Setup
```bash
cd backend
npm install
npm run dev
```
*The backend server will run on http://localhost:5000.*

### 3. AI Service Setup
```bash
cd ai-service
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
*The AI service will run on http://localhost:5001.*

### 4. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
*The React frontend will be available at http://localhost:5173.*

## Usage

1. Start all three servers (Backend, AI Service, Frontend).
2. Open your browser and navigate to the frontend URL (usually `http://localhost:5173`).
3. Use the interface to browse the heatmap, view existing reports, or submit a new pothole report with an image.
4. Access the admin dashboard to moderate and analyze the reports.

## Production Deployment

### 1. AI Service (Render)
1. Create a new **Web Service** on Render connected to your repository.
2. Set the Root Directory to `ai-service`.
3. Set the Environment to `Python 3`.
4. Build Command: `pip install -r requirements.txt`
5. Start Command: `gunicorn app:app -b 0.0.0.0:$PORT`
6. Once deployed, note the provided Render URL (e.g., `https://pothole-ai.onrender.com`).

### 2. Backend (Render)
1. Create a new **Web Service** on Render.
2. Set the Root Directory to `backend`.
3. Set the Environment to `Node`.
4. Build Command: `npm install`
5. Start Command: `npm start`
6. Add Environment Variables:
   - `MONGO_URI`: Your production MongoDB connection string.
   - `AI_SERVICE_URL`: The URL of the AI Service from the previous step.
7. *Note on Storage*: Render web services have ephemeral storage. Add a **Persistent Disk** to your backend service mounted at `/uploads` if you want user uploaded images to be retained across deployments.

### 3. Frontend (Vercel)
1. Create a new **Project** on Vercel connected to your repository.
2. Set the Framework Preset to `Vite`.
3. Set the Root Directory to `frontend`.
4. Add the Environment Variable:
   - `VITE_API_URL`: The URL of your deployed Backend on Render.
5. Deploy. The `vercel.json` file included in the repository will automatically ensure React routing works properly.
