# 🎬 Netflix 1990s Movie EDA

**English** · [Deutsch](README.de.md)

This project explores **Netflix movies released between 1990 and 1999**.  
The goal is to practice real data-analysis skills by cleaning, filtering, and analyzing movie data to answer two key questions:

1. **What was the most frequent (mode) movie duration in the 1990s?**  
2. **How many short action movies (< 90 minutes) were released in the 1990s?**

This project is part of my data-science learning journey.

---

## 🛠 Tech Stack

- **Python**
- **pandas**
- **matplotlib**
- **seaborn**
- **Jupyter Notebook**
- **GitHub Codespaces**
- **Git**

---

## ⭐ Features

- Load and inspect the Netflix dataset  
- Clean the messy `duration` string column  
- Filter movies released between **1990–1999**  
- Calculate the **most common 1990s movie duration**  
- Identify and count **short action movies (<90 min)**  
- Visualize movie duration distribution  
- Analyze top genres in the 1990s  
- Organized project structure with `/data` and `/notebooks`

---

## 🔍 The Process

1. **Data Loading**  
   Imported the CSV dataset using pandas and explored the structure with `.head()`, `.info()`, and `.value_counts()`.

2. **Filtering 1990s Movies**  
   Selected only rows where `type == "Movie"` and `release_year` is between 1990 and 1999.

3. **Cleaning the Duration Column**  
   Converted the string `"123 min"` into the integer `123` to allow numeric analysis.

4. **Computing the Mode**  
   Identified the most common movie duration among 1990s movies (result: **94 minutes**).

5. **Short Action Movie Detection**  
   Filtered movies where:
   - genre = "Action"
   - duration < 90 minutes

6. **Visualization**  
   Plotted a histogram of movie durations and a bar chart of top genres.

---

## 📚 What I Learned

- How to clean messy real-world data  
- Filtering DataFrames using multiple conditions  
- Using `.mode()` to compute the most frequent value  
- Extracting numeric data from strings  
- Organizing a project repository professionally  
- Working inside GitHub Codespaces  
- Creating reproducible notebooks  
- Writing clean README documentation

---

## 🚀 How to Run It

### 1. Clone the repository
```bash
git clone https://github.com/Maxi3010/netflix-1990s-movie-eda.git
cd netflix-1990s-movie-eda
```
