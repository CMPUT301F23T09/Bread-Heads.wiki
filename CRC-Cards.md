# Item

| Responsibilities | Collaborators |
|-|-|
| Contains the details of an item (name, make, model, date, value, serial number, comments, list of tags, images) | ItemList |
| Change and edit details of item| ItemAdapter |
| Attach and remove tags and photos from an item| TagList |

# ItemList

| Responsibilities | Collaborators |
|-|-|
| Contains list of Item objects | Item |
|| ItemAdapter |
|| MainActivity |

# ItemAdapter

| Responsibilities | Collaborators |
|-|-|
| Displays item information (name, make, model, date, value, serial number, comments, tags, images) in a row | extends ArrayAdapter<Item> |
| Can expand to show more info, or retract to hide info | Item |
|| TextView |

# Tag

| Responsibilities | Collaborators |
|-|-|
| Tag to be given to an item indicating a particular property | TagList |

# TagList

| Responsibilities | Collaborators |
|-|-|
| Stores and retrieves list of tags | Item |
| Create new tags and add to list, or remove tags from list | ItemList |
|| MainActivity
|| ItemViewActivity |

# User

| Responsibilities | Collaborators |
|-|-|
| Store and retrieve a name for the current user | UserList |
|| MainActivity |
|| UserActivity |

# UserList

| Responsibilities | Collaborators |
|-|-|
| Manage users associated with the account through integration with the Firestore database | User |
| Generate users with unique names without needing an explicit log-on or sign-up screen | MainActivity |
|| UserActivity |


# MainActivity

| Responsibilities | Collaborators |
|-|-|
| Main menu screen that contains our listview with all the items in our list | ItemList |
| Contains add, search, sort, filter, delete buttons, as well as a user button to change username | ItemAdapter |
| Retrieves and queries all items in a list | User |
| Filters and sorts displayed items according to user inquiry | UserList |
|| ItemViewActivity |
|| UserActivity |

# ItemViewActivity

| Responsibilities | Collaborators |
|-|-|
| Displays all information for a given item (description, date, value, make, model, serial number, comment, photos, tags) | Item |
| Open edit item pop-up | MainActivity |
|| TagList |

# UserActivity 

| Responsibilities | Collaborators |
|-|-|
| Allows user to change their displayed username | User |
|| UserList |
|| MainActivity |

# FirestoreInteract
| Responsibilities | Collaborators |
|-|-|
| Connects objects implementing FirestorePuttable interface with Firestore | Item |
| Adds objects to Firestore | ItemList |
| Retrieves objects from Firestore | Tag |
| Manages user profiles | User |
| Stores and downloads photos | MainActivity |