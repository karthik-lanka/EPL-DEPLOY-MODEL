# Render Deployment Guide - EPL Prediction Hub

This guide will help you deploy the EPL Prediction Hub application to Render.

## Prerequisites

- A GitHub account
- A Render account (free tier available at https://render.com)
- This repository pushed to GitHub

## Project Overview

The EPL Prediction Hub is a Flask web application with two ML-powered prediction features:

1. **Top Goal Scorer Prediction** - Predicts season goals based on player statistics
2. **Top Assist Provider Prediction** - Predicts season assists based on player statistics

## Deployment Files

The repository includes all necessary files for Render deployment:

- **`requirements.txt`** - Python dependencies
- **`runtime.txt`** - Python version specification (Python 3.11.11)
- **`Procfile`** - Render start command (uses gunicorn)
- **Model files** - Pre-trained ML models (`.pkl` files)

## Step-by-Step Deployment Instructions

### 1. Push Your Code to GitHub

If you haven't already:

```bash
git init
git add .
git commit -m "Initial commit - EPL Prediction Hub"
git branch -M main
git remote add origin <your-github-repo-url>
git push -u origin main
```

### 2. Create a New Web Service on Render

1. Log in to [Render Dashboard](https://dashboard.render.com/)
2. Click **"New +"** button in the top right
3. Select **"Web Service"**

### 3. Connect Your Repository

1. Connect your GitHub account if you haven't already
2. Find and select your EPL Prediction Hub repository
3. Click **"Connect"**

### 4. Configure Your Web Service

Render will auto-detect most settings from your repository files. Verify the following:

**Basic Settings:**
- **Name**: `epl-prediction-hub` (or your preferred name)
- **Region**: Choose the closest region to your users
- **Branch**: `main`
- **Root Directory**: Leave blank (or `.` if required)

**Build & Deploy Settings:**
- **Runtime**: `Python 3`
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `gunicorn app:app --bind 0.0.0.0:$PORT --workers 2`
  (Render auto-detects this from `Procfile`)

**Instance Settings:**
- **Instance Type**: `Free` (for testing) or `Starter` (for production)
- **Environment**: `Python 3.11.11`

### 5. Environment Variables (Optional)

No environment variables are required for basic functionality. The app uses pre-trained models included in the repository.

### 6. Deploy

1. Review all settings
2. Click **"Create Web Service"**
3. Render will start building and deploying your app
4. Wait for the deployment to complete (usually 2-5 minutes)

### 7. Access Your Application

Once deployed:
- Your app will be available at: `https://your-app-name.onrender.com`
- The URL will be shown in the Render dashboard

## Post-Deployment

### Testing Your Deployment

1. Visit your app URL
2. Test both prediction features:
   - **Goal Scorer Prediction**: Click "Make Prediction" and fill in player stats
   - **Assist Prediction**: Click "Predict Assists" and fill in player stats

### Monitoring

- View logs in the Render dashboard under your service's "Logs" tab
- Monitor performance and uptime in the dashboard

### Custom Domain (Optional)

To use a custom domain:

1. Go to your service settings in Render
2. Click "Custom Domains"
3. Add your domain and follow the DNS configuration instructions

## Troubleshooting

### Build Fails

- Check that `requirements.txt` is present and properly formatted
- Verify Python version in `runtime.txt` matches available versions
- Review build logs in Render dashboard

### App Doesn't Start

- Verify the Procfile command is correct
- Check that port binding uses `$PORT` environment variable
- Review application logs for errors

### Predictions Not Working

- Ensure all `.pkl` model files are committed to your repository
- Check that model files are not in `.gitignore`
- Verify feature names match between models and forms

## Architecture

```
/
├── app.py                    # Main Flask application
├── templates/                # HTML templates
│   ├── home.html            # Landing page
│   ├── goal_scorer.html     # Goal prediction form
│   └── top_assist.html      # Assist prediction form
├── static/
│   └── style.css            # Application styles
├── model.pkl                # Goal scorer ML model
├── imputer.pkl              # Data imputer for goal model
├── label_encoder.pkl        # Label encoder for goal model
├── assist_model.pkl         # Assist prediction ML model
├── assist_label_encoder.pkl # Label encoder for assist model
├── features.txt             # Goal model features
├── assist_features.txt      # Assist model features
├── requirements.txt         # Python dependencies
├── runtime.txt              # Python version
└── Procfile                 # Render start command
```

## Model Information

### Goal Scorer Model
- **Type**: Gradient Boosting Regressor
- **Features**: Position, Age, Appearances, Minutes Played, Goals Previous Season, Assists, Goals Per 90, etc.

### Top Assist Model
- **Type**: Random Forest Regressor
- **Performance**: R² Score of 0.9757 (97.57% accuracy)
- **Features**: Age, Position, Minutes Played, Previous Season Stats, Key Passes, Expected Assists, etc.

## Free Tier Limitations

Render's free tier includes:
- App sleeps after 15 minutes of inactivity
- 750 hours/month of runtime
- Slower performance compared to paid tiers

For production use, consider upgrading to a paid tier.

## Support

For issues with:
- **Render platform**: Contact Render support or check their documentation
- **Application code**: Check the repository issues or application logs

## Cost Estimate

- **Free Tier**: $0/month (with limitations)
- **Starter Tier**: $7/month per service
- **Standard Tier**: $25/month per service

Choose based on your traffic and performance needs.

---

**Deployment Complete!** Your EPL Prediction Hub is now live and accessible to users worldwide.
