## Change format for completedAt (1.6+)

You can use any date format with Moment.js [docs](https://momentjs.com/docs/#/displaying/). The format you choose will be appended to the task when it is marked as completed. Keep in mind that the plugin identifies where your custom format starts by recognizing the first emoji or word. This initial marker is removed from the task body to display in the plugin UI. Also, note that only one format will be parsed at a time; other formats will not be processed.

**Now you can add a custom marker:**  
![image](https://github.com/user-attachments/assets/894cd729-0b87-4bb6-a3e7-d7a0b40b6bc7)  
**On complete task, it shows this:**  
![image](https://github.com/user-attachments/assets/3c9f15b6-5225-4a90-8715-fdee5639624a)

## Filters

![image](https://github.com/user-attachments/assets/7309c7f7-a450-45fd-bc01-71a88f145821)

## Sorting (1.6+)

The plugin's sorting logic is based on type, order, and a `sort after limit` flag. Sorting types include `numerical`, `alphabetical`, and `any`.
The order can be `ascending` or `descending` (for the `any` type, selecting `descending` will simply reverse the list). A boolean flag determines whether sorting occurs before or after limiting the number of tasks.

![image](https://github.com/user-attachments/assets/e88db8c8-cbce-4688-9912-aa0a04065b2b)

## Difficulty

You can add new difficulties, or customize older ones to match your desired coin earning.

![image](https://github.com/user-attachments/assets/19029c10-b01d-45fb-978b-eec6493b57ef)

## Rewards 

### Toggle credit mode (1.7+)

You can use `toggle credit mode` to bypass the restriction of purchasing rewards without sufficient coins in your balance. This feature is useful when you want to claim rewards early, allowing you to pursue your goals sooner and reward yourself. You can then pay off the balance once you've earned enough coins.
![image](https://github.com/user-attachments/assets/81448d05-3788-4b9e-b453-552cc6e5b8a1)
  
You can still buy even with a negative balance:  
![image](https://github.com/user-attachments/assets/c1a2dd5b-f30d-4a15-8c13-a81aef327289)

## Tasks

### Toggle negative counter (1.7+)

![image](https://github.com/user-attachments/assets/4c27998b-1b5b-4882-bfe1-cad27b31f706)

### Show groups collapsed by default (1.8+)

![image](https://github.com/user-attachments/assets/4f6d0201-b31a-4b17-a857-5b2bee6114b4)

