# Flask Calculator Web App

A Flask-based web calculator application designed as a learning project to demonstrate web application development, deployment, and common pitfalls when transitioning from CLI to web programming.

## 🎯 Project Scope

This project serves as:
- **Educational Example**: Demonstrates the difference between CLI and web application architecture
- **Deployment Practice**: Provides hands-on experience with Flask app deployment using conda environments
- **Refactoring Exercise**: A real-world scenario requiring code improvements to function properly
- **Web Development Foundation**: Starting point for building interactive web applications with Flask

### Current Status

⚠️ **Version 0.1.0 - Educational/Broken State**

This application intentionally contains structural issues to teach important web development concepts:
- Uses `input()` statements (CLI-style) instead of web request handling
- Demonstrates why console I/O doesn't work in web contexts
- Provides a practical refactoring exercise for learners

**Target Audience**: Developers learning Flask, web application architecture, or transitioning from CLI to web development.

## ✨ Features (Planned vs Current)

### Current Implementation
- ✅ Basic Flask application structure
- ✅ Welcome page at root URL (`/`)
- ✅ Division calculator endpoint (`/division`)
- ✅ Multiplication calculator endpoint (`/multiplication`)
- ✅ Conda environment configuration
- ✅ Production-ready dependencies (Gunicorn, pytest)

### Known Limitations
- ❌ Calculator endpoints don't accept web input (use `input()` instead)
- ❌ No HTML templates or user interface
- ❌ No form handling or HTTP methods (GET/POST)
- ❌ Global variables cause concurrency issues
- ❌ No error handling (division by zero, invalid inputs)

### Recommended Enhancements
- 🎯 Replace `input()` with Flask request parameters
- 🎯 Add HTML/CSS templates for user interface
- 🎯 Implement POST request handling for calculations
- 🎯 Add input validation and error handling
- 🎯 Include unit tests and integration tests
- 🎯 Add additional operations (addition, subtraction, exponentiation, etc.)
- 🎯 Implement calculation history tracking
- 🎯 Add REST API endpoints (JSON responses)

## 🚀 Quick Start

### Prerequisites

- **Anaconda or Miniconda** - [Download here](https://docs.conda.io/en/latest/miniconda.html)
- **Python 3.9+** (managed via conda)
- **Git** (optional, for version control)
- **Web Browser** (Chrome, Firefox, Safari, etc.)

### Installation

1. **Clone or download this project**:
   ```bash
   # Using Git
   git clone <repository-url>
   cd flask_web_calculator
   
   # Or download and extract the ZIP file, then navigate to the folder
   ```

2. **Create the conda environment**:
   ```bash
   conda env create -f environment/environment.yml
   ```
   
   This creates an environment named `flask_web_calculator` with:
   - Python 3.9
   - Flask 2.3.0+
   - Gunicorn (production WSGI server)
   - pytest (testing framework)
   - python-dotenv (environment variables)

3. **Activate the environment**:
   ```bash
   conda activate flask_web_calculator
   ```

### Running the Application

⚠️ **Important**: The current version will hang waiting for terminal input due to `input()` statements. This demonstrates why CLI-style code doesn't work in web apps.

1. **Activate the environment** (if not already active):
   ```bash
   conda activate flask_web_calculator
   ```

2. **Run the Flask application**:
   ```bash
   python app.py
   ```
   
   The app will prompt for two numbers in the terminal. This is the **structural issue** that needs fixing.

3. **Access the application**:
   - Open your browser to `http://127.0.0.1:5000`
   - Available endpoints:
     - `/` - Welcome page (works)
     - `/division` - Division calculator (broken - needs refactoring)
     - `/multiplication` - Multiplication calculator (broken - needs refactoring)

4. **Stop the application**:
   - Press `Ctrl+C` in the terminal

## 📁 Project Structure

```
flask_web_calculator/
├── app.py                    # Main Flask application (needs refactoring)
├── README.md                 # This file
├── environment/
│   ├── environment.yml       # Conda environment specification
│   └── requirements.txt      # Pip-compatible requirements
└── .gitignore               # Git ignore patterns (if present)
```

### File Descriptions

- **`app.py`** - Main Flask application with route definitions (currently broken)
- **`environment/environment.yml`** - Conda environment configuration with Python 3.9 and all dependencies
- **`environment/requirements.txt`** - Alternative pip-based installation file
- **`README.md`** - Project documentation (you're reading it!)

## 🔧 Understanding the Problems

### Issue 1: Console Input in Web Context

```python
# ❌ WRONG: This blocks the server waiting for terminal input
num1 = int(input('Enter your first number: '))
num2 = int(input('Enter your second number: '))

@app.route('/division')
def division():
    return f"Result: {num1/num2}"
```

**Why it's broken**: 
- `input()` waits for terminal input, blocking the web server
- Web applications receive data through HTTP requests, not stdin
- Multiple users can't share global variables

### Issue 2: No Request Parameter Handling

The calculator endpoints don't accept any input from web requests. They try to use globally defined variables from `input()`.

### Issue 3: No User Interface

There are no HTML templates or forms for users to input numbers via a web browser.

## 🛠️ How to Fix It

### Option 1: Query Parameters (Simple)

```python
from flask import request

@app.route('/division')
def division():
    try:
        num1 = float(request.args.get('num1', 0))
        num2 = float(request.args.get('num2', 1))
        
        if num2 == 0:
            return "Error: Cannot divide by zero!", 400
            
        result = num1 / num2
        return f"Result: {num1} ÷ {num2} = {result}"
    except ValueError:
        return "Error: Invalid number format!", 400
```

**Usage**: `http://127.0.0.1:5000/division?num1=10&num2=2`

### Option 2: HTML Forms (Recommended)

**1. Create `templates/calculator.html`:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Flask Calculator</title>
</head>
<body>
    <h1>Calculator</h1>
    <form method="POST" action="/division">
        <input type="number" name="num1" placeholder="First number" required>
        <input type="number" name="num2" placeholder="Second number" required>
        <button type="submit">Divide</button>
    </form>
    {% if result %}
        <h2>Result: {{ result }}</h2>
    {% endif %}
</body>
</html>
```

**2. Update `app.py`:**

```python
from flask import Flask, render_template, request

app = Flask(__name__)

@app.route('/')
def welcome():
    return "Welcome to the Flask Calculator!"

@app.route('/division', methods=['GET', 'POST'])
def division():
    if request.method == 'POST':
        try:
            num1 = float(request.form.get('num1'))
            num2 = float(request.form.get('num2'))
            
            if num2 == 0:
                return render_template('calculator.html', error="Cannot divide by zero!")
            
            result = num1 / num2
            return render_template('calculator.html', result=result)
        except (ValueError, TypeError):
            return render_template('calculator.html', error="Invalid input!")
    
    return render_template('calculator.html')

if __name__ == '__main__':
    app.run(debug=True)
```

### Option 3: REST API (Advanced)

```python
from flask import Flask, request, jsonify

@app.route('/api/calculate', methods=['POST'])
def calculate():
    data = request.get_json()
    operation = data.get('operation')
    num1 = float(data.get('num1'))
    num2 = float(data.get('num2'))
    
    operations = {
        'add': lambda a, b: a + b,
        'subtract': lambda a, b: a - b,
        'multiply': lambda a, b: a * b,
        'divide': lambda a, b: a / b if b != 0 else None
    }
    
    result = operations.get(operation, lambda a, b: None)(num1, num2)
    
    if result is None:
        return jsonify({'error': 'Invalid operation or division by zero'}), 400
    
    return jsonify({'result': result})
```

## 🧪 Testing

After refactoring the app, create and run tests:

**Create `test_app.py`:**

```python
import pytest
from app import app

@pytest.fixture
def client():
    app.config['TESTING'] = True
    with app.test_client() as client:
        yield client

def test_welcome(client):
    """Test the welcome page"""
    response = client.get('/')
    assert response.status_code == 200
    assert b"Welcome" in response.data

def test_division_valid(client):
    """Test division with valid inputs"""
    response = client.get('/division?num1=10&num2=2')
    assert response.status_code == 200
    assert b"5" in response.data

def test_division_by_zero(client):
    """Test division by zero handling"""
    response = client.get('/division?num1=10&num2=0')
    assert response.status_code == 400
    assert b"zero" in response.data.lower()
```

**Run tests:**

```bash
conda activate flask_web_calculator
pytest -v
```

## 🌍 Environment Management

### Common Commands

```bash
# List all conda environments
conda env list

# Activate the environment
conda activate flask_web_calculator

# Deactivate current environment
conda deactivate

# Update environment (after modifying environment.yml)
conda env update -f environment/environment.yml --prune

# Remove environment completely
conda env remove -n flask_web_calculator

# Export current environment
conda env export > environment/environment.yml
```

### Adding New Packages

**Method 1: Using conda (preferred)**
```bash
conda activate flask_web_calculator
conda install package_name
conda env export > environment/environment.yml
```

**Method 2: Using pip**
```bash
conda activate flask_web_calculator
pip install package_name
# Update requirements.txt
pip freeze > environment/requirements.txt
```

**Method 3: Edit environment.yml directly**
```yaml
dependencies:
  - python=3.9
  - pip
  - pip:
    - flask>=2.3.0
    - your-new-package>=1.0.0
```

Then run:
```bash
conda env update -f environment/environment.yml --prune
```

## 🚢 Deployment

### Development Server (Current)

```bash
python app.py
# Runs on http://127.0.0.1:5000
# Debug mode enabled by default
```

### Production Server (Gunicorn)

⚠️ **Important**: Fix the app structure before deploying to production.

**Using Gunicorn (included in dependencies):**

```bash
# Single worker
gunicorn app:app

# Multiple workers (production)
gunicorn -w 4 -b 0.0.0.0:8000 app:app

# With worker timeout
gunicorn -w 4 -b 0.0.0.0:8000 --timeout 120 app:app
```

### Deployment Platforms

Once the app is fixed, consider these deployment options:

1. **Heroku**
   - Create `Procfile`: `web: gunicorn app:app`
   - Push to Heroku: `git push heroku main`

2. **AWS Elastic Beanstalk**
   - Package app with dependencies
   - Deploy using EB CLI

3. **Google Cloud Run**
   - Containerize with Docker
   - Deploy serverless containers

4. **Docker Container**
   ```dockerfile
   FROM python:3.9-slim
   WORKDIR /app
   COPY environment/requirements.txt .
   RUN pip install -r requirements.txt
   COPY . .
   CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:8000", "app:app"]
   ```

### Environment Variables

For production, use environment variables for configuration:

**Create `.env` file:**
```bash
FLASK_ENV=production
SECRET_KEY=your-secret-key-here
DATABASE_URL=your-database-url
```

**Update `app.py`:**
```python
from dotenv import load_dotenv
import os

load_dotenv()

app.config['SECRET_KEY'] = os.getenv('SECRET_KEY', 'dev-key')
```

## 🐛 Troubleshooting

### Common Issues and Solutions

#### 1. Environment creation fails
   - **Solution**: Ensure conda is properly installed and in your PATH
   - Check that `environment/environment.yml` exists in the current directory
   - Try updating conda: `conda update conda`
   - Use verbose mode to see errors: `conda env create -f environment/environment.yml -v`

#### 2. Flask app doesn't start
   - Ensure the conda environment is activated: `conda activate flask_web_calculator`
   - Check that all dependencies are installed: `conda list`
   - Verify Python version: `python --version` (should be 3.9.x)
   - Check for typos in `app.py`

#### 3. App hangs on startup
   - **This is expected** with the current broken version!
   - The `input()` statements block the server waiting for terminal input
   - **Solution**: Refactor the code to remove `input()` (see "How to Fix It" section)
   - Press `Ctrl+C` to stop the server

#### 4. "ModuleNotFoundError: No module named 'flask'"
   - The conda environment is not activated
   - Run: `conda activate flask_web_calculator`
   - Verify with: `which python` (should show path to conda environment)

#### 5. Port already in use
   - Another application is using port 5000
   - **Solution**: Change the port in `app.py`:
     ```python
     app.run(port=5001)  # Or any other available port
     ```
   - Or find and kill the process: `lsof -ti:5000 | xargs kill -9`

#### 6. Changes not reflecting in browser
   - Browser cache issue
   - **Solution**: Hard refresh (Cmd+Shift+R on Mac, Ctrl+F5 on Windows)
   - Or enable debug mode: `app.run(debug=True)`

#### 7. Template not found error
   - Templates must be in a `templates/` directory
   - **Structure should be**:
     ```
     flask_web_calculator/
     ├── app.py
     └── templates/
         └── calculator.html
     ```

## 📚 Learning Resources

### Flask Documentation
- [Official Flask Documentation](https://flask.palletsprojects.com/)
- [Flask Quickstart](https://flask.palletsprojects.com/en/2.3.x/quickstart/)
- [Flask Tutorial](https://flask.palletsprojects.com/en/2.3.x/tutorial/)

### Web Development Concepts
- **HTTP Methods**: GET vs POST vs PUT vs DELETE
- **Request Handling**: Query parameters, form data, JSON
- **Templates**: Jinja2 templating engine
- **Sessions**: Maintaining state across requests
- **Error Handling**: HTTP status codes and error pages

### Deployment Guides
- [Deploying Flask with Gunicorn](https://flask.palletsprojects.com/en/2.3.x/deploying/gunicorn/)
- [Heroku Flask Deployment](https://devcenter.heroku.com/articles/getting-started-with-python)
- [Docker for Flask Apps](https://docs.docker.com/language/python/)

### Testing Resources
- [pytest Documentation](https://docs.pytest.org/)
- [Flask Testing](https://flask.palletsprojects.com/en/2.3.x/testing/)

## 🎯 Learning Objectives & Exercises

This project is designed to teach:

### 1. **CLI vs Web Application Architecture**
   - **Exercise**: Explain why `input()` doesn't work in web apps
   - **Exercise**: Refactor the calculator to use query parameters

### 2. **HTTP Request Handling**
   - **Exercise**: Implement addition and subtraction endpoints
   - **Exercise**: Add error handling for invalid inputs
   - **Exercise**: Create a REST API endpoint that returns JSON

### 3. **Template Rendering**
   - **Exercise**: Create an HTML form for calculator input
   - **Exercise**: Add CSS styling to make it visually appealing
   - **Exercise**: Display calculation history

### 4. **Environment Management**
   - **Exercise**: Add a new package (e.g., Flask-CORS) to the environment
   - **Exercise**: Create a `.env` file for configuration
   - **Exercise**: Export and share your environment with teammates

### 5. **Testing**
   - **Exercise**: Write unit tests for all calculator operations
   - **Exercise**: Add integration tests for form submissions
   - **Exercise**: Test error handling (division by zero, invalid inputs)

### 6. **Deployment**
   - **Exercise**: Deploy the fixed app to Heroku
   - **Exercise**: Create a Docker container for the app
   - **Exercise**: Set up production environment variables

## 🗺️ Roadmap & Next Steps

### Phase 1: Fix Core Issues (Beginner)
- [ ] Remove `input()` statements
- [ ] Implement query parameter handling
- [ ] Add basic error handling (division by zero)
- [ ] Create a simple HTML template
- [ ] Write initial unit tests

### Phase 2: Enhance Functionality (Intermediate)
- [ ] Add all basic operations (add, subtract, multiply, divide)
- [ ] Implement form-based input with POST requests
- [ ] Add CSS styling for better UI
- [ ] Create calculation history feature
- [ ] Add input validation
- [ ] Write comprehensive test suite

### Phase 3: Advanced Features (Advanced)
- [ ] Build REST API endpoints (JSON responses)
- [ ] Add scientific calculator functions (sqrt, power, log, etc.)
- [ ] Implement user sessions for history tracking
- [ ] Add database integration (SQLite/PostgreSQL)
- [ ] Create frontend with JavaScript/React
- [ ] Add authentication and user accounts
- [ ] Deploy to production (Heroku/AWS/Docker)

### Phase 4: Production Readiness
- [ ] Implement logging and monitoring
- [ ] Add CSRF protection
- [ ] Set up CI/CD pipeline
- [ ] Add rate limiting
- [ ] Create API documentation (Swagger/OpenAPI)
- [ ] Performance optimization
- [ ] Security audit

## 🤝 Contributing

Contributions are welcome! This is an educational project, so improvements that help learners understand Flask better are especially appreciated.

### How to Contribute

1. **Fork the repository**
   ```bash
   git clone https://github.com/yourusername/flask_web_calculator.git
   cd flask_web_calculator
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow PEP 8 style guide for Python code
   - Add comments explaining complex logic
   - Update documentation as needed

4. **Run tests**
   ```bash
   conda activate flask_web_calculator
   pytest -v
   ```

5. **Commit and push**
   ```bash
   git add .
   git commit -m "Add: your feature description"
   git push origin feature/your-feature-name
   ```

6. **Submit a Pull Request**
   - Describe what changes you made and why
   - Reference any related issues

### Priority Contributions Needed

1. **Fix the structural issues** in `app.py`
2. **Add HTML templates** with forms
3. **Implement proper error handling**
4. **Create comprehensive test suite**
5. **Add more calculator operations**
6. **Improve documentation** with more examples
7. **Add deployment guides** for various platforms

### Code Style

- Follow [PEP 8](https://pep8.org/) for Python code
- Use meaningful variable and function names
- Add docstrings to functions
- Keep functions small and focused
- Write tests for new features

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

```
MIT License

Copyright (c) 2025 Flask Calculator Project

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 📧 Contact & Support

- **Issues**: Report bugs or request features via [GitHub Issues](https://github.com/yourusername/flask_web_calculator/issues)
- **Discussions**: Join conversations in [GitHub Discussions](https://github.com/yourusername/flask_web_calculator/discussions)
- **Questions**: Tag with `#flask` or `#python` on Stack Overflow

## 🙏 Acknowledgments

- Built with [Flask](https://flask.palletsprojects.com/) - The Python micro web framework
- Environment management by [Conda](https://docs.conda.io/)
- Testing with [pytest](https://pytest.org/)
- Deployment with [Gunicorn](https://gunicorn.org/)

---

**Happy Coding! 🚀**

*This project is designed for learning purposes. The intentional bugs are teaching opportunities, not mistakes!*
