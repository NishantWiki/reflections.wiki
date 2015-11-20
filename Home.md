
- Difference b/w List and List<Object>
  - a String can be inserted into List b/w not into List<Object>
  - List<String> is a sub-type of List but not of List<Object>

- Difference b/w List and List<?>
  List<?> : generic with unbound wild card type, list of some unknown type
  - one can add elements of any type in List, but in List<?> no element of any
    type can be added except for null

- Generic type information is erased at run-time, therefore
  - raw types should be used in class literals : List.class, String[].class,
    and int.class are valid but List<String>.class and List<?>.class are not
  - instanceof operators cannot be applied on parameterized types except for
    unbound parameterized types
      `List<String> list = new LinkedList<>();`
      `list instanceof List;`
      `list instanceof List<?>; // valid, same as previous check`
                               `// '<?>' just adds extra noise`

    - legitimate use of instanceof raw type
        `if (o instanceof Set) {`
          `Set<?> m = (Set<?>) o;  // checked conversion, no warning`
          `...`
        `}`

