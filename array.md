[decl_array]를 통해 구체화되는 구조체입니다.  
  
```
#define decl_array(declname, type, length)
struct declname;
```  
  
***  
  
## 멤버 변수  
- type data[length]  
  
***  
  
## 유사 메소드(멤버 함수포인터 변수)  
| Method names | Description |  
| :--- | :--- |  
| | **Capacity** |  
| [get_length](array_get_length)  | 배열의 길이 반환 |  
| | **Element Access** |  
| [get](array_get) | 인덱스에 해당하는 요소 반환 |  
| [get_ptr](array_get_ptr) | 인덱스에 해당하는 요소를 포인터로 반환 |  
| [get_cptr](array_get_cptr) | 인덱스에 해당하는 요소를 상수 포인터로 반환 |  
| | **수정하지 않는 연산** |  
| [clone](array_clone)   | 객체 자신을 깊게 복사해서 반환 |  
| | **반복자** |  
| [begin](array_begin)   | 처음을 가리키는 반복자 반환 |  
| [end](array_end)   | 끝을 가리키는 반복자 반환 |  
| | **선형 탐색** |  
| [find](array_find)   | 특정 값을 탐색하고 해당하는 반복자를 반환 |  
| [find_by](array_find_by)   | 특정 함수가 true를 반환하는 요소를 탐색하고 해당하는 반복자를 반환 |  
| [indexof](array_indexof)   | 특정 값을 탐색하고 해당하는 인덱스를 반환 |  
| [indexof_by](array_indexof_by)   | 특정 함수가 true를 반환하는 요소를 탐색하고 해당하는 인덱스를 반환 |  
| [contains](array_contains)   | 특정 값을 탐색하고 값이 존재한다면 true 반환 |  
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