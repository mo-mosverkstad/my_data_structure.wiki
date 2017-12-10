# My Data Structure implemented by Python
Welcome to the my_data_structure wiki!
Here I write down all of my experiences and ideas in this wiki.

## MyList
The MyList is unsorted linked list which is comprised by multiple instances of Node.

### MyList structure
The class Node structure is:
The variables of class Node:
- value: the value in the Node (no type limitation)
- next: the point which links to the next Node.

The class MyList structure is:
The variables of Class MyList:
- head: the point which links to the first Node of this list.
- tail: the point which links to the last Node of this list.
- length: the number of Node in this list.

The methods of Class MyList:
* append: add the new Node in the tail
  * parameters: value
  * return value: None
* get: get the Node value according to the index
  * parameters: index
  * return value: the value of Node if found, otherwise None
* insert: insert the new Node before the one identified by index
  * parameters: value, index
  * return value: None
* index: find the index according to the value
  * parameter: value
  * return value: index if found, otherwise -1
* [] (__getitem__): get the Node value according to the index, same as get
  * parameters: index
  * return value: the value of Node if found, otherwise None
* [] (__setitem__): set the node value according to the index
  * parameters: index
  * return value: None
* delete: unfinished
* sort: unfinished


### My improvements
During my programming, I find the logic of looking for the Node according to the index has been duplicated in several methods, e.g. get, insert, index, so I plan to abstract it as a common private function.