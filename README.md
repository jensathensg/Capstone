# People You May Know 
- People_You_May_Know.ipynb — complete markdown in Colab notebook.
- Analysis.pdf — printable report.
- PYMK.pdf — design decisions of the project 

Run in Google Colab
1. Download and extract this ZIP archive.
2. Open https://colab.research.google.com/.
3. Choose File → Upload notebook.
4. Upload People_You_May_Know.ipynb.
5. Choose Runtime → Run all.
6. The first data cell downloads facebook_combined.txt.gz directly from Stanford SNAP.
7. It prints the dataset checks, friends, suggestions, and test results.

Dataset:
facebook_combined.txt.gz

The official SNAP lists 4,039 nodes and 88,234 undirected edges. The data was collected from survey participants using a Facebook app and anonymized. 

Data structures
- Graph
- Hash set
- Heap
