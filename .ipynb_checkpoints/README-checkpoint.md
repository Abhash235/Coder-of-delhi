# Coder of Delhi
## People You May Know & Pages You Might Like

## Problem Statement

A dataset is provided containing:

* Users
* Their friends
* Pages they like

### Objective

Build a Python program that analyzes the dataset and recommends:

1. **People You May Know**

   * Suggest users who are not direct friends but share mutual friends.

2. **Pages You Might Like**

   * Suggest pages liked by a user's friends that the user has not liked yet.

### Example

**User:** Alice

**Friends:** Bob, Charlie

**Liked Pages:** Python, Data Science

If Bob and Charlie both know David, then **David** can be recommended as a *Person You May Know*.

If Bob likes *Machine Learning* and Alice has not liked it, then *Machine Learning* can be recommended as a *Page You Might Like*.

### Expected Output

For each user:

* List of recommended friends
* List of recommended pages

### Technologies

* Python
* Dictionaries
* Sets
* Basic Data Structures
