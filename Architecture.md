## System Architecture

Frontend (Next.js)
↓
Backend API (FastAPI)
↓
Validation Layer
↓
AI Model (YOLO)
↓
Detection Processing
↓
Report Generator

## Flow
1. User uploads image via frontend
2. Backend validates file (security checks)
3. Image is passed to YOLO model
4. Model returns detected objects
5. Results are structured and validated
6. Report generator maps results to DSAPT
7. Final output is returned to user

## Key Components
- Secure file upload handler
- YOLO inference integration
- Detection validation layer
- Report generation module