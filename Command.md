# 1. General Structure
## 1.1 Command
## 1.2 Arguments

# 2. Command List
## 2.1 AddTaskCommand
### 2.1.1 Example
**Input:** 
`add #cs2103 #homework on Thursday !1`

**Output:**
`{(string) add, {(string) #cs2103 homework, (date) 24th of March, {(string) cs2103, (string) homework}, (int) 1}}`

**Input:**
`add add #party on 17th of March on 16th of March !2`

**Output:**
`{(string) add, {(string) add #party on 17th of March, (date) 16th of March, {(string) party}, (int) 2}}`

## 2.2 DisplayTaskCommand
**Input:**
`display`

**Output:**
`{(string) display}`

## 2.3 UndoTaskCommand
**Input:**
`undo`

**Output:**
`{(string) display}`

## 2.4 DeleteTaskCommand
**Input:**
`delete 10`

**Output:**
`{(string) delete, {(int) 10}}`

## 2.5 EditTaskCommand
**Input:**
`edit 10`

**Output:**
`{(string) edit {(int) 10}}`

## 2.6 ClearTaskCommand
**Input:**
`clear`

**Output:**
`{(string) clear}`

## 2.7 SearchTaskCommand
**Input:**
`search cs2103`

**Output:**
`{(string) search, {(string) cs2103}}`

## 2.8 SortTaskCommand
**Input:**
`sort`

**Output:**
`{(string) sort}`