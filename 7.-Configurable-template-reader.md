Since 2.0.0 version you can configure template reader using `TemplateContextBuilder#style`, 
e.g. you can change style to 'django'-like:

```java
.style(
    ImmutableTemplateStyle.builder()
        .style(StyleAspect.BEGIN_METHOD, '{')
        .style(StyleAspect.END_METHOD, '}')
        .style(StyleAspect.METHOD_MARKER, '%')
        .style(StyleAspect.BEGIN_VALUE, '{')
        .style(StyleAspect.END_VALUE, '}')
        .create()
)
```

Unfortunately that's all you can to change, but it's better than nothing