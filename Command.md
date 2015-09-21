# 1. General Structure
## 1.1 Command
## 1.2 Arguments

# 2. Command List
## 2.1 AddTaskCommand
### 2.1.1 Example
**Input:** 
`add #cs2103 #homework on Thursday`

**Output:**
`{(string) add, {(string) #cs2103 homework, (date) 24th of March, {(string) cs2103, (string) homework}}}`

**Input:**
`add add #party on 17th of March on 16th of March`

**Output:**
`{(string) add, {(string) add #party on 17th of March, (date) 16th of March, {(string) party}}}`

## 2.2 DisplayTaskCommand
**Input:**
`display`

**Output:**
`{(string) display}`

## 2.3 UndoTaskCommand
**Input:**

**Output:**

## 2.4 DeleteTaskCommand
**Input:**

**Output:**

## 2.5 EditTaskCommand
**Input:**

**Output:**

## 2.6 ClearTaskCommand
**Input:**

**Output:**

## 2.7 SearchTaskCommand
**Input:**

**Output:**

## 2.8 SortTaskCommand
**Input:**

**Output:**
