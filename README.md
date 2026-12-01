# AI Programming Foundations Project — NYC Airbnb Data Workflow

## Project Description
This project builds a reproducible data workflow in a Jupyter Notebook: it loads raw data, cleans it with documented functions, explores it with reusable analysis functions, and presents four labelled visualizations with a written interpretation. It uses the [New York City Airbnb Open Data (2019)](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data) dataset (`AB_NYC_2019.csv`, 48,895 listings) to explore what drives nightly prices across the five boroughs.

## Project Files
- `data_workflow.ipynb`: the full workflow notebook
- `AB_NYC_2019.csv`: the raw dataset (must stay in the same folder as the notebook)
- `requirements.txt`: exact package versions
- `figures/`: figures saved by the notebook
- `module_summary.pdf`: written report with citations

## How to Run the Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/pprasad-byte/ai-programming-foundations-project.git
   cd ai-programming-foundations-project
   ```

2. **Create a virtual environment and install dependencies** (Python 3.11+)
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Open and run the notebook**
   ```bash
   jupyter notebook data_workflow.ipynb
   ```
   In Jupyter, choose **Kernel → Restart Kernel and Run All Cells**. The notebook runs top to bottom without errors and writes its figures to `figures/`.

## Updating requirements.txt
If you add packages, regenerate the file from the activated environment:
```bash
pip freeze > requirements.txt
```
