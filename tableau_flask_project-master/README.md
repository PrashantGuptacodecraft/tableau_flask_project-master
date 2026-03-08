# 🏠 Household Power Consumption Dashboard - Flask Web Application

A beautiful, fully-functional Flask web application that embeds your Tableau dashboard for household power consumption analysis.

## 📋 Project Structure

```
tableau_flask_project/
│
├── app.py                      # Flask application backend
├── requirements.txt            # Python dependencies
├── README.md                   # This file
│
└── templates/
    ├── index.html             # Home page with navigation
    ├── dashboard.html         # Interactive dashboard view
    ├── story.html            # Story visualization view
    └── analysis.html         # Analysis report view
```

## ✨ Features

✅ **Flask Web Server** - Python-based web framework
✅ **Responsive Design** - Works on desktop, tablet, and mobile devices
✅ **Embedded Tableau Dashboards** - Your power consumption visualizations
✅ **Navigation System** - Easy access to multiple views
✅ **Interactive UI** - Modern, professional interface with animations
✅ **Multiple Pages**:
   - **Home**: Welcome page with feature cards
   - **Dashboard**: Interactive Tableau dashboard with filters
   - **Story**: Guided narrative visualization
   - **Analysis**: Detailed analysis report with insights

## 🚀 Quick Start

### Step 1: Navigate to Project Directory

```bash
cd c:\Users\saura\Documents\daproject\tableau_flask_project
```

### Step 2: Install Python Dependencies

```bash
pip install -r requirements.txt
```

Or install Flask directly:

```bash
pip install flask
```

### Step 3: Run the Flask Application

```bash
python app.py
```

You'll see output like:
```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

### Step 4: Open in Browser

Open your web browser and navigate to:

```
http://127.0.0.1:5000
```

Or:

```
http://localhost:5000
```

## 📖 Pages Overview

### 🏠 Home Page (/)
- Welcome message
- Feature cards with navigation
- Key features overview
- Getting started information

### 📊 Dashboard Page (/dashboard)
- Full-screen Tableau dashboard embed
- Interactive filters
- Real-time data visualization
- Feature badges

### 📖 Story Page (/story)
- Guided narrative visualization
- Curated insights
- Storyline progression
- Visual discovery journey

### 📈 Analysis Page (/analysis)
- Comprehensive analysis report
- Multiple chart views
- Key insights and metrics
- Efficiency recommendations

## 🎨 Design Features

- **Modern Gradient Design**: Purple gradient background with white content cards
- **Responsive Layout**: Grid-based responsive design
- **Smooth Animations**: Fade-in effects and hover animations
- **Professional Colors**: Purple (#667eea) and dark accent colors
- **Mobile Friendly**: Works seamlessly on all screen sizes

## 🔧 Configuration

The Tableau dashboard URL is set in the HTML template files:

```html
<iframe 
    src="https://public.tableau.com/views/powerconsumtion/powerconsumtionanalysis"
    width="1200"
    height="800">
</iframe>
```

If you want to use a different Tableau visualization, update the `src` attribute in:
- `templates/dashboard.html`
- `templates/story.html`
- `templates/analysis.html`

## 📱 Responsive Breakpoints

- **Desktop**: Full-width layout optimized for 1200px+
- **Tablet**: Adjusted layout for 768px - 1199px
- **Mobile**: Single-column layout for < 768px

## 🛠️ Development

### Enable/Disable Debug Mode

In `app.py`, you can control debug mode:

```python
app.run(debug=True)   # Development mode
app.run(debug=False)  # Production mode
```

### Add More Pages

To add a new page:

1. Create a new route in `app.py`:
```python
@app.route("/newpage")
def newpage():
    return render_template("newpage.html")
```

2. Create `templates/newpage.html`

3. Add navigation link to `templates/index.html`:
```html
<li><a href="/newpage">📄 New Page</a></li>
```

## 🌐 Deploy Options

### Local Deployment
- Run with `python app.py`
- Accessible on `http://localhost:5000`

### Production Deployment
Consider deploying to:
- **Heroku**: Free/paid cloud platform
- **PythonAnywhere**: Python hosting
- **AWS EC2**: Amazon Web Services
- **DigitalOcean**: VPS hosting
- **Replit**: Cloud IDE with hosting

### Production Requirements

For production deployment, use a production WSGI server:

```bash
pip install gunicorn
gunicorn app:app
```

## 📊 Tableau Configuration

Your Tableau URL: `https://public.tableau.com/views/powerconsumtion/powerconsumtionanalysis`

The dashboards are already embedded in all pages. The visualizations will:
- Load automatically when page loads
- Respond to user interactions
- Maintain state during session
- Display properly on all devices

## ⚠️ Troubleshooting

### Port Already in Use
If port 5000 is already in use:

```python
app.run(debug=True, port=5001)
```

### Tableau Dashboard Not Loading
- Ensure your Tableau URL is correct
- Check internet connectivity
- Verify Tableau visualization is public
- Clear browser cache and reload

### Static Files Issues
If CSS doesn't load:
1. Restart Flask server
2. Clear browser cache (Ctrl+Shift+Delete)
3. Hard refresh (Ctrl+Shift+R)

## 📝 Notes

- All pages use inline CSS for simplicity
- The application uses Flask's built-in development server
- Suitable for low to medium traffic scenarios
- For high traffic, use production WSGI servers

## 🤝 Support

For issues or improvements:
1. Check the Tableau link is correct
2. Ensure Flask is properly installed
3. Verify Python version (3.7+)
4. Check firewall settings if access is blocked

## 📄 License

This project is open source and available for educational and commercial use.

## 🎓 Learning Resources

- [Flask Documentation](https://flask.palletsprojects.com/)
- [Tableau Public](https://public.tableau.com/)
- [HTML & CSS Guide](https://developer.mozilla.org/en-US/docs/Web/Guide)
- [Python Web Development](https://www.python.org/)

---

**Created**: 2026
**Status**: ✅ Production Ready
**Version**: 1.0.0

Happy analyzing! 📊⚡
