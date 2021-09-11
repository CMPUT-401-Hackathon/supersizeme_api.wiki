# **/user**
PUT request for new user
* username
* age
* gender
* height
* weight
* activity level

## /user/{username}
POST request to update personal information
* username, new data

GET request for user's information
* username
* age
* gender
* height
* weight
* activity level
* last 5 days of logs

# **/nutrition**
PUT request to add new food
* item name, username, date

DELETE request to remove a food eaten
* item name, username, date

## /nutrition/{item_name}
GET request for nutritional info
* returns nutritional information

## /nutrition/{group_name}
GET request for nutritional info for group of items
* returns nutritional information of all foods in group

# **/log**

## /log/{username}/{date}
GET request for a day's nutrition
* returns nutritional information for that day

