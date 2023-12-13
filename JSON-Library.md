Lyx has a fast, quick built in method of loading and storing table data within json files.  
Of course, JSON is never the ideal option for data, but it does work!

# Functions

``function lyx:JSONSave(name, tbl)``
| Parameter | Type | Description |
|--|--| -- |
|name | string | Name of file to store data in (ex. "cool_data.txt")|
| tbl | table | Table of data to store in json format |

### Example
```lua
local data = {"test", "test2"}
lyx:JSONSave("test_data.txt", data)
```
This example stores the ``data`` table in a file titled ``test_data.txt`` in json format!

***

``function lyx:JSONLoad(name)``
| Parameter | Type | Description |
|--|--| -- |
|name | string | Name of file to load data from (ex. "cool_data.txt")|

### Returns
| Parameter | Type | Description |
|--|--| -- |
|tbl | table | Loaded data from the file, returns nil if unable to load anything. |

### Example
```lua
local data = lyx:JSONLoad("test_data.txt")
if data then
    print(data[1])
end
```
This example loads the data from the ``test_data.txt`` file and prints the first key if the table exists.