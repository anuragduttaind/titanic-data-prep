## Passenger Details Prediction System ##
This is a Machine Learning project based on the Titanic passenger dataset.
The main purpose is to predict whether a passenger survived or did not survive based on their passenger details.
For example, the system looks at information such as:
Passenger class
Gender
Age
Number of siblings/spouses
Number of parents/children
Ticket fare
Port where the passenger boarder
Then the machine learning model learns patterns from the historical Titanic data and predicts the survival result.

2. Understanding the Dataset
The Titanic dataset contains information about 891 passengers and 12 columns.
Some important columns are:
Column	Meaning
PassengerId	Unique passenger number
Survived	Whether passenger survived
Pclass	Passenger's class
Name	Passenger name
Sex	Male/Female
Age	Passenger age
SibSp	Number of siblings/spouses
Parch	Number of parents/children
Ticket	Ticket number
Fare	Ticket price
Cabin	Cabin number
Embarked	Boarding location
The most important column for prediction is Survived.
Survived = 0 → Did not survive
Survived = 1 → Survived

4. Step 1 — Explore the Data
First, we examine the dataset to understand what information it contains.
We check:
Number of rows
Number of columns
Data types
Missing values
First few records
In your dataset:
Rows = 891
Columns = 12
We also discovered missing values.
Missing values
Age       → 177 missing
Cabin     → 687 missing
Embarked  → 2 missing
This is important because machine learning models generally cannot work properly with missing values.
5. Step 2 — Handle Missing Values
Now we need to fix the missing information.
Age
There are 177 missing Age values.
Instead of deleting those passengers, we replace the missing age with the median age.
Median means the middle value when all ages are arranged in order.
## Why median?
Because age can contain very young and very old passengers, and median is less affected by extreme values.
Embarked
Only 2 passengers have missing boarding locations.
We replace these missing values with the most common boarding location.
This is called mode imputation.
Cabin
The Cabin column has 687 missing values, which is a very large number.
We can replace missing cabin values with:
Unknown
However, for this basic prediction project, we remove the Cabin column because it contains too many missing values and isn't necessary for our model.
5. Step 3 — Convert Text into Numbers
Machine learning algorithms work with numerical values, not words like:
Male
Female
C
Q
S
So we convert categorical information into numbers.
For example:
Sex
Female → 0
Male   → 1
For Embarked, we create numerical columns representing the different ports.
This process is called encoding.
Why do we encode?
Because the machine learning model needs numerical values to calculate relationships and patterns.
6. Step 4 — Feature Scaling
Different columns have very different ranges.
For example:
Age  → 0 to around 80
Fare → 0 to more than 500
Pclass → 1 to 3
If we directly give these values to some machine learning algorithms, features with larger numerical ranges can have more influence.
So we use standardization.
After standardization, the numerical features are placed on a similar scale.
The approximate result is:
Mean = 0
Standard deviation = 1
This process is called feature scaling.
7. Step 5 — Find Outliers

An outlier is a value that is unusually different from most other values.
For example, imagine most passengers paid:
₹10
₹20
₹30
₹40
but one passenger paid:
₹500
That ₹500 value may be considered an outlier.
In the Titanic dataset, we check outliers mainly in:
Age
SibSp
Parch
Fare
We use a boxplot to visually identify them.
8. Step 6 — Remove Outliers

We use a statistical technique called IQR — Interquartile Range.
The basic idea is:
Q1 → 25% point
Q3 → 75% poiny
IQR = Q3 - Q1
Values that are far below or above the normal range are considered potential outliers.
The common rule is:
Lower limit = Q1 - 1.5 × IQR
Upper limit = Q3 + 1.5 × IQR


After completing these steps, the dataset is cleaner and ready for machine learning.

## The overall process  Architecture .

Titanic Dataset
       ↓
Explore Data
       ↓
Find Missing Values
       ↓
Handle Missing Values
       ↓
Encode Categorical Data
       ↓
Scale Numerical Features
       ↓
Find Outliers
       ↓
Remove Outliers
       ↓
Clean Dataset
       ↓
Machine Learning Model
       ↓
Predict Passenger Survival
