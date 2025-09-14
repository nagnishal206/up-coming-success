# ACTMS - Anti-Corruption Tender Management System

## Overview

ACTMS (Anti-Corruption Tender Management System) is a comprehensive web application designed to ensure transparency and integrity in government tender processes. The system combines traditional tender management with AI-powered anomaly detection to identify suspicious bidding patterns and maintain accountability. The platform serves as a centralized hub where government departments can publish tenders, companies can submit bids, and administrators can monitor the entire process for irregularities using machine learning algorithms.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Backend Architecture
The system uses a **Flask-based REST API** architecture with modular service components. The main application (`app.py`) serves as the central controller that orchestrates various specialized services:

- **Database Service**: SQLite-based data persistence layer handling tenders, bids, and audit logs with row-factory support for easy data access
- **ML Service**: Isolation Forest-based anomaly detection system for identifying suspicious bid patterns using scikit-learn
- **Chatbot Service**: AI integration (Google Gemini) with FAQ fallback for user assistance and support
- **NLP Service**: Text analysis service using spaCy for proposal evaluation and quality assessment
- **File Handler**: Secure file upload and validation system with hash verification using SHA-256

The Flask application is configured for both development and production environments with appropriate CORS settings and security measures.

### Frontend Architecture
The system uses a **static HTML/CSS/JavaScript frontend** with Tailwind CSS for responsive styling and Chart.js for data visualization. The frontend communicates with the backend through RESTful API calls using the fetch API. The interface includes a responsive sidebar navigation, dashboard with statistics, and interactive forms for tender and bid management.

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
- **Hash verification**: SHA-256 hashing for file integrity checking
- **Audit logging**: Comprehensive action tracking for all major operations
- **Input sanitization**: Secure filename handling and request validation

## External Dependencies

### Python Libraries
- **Flask & Flask-CORS**: Web framework and cross-origin resource sharing
- **scikit-learn**: Machine learning library for Isolation Forest anomaly detection
- **pandas & numpy**: Data manipulation and numerical computing
- **spaCy**: Natural language processing for text analysis
- **joblib**: Model serialization and persistence
- **google-genai**: Google Gemini AI integration for chatbot functionality

### Frontend Libraries
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Chart.js**: JavaScript charting library for dashboard visualizations
- **Google Fonts (Inter)**: Typography for consistent UI appearance

### File Storage
- **Local filesystem**: File uploads stored in `/uploads` directory
- **SQLite**: Embedded database for development and small-scale deployments

### AI Services
- **Google Gemini API**: AI-powered chatbot responses with FAQ fallback system
- **spaCy English Model**: Natural language processing capabilities for text analysis

### Development Tools
- **Python 3.x**: Runtime environment
- **uv package manager**: Dependency management and installation
- **Replit**: Development and deployment environment