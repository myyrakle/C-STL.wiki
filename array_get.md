```
#define decl_array(declname, type, length)
size_t declname_get(const declname* self, size_t index)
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