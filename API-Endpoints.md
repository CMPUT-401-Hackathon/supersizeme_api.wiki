**/user**
- CREATE request for new user
* username
* age
* gender
* height
* weight
* activity level

-/user/update
* POST request to update personal information
* username, new data

- POST request for login
* feeds in username
* get back daily log (last 5 days), nutritional recommendations

**/nutrition**
- POST request for nutritional info
* feeds in item name, gets back nutritional information

- /nutrition/add
* POST request to add new food
* item name, username, date

- /nutrition/delete
* POST request to remove a food eaten
* item name, username, date

**/log**
- POST request for a day's nutrition
- sends username and date, gets back nutrition for that day


