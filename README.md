# Study Session Manager

A console program in C++ for organising subjects and study time. A group project for the 3rd semester of a BS in Software Engineering.

## Features

- **Subjects:** add, display, search, update and delete subjects with their textbook details
- **Study sessions:** plan sessions, change the hours and view the schedule
- **Priority order:** enter scores for five subjects to see which ones need the most attention
- **Action history:** save actions and undo the latest one
- **Result prediction:** estimate an overall result from the average mark

## Data structures used

| Part | Data structure or algorithm |
|---|---|
| Subjects | Array of structs, linear search |
| Study sessions | Singly linked list |
| Priority order | Bubble sort by score |
| Action history | Stack built on an array |

## Run it

```
g++ main.cpp -o study
./study
```

## Limitations

- Names and titles must be a single word.
- The menu expects a number, so typing letters is not handled properly.
- Data is not saved when the program closes.
