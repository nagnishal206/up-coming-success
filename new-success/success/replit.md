# ACTMS - Anti-Corruption Tender Management System

## Overview

ACTMS (Anti-Corruption Tender Management System) is a comprehensive web application designed to ensure transparency and integrity in government tender processes. The system combines traditional tender management functionality with advanced AI-powered anomaly detection to identify potentially fraudulent or suspicious bidding patterns. The platform serves as a centralized hub where government departments can publish tenders, companies can submit bids, and administrators can monitor the entire process for irregularities using machine learning algorithms.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes (September 14, 2025)

- **Project Import Setup**: Successfully imported and configured the GitHub project for Replit environment
- **Dependencies Installed**: All Python dependencies installed via uv package manager including Flask, scikit-learn, pandas, spaCy, etc.
- **Frontend Configuration**: Fixed JavaScript security dashboard error and improved chart creation with proper error handling
- **Workflow Setup**: Configured Flask application to run on port 5000 with proper host settings (0.0.0.0) for Replit environment
- **Deployment Ready**: Configured autoscale deployment settings for production use

## System Architecture

### Backend Architecture
The system uses a **Flask-based REST API** architecture with modular service components. The main application (`app.py`) serves as the central controller that orchestrates various specialized services:

- **Database Service**: SQLite-based data persistence layer handling tenders, bids, and audit logs with row-factory support for easy data access
- **ML Service**: Isolation Forest-based anomaly detection system for identifying suspicious bid patterns using scikit-learn
- **Chatbot Service**: AI integration (originally OpenAI GPT, later adapted to Google Gemini) with FAQ fallback for user assistance
- **NLP Service**: Text analysis service using spaCy for proposal evaluation and quality assessment
- **File Handler**: Secure file upload and validation system with hash verification using SHA-256

The Flask application is configured for both development and production environments with appropriate CORS settings and security measures.

### Frontend Architecture
The system uses a **static HTML/CSS/JavaScript frontend** with Tailwind CSS for styling and Chart.js for data visualization. The frontend communicates with the backend through RESTful API calls using the fetch API. The interface features a responsive design with a collapsible sidebar navigation and modern gradient styling.

### Data Storage Solutions
**SQLite Database** serves as the primary data store with three main tables:
- **Tenders**: Store tender information including metadata, deadlines, estimated values, and file references
- **Bids**: Store bid submissions with anomaly scores, suspicious flags, and proposal content
- **Audit Logs**: Track all system actions for transparency and accountability

File storage uses a **local filesystem approach** with uploads stored in `/uploads` directory and trained ML models persisted in `/models` directory using joblib serialization.

### Machine Learning Architecture
The system employs **Isolation Forest algorithm** from scikit-learn for unsupervised anomaly detection with:
- 10% contamination threshold for flagging suspicious bids
- Feature extraction from bid amounts, proposal text quality, timing patterns, company information, and NLP-derived metrics
- Model persistence and retraining capabilities through dedicated API endpoints
- Performance metrics tracking for model evaluation and testing

Features analyzed include bid amounts, proposal length, company name patterns, submission timing, readability scores, formality scores, and various text quality indicators.

### Security and Validation
Multi-layered security approach includes:
- **File validation**: Size limits (15MB), extension filtering (PDF, DOC, DOCX, TXT, RTF), and content verification
- **Hash verification**: SHA-256 hashing for file integrity checking and duplicate detection
- **Audit logging**: Comprehensive action tracking for all major operations including tender creation, bid submission, and alert resolution
- **Input sanitization**: Secure filename handling using werkzeug utilities and request validation

### API Design
RESTful API structure with JSON responses for frontend integration:
- Dashboard statistics endpoint for system overview
- CRUD operations for tenders and bids with file upload support
- Anomaly detection endpoints for suspicious bid identification
- Alert management system for AI-generated warnings
- Model training and testing endpoints for ML operations
- Chatbot integration for user support

## External Dependencies

### Core Framework Dependencies
- **Flask**: Web application framework with CORS support for cross-origin requests
- **SQLite3**: Built-in database engine for data persistence without external server requirements

### Machine Learning Stack
- **scikit-learn**: Provides Isolation Forest algorithm and preprocessing utilities (StandardScaler, LabelEncoder)
- **pandas**: Data manipulation and analysis for ML feature engineering
- **numpy**: Numerical computing support for ML operations
- **joblib**: Model serialization and persistence

### Natural Language Processing
- **spaCy**: Advanced NLP library with English language model (en_core_web_sm) for text analysis
- **Google Gemini API**: AI chatbot integration (evolved from original OpenAI GPT requirement)

### File Handling and Security
- **werkzeug**: Secure filename handling and file upload utilities
- **hashlib**: Built-in Python library for SHA-256 file integrity verification

### Development and Utilities
- **python-dotenv**: Environment variable management for API keys and configuration
- **flask-cors**: Cross-Origin Resource Sharing support for frontend integration

### Optional Dependencies
The system includes fallback mechanisms for missing dependencies, particularly for spaCy models and AI API integrations, ensuring core functionality remains available even when optional components are unavailable.