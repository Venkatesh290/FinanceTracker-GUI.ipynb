Finance Tracker GUI

A simple yet powerful Python-based personal finance tracker with a graphical interface to help users manage income, expenses, and savings.
The app provides expense categorization, data visualization, and report generation, all built using Tkinter and Pandas.

🚀 Features

💵 Add / Edit / Delete Transactions (income or expense)

📊 Categorize Expenses (Food, Transport, Rent, etc.)

📈 Visualize Data with Matplotlib charts

🧾 Generate Summary Reports — daily, weekly, or monthly

💾 Persistent Storage using CSV/Excel

🧮 Automatic Balance Calculation

🛠️ Tech Stack
Component	Technology
Language	Python 3.8+
GUI Framework	Tkinter
Data Handling	Pandas
Visualization	Matplotlib
Storage	CSV or Excel File
IDE (recommended)	Jupyter Notebook or VS Code
📂 Folder Structure
FinanceTrackerGUI/
│
├── FinanceTracker_GUI.ipynb      # Main Jupyter Notebook
├── transactions.csv               # (Generated) Data file
├── requirements.txt               # Dependencies
├── README.md                      # Documentation
└── assets/                        # Optional images/icons

⚙️ Installation & Setup
1. Clone the Repository
git clone https://github.com/Venkatesh290/FinanceTracker-GUI.git
cd FinanceTracker-GUI

2. Install Dependencies

Create a virtual environment (optional) and install required packages:

pip install -r requirements.txt


requirements.txt

pandas
matplotlib
tk

3. Run the Application

You can run it directly from Jupyter Notebook or any Python IDE:

jupyter notebook FinanceTracker_GUI.ipynb


Or, convert it into a standalone .py script and run:

python FinanceTracker_GUI.py

🧭 Usage Instructions

Launch the GUI.

Enter your income or expense details with category and amount.

View your transaction list in a table format.

Use the “Show Summary” button to see your total income, expenses, and balance.

Click “Visualize” to view bar/pie charts of spending by category.

Save and exit — your data will persist in transactions.csv.
