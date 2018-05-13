### HashMap in Java works on hashing principle
- It is a data structure which allows us to store object and retrieve it in constant time **_O(1)_** provided we know the key.
- In hashing, hash functions are used to link key and value in HashMap. Objects are stored by calling put(key, value) method of HashMap and retrieved by calling get(key) method.
- When we call **put** method, **_hashcode()_** method of the key object is called so that hash function of the map can **find a bucket location to store value object**, which is **actually an index of the internal array**, known as the table. 
- HashMap internally stores mapping **__in the form of Map.Entry__** object which **contains both key and value object**.
- When you want to retrieve the object, you call the **_get()_** method and again pass the key object. This time again key object **generate same hash code** (it's mandatory for it to do so to retrieve the object and **that's why HashMap keys are immutable** e.g. String) and we end up at same bucket location.
- **collision in HashMap**: Since the internal array of HashMap is of **fixed size**, and if you keep storing objects, at some point of time hash function will return same bucket location for two different keys, this is called collision in HashMap. **In this case, a linked list is formed at that bucket location and a new entry is stored as next node**.
- If we try to retrieve an object from this linked list, we need an extra check to search correct value, **this is done by equals() method**.Since each node contains an entry, HashMap **keeps comparing entry's key object with the passed key using equals()** and when it return true, Map returns the corresponding value.\
冲突时，继续比较entry的key,遍历Linkedlist，通过key的equals方法比较传入的key和entry的key是否相等，若相等，则返回。
- 冲突时的时间复杂度变化： Since searching inlined list is **_O(n)_** operation, in worst case hash collision reduce a map to linked list. **This issue is recently addressed in Java 8 by replacing linked list to the tree to search in _O(logN)_ time**.
***
### HashMap Interview Question
- HashMap accept **_null_** while Hashtable doesn't.
- HashMap is not _**synchronized**_.

- **Q**: **Do you Know how HashMap works in Java or How does get() method of HashMap works in Java?**\
**A**: **HashMap works on the principle of hashing**. we have _put(key, value)_ and _get(key)_ method for storing and retrieving Objects from HashMap. When we pass Key and Value object to _put()_ method on Java HashMap, HashMap implementation calls **hashCode method on Key object**(调用key的hashcode方法) and **applies returned hashcode into its own hashing function to find a bucket location for storing Entry object**, important point to mention is that **HashMap in Java stores both key and value object as _Map.Entry_ in a bucket** which is essential to understand the retrieving logic.
- **Q**: **What will happen if two different objects have the same hashcode?**\
**A**: Since hashcode is same, bucket location would be same and collision will occur in HashMap. Since HashMap uses LinkedList to store object, this entry (object of _**Map.Entry**_ comprise key and value )  will be stored in LinkedList.
- **Q**: **How will you retrieve Value object  if two Keys will have the same hashcode**?\
**A**: we will call _**get()**_ method and then HashMap uses Key Object's hashcode to find out bucket location, we will traversal in LinkedList, we will **call keys.equals() method** to identify a correct node in LinkedList and return associated value object for that key in Java HashMap.
-