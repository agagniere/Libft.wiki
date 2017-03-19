A C implementation of C++ Vector<T>

# Sample use :

#### Easy to fill :

```C
t_array table[1];

*table = NEW_ARRAY(some_type_t);      // create an array of a given type
fta_reserve(table, 157);              // if you expect a minimum of 157 elements
while (n = get(&n_elements))          /* suppose you have n elements */
    fta_append(table, n_elements, n); // to add data at the end of the array
fta_insert(table, data, n, 21);       // to put data anywhere in the array
fta_trim(table);                      // if you don't expect to modify the array anymore
```

#### Easy to iterate over :

```C
void *iterator;

iterator = ARRAY_ITERATOR(table);
while (ARRAY_HASNEXT(table, iterator))
    do_someting((some_type_t *)iterator);

/* -----== OR ==----- */

for (size_t i = 0 ; i < table->size ; i++) {
    do_something(ARRAY_GETT(some_type_t, i));
    fta_popindex(table, i, n);                // get rid of elements as you please
}

/* -----== OR ==----- */

fta_iter(table, &do_something);
```

```C
fta_release(table);                           // free the array at the end to prevent leaks
```
