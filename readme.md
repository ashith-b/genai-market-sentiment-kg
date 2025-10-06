## Generative AI-Powered Knowledge Graph for Market Sentiment Analysis
This project leverages Generative AI to enhance market data analysis by automating data extraction, processing, and structuring. Using web scraping, NLP, and knowledge graph construction, the system collects real-time financial information from diverse sources like stock feeds and news sites. The data is stored in a Neo4j knowledge graph and integrated with LlamaIndex and OpenAI to deliver context-aware insights. This approach enables faster, more accurate, and deeper market sentiment analysis, empowering investors to make informed decisions efficiently.


# Execution Instructions

# Python version 3.10

To create a virtual environment and install requirements in Python 3.10 on different operating systems, follow the instructions below:

### For Windows:

Open the Command Prompt by pressing Win + R, typing "cmd", and pressing Enter.

Change the directory to the desired location for your project:


`cd C:\path\to\project`

Create a new virtual environment using the venv module:


`python -m venv myenv`

Activate the virtual environment:

`myenv\Scripts\activate`


Install the project requirements using pip:

`pip install -r requirements.txt`

### For Linux/Mac:
Open a terminal.

Change the directory to the desired location for your project:

`cd /path/to/project`

Create a new virtual environment using the venv module:

`python3.10 -m venv myenv`


Activate the virtual environment:

`source myenv/bin/activate`

Install the project requirements using pip:

`pip install -r requirements.txt`

These instructions assume you have Python 3.10 installed and added to your system's PATH variable.

## Execution Instructions if Multiple Python Versions Installed

If you have multiple Python versions installed on your system, you can use the Python Launcher to create a virtual environment with Python 3.10. Specify the version using the -p or --python flag. Follow the instructions below:

For Windows:
Open the Command Prompt by pressing Win + R, typing "cmd", and pressing Enter.

Change the directory to the desired location for your project:

`cd C:\path\to\project`

Create a new virtual environment using the Python Launcher:

`py -3.10 -m venv myenv`

Note: Replace myenv with your desired virtual environment name.

Activate the virtual environment:

`
myenv\Scripts\activate
`

Install the project requirements using pip:

`pip install -r requirements.txt`


### For Linux/Mac:
Open a terminal.

Change the directory to the desired location for your project:

`cd /path/to/project
`
Create a new virtual environment using the Python Launcher:


`python3.10 -m venv myenv`


Note: Replace myenv with your desired virtual environment name.

Activate the virtual environment:

`source myenv/bin/activate`

Install the project requirements using pip:

`pip install -r requirements.txt`


By specifying the version using py -3.10 or python3.10, you can ensure that the virtual environment is created using Python 3.10 specifically, even if you have other Python versions installed.



```
graph-rag
├─ dataset.zip
├─ engine.py
├─ notebook
│  └─ updated_market_data_analysis.ipynb
├─ readme.md
├─ references
│  └─ Solution Methodology.pdf
├─ requirements.txt
├─ src
│  ├─ constants.py
│  ├─ graph_store_creation.py
│  └─ utils.py
└─ storage
   ├─ default__vector_store.json
   ├─ docstore.json
   ├─ graph_store.json
   ├─ image__vector_store.json
   └─ index_store.json

```