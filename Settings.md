## Change format for completedAt (1.6+)

You can use any date format with Moment.js [docs](https://momentjs.com/docs/#/displaying/). The format you choose will be appended to the task when it is marked as completed. Keep in mind that the plugin identifies where your custom format starts by recognizing the first emoji or word. This initial marker is removed from the task body to display in the plugin UI. Also, note that only one format will be parsed at a time; other formats will not be processed.

**Now you can add a custom marker:**  
![image](https://github.com/user-attachments/assets/894cd729-0b87-4bb6-a3e7-d7a0b40b6bc7)  
**On complete task, it shows this:**  
![image](https://github.com/user-attachments/assets/3c9f15b6-5225-4a90-8715-fdee5639624a)

## Filters

WIP

## Sorting (1.6+)

The plugin's sorting logic is based on type, order, and a `sort after limit` flag. Sorting types include `numerical`, `alphabetical`, and `any`.
The order can be `ascending` or `descending` (for the `any` type, selecting `descending` will simply reverse the list). A boolean flag determines whether sorting occurs before or after limiting the number of tasks.

![image](https://github.com/user-attachments/assets/e88db8c8-cbce-4688-9912-aa0a04065b2b)

## Difficulty

WIP
