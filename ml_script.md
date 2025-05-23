# Description

A Python script that takes in a dataset (`.csv` file), and trains `LinearRegression`, `KNeighborsClassifier`, and `DecisionTreeClassifier` (can add more models), to find the models' classification and regression scores.

# Requires

1. numpy
2. pandas
3. matplotlib
4. seaborn
5. scikit-learn

# How to use

1. Running the app will prompt you with 5~7 inputs:
	1. Path to the csv file. Supports leading and trailing quotation marks on the input path.
	2. The independent variable. This is the variable that you want the model to predict.
	3. Asks if there are text variables. If there are,
		1. asks for the column name (case-sensitive) that are **textual and categorical**.
		2. asks for the column name (case-sensitive) that are **textual and non-categorical**.
	4. Asks for seed. Integer number, must be at least 0.
	5. Asks for test size percentage. That is, how much of the dataset's data will be used for testing. E.g. input 30 if 70% will be for training and 30% for test.
2. After answering the prompts, the program will go through all all the models to train and test them, and record their results. The results are Accuracy for classification and R-squared for regression. 
3. Output all the results of the models onto the terminal.