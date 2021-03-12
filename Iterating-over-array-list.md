You're able to iterate over array or list and insert the text formatted for element.

Syntax:
```
<* for [element-label] : [path-to-array-or-list] *>
<* endfor *>
```

Examples:
```html
<* for element : elements *>
  <div id="^^element.id^^">
    <a>Index: ^^loop.index^^</a>
    <a>Value: ^^element.value^^</a>
  </div>
<* endfor *>
```

Also you can annotate the method which returns Collection with @ReturnsArrayList

```java
List<String> values = new ArrayList<>();

@ReturnsArrayList
public Collection<String> getValues() {
  return values;
}
```

The annotation optimizes iteration over that list, but only for `ArrayList`.