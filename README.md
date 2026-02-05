# Background Remover

A simple web application that removes backgrounds from images using AI. Upload any image and get a transparent PNG with the background removed.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Features

- 🖼️ Upload images (JPEG, PNG, etc.)
- 🤖 AI-powered background removal using [rembg](https://github.com/danielgatis/rembg)
- 📥 Download processed images with transparent backgrounds
- 🚀 Fast processing with FastAPI backend

## Tech Stack

**Frontend:**
- HTML5
- CSS3
- Vanilla JavaScript

**Backend:**
- Python 3.12
- FastAPI
- Pillow (PIL)
- rembg (background removal AI)

## Getting Started

### Prerequisites

- Python 3.10 or higher
- A modern web browser

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Rakshith1997-netizen/background_remover.git
   cd background_remover
   ```

2. **Set up the Python virtual environment**
   ```bash
   cd backend
   python -m venv env
   ```

3. **Activate the virtual environment**

   On macOS/Linux:
   ```bash
   source env/bin/activate
   ```

   On Windows:
   ```bash
   .\env\Scripts\activate
   ```

4. **Install dependencies**
   ```bash
   pip install fastapi uvicorn pillow rembg python-multipart
   ```

### Running the Application

1. **Start the backend server**
   ```bash
   cd backend/api
   uvicorn main:app --reload
   ```
   The API will be available at `http://localhost:8000`

2. **Open the frontend**
   
   Open `index.html` in your web browser, or use a local server:
   ```bash
   # From the project root directory
   python -m http.server 3000
   ```
   Then visit `http://localhost:3000`

### Usage

1. Click "Choose File" to select an image
2. Click "Remove Background" button
3. Wait for the AI to process your image
4. Click "Download Image" to save the result

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check endpoint |
| POST | `/remove-bg` | Upload image and remove background |

### Example API Usage

```bash
curl -X POST "http://localhost:8000/remove-bg" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@your-image.jpg" \
  --output result.png
```

## Project Structure

```
background_remover/
├── index.html          # Frontend HTML
├── style.css           # Frontend styles
├── app.js              # Frontend JavaScript
├── backend/
│   └── api/
│       └── main.py     # FastAPI backend
└── README.md
```

## Credits

This project was built following the tutorial from **[freeCodeCamp.org](https://www.freecodecamp.org)**:
- [How to Go from Hello World to Building Real World Applications](https://www.freecodecamp.org/news/how-to-go-from-hello-world-to-building-real-world-applications/)

Special thanks to:
- [freeCodeCamp](https://www.freecodecamp.org) for the excellent tutorials and learning resources
- [rembg](https://github.com/danielgatis/rembg) for the AI background removal library

## License

This project is open source and available under the [MIT License](LICENSE).

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

---

Made with ❤️ following freeCodeCamp tutorials
