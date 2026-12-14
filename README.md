# Data-Methodology
📚 Analyzing a Library Data Set

An end-to-end data analysis of 2,000 fiction books from the Open Library Search API: data collection, inspection, cleaning, exploratory analysis and hypothesis testing.

Project Workflow
Data collection: fetch 20 pages of 100 results for subject:fiction and save them to raw_books.csv.
Data inspection: check data types, missing values, invalid entries, duplicates and IQR outliers.
Data cleaning: fill missing page counts manually, fix invalid publication years, strip extra spaces and save Books_Cleaned.csv.
EDA: distributions, two dashboards and three hypotheses.
Dataset
Stage	Rows	Columns	Null cells
Raw	2,000	14	8
Cleaned	1,999	12	0

Main features: title, author, first publication year, median page count, edition count, languages, average rating, ratings count, "want to read" count, "already read" count and ebook access type.

Cleaning Decisions
Issue	Action
8 missing page counts	7 filled manually from Open Library; 1 web novel removed
2 books with publication year 0	Corrected (1897 and 1898)
Extra spaces in publisher	Stripped
publisher and subject columns	Dropped
Outliers	Kept, as they are real values
Repeated titles	Kept
Key Findings
The average rating is about 4.01, with most books rated near 4 stars.
Popularity is highly skewed: the median "want to read" count is 204, while the maximum is 40,769.
35.6% of the books were first published in 2000 or later.
Ratings count and "already read" count are strongly related (Spearman ρ = 0.87).
Hypothesis	Result
H1: Older works have more editions	Supported (ρ = -0.56, p < 0.001)
H2: Ebook access type depends on publication year	Explored visually (stacked bar chart)
H3: Works in more languages attract more "want to read"	Supported (ρ = 0.49, p < 0.001)

These results show association, not causation.

Tools

Python, pandas, requests, Matplotlib, Seaborn, squarify, SciPy and Jupyter Notebook.

How to Run
bash
pip install pandas requests matplotlib seaborn squarify scipy jupyter
jupyter notebook

Open the notebook and run all cells in order. If raw_books.csv does not exist, it is downloaded from the API, so the results may differ slightly from those above.

Limitations
The sample is the first 2,000 search results, not a random sample of all fiction.
Reader statistics come from Open Library users only and reflect the time of collection.
Multi-valued fields are truncated to 5 items.
Averages based on very few ratings are unreliable.
