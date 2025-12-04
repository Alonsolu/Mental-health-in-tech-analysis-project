Mental Health in Tech – Data Analytics Project
=============================================

1. Project overview
-------------------

This project analyses the OSMI / Kaggle *Mental Health in Tech* survey to answer three questions:

- How common are mental‑health treatment and work interference among tech workers?
- Which workplace factors (benefits, leave, supervisor support, stigma) are most strongly associated with treatment and interference?
- Can simple, interpretable models help flag higher‑risk situations?

The focus is on *clear, actionable insights* for HR and leadership rather than maximising model accuracy.


2. Files in this project
------------------------

- 'MentalHealth_Data_Analysis.ipynb'
  - Main Jupyter notebook with the full analysis:
    - Data loading and cleaning
    - Feature engineering
    - Exploratory data analysis (EDA) with professional visualisations
    - Correlation analysis and heatmap
    - Predictive modelling (logistic regression, decision trees)
    - Auto-generated key driver summary

- 'MentalHeath.csv'
  - Survey dataset used by the notebook. The notebook assumes this file is in the *same folder* as the notebook.

- 'MentalHealth_Presentation.pptx'
  - Slide-by-slide powerpoint presentation based on the notebook results.
  - Designed for presenting the project to lecturers, students, and non-technical stakeholders.

- 'README.txt'
  - This file showing precise description of the project and how to run the analysis.

(Outside the 'Project' folder you may also have additional reference files, such as assignment instructions or older notebooks. They are not required to run this analysis.)


3. Requirements and setup
-------------------------

### Python and libraries

- Python *3.8 or later*.
- Install the main libraries with:

'''bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
'''

4. How to run the analysis
--------------------------

1. *Prepare the files locally*
   - Ensure the 'MentalHealth_Data_Analysis.ipynb' and 'MentalHeath.csv' are in the same folder on your computer.

2. *Open Google Colab*
   - Go to https://colab.research.google.com in your browser.

3. *Upload the notebook and data*
   - In Colab, use **File → Upload notebook** and select the 'MentalHealth_Data_Analysis.ipynb'.
   - Upload 'MentalHeath.csv' into the Colab environment (for example via the left **Files** panel or 'files.upload()').
   - Check that the 'data_path' in the first data-loading cell still points to '"MentalHeath.csv"'.

4. *Run the analysis in Colab*
   - Use **Runtime → Run all**.
   - The notebook will load the data, clean and prepare it, run EDA and correlations, build simple models and print key driver summaries.

5. *Review results*
   - Use the notebook outputs in Colab to understand the findings.
   - Open 'MentalHealth_Presentation.pptx' locally to map results and get a precise overview of project, methods, findings, and recommendations.


5. Notes
--------

- If you move the notebook or CSV file to a different folder, update the 'data_path' in the first data-loading cell of 'MentalHealth_Project_Analysis.ipynb'.
- The analysis is designed to be *transparent and reproducible*: all steps from raw data to recommendations are visible in the notebook.


6. AI Assistance
----------------

Parts of this project were assisted by AI tools:

- Parts of the project code were assisted by ChatGPT and Claude to expedite code development and optimize algorithms.
- The analysis is based on the "Mental Health in Tech Survey" dataset published by Open Sourcing Mental Illness (OSMI) and hosted on Kaggle.

