
# Learn Easy YAML by example

Here we are going to parse a YAML file step by step using the Easy YAML module.
The YAML below is the file to be parsed.

```YAML
---
order    : 00001
date     : 2012-02-14T13:07:01
customer:
  name   : John
  contact: Smith
  address: 10 Mathew St, Liverpool L2 6RE, UK
products:
  - sku         : BL394D
    quantity    : 4
    description : Basketball
    price       : 450.00
  - sku         : BL4438H
    quantity    : 1
    description : Super Hoop
    price       : 2392.00
```

## Parse a stream

To parse a YAML file we use the `eyaml_parse()` function. This function creates a linked tree `struct eyaml * stream` with all the YAML information.

```C
/* Parse a yaml file in stdin: */
struct eyaml* stream;
int err = eyaml_parse(&stream, stdin);
if (err) {
    fprintf(stderr, "error parse: %d\n", err);
    return 1;
}
```

When we are not going to use the created tree, we destroy it to free its memory.

```C
/* Free the linked tree: */
eyaml_destroy(stream);
```

## Get the first  document of a stream

All Easy YAML nodes are of one of these types
* Sequence
* Mapping
* Scalar

When we successfully parse a YAML, we get the root node that it is called stream.
The stream node, (the root), is always of type sequence.
The child nodes of the stream are called documents.
And they can be of the mapping type or of the sequence type.

In the snippet below with the `eyaml_child()` function we obtain the first child node of the root node, that is, the first document in the stream.
And with the `eyaml_type()` function we verify that it is of the mapping type.

```C
/* In this example it is expected that the file has at least one
 * document and that this document is mapping type */

/* Get the first document of the yaml file: */
struct eyaml* doc = eyaml_child(stream);
if (NULL == doc || EYAML_MAPPING != eyaml_type(doc)) {
    fputs("Error: the first document in the file must be a mapping", stderr);
    return 1;
}
```

## Get a child node of a mapping

To get a child node of a mapping by name we use the `eyaml_name2child()` function.
If it finds it, it returns its reference.

To get the value of a scalar node we use the `eyaml_value()` function.

```C
struct eyaml* order = eyaml_name2child(doc, "order");
if (NULL == order || EYAML_SCALAR != eyaml_type(order)) {
    fputs("Error: the 'order' field is not found or is not a scalar\n", stderr);
    return 1;
}
char const* orderval = eyaml_value(order);
printf("The order is '%s'\n", orderval); /* -> "The order is '00001'\n" */
```

To make it shorter. To search for a child node of a mapping by name and obtain its value we use the `eyaml_name2value()` function.
If it does not find the child or the child is not of the scalar type, it returns null.

The snippet below is equivalent to the one above.

```C
char const* orderval = eyaml_name2value(doc, "order");
if (NULL == orderval) {
    fputs("Error: the 'order' field is not found or is not a scalar\n", stderr);
    return 1;
}
printf("The order is '%s'\n", orderval); /* -> "The order is '00001'\n" */
```

## Iterate a sequence

Iterate over a sequence is easy. We have two functions:
to get the first child of the sequence we use the `eyaml_child()` function,
and to get the next children we use the `eyaml_sibling()` function.

```C
/* Search the sequence named 'products' */
struct eyaml* products = eyaml_name2child(doc, "products");
if (NULL == products || EYAML_SEQUENCE != eyaml_type(products)) {
    fputs("Error: the 'products' field is not found or is not a sequence\n", stderr);
    return 1;
}

/* For each product in products: */
for(struct eyaml* product = eyaml_child(products); NULL != product; product = eyaml_sibling(product)) {
    int err = process(product);
    if (err) {
        fprintf(stderr, "Error processing product %d\n", err);
        return 1;
    }
}
```

An alternative way to iterate a sequence is to use the `eyaml_length()` function to get the number of items and the `eyaml_index2child()` function to find an item by its index.

The snippet below is equivalent to the one above.

```C
/* Search the sequence named 'products' */
struct eyaml* products = eyaml_name2child(doc, "products");
if (NULL == products || EYAML_SEQUENCE != eyaml_type(products)) {
    fputs("Error: the 'products' field is not found or is not a sequence\n", stderr);
    return 1;
}

/* For each product in products: */
int total = eyaml_length(products);
for(int i = 0; i < total; ++i) {
    struct eyaml* product = eyaml_index2child(products, i);
    int err = process(product);
    if (err) {
        fprintf(stderr, "Error processing product %d\n", err);
        return 1;
    }
}
```

## Get several scalar values from a mapping

In the examples above ([Iterate a sequence](#iterate-a-sequence)) we iterated through a sequence of products.
And we processed each product by invoking the `process()` function.

In the snippet we see the implementation of the `process()` function. We expect that each product is a mapping. Just print the value of some members of the type scalar.

We can obey all of them at the same time by invoking the `eyaml_names2values()` function. This function returns the number of values found.

```C
int process(struct eyaml* product) {
    struct {
        char const* sku;
        char const* quantity;
        char const* description;
        char const* price;
    } info;
    int num = eyaml_names2values(product, &info, "sku", "quantity", "description",  "price", NULL);
    if (4 != num)
        return 1;
    puts("\nProduct:");
    printf("sku: '%s'\n", info.sku);
    printf("quantity: '%s'\n", info.quantity);
    printf("description: '%s'\n", info.description);
    printf("price: '%s'\n", info.price);
    return 0;
}
```