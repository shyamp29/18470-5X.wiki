# Backend Setup
## Python
We are using the latest current Python version (**3.14.3**). 

1. **Verify Python Version:** Ensure you have Python 3.14.3 installed. You can find the downloads on the offical [Python](https://www.python.org/downloads/) site.
   ```bash
   python --version
   ```
2. **Create a Virtual Environment:** We use virtual environments to isolate our dependencies.
   ```bash
   python -m venv .venv
   ```
3. **Activate the Environment:**
   * *Mac/Linux:* `source venv/bin/activate`
   * *Windows:* `venv\Scripts\activate.bat`
4. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
## Database
TODO

# Frontend Setup
We use NPM for JavaScript package management and Vite for our build tool.

1. **Install Dependencies:**
   ```bash
   npm install
   ```
2. **Run the Development Server:**
   ```bash
   npm run dev
   ```