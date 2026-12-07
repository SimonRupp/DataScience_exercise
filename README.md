# Data Science Projects & Exercises

A collection of practical data science projects completed during my studies. These Jupyter notebooks explore the workflow from data preparation and exploratory analysis to model training, evaluation, and interpretation.

Topics include statistical modeling, classical machine learning, information extraction with language models, knowledge graphs, and image classification with convolutional neural networks. The repository includes collaborative work and different versions of individual exercises. Most notebook explanations are in German.

## Projects

| Topic | Focus and methods | Notebooks |
| --- | --- | --- |
| Frequent patterns | Market basket analysis with Apriori and association rules; support, confidence, and lift | [Analysis](03_frequent_patterns/frequent_patterns.ipynb) |
| Electricity meter data | Temporal consumption patterns, regression with periodic components, and statistical error analysis | [Simon](04_stromzaehler/stromzaehler_simon.ipynb) · [Daniel](04_stromzaehler/stromzaehler_daniel.ipynb) |
| Feature engineering | Scaling, logistic regression, and comparisons of PCA dimensionality on breast cancer data | [Analysis](05_feature_engineering/feature_engineering.ipynb) |
| Clustering and outlier detection | Synthetic datasets, k-means, DBSCAN, z-scores, Isolation Forest, and Local Outlier Factor | [Simon](06_clustering_outlier-detection/clustering_simon.ipynb) · [Daniel](06_clustering_outlier-detection/clustering_outlier-detection_daniel.ipynb) |
| Model optimization | Automated model comparison with PyCaret and decision threshold optimization | [Analysis](07_optimierung/optimierung_simon.ipynb) |
| Hyperparameter optimization | Iris classification with scikit-learn pipelines and GridSearchCV | [Analysis](07_1_hyperparameter-optimierung/hyperparameter_optimierung.ipynb) |
| Real estate analysis | Structured extraction from PDF text with a language model, exploratory analysis, and linear regression | [Analysis](08_immobilie/immobilie_simon.ipynb) · [PyCaret comparison](08_immobilie/pycaret/aufgabe4_pycaret.ipynb) |
| Information extraction | Convert real estate listings into structured records using a local language model and Pydantic | [Analysis](08_information_extraction/information_extraction.ipynb) |
| Fairness analysis | Investigate problematic features and proxies in Boston Housing data; compare model variants and uncertainty | [Simon](09_1_fairness_analyse/fairness_simon.ipynb) · [Alternative version](09_1_fairness_analyse/fairness_analyse.ipynb) |
| Knowledge graphs | Graph visualization, entity and relation embeddings, and projections with PCA and t-SNE | [Analysis](09_2_knowledge_graphs/knowledge_graphs_daniel.ipynb) |
| Image classification | MNIST classification with TensorFlow/Keras, CNN architecture comparisons, and confusion matrices | [Analysis](10_bilderkennung/bilderkennung_simon.ipynb) |

## Tools and libraries

- **Data analysis:** Python, NumPy, pandas, SciPy, statsmodels
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** scikit-learn, PyCaret, mlxtend
- **Deep learning:** TensorFlow/Keras
- **Language models and text extraction:** Ollama, an OpenAI-compatible API, Pydantic, pypdf
- **Graphs:** NetworkX
- **Workflow:** Jupyter notebooks, uv, Git

## Getting started

You will need **Python 3.12**, **uv**, and a notebook editor such as VS Code with the Python and Jupyter extensions.

1. Clone the repository and open its root directory.
2. Install the main environment using the included lockfile:

   ```bash
   uv sync --locked
   ```

3. Open a notebook and select the Python interpreter in the root `.venv` directory as its kernel.
4. Restart the kernel and run the cells in order. Many file paths are relative to the notebook's directory, so use that directory as the working directory.

### PyCaret environment

The real estate PyCaret comparison has a separate environment using **Python 3.11** and **PyCaret 3.3.2**:

```bash
cd 08_immobilie/pycaret
uv sync --locked
```

Select the `.venv` inside this subdirectory as the kernel for its notebook. The model optimization notebook also uses PyCaret and requires a compatible environment; PyCaret is not included in the main environment.

### Project-specific requirements

- **Frequent patterns:** The notebook imports `mlxtend`, which is not yet declared in the main environment. Add it with `uv add mlxtend` if you want to run this project.
- **Information extraction:** Requires a running Ollama service and the model specified by `MODEL` in the notebook.
- **Real estate extraction:** Uses a local OpenAI-compatible proxy at `http://localhost:6655/openai/v1/` and reads `HAI_API_KEY` from a local `.env` file in the notebook directory. Configure the endpoint, model, and credentials for your own environment. Keep credentials out of version control.
- **Image classification:** Downloads MNIST from Hugging Face when run. An internet connection is required for the initial download, and CNN training takes additional compute time.
