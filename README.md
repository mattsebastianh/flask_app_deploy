# Flask Calculator App

A simple Flask web application that performs basic mathematical calculations.

⚠️ **Important Note**: This application currently has structural issues that prevent it from working properly as a web application. The app uses `input()` statements which don't work in web contexts. See the [Known Issues](#known-issues) section below.

## Features

- Welcome page at root URL (`/`)
- Division calculator endpoint (`/division`)
- Multiplication calculator endpoint (`/multiplication`)
- Conda environment configuration for easy dependency management

## Setup Instructions

### Prerequisites

- Anaconda or Miniconda installed on your system
- Git (optional, for version control)

### Installation

1. **Clone or download this project** (if using Git):
   ```bash
   git clone <repository-url>
   cd flask_app_deploy
   ```

2. **Create conda environment**:
   ```bash
   conda env create -f environment.yml
   ```

3. **Activate the environment**:
   ```bash
   conda activate flask_app_deploy
   ```

### Running the Application

1. **Ensure the conda environment is activated**:
   ```bash
   conda activate flask_app_deploy
   ```

2. **Run the Flask application**:
   ```bash
   python app.py
   ```

3. **Access the application**:
   - Open your web browser and navigate to `http://127.0.0.1:5000`
   - Available endpoints:
     - `/` - Welcome page
     - `/division` - Division calculator (⚠️ currently broken - see Known Issues)
     - `/multiplication` - Multiplication calculator (⚠️ currently broken - see Known Issues)

### Environment Management

- **List all conda environments**:
  ```bash
  conda env list
  ```

- **Deactivate environment**:
  ```bash
  conda deactivate
  ```

- **Remove environment** (if needed):
  ```bash
  conda env remove -n flask_app_deploy
  ```

- **Update environment** (after modifying environment.yml):
  ```bash
  conda env update -f environment.yml --prune
  ```

### Development

#### Installing Additional Packages

1. **Using conda**:
   ```bash
   conda activate flask_app_deploy
   conda install package_name
   ```

2. **Using pip**:
   ```bash
   conda activate flask_app_deploy
   pip install package_name
   ```

3. **Export updated environment** after installing new packages:
   ```bash
   conda env export > environment.yml
   ```

#### Running Tests

```bash
conda activate flask_app_deploy
pytest
```

### Files Description

- `app.py` - Main Flask application file (⚠️ needs refactoring - see Known Issues)
- `environment.yml` - Conda environment configuration with Python 3.9 and Flask dependencies
- `requirements.txt` - Python package dependencies in pip format
- `.gitignore` - Git ignore patterns (simplified version)

## Known Issues

⚠️ **Critical**: The current `app.py` has structural problems:

1. **Input statements**: The app uses `input()` to get user numbers, which doesn't work in web applications
2. **Global variables**: Numbers are stored as global variables, causing issues with multiple users
3. **No form handling**: The calculator endpoints don't accept parameters from web requests

### Recommended Fixes

To make this a proper web application, consider:

1. **Remove input() statements** and use Flask request parameters or forms
2. **Add HTML templates** for user interfaces
3. **Use POST requests** for calculator operations
4. **Handle errors** (division by zero, invalid inputs)

Example fixed route:
```python
from flask import request

@app.route('/division', methods=['GET', 'POST'])
def division():
    if request.method == 'POST':
        num1 = float(request.form.get('num1', 0))
        num2 = float(request.form.get('num2', 1))
        if num2 != 0:
            result = num1 / num2
            return f"Result: {result}"
        return "Error: Division by zero!"
    return render_template('calculator_form.html')
```

### Troubleshooting

1. **Environment creation fails**:
   - Ensure conda is properly installed and in your PATH
   - Check that environment.yml is in the current directory
   - Try updating conda: `conda update conda`

2. **Flask app doesn't start**:
   - Ensure the conda environment is activated
   - Check that all dependencies are installed: `conda list`
   - Verify Python version: `python --version`

3. **App hangs on startup**:
   - This is expected due to the `input()` statements in the current code
   - The app will wait for terminal input before serving web requests
   - Press Ctrl+C to stop and fix the code structure

### Production Deployment

⚠️ **Warning**: Do not deploy the current version to production due to the structural issues mentioned above.

After fixing the application structure, consider:
- **Gunicorn** (included in dependencies):
  ```bash
  gunicorn -w 4 -b 0.0.0.0:8000 app:app
  ```
- Environment variables for configuration (use python-dotenv)
- Docker containers for consistent deployment
- Cloud platforms (AWS, Google Cloud, Heroku)
- Add proper error handling and logging
- Implement security measures (CSRF protection, input validation)

## Next Steps

To make this a fully functional web application:

1. **Refactor app.py** to remove `input()` statements
2. **Create HTML templates** in a `templates/` directory
3. **Add form handling** for user input
4. **Implement proper error handling**
5. **Add CSS styling** for better UI
6. **Write unit tests** using pytest
7. **Add input validation** and security measures

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests: `pytest`
5. Submit a pull request

Priority contributions needed:
- Fix the structural issues in `app.py`
- Add HTML templates
- Implement proper form handling
- Add comprehensive tests

## License

This project is open source and available under the [MIT License](LICENSE).