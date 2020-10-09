This page goes over how to use database.py, the database access library on the backend.

# Database

## `Database() `
* The constructor for the Database class. Used to instantiate a Database reference
* Args:
  * collection (str): the name of the collection
  * firestore (google.cloud.firestore.client): A Firestore client object, or a mock test object.
* Returns:
  * None

### `add()`
* Helper function to add object into the database.
* Args:
  * obj (Dict[str, Any]): A Dictionary containing the data you want to insert.
  * id (int, str): An identifying string or int. Optional.
* Returns:
  * boolean, True if the document is successfully added, False if there was an error.

### `get()`
* Helper function to get documents from the database.
* Args:
  * id (int, str): An identifying string or int.
* Returns:
  * Dict[str, Any] if the document is successfully added. Boolean value of False if there was an error.

### `query()`
* Helper function to query documents based on parameters.
* Args:
  * field (str): The field that you want to query on.
  * operation (str): Can be "==", ">=", "<=". Find out more at this link: https://googleapis.dev/python/firestore/latest/query.html#google.cloud.firestore_v1.query.Query.where
  * value (str): The value you are comparing to.
* Returns:
  * List[Dict[str, Any]] if there are no errors. Boolean value of False if there is an error.

### `update()`
* Helper function to query documents based on parameters.
* Args:
  * id (str, int): The id of the document you want (email for us).
  * update_dict (Dict[str, Any]): A dictionary of the fields you want to update
* Returns:
  * True

### `delete()`
* Helper function to delete documents based on parameters.
* Args:
  * id (str, int): The id of the document you want to delete(email for us).
* Returns:
  * True

# Example usage
```Python
from database import Database

def delete_account(email: str):
    account_db = Database("accounts")
    try:
        account_db.delete(email)
        return http200("Account deleted")
    except:
        return http400("Error in account deletion")
```