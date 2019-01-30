[decl_array](decl_array(English))  
  
```
#define decl_array(declname, type, length)
struct declname;
```  
  
***  
  
## Member Variables  
- type data[length]  
  
***  
  
## Similar Methods(Member Function Pointer Variables)  
| Method names | Description |  
| :--- | :--- |  
| | **Capacity** |  
| [get_length](array_get_length)  | return length of array |  
| | **Element Access** |  
| [get](array_get) | return element corresponding to the index |  
| [get_ptr](array_get_ptr) | return pointer of element corresponding to the index |  
| [get_cptr](array_get_cptr) | return const pointer of element corresponding to the index |  
| | **Non-modifying Operation** |  
| [clone](array_clone)   | return self after deep copy |  
| | **Iterators** |  
| [begin](array_begin)   | return iterator to the beginning |  
| [end](array_end)   | return iterator pointing to the end |  
| | **Linear Search** |  
| [find](array_find)   | find a specific value and return the iterator in that location |  
| [find_by](array_find_by)   | find the value that a specific function return true, and return the iterator in that location |  
| [indexof](array_indexof)   | find a specific value and return that index |  
| [indexof_by](array_indexof_by)   | find the value that a specific function return true, and return the index |  
| [contains](array_contains)   | return true if it contains a specific value |  
| [contains_by](array_contains_by)   | return true if it contains the value that a specific function return true |  
| | **Binary Search** |  
| [bfind](array_bfind)   | binary search find a specific value and return the iterator in that location |  
| [bfind_by](array_bfind_by)   | binary search find the value that a specific function return true, and return the iterator in that location |  
| [bindexof](array_bindexof)   | binary search find a specific value and return that index |  
| [bindexof_by](array_bindexof_by)   | binary search find the value that a specific function return true, and return the index |  
| [bcontains](array_bcontains)   | return true if it contains a specific value. using binary search |  
| [bcontains_by](array_bcontains_by)   | return true if it contains the value that a specific function return true. using binary search |  
| | **Modifying Operation** |  
| [fill](array_fill)   | fill array with a specific value |  
| [fill_ptr](array_fill_ptr)   | fill array with a specific value pointer |  
| | **Sorting Operation** |  
| [sort](array_sort)  | sort array |  
| [sort_by](array_sort_by)  | sort array by compare function |  
| | **Range** |  
| [for_each](array_for_each)   | call a specific function while iterate all the elements  |  
| [for_each_ptr](array_for_each_ptr)   | call a specific function while iterate all the elements by the pointer |  
*** 