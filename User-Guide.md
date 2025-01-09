# ```pandas-emetrics``` User Guide
Welcome! In this guide, you will find information on the installation and usage of ```pandas-emetrics```. 

# Table of Contents
- [Installation](#installation)
- [Glossary](#glossary)
- [Documentation](#documentation)
  - [Metrics](#metrics)
  - [Processing](#processing)

# Installation
To install `pandas-emetrics`, simply execute `pip install pandas-emetrics` in your environment. This will download `pandas-emetrics` and all necessary dependencies to get started!

# Glossary
**explicit identifier:** A variable that can directly, uniquely identify an individual. Examples include Name, Social Security Number, and certain types of ID Numbers.

**quasi identifier:** A variable that cannot singlehandedly identify an individual, but can in combination with other quasi identifiers. Examples include things such as Age, Weight, and Zip Code.

**sensitive attribute:** A variable that is not identifying, but rather provides additional, personal information about an individual. Examples include Salary and Medical Condition.

**equivalence class:** A group of records in a dataset sharing the same values for quasi identifiers. For example, Person A and Person B would be in an equivalence class if they were of the same gender and height.

**k-anonymity:** The length of the smallest equivalence class in the dataset. Represents the level of anonymity in a dataset. A dataset is said to be K-Anonymous if the quasi identifiers for every individual are identical to at least K-1 other individuals in the dataset.

**l-diversity:** An extension of k-anonymity that measures the unique number of sensitive attributes for each equivalence class. The l-value is the minimum number of unique sensitive attributes in all equivalence classes. A dataset is said to be l-diverse if there are at least l distinct values for each sensitive attribute in each equivalence class.

# Documentation

## Metrics
### k_anonymity(quasi) -> int
```
Parameters:
quasi: list[str]
  * The DataFrame's quasi identifier(s)

Returns:
int
  * The K-value for anonymity

Example Usage:
# Create a DataFrame
df = pd.DataFrame({'Age': [22, 22, 24, 24], 'Height': [185, 185, 192, 192], 'Salary': [62000, 67000, 55000, 55000]})

# Apply K Anonymity 
k = df.k_anonymity(quasi=['Age', 'Height'])

print(k) # k = 2
```
### l_diversity(quasi, sensitive) -> int
```
Parameters:
quasi: list[str]
  * The DataFrame's quasi identifier(s)
sensitive: list[str]
  * The DataFrame's sensitive attribute(s)

Returns:
int 
  * The L-value for diversity

Example Usage:
# Create a DataFrame
df = pd.DataFrame({'Age': [22, 22, 24, 24], 'Height': [185, 185, 192, 192], 'Salary': [62000, 67000, 55000, 55000]})

# Apply L diversity
l = df.l_diversity(quasi=['Age', 'Height'], sensitive=['Salary'])

print(l) # l = 1
```

## Processing
### diff_privacy(columns, epsilon=0.5, sensitivity='count', noise='laplace', inplace=False) -> None | pd.DataFrame
> [!WARNING] 
> This function uses local sensitivity. This may not be sufficient for all cases. In situations where data anonymization and the prevention of re-identification is of the utmost importance, it is best to to apply differential privacy on your own using global sensitivity.
```
Parameters:
columns: list[str]
  * A list of columns to add noise to. Must be numeric
epsilon: float
  * Quantifies the level of privacy protection. Smaller epsilon values yield increased privacy at the risk of degenerated data utility.
sensitivity: 'count' | 'mean' | 'sum' | 'median'
  * Indicates which type of query is being performed on the DataFrame. In differential privacy, sensitivity represents MAX(|f(D1) - f(D2)|), 
    where D1 and D2 are databases that differ in only  one element or row. In our case, we are picking what function for f().
noise: 'laplace' | 'gaussian'
  * Indicates the distribution that noise is drawn from
inplace: bool
  * Indicates whether or not the action should be performed in place, overriding the DataFrame's current values

Returns:
None | pd.DataFrame
  * Returns None if inplace=True, else returns a copy of the DataFrame with added noise

Example Usage:
# Load a DataFrame
df = pd.read_csv('scholarships.csv')

# Apply differential privacy on a mean query
# Here, we select a low epsilon value for better anonymization and use noise pulled from a gaussian distrubution
noisy_df = df.diff_privacy(columns=['Amount'], epsilon=0.1, sensitivity='mean', noise='gaussian', inplace=False)

# Publish anonymized results to prevent sensitive information from being attributed to specific individuals
noisy_df.to_csv('public_scholarship_data.csv')

# It may be best to play around with this function's parameters to find a good balance between anonymization and retaining key data statistics
```
### k_anonymize(quasi, k, inplace=False) -> None | pd.DataFrame
```
Parameters:
quasi: list[str]
  * The DataFrame's quasi identifier(s)
k: int
  * The k-value for anonymization. Must be 0 < k < n, where n = number of samples in your DataFrame
inplace: bool
  * Indicates whether or not the action should be performed in place, overriding the DataFrame's current values

Returns:
None | pd.DataFrame
  * Returns None if inplace=True, else returns a copy of the DataFrame after being k-anonymized

Example Usage:
# Create a DataFrame
df = pd.DataFrame({'Age': [20, 23, 28, 32], 'Weight': [135, 165, 185, 230]})

# Apply k-Anonymization
df.k_anonymize(quasi=['Age', 'Weight'], k=2, inplace=True)

# Display results
print(df.head(n=4))

# |       Age     Weight |
# | 0 [20-23]  [135-165] |
# | 1 [20-23]  [135-165] |
# | 2 [28-32]  [185-230] |
# | 3 [28-32]  [185-230] |
```
### suppress(columns, suppressor, inplace=False) -> None | pd.DataFrame
```
Parameters:
columns: list[str]
  * A list of columns to be suppressed
suppressor: str
  * A string used as a suppressor
inplace: bool
  * Indicates whether or not the action should be performed in place, overriding the DataFrame's current values

Returns:
None | pd.DataFrame
  * Returns None if inplace=True, else returns a copy of the DataFrame after being k-anonymized

Example Usage:
# Create DataFrame
df = pd.DataFrame({'Name': ['Skull Trooper', 'Brite Bomber', 'Renegade Raider'], 'Elims': ['12', '9', '19']})

# Apply data suppression on explicit identifier
df.suppress(columns=['Name'], suppressor='*', inplace=True)

# Display suppressed results
print(df.head(3))

# |   Name Elims |
# | 0    *    12 |
# | 1    *     9 |
# | 2    *    19 |
```