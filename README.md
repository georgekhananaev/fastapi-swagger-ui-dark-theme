# FastAPI Swagger UI Dark Theme

A modern dark theme for FastAPI's Swagger UI documentation interface, designed to reduce eye strain and provide a sleek, professional appearance for your API documentation.

## ✨ Features

- **Dark Mode**: Complete dark theme implementation for Swagger UI
- **Modern Design**: Clean and professional interface with improved readability
- **Easy Integration**: Simple drop-in CSS file for FastAPI applications
- **Minified Version**: Production-ready minified CSS for optimal performance
- **Compatible**: Works seamlessly with [FastAPI DocShield](https://github.com/georgekhananaev/fastapi-docshield) for enhanced documentation security

## 📦 Installation

### Method 1: Direct CSS Import

1. Download either `swagger_ui_dark.css` or `swagger_ui_dark.min.css` from this repository
2. Place the CSS file in your FastAPI project's static directory
3. Configure your FastAPI application to use the custom CSS:

```python
from fastapi import FastAPI
from fastapi.openapi.docs import get_swagger_ui_html
from fastapi.staticfiles import StaticFiles

app = FastAPI(docs_url=None)

# Mount static files
app.mount("/static", StaticFiles(directory="static"), name="static")

@app.get("/docs", include_in_schema=False)
async def custom_swagger_ui_html():
    return get_swagger_ui_html(
        openapi_url=app.openapi_url,
        title=app.title + " - Swagger UI",
        swagger_css_url="/static/swagger_ui_dark.min.css"
    )
```

### Method 2: Use with FastAPI DocShield (Recommended)

For enhanced security features alongside the dark theme, integrate with [FastAPI DocShield](https://github.com/georgekhananaev/fastapi-docshield):

```python
from fastapi import FastAPI
from fastapi_docshield import DocShield
from pathlib import Path
import logging

# Configure logging
logger = logging.getLogger(__name__)

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}

# Load dark theme CSS from local file with error handling
try:
    css_path = Path("static/swagger_ui_dark.min.css")
    with open(css_path, "r", encoding="utf-8") as f:
        dark_css = f.read()
    logger.info("Dark theme CSS loaded successfully")
except FileNotFoundError:
    logger.warning(f"Dark theme CSS file not found at {css_path}")
    dark_css = ""  # Fallback to default theme
except Exception as e:
    logger.warning(f"Failed to load dark theme CSS - {type(e).__name__}: {str(e)}")
    dark_css = ""  # Fallback to default theme

# Apply DocShield with dark theme and authentication
DocShield(
    app=app,
    credentials={"admin": "admin123456"},  # Protect with authentication
    custom_css=dark_css,  # Apply dark theme (falls back to default if loading failed)
    prefer_local=True  # Use local files for better reliability
)
```

#### Alternative: Load from URL

```python
from fastapi import FastAPI
from fastapi_docshield import DocShield
import requests

app = FastAPI()

# Fetch dark theme CSS from GitHub
dark_theme_url = "https://raw.githubusercontent.com/georgekhananaev/fastapi-swagger-ui-dark/main/swagger_ui_dark.min.css"
dark_css = requests.get(dark_theme_url).text

DocShield(
    app=app,
    credentials={
        "admin": "admin_password",
        "developer": "dev_password"  # Multiple users supported
    },
    custom_css=dark_css
)
```

## 🎨 Usage

Once integrated, your FastAPI Swagger UI documentation will automatically display with the dark theme. No additional configuration is required.

### Customization

You can further customize the theme by modifying the CSS variables in the `swagger_ui_dark.css` file:

```css
:root {
    --primary-color: #61affe;
    --background-color: #1e1e1e;
    --text-color: #e0e0e0;
    /* Add more custom variables */
}
```

## 🚀 Features Highlights

- **Syntax Highlighting**: Improved code block visibility with dark-mode optimized colors
- **Response Examples**: Clear distinction between different response codes
- **Input Fields**: Enhanced form inputs with better contrast
- **Navigation**: Improved sidebar and operation blocks visibility
- **Buttons & Controls**: Styled interactive elements for better user experience


## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**George Khananaev**
- GitHub: [@georgekhananaev](https://github.com/georgekhananaev)

## 🙏 Acknowledgments

- Built for the FastAPI community
- Inspired by modern dark theme design principles
- Compatible with [FastAPI DocShield](https://github.com/georgekhananaev/fastapi-docshield) for enhanced security

## 💬 Support

If you find this project helpful, please give it a ⭐ on GitHub!

For issues, questions, or suggestions, please open an issue on the [GitHub repository](https://github.com/georgekhananaev/fastapi-swagger-ui-dark/issues).