## I'm just leaving notes here.

- In top level object, track tree nodes with some type of hash map
- Key type configurable
- Map implementation configurable?
- Tree structure is tracked/managed by top level object and not defined by parent child relationships within each node
- Nodes hold a data type that can be one of:
    - string
    - number
        - int
        - float
    - null
    - array of the former
    - object
    - complex type that can be decomposed into the aforementioned primitives
