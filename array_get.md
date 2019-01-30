```
#define decl_array(declname, type, length)
size_t declname_get(const declname* self, size_t index)
```
  
인덱스에 해당하는 요소를 반환합니다.  
  
***  
  
### 매개변수  
**self**: 객체 자신입니다.  
**index**: 접근할 인덱스입니다.
  
***  
  
### 반환값
인덱스에 존재하는 값이 반환됩니다.  
  
***  
  
### 복잡도  
Constants. O(1)  
  
***  

### 메모  
반환되는 것은 단지 값일 뿐입니다.
  
***  
  
### 예시  
...
  
***  
  
### 참고  
...