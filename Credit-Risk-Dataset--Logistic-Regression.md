**Dataset:** The dataset is for a banking client who disburse multiple loans to their customers in different segment. Still, the bank is worried about the NPA and defaulters. Although bank screen the customer before providing the loan but still the default rate is quite high.

They are looking to build a system which can tell them whether the new customer will be making the default or not before approving the loan. Also, the probability of making the default so that bank can decide whether to submit the loan or not.

**Dataset Download: **The sample dataset used here can be downloaded from the code section as a file.
[Download Dataset](https://github.com/heyashutosh/machinelearning/blob/master/CreditRisk.csv)

**Dataset Details:** It contains 614 rows and 12 columns. The last column in the dataset "Loan_Status" is the dependent column.

`<class 'pandas.core.frame.DataFrame'>
RangeIndex: 614 entries, 0 to 613
Data columns (total 12 columns):
Gender               614 non-null object
Married              614 non-null object
Dependents           614 non-null object
Education            614 non-null int64
Self_Employed        614 non-null object
ApplicantIncome      614 non-null int64
CoapplicantIncome    614 non-null float64
LoanAmount           614 non-null object
Loan_Amount_Term     614 non-null object
Credit_History       614 non-null object
Property_Area        614 non-null int64
Loan_Status          614 non-null object
dtypes: float64(1), int64(3), object(8)
memory usage: 57.6+ KB`

**Observation:** After analysis, the accuracy of the model is around 80% which is a decent result. That means out of 100 customers, we are correctly able to predict the loan status of 80 customers which can be great help to the bank.
![](https://screenpresso.com/=SBDKg)

If you want to learn more, please check our details guide on: [Logistic regression using python]
https://www.hdfstutorial.com/blog/logistic-regression-in-python/