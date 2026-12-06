# Weekly-Study-Time-Tracker


# Weekly Study Time Tracker

## 1. Introduction

The Weekly Study Time Tracker is a Python-based project designed to record and manage study time throughout a week. It helps students track the time spent on different subjects and understand their weekly study habits.

The program provides a menu-driven interface where users can add study sessions, view recorded sessions, check weekly summaries and display charts.

## 2. Objectives

- To record daily study sessions.
- To track study time for different subjects.
- To calculate total weekly study time.
- To display subject-wise study time.
- To represent study data using charts.

## 3. Problem Statement

Students often find it difficult to maintain a record of how much time they spend studying different subjects. This project provides a simple solution by allowing users to record study sessions and analyze their weekly study activities.

## 4. Technologies Used

- **Programming Language:** Python
- **Library:** Matplotlib
- **Platform:** Google Colab
- **Data Structure:** List and Dictionary

## 5. Features of the Project

1. **Add Study Session:** Allows users to enter the day, subject and minutes studied.
2. **View Saved Sessions:** Displays all recorded study sessions.
3. **Weekly Summary:** Calculates total sessions, total minutes, total hours and subject-wise study time.
4. **Display Charts:** Generates daily and subject-wise bar charts.
5. **Exit:** Allows users to close the program.

## 6. Working Methodology

The project uses a menu-driven approach.

- First, sample study records are loaded into a list.
- Users select an option from the main menu.
- The program accepts study details and stores them as dictionaries.
- The recorded data is processed to calculate totals.
- Matplotlib is used to generate visual charts.
- The program continues until the user selects the Exit option.

## 7. Sample Study Data

The program starts with 10 sample study sessions across three subjects: Python, Mathematics and Electronics.

| Day | Subject | Study Time |
|---|---|---:|
| Monday | Python | 45 minutes |
| Monday | Mathematics | 60 minutes |
| Tuesday | Electronics | 40 minutes |
| Tuesday | Python | 50 minutes |
| Wednesday | Mathematics | 55 minutes |
| Wednesday | Electronics | 35 minutes |
| Thursday | Python | 60 minutes |
| Friday | Mathematics | 45 minutes |
| Saturday | Electronics | 50 minutes |
| Sunday | Python | 30 minutes |

## 8. Sample Weekly Summary

Based on the initial sample data:

- Total study sessions: 10
- Total study time: 470 minutes
- Total study hours: 7.83 hours

### Subject-wise Study Time

| Subject | Total Time |
|---|---:|
| Python | 185 minutes |
| Mathematics | 160 minutes |
| Electronics | 125 minutes |

## 9. Data Visualization

The project generates two bar charts using Matplotlib:

- **Daily Study Time Chart:** Displays the total study time for each day of the week.
- **Subject-wise Study Time Chart:** Compares the total time spent on each subject.

These charts help users understand their study patterns visually.

## 10. Validation and Error Handling

The program includes basic input validation:

- Day must be between 1 and 7.
- Subject name cannot be empty.
- Study minutes must be a positive number.
- Invalid numerical inputs are handled using exception handling.

## 11. Advantages

- Easy to use and understand.
- Helps students monitor study time.
- Provides automatic weekly calculations.
- Displays information through graphical charts.
- Uses basic Python concepts and functions.

## 12. Future Scope

The project can be improved by adding:

- Permanent storage using CSV files.
- Monthly and yearly study reports.
- More detailed data visualization.
- A graphical user interface.
- Automatic progress tracking.

## 13. Conclusion

The Weekly Study Time Tracker successfully demonstrates how Python can be used to record, manage and analyze study time. It uses lists, dictionaries, functions, loops, conditional statements and Matplotlib to provide a simple study tracking solution.

This project helps students understand their study habits and manage their time more effectively.

---

**Project Name:** Weekly Study Time Tracker  
**Programming Language:** Python  
**Developed Using:** Google Colab
