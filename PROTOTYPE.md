# Final Project Prototype

## API Description 
We are using Google Sheets API as for the the third party API requirement of our final project. Since many schools already use Google Sheets to create a variety of data trackers, this will allow teachers to edit and manipulate student grades from a platform they are already familiar with. Our app will allow them to visualize this data and add additional info for each student (e.g. contact, to-items, deadlines, absence notices, etc.)

For the search function in our app we mostly used the sheetsByTitle method for the worksheet on the following link: https://docs.google.com/spreadsheets/d/1nGiiLmtczjO9BaFoSXE4IKQX5EKxqhQ-zLbTpfwGTQU/edit#gid=0

## Preliminary Schema
![](https://user-images.githubusercontent.com/49099716/114486343-b3b41a00-9bdb-11eb-98da-60c1f5f2dbc2.png)

## Search criteria
We have implemented two different search criteria. The first one is the search by advisory. By entering the last name of the student advisor, we would get all a summary of all the students under that advisor. The second search criteria is a search by student. Entering the full name of the student acts like a filter that returns a summary of the student with the name matching the search box. In both cases if the attribute in the search box does not exist we get a pop-up letting the user know there are no results for their search.

## Summary results
For both the advisory and student search the summary result is a grid of cards with the student’s information.

## Details results
Clicking on a student card display’s the corresponding student’s advisor and grades.

## Example Queries
### Advisory Search
![](https://user-images.githubusercontent.com/49099716/112906832-de21b580-90ba-11eb-85d0-7b618d929e40.png)

### Student Search
![](https://user-images.githubusercontent.com/49099716/112907067-30fb6d00-90bb-11eb-8bfe-804b3565f7da.png)

### Details
![](https://user-images.githubusercontent.com/49099716/112907258-8c2d5f80-90bb-11eb-817e-8c610e36db7b.png)

### Heroku Link: https://wbdv-sp21-02-ikpg-prototype.herokuapp.com/search