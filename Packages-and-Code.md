## Packages
In order to maintain proper structure and organization of our project files, we have created separate packages for our [database](https://github.com/EECS2311/EECS2311/tree/main/src/database), [demo](https://github.com/EECS2311/EECS2311/tree/main/src/demo), [logic](https://github.com/EECS2311/EECS2311/tree/main/src/domain/logic),  [GUI](https://github.com/EECS2311/EECS2311/tree/main/src/gui), and [testing](https://github.com/EECS2311/EECS2311/tree/main/src/test).

### [Database](https://github.com/EECS2311/EECS2311/tree/main/src/database)
Represents a simple database for storing and managing:
- Containers
- Items
- Settings
- Recipes
- Notes
- Grocery Lists
- Storage Tips
- Item Tags

### [Demo](https://github.com/EECS2311/EECS2311/tree/main/src/demo)
Currently includes a demo for adding items.

### [Logic](https://github.com/EECS2311/EECS2311/tree/main/src/domain/logic)
Includes all the backend code for this program:
- Container and container utility
- Food freshness
- Food Group
- Generic Tag
- Item and item utility
- Tag interface and tag utility
- User

### [GUI](https://github.com/EECS2311/EECS2311/tree/main/src/gui)
Includes all the GUI code for the following functions:
- Add item
- Container view
- Delete item
- Home
- Item list
- Recipes
- Settings
- All Items list
- Statistics
- Grocery List
- Calendar

### [Testing](https://github.com/EECS2311/EECS2311/tree/main/src/test)
Includes all the testing files for the source codes.

# Usage Notes
- Updating storage tips database for a particular item should follow the format of all lower-case with the first character capitalized
  * i.e. `Apple`, not `apple` or `APPLE`