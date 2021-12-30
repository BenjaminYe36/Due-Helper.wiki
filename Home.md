# Application Overview
The logic behind Due Helper was to keep track of tasks that have due dates and fall under different categories. <br/>
Thus, tasks can only be created when a category is selected, and a due date is filled. <br/> <br/>
Each Task will contain the following information:
- a check box that represents completeness
- a tag that shows its category name
- the description of this task
- (if set) a tag of available date (hover to see days difference from today)
- a tag of due date (hover to see days difference from today)

The app will help you sort out all the tasks in the following manner:
- available tasks with the closer due date will be towards the top of the list
- unavailable tasks will be in the middle
- completed tasks will be at the bottom

## Screenshots
[![TfCjNF.png](https://s4.ax1x.com/2021/12/30/TfCjNF.png)](https://imgtu.com/i/TfCjNF)
[![TfCz9J.png](https://s4.ax1x.com/2021/12/30/TfCz9J.png)](https://imgtu.com/i/TfCz9J)

## Modifying Categories
### Add a category
Add your categories before being able to add tasks under it. <br/>
You can do that by clicking the new category button on the left side bar.
### Rename a category
Double click on the category name under `[Categories]` on the left side bar to enable edit, press enter or click outside the input box to save, press esc to discard changes.
### Delete a category
Right click on on the category name under `[Categories]` on the left side bar click delete and confirm the pop confirm message to delete. <br/>
**Note: Deleting a category will also delete all tasks under it, so be careful!**
### Reorder categories
Click the Reorder button on the left side bar and drag the category names in the list in the popup to reorder them.

## Modifying Tasks
### Add a task
Click the rounded plus icon in the top right corner to add a task.
### Edit a task
Right click on that task and select edit. <br/>
Check the checkbox to toggle between complete or incomplete.
### Delete a task
Right click on that task, select delete and confirm pop confirm to delete.

## The side bar options
`All Tasks` will show all the tasks you added in this app. <br/>
`Urgent Tasks` will only show incomplete and available tasks that are due very soon (tasks that due today or tomorrow). <br/>
`Current Tasks` will show all available tasks (complete or incomplete). <br/>
`Future Tasks` will show all unavailable tasks. <br/>
Under `[Categories]`, clicking on the category name will show all tasks under that category.

## The switch for grouping by categories or not
Default settings for grouping by categories is off. You can click the switch in the top right corner to turn it on. <br/>

## Data location
Due helper runs entirely locally, and it stores its data under user data folder. <br/>
 You can open the data file in system explorer by clicking the menu in the top left corner under File -> Open task data location.