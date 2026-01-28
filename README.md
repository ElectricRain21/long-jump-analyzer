# Long Jump Analyzer

An AI-powered web application for analyzing long jump performance with detailed metrics and progress tracking.

## Features

- 📸 Upload photos or videos of long jumps
- 🤖 AI-powered analysis using Claude's vision capabilities
- 📊 Detailed metrics: distance, takeoff angle, speed, form score
- 📈 Progress tracking with statistics dashboard
- 💾 Automatic data saving in browser
- 🎯 Technique breakdown and personalized feedback

## How to Use

### Option 1: Run Locally (Easiest)

1. Simply open the `index.html` file in any modern web browser (Chrome, Firefox, Safari, Edge)
2. No installation or server required!

### Option 2: For Submission/Sharing

You can submit the entire `long-jump-app` folder or just the `index.html` file. Anyone can open it in their browser.

## Setup Instructions

### First Time Setup

1. **Get an Anthropic API Key** (Required for AI analysis)
   - Go to https://console.anthropic.com
   - Create an account or sign in
   - Navigate to API Keys section
   - Create a new API key
   - Copy the key (it starts with "sk-ant-...")

2. **Enter Your API Key**
   - When you first open the app, you'll be prompted to enter your API key
   - Paste your API key and click "Save API Key"
   - Your key is stored locally in your browser (never shared or uploaded anywhere)

### Using the App

1. **Upload a Jump**
   - Click "Choose File" on the Upload tab
   - Select a photo or video of a long jump
   - Wait for AI analysis (takes 5-10 seconds)

2. **View Analysis**
   - Automatic detailed breakdown of technique
   - Key metrics displayed (distance, angle, speed, form score)
   - Strengths and areas for improvement identified

3. **Track Progress**
   - All jumps are automatically saved
   - View history tab to see all previous jumps
   - Dashboard shows statistics: best distance, averages, improvement percentage

## Tips for Best Results

- Film from the side angle for optimal analysis
- Include the full jump from approach to landing
- Ensure good lighting and video quality
- Include visible distance markers when possible

## Technical Details

- **Technology**: React, HTML5, JavaScript
- **AI Model**: Claude Sonnet 4 (Anthropic)
- **Storage**: Browser LocalStorage
- **File Support**: JPG, PNG, MP4, MOV, and most common image/video formats

## Privacy & Data

- All data is stored locally in your browser
- API key is never shared or transmitted except to Anthropic's secure API
- Jump images/videos are stored in your browser only
- No server required - runs completely offline except for AI analysis calls

## Troubleshooting

**Q: The analysis isn't working**
- Check that you've entered a valid Anthropic API key
- Ensure you have internet connection (required for AI analysis)
- Try with a different image/video

**Q: Where is my data stored?**
- All data is in your browser's LocalStorage
- Data persists between sessions
- Clearing browser data will delete saved jumps

**Q: Can I use this without an API key?**
- No, an API key is required for the AI analysis feature
- You can get a free API key from Anthropic with free credits

## System Requirements

- Modern web browser (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- Internet connection (for AI analysis only)
- 2GB+ RAM recommended

## Support

For issues or questions about:
- The app itself: Check the code or modify as needed
- Anthropic API: Visit https://docs.anthropic.com
- API pricing: Visit https://www.anthropic.com/pricing

## License

Feel free to modify and use this app for personal or educational purposes.
