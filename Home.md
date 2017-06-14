Welcome to the DiskCache wiki!
#### Purpose
To create an LRU cache that uses file system to store entries.

#### Data Structures
For an LRU cache two data structures are required. One is a queue to maintain the LRU order.
The other is the HashMap to get the entry in O(1) time. Now since Java has a class LinkedHashMap
with a constructor that allows the entries to be arranges in the order of access i.e. the latest accessed
entries will be at the last and the oldest accessed entries will be at the first. This satisfied the 
requirement for the LRU data structure.

Since we are using files to store the values where each file will contain the value of an entry, each cache entry will have a File Object. The file name will be the hash of the key for convinience

#### Implementation
The Cache uses two type, KeyType for keys and ValueType for values. It has two exposed methods ``` get(K key) ``` and 
``` put(K key, V value) ```. The get() method will check for entries in the cache by looking it to the hash map. Here the 
LinkedHashMap will put the accessed entry to the top thus maintaining the LRU order. The put() method will check if the key exist, remove if it exists, and add the updated value into the hash map. Here if adding the new entry will result in capacity overflow, then the entries will be removed in LRU order until it satisfies the capacity.

Now for the case when the cache files are already present in the files, the entries will be arranged in the order from old to new.

#### Usage
First initialize the cache with the key type and value type. Initialization requires the cache directory, cache capacity in bytes and a CacheIO class for reading from a file and writing to a file policy. Sample usage is there in Main class for cache that stores Strings
