# **/user**
POST request for new user
* username
* age
* gender
* height
* weight
* activity level

## /user/{username}
PUT request to update personal information
* gives new data that should be updated

GET request for user's information
* username
* age
* gender
* height
* weight
* activity level
* last 5 days of logs

# **/nutrition**
GET request for group names
* returns all of the different categories of foods

## /nutrition/{item_name}
GET request for nutritional info
* returns nutritional information

## /nutrition/{group_name}
GET request for nutritional info for group of items
* returns nutritional information of all foods in group

# **/log**

## /log/{username}/{date}
POST request to add new food
* passes in item name, amount

DELETE request to remove a food eaten
* passes in item name

PUT request to update a food that has been added
* passes in item name, amount

GET request for a day's nutrition
* returns nutritional information for that day

