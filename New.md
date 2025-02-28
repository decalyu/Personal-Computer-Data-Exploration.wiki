# 🚀✨ **Workshop 2: 📊 Visualize AI Data!** ✨🚀

# 🎯 **Goal**

📊 Learn how to **clean, analyze, and visualize** real-world datasets using Python tools like Pandas and Seaborn. No prior experience needed—just bring your **curiosity and creativity**! 🚀

---

## 📚 **1. Understanding Datasets 🤔**

### **What is a Dataset? 📂**

A **dataset** is a collection of structured information that AI models use to learn. Data can come in different formats, such as:

📸 **Images** (e.g., photos of animals for recognition)  
📜 **Text** (e.g., social media posts for chatbots)  
📊 **Numbers** (e.g., weather reports for predictions)  
🎵 **Audio** (e.g., music for recommendations)  

💡 **Think:** Where else do you see AI using datasets in real life? 🤔💭

---

## 📚 **2. What Are Libraries? 🛠️**

A **library** is a collection of pre-written code that helps programmers complete tasks quickly. Instead of writing everything from scratch, libraries provide ready-made functions for handling data, creating graphs, and performing calculations.

### **Common Libraries for AI and Data Science**

📦 **Pandas** - Organizes and processes data (like tables in Excel).  
📊 **Seaborn** - Creates visually appealing charts.  
📉 **Matplotlib** - Makes customizable graphs and plots.  

Libraries save time and reduce errors by providing tested tools. 

💡 **Think:** How can these help in AI and data science? 🤔

---

## 🔍 **3. Hands-on: Exploring a Real Dataset**

### 🚀 **Step 1: [Open Google Colab](https://colab.research.google.com)

1️⃣ Open your browser and go to **Google Colab**.\
2️⃣ Click **+ New notebook**.

### 💾 **Step 2: Loading the Dataset**

1️⃣ Click **+ Code** in the top left to add a new code cell.\
2️⃣ Copy and paste the following code into the new code cell:

```python
# Import the Pandas library to handle data
import pandas as pd  # Pandas helps us work with structured data like tables

# Create a simple dataset with missing values using a dictionary
# Each key (column name) has a list of values (rows of data)
data = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eve'],  # Names of students
    'Age': [25, 30, 35, None, 40],  # Age column, with one missing value (None)
    'Score': [90, 85, 88, 92, None]  # Score column, with one missing value (None)
})

# Display the dataset as a table
data
```

### ▶ **Step 3: Run the Code**

▶ **Click Run (▶) and check the output!** You will see a small table with missing values (`NaN`).

---

## 🧹 **4. Cleaning the Data**

### 🚀 **Step 4: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

```python
# Fill missing values with the column average (only for numeric columns)
data.fillna(data.select_dtypes(include=['number']).mean(), inplace=True)  # Replace NaN with column averages

# Show the cleaned dataset
data  # Display the updated table
```

### ▶ **Step 5: Run the Code**

▶ **Click Run (▶) and check the output.** Now, there are no missing values! 🎉

---

## 📊 **5. Analyzing the Data**

### 🚀 **Step 6: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

```python
# Show basic statistics about the dataset
data.describe()  # This provides mean, min, max, and other useful statistics
```

### ▶ **Step 7: Run the Code**

▶ **Click Run (▶) to see useful insights like average scores and ages.**

---

## 📊 **6. Sorting Data to Find Top Scores**

### 🚀 **Step 8: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

```python
# Sort students by their scores in descending order (highest first)
data.sort_values(by="Score", ascending=False)
```

### ▶ **Step 9: Run the Code**

▶ **Click Run (▶) and see students ranked by their scores!**

---

## 🎨 **7. Visualizing Data**

### 📊 **Bar Chart: Comparing Scores**

### 🚀 **Step 10: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

```python
# Import visualization libraries
import seaborn as sns  # Seaborn helps us make graphs
import matplotlib.pyplot as plt  # Matplotlib is used for chart customization

# Create a bar chart of student scores
sns.barplot(x=data["Name"], y=data["Score"])  # Draw a bar chart comparing scores
plt.title("Student Scores")  # Add a title to the chart
plt.show()  # Show the graph
```

### ▶ **Step 11: Run the Code**

▶ **Click Run (▶) and check the colorful bar chart comparing student scores!**

---

## 📊 **Scatter Plot: Finding Patterns**

### 🚀 **Step 12: Add a New Code Cell**

1️⃣ Click **+ Code** to add another code cell.\
2️⃣ Copy and paste the following code:

```python
# Import visualization libraries
import seaborn as sns  # Seaborn helps us make graphs
import matplotlib.pyplot as plt  # Matplotlib is used for chart customization

# Create a scatter plot for Age vs. Score
sns.scatterplot(x=data["Age"], y=data["Score"])  # Draw a scatter plot showing relationships
plt.title("Age vs. Score")  # Add a title to the chart
plt.show()  # Show the graph
```

### ▶ **Step 13: Run the Code**

▶ **Click Run (▶) and check the scatter plot to see if older students tend to have higher scores!**

---

## 🏆 **Step 14: Challenge Yourself!**

### 🤾‍♂️ **Challenge 1: Add More Students**
📌 **Task:** Modify the dataset by adding at least **two more students** with their **Name, Age, and Score** values.

💡 **Hint:** Edit the `data = pd.DataFrame({...})` section and include new students.

---

### 🤾‍♀️ **Challenge 2: Sort by Age Instead of Score**
📌 **Task:** Modify the sorting function to arrange students **by Age instead of Score**.

💡 **Hint:** Change the `data.sort_values(...)` function, replacing `"Score"` with `"Age"`.

---

### 🤾 **Challenge 3: Change the Scatter Plot Axes**
📌 **Task:** Modify the scatter plot to visualize **different relationships** between variables.

💡 **Hint:** In `sns.scatterplot(...)`, replace `x=data["Age"]` and `y=data["Score"]` with **different column names** (e.g., `x=data["Name"]`, `y=data["Score"]`).


🎉 **Your AI Data Exploration is Complete!** 🚀

---


🎯 **Next Steps:** Try **customizing the graphs** or **adding new data!**

📚 **Additional AI Resources**

- [Google Colab Guide](https://colab.research.google.com/)
- [Python for Beginners](https://www.python.org/about/gettingstarted/)
- [AI for Kids](https://ai4k12.org/)

🎉 **Keep exploring AI, and see you at the next workshop!** 

