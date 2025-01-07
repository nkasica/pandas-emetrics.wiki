# ```pandas-emetrics``` User Guide
Welcome! In this guide, you will find information on the installation and usage of ```pandas-emetrics```. 

# Table of Contents
- [Installation](#installation)
- [Glossary](#glossary)
- [Documentation](#documentation)
  - [Metrics](#metrics)
  - [Processing](#processing)

# Installation
**fill out when fully published**

# Glossary
**explicit identifier:** A variable that can directly, uniquely identify an individual. Examples include Name, Social Security Number, and certain types of ID Numbers.

**quasi identifier:** A variable that cannot singlehandedly identify an individual, but can in combination with other quasi identifiers. Examples include things such as Age, Weight, and Zip Code.

**sensitive attribute:** A variable that is not identifying, but rather provides additional, personal information about an individual. Examples include Salary and Medical Condition.

**equivalence class:** A group of records in a dataset sharing the same values for quasi identifiers. For example, Person A and Person B would be in an equivalence class if they were of the same gender and height.

**k-anonymity:** The length of the smallest equivalence class in the dataset. Represents the level of anonymity in a dataset. A dataset is said to be K-Anonymous if the quasi identifiers for every individual are identical to at least K-1 other individuals in the dataset.

**l-diversity:** An extension of k-anonymity that measures the unique number of sensitive attributes for each equivalence class. The l-value is the minimum number of unique sensitive attributes in all equivalence classes. A dataset is said to be l-diverse if there are at least l distinct values for each sensitive attribute in each equivalence class.

# Documentation

## Metrics
### k_anonymity(quasi)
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
### l_diversity(quasi, sensitive)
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




