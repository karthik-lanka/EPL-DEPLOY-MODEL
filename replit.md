# EPL Prediction Hub

## Overview
AI-powered Premier League prediction application with machine learning models for goal scoring and assist predictions.

## Project Structure

### Core Application
- **Flask Web App** running on port 5000
- **Two ML Models**:
  1. Goal Scorer Prediction (Gradient Boosting Regressor)
  2. Top Assist Provider Prediction (Random Forest Regressor)

### Key Features
1. **Landing Page**: Modern UI with two prediction options
2. **Goal Scorer Prediction**: Predicts season goals based on player stats
3. **Top Assist Prediction**: Predicts season assists based on player stats

## Technical Stack
- Python 3.11
- Flask 2.2.5
- scikit-learn 1.2.2
- pandas 2.2.2
- numpy 1.25.2
- gunicorn 20.1.0 (production server)

## Model Files
- `model.pkl` - Goal scorer prediction model
- `imputer.pkl` - Data imputer for missing values
- `label_encoder.pkl` - Encodes player positions for goal model
- `assist_model.pkl` - Top assist prediction model (R² 0.9757)
- `assist_label_encoder.pkl` - Encodes player positions for assist model
- `features.txt` - Goal scorer feature list
- `assist_features.txt` - Assist model feature list
- `topassist.csv` - Historical assist data (322 records)

## Deployment

### Development (Replit)
- Workflow configured to run Flask app on port 5000
- Access via Replit webview

### Production (Render)
- Complete deployment package ready
- Uses gunicorn as production WSGI server
- See `RENDER_DEPLOYMENT_GUIDE.md` for detailed instructions

## Recent Changes
- 2025-10-01: Replaced match winner with top assist prediction
  - Trained new Random Forest model for assist prediction (97.57% accuracy)
  - Created clean form layout without section headings
  - Removed match winner files and dependencies
  - Updated all templates and routes
  - Created comprehensive Render deployment guide
- 2025-10-01: GitHub import setup completed for Replit environment
  - Installed Python 3.11 module and all dependencies
  - Configured Flask workflow to run on port 5000 with webview output
  - Configured deployment with gunicorn for autoscale production deployment

## Architecture
```
/
├── app.py                    # Main Flask application
├── templates/                # HTML templates
│   ├── home.html            # Landing page
│   ├── goal_scorer.html     # Goal prediction form
│   └── top_assist.html      # Assist prediction form
├── static/
│   └── style.css            # Modern CSS with gradients
├── model.pkl                # Goal scorer ML model
├── imputer.pkl              # Data imputer
├── label_encoder.pkl        # Goal model label encoder
├── assist_model.pkl         # Assist prediction ML model
├── assist_label_encoder.pkl # Assist model label encoder
├── features.txt             # Goal model features
├── assist_features.txt      # Assist model features
├── requirements.txt         # Python dependencies
├── runtime.txt              # Python version
├── Procfile                 # Render start command
└── RENDER_DEPLOYMENT_GUIDE.md  # Deployment instructions
```

## User Preferences
- Modern, gradient-based UI design
- Responsive layout for mobile and desktop
- Clean, professional aesthetic
- Clear call-to-action buttons
- Simple forms without excessive section headings
