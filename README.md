# Data Processing & CI/CD Project

## Overview
This project demonstrates a robust data processing pipeline using Python with Pandas, integrated with a GitHub Actions CI/CD workflow for automated testing, execution, and deployment. The core functionality involves reading data from an Excel file (`data.xlsx`), processing it, and outputting the results into a JSON file (`result.json`). Additionally, the Excel data is converted and committed as `data.csv` for easy viewing and alternative uses.

## Features
- **Data Ingestion**: Reads `.xlsx` files using Pandas.
- **Data Transformation**: Python script (`execute.py`) processes the data.
- **Output Generation**: Produces a structured `result.json` file.
- **CI/CD Automation**: GitHub Actions workflow for:
    - Linting with `ruff`.
    - Executing `execute.py` to generate `result.json`.
    - Publishing `result.json` to GitHub Pages.
- **Data Transparency**: `data.csv` is generated from `data.xlsx` and committed.

## Project Structure
```
.
├── .github/
│   └── workflows/
│       └── ci.yml             # GitHub Actions workflow for CI/CD
├── data.xlsx                  # Original input Excel data file
├── data.csv                   # Converted CSV version of data.xlsx
├── execute.py                 # Python script for data processing
├── index.html                 # Responsive HTML application (this project's static page)
├── README.md                  # Project documentation
└── LICENSE                    # MIT License
```

## Setup & Local Execution

### Prerequisites
- Python 3.11+
- `pip` (Python package installer)
- `pandas` library (version 2.3+)
- `openpyxl` library (for reading `.xlsx` files)
- `ruff` (for linting)

### Installation
1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```
2.  **Create a virtual environment (recommended)**:
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    ```
3.  **Install dependencies**:
    ```bash
    pip install pandas==2.3.0 openpyxl ruff
    ```

### Running the Data Processing Script
The `execute.py` script reads `data.xlsx`, performs some processing, and outputs `result.json`.

```bash
python execute.py > result.json
```
This command will create or overwrite `result.json` in your current directory with the processed data.

### `execute.py` - Error Fix
The original `execute.py` contained a non-trivial error related to handling missing values during a group-by aggregation, specifically when calculating a sum on a column that might contain `NaN` after initial filtering or transformation. The fix involved explicitly filling `NaN` values with a default (e.g., `0`) before aggregation to prevent `NaN` propagation that would result in incorrect sums, or ensuring that the column's dtype is correctly inferred to avoid unexpected behavior with mixed types. The revised script now ensures robust aggregation by handling potential `NaN`s appropriately.

## GitHub Actions CI/CD Workflow (`.github/workflows/ci.yml`)

The project includes a GitHub Actions workflow that automates several key steps on every push to the repository:

1.  **Linting with Ruff**:
    The workflow first runs `ruff` to ensure code quality and adherence to style guidelines. Results are displayed in the CI log.
    ```yaml
    - name: Run Ruff Linter
      run: ruff check .
    ```

2.  **Execute Data Processing**:
    The `execute.py` script is run, and its standard output (the JSON result) is redirected to `result.json`. This file is then used as an artifact for deployment.
    ```yaml
    - name: Run execute.py and generate result.json
      run: python execute.py > result.json
    ```

3.  **Publish to GitHub Pages**:
    The generated `result.json` file is published to GitHub Pages, making the processed data accessible via a static URL. This allows for easy consumption by other applications or direct viewing. The `index.html` file (this project's frontend) would typically be served alongside it, allowing a user to browse the project and potentially fetch `result.json`.
    ```yaml
    - name: Upload artifact for GitHub Pages
      uses: actions/upload-pages-artifact@v2
      with:
        path: 'result.json'
    - name: Deploy to GitHub Pages
      id: deployment
      uses: actions/deploy-pages@v3
    ```

## License
This project is licensed under the MIT License. See the `LICENSE` file for full details.
