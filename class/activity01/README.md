# Dart Data Analyzer - User Profile and Activity Summary

## Mode

- Individual activity

## Submission Mode

- Canvas online submission

### Students must upload

- `.dart` file
- screenshot of output
- short note (2-4 lines) explaining how null safety was handled

## Problem Statement

You are given raw user-related data from a simple mobile application.
Your task is to write a Dart program that processes the data and generates a meaningful summary.

The application stores:

- user profile details
- visited cities
- purchased item prices
- login activity
- optional referral code

You must use Dart basics only. Do not use classes, packages, or advanced Flutter concepts.

## Given Data

Students must use the following input in their program:

```dart
void main() {
  String? userName = "Aarav";
  int? age = 21;
  dynamic referralCode = null;

  List<double> purchaseAmounts = [499.99, 1299.50, 199.0, 499.99, 50.0];
  List<String> visitedCities = ["Delhi", "Gurugram", "Delhi", "Noida", "Gurugram", "Jaipur"];
  Map<String, int> loginPerDay = {
    "Mon": 2,
    "Tue": 0,
    "Wed": 3,
    "Thu": 1,
    "Fri": 4
  };

  // Write your solution below
}
```

## Objectives to Complete

### Part A - User Profile Summary

#### Objective 1

Print a welcome message using string interpolation.

Example format:

`Welcome Aarav`

If `userName` is null, print:

`Welcome Guest`

#### Objective 2

Print whether the user is:

- Minor if age < 18
- Adult if age is between 18 and 59
- Senior if age >= 60
- Age not available if age is null

#### Objective 3

Check the `referralCode`.

- If it is null, print `Referral Code: Not Applied`
- Otherwise print its value

This objective must use null safety properly.

### Part B - Purchase Analysis

#### Objective 4

Print:

- total purchase amount
- average purchase amount
- highest purchase amount

Output labels should be clear.

#### Objective 5

Count how many purchases are:

- High value if amount >= 500
- Low value otherwise

Print both counts.

### Part C - Cities Analysis

#### Objective 6

Remove duplicate cities and print only unique city names using a `Set`.

#### Objective 7

Count how many times each city appears and store the result in a `Map`.

Expected idea:

- Delhi -> 2
- Gurugram -> 2
- Noida -> 1
- Jaipur -> 1

### Part D - Login Analysis

#### Objective 8

Using the `loginPerDay` map, compute:

- total weekly logins
- the day with maximum logins
- number of inactive days (days where login count is 0)

#### Objective 9

Using loop + conditional logic, print a label for each day:

- `Inactive` if login count is 0
- `Low Activity` if login count is 1 or 2
- `High Activity` if login count is 3 or more

Example:

- Mon -> Low Activity
- Tue -> Inactive
- Wed -> High Activity

### Part E - Null Safety + Dynamic Understanding

#### Objective 10

Assign a non-null string value to `referralCode`, such as:

`referralCode = "NEWUSER50";`

Then print:

- its value
- its runtime type

After that, change it again to an integer value and print the runtime type again.

This is to demonstrate understanding of `dynamic`.

## Constraints

Students must follow these rules:

- Use only concepts covered in Dart basics
- Do not use classes or functions beyond `main()`
- Use at least:
  - one if-else ladder
  - one for loop or for-in loop
  - one `Set`
  - one `Map`
  - one example of null safety operator
  - one example showing `dynamic`
- Output should be properly labelled and readable
- Do not hardcode final answers manually

## Deliverables for Canvas Submission

Students must submit:

1. Source Code File

   - Upload: `rollno_name_activity1.dart`

2. Output Screenshot

   - One screenshot showing complete execution output

3. Short Reflection

   - Add comments in your code

## Evaluation Rubric (10 Marks)

| Criterion | Marks |
| --- | --- |
| Correct handling of variables, data types, interpolation | 2 |
| Correct use of list, set, map | 2 |
| Correct use of looping and conditional logic | 2 |
| Proper null safety handling | 2 |
| Output clarity + code correctness/completeness | 2 |
