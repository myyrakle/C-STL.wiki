[[decl_array]]를 통해 구체화되는 함수입니다.  
  
```
#define decl_array(declname, type, length)
size_t declname_get_length(const declname* self)
```

return length of array  
  
***  
  
### Parameters  
**self**: Object self  
  
***  
  
### Return values
length of array  
  
***  
  
### Complexity  
Constants. O(1)  
  
***  

### Notes  
This function operates independently of the value of self. This is because the length value is already fixed at the time of macro extension.  
The self parameter just exists for consistency.
  
***  
  
### Example  
...
  
***  
  
### See also  
...