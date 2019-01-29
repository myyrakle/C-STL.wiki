Defined in header "[[array.h]]"
  
```
\#define decl_array(declname, type, length)  
```
  
declname: typename to be specified  
type: element type of array  
length: length of array  
```
//Array Reference
decl_array(declname,type,length)   
     
struct declname##_iterator
{
    type* ptr;
    void next(declname##_iterator*);
    void prev(declname##_iterator*);
    type get(const declname##_iterator*);
    type* get_ptr(declname##_iterator*);
    int equals(const declname##_iterator*, const declname##_iterator*);
};   
   
struct declname
{
    type data[length];
    size_t get_length(const declname*);
    void sort(declname*);
    void sort_by(declname*, int(*)(const type*, const type*));
    declname clone(const declname*);
    declname##_iterator begin(declname*);
    declname##_iterator end(declname*);
    void fill(declname*, const type);
    void fill_ptr(declname*, const type*);
    declname##_iterator find(const declname*, const type);
    declname##_iterator find_by(const declname*, int(*)(const type*));
    declname##_iterator bfind(const declname*, const type);
    declname##_iterator bfind_by(const declname*, const type*, int(*)(const type*, const type*));
    size_t indexof(const declname*, const type);
    size_t indexof_by(const declname*, int(*)(const type*));
    size_t bindexof(const declname*, const type);
    size_t bindexof_by(const declname*, const type*, int(*)(const type*, const type*));
    int contains(const declname*, const type);
    int contains_by(const declname*, int(*)(const type*));
    int bcontains(const declname*, const type);
    int bcontains_by(const declname*, const type*, int(*)(const type*, const type*));
    void for_each(const declname*, void(*)(const type));
    void for_each_ptr(declname*, void(*)(type*));
};   
   
declname make_##declname(void);
```