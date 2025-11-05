# 💻 Most Posted Programming Languages on Stack Overflow

This project analyzes Stack Overflow data to explore which programming languages have been most discussed and how their popularity has changed over time.  
By reshaping and visualizing the dataset, we can see clear trends in developer interest across years.

---

## 📊 Project Objectives
- Identify the most popular programming languages based on Stack Overflow posts  
- Visualize programming language trends over time  
- Apply data cleaning and transformation techniques  
- Use rolling averages to smooth out fluctuations and reveal patterns  

---

## 🛠️ Technologies Used
- **Python 3**
- **pandas** – data manipulation and transformation  
- **matplotlib** – data visualization  

---

## 📂 Dataset
The dataset used: `QueryResults.csv`  
It contains:
- `DATE` – date of post activity  
- `TAG` – programming language tag  
- `POSTS` – number of posts  

The dataset is likely exported from the Stack Overflow Data Explorer.

---

## 🧹 Data Cleaning and Preparation
1. Loaded CSV into a DataFrame and renamed columns for clarity.  
2. Checked for missing values and replaced `NaN` with zeros.  
3. Converted the `DATE` column to datetime format.  
4. Pivoted the dataset to make each language a column for easier visualization.  

---

## 📈 Visualizations
- Multi-line plots showing each programming language’s posting trend over time.  
- Rolling mean smoothing (6-month window) to observe long-term popularity trends.  

Example visualization (generated in the notebook):
```python
plt.figure(figsize=(16,10))
for column in reshaped_df.columns:
    plt.plot(reshaped_df.index, reshaped_df[column], linewidth=3, label=reshaped_df[column].name)
plt.legend(fontsize=16)
```

---

## How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/tonybenard/stackoverflow-language-trends.git
   cd stackoverflow-language-trends
   ```
2. Install required depencies
   ```bash
   pip install pandas matplotlib
   ```
3. Run the notebook
   ```bash
   jupyter notebook "most-posted-programming-language-on-stackoverflow.ipynb"
   ```

   ---
   
   ## 📊 Insights

1. Programming languages like Python and JavaScript show steady growth.
2. Some older languages (like C# or Java) show stable or declining posting rates.
3. Rolling averages make it easier to compare long-term language popularity.
