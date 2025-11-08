# 🧠 **Day 1 – Introduction to AI and Linear Regression**

## 📘 **What I Learned Today**
- **AI (Artificial Intelligence):** Machines doing tasks that normally require human intelligence.  
- **Machine Learning (ML):** A way to make AI work by letting machines learn patterns from data instead of following fixed rules.  
- **Key Idea:** AI figures things out based on examples (**data**) — not just a set of instructions.  

---

## ⚙️ **Complete Setup Guide for Day 1**

### **1️⃣ Install Python**
- Go to [python.org/downloads](https://www.python.org/downloads/).  
- Download and install the latest version of **Python 3**.  
- During installation, check the box that says **“Add Python to PATH.”**

---

### **2️⃣ Install Visual Studio Code (VS Code)**
- Download from [code.visualstudio.com](https://code.visualstudio.com).  

---

### **3️⃣ Required VS Code Extensions**
After installing VS Code, open the **Extensions** tab (left sidebar or `Ctrl+Shift+X`) and install the following:  
1. **Python** — by Microsoft  
2. **Jupyter** — by Microsoft  
3. **Pylance** — for better code intelligence  
4. **Jupyter Keymap** — optional, adds Jupyter shortcuts  
5. **Jupyter Notebook Renderers** — optional, improves visuals for notebook outputs  

---

### **4️⃣ Create Your Project Folder**
Example structure:
```
100DaysOfML/
│
├── Day1/
│   ├── Day1_LearningNotes.md
│   └── Day1_Practice.ipynb
```

---

### **5️⃣ Install the Required Python Packages**
Open the **terminal** in VS Code (`Ctrl + `) and run these commands one after another:

```
pip install numpy
pip install scikit-learn
pip install notebook
pip install ipykernel
```

**Explanation:**
- **numpy** → handles numerical data and arrays  
- **scikit-learn** → provides Machine Learning models (like Linear Regression)  
- **notebook** → allows `.ipynb` notebooks to run  
- **ipykernel** → connects Python to Jupyter  

---

### **6️⃣ Start Your Notebook**
1. Create a new file and save it as:  
   **Day1_Practice.ipynb**  
2. Click the **“Run All”** button at the top to execute every cell.  
3. The **output** will appear directly below each code cell.

---

## 📊 **Linear Regression Overview**

### **Purpose**
Predict a number based on other numbers.

### **Examples**
| Input (X) | Output (Y) | Example Meaning |
|------------|-------------|----------------|
| 1 | 1000 | 1 hour → ₦1000 earned |
| 2 | 2000 | 2 hours → ₦2000 earned |
| 3 | 3000 | 3 hours → ₦3000 earned |

AI learns the relationship:  
**Y = 1000 × X**  

Predict for **4 hours worked → ₦4000**

---

### **Mathematical Formula**
Y = mX + b  

Where:  
- **X** → Input (hours worked)  
- **Y** → Output (money earned)  
- **m** → Slope (rate of change)  
- **b** → Intercept (starting point)

---

## 🧩 **Python Practice Code**

```python
from sklearn.linear_model import LinearRegression
import numpy as np

# Input data (Hours Worked)
X = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)

# Output data (Money Earned)
Y = np.array([1000, 2000, 3000, 4000, 5000])

# Create Linear Regression model
model = LinearRegression()

# Train the model (AI learns the pattern)
model.fit(X, Y)

# Predict new values
hours = np.array([[6], [7]])  # Predict for 6 and 7 hours
predictions = model.predict(hours)

for i, h in enumerate(hours):
    print(f"Predicted money earned for {h[0]} hours: {predictions[i]}")
```

---

## 💭 **Reflection**
Today I learned that **AI doesn’t just follow rules; it figures out patterns from data.**  
Linear Regression is one of the simplest ways to see how AI learns and makes predictions from examples.  
