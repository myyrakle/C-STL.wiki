in "queue.h"
```
decl_queue(declname,type);

struct declname##_node{ 
	type data; 
	declname##_node* next; 
}; 

struct declname{ 	declname##_node *head, *tail; 
	size_t dcnt; 
	
	void (*push)(declname*,type); 
	void (*pop)(declname*); 
	size_t (*size)(declname*); 
	bool (*empty)(declname*); 
	type (*front)(declname*); 
	void (*clear)(declname*); 
}; 

declname make_##declname(void); 
```