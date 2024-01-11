Using dict.get(key) instead of dict[key] 

When we use dict.get(key) instead of dict[key]:

* they have the same behaviour if the key exists in the dictionary
* dict[key] raises a KeyError if the key doesn’t exist. Code crashes.
* **dict.get(key) returns None if the key doesn’t exist. No crashes**.