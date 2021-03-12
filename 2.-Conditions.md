You can insert the text if condition is satisfied

Syntax:
```
<* if [condition] *>
<* endif *>
```

Examples:
```
<* if (user.permission & page.permission) == 0 *>
  You don't have a permission to visit the page
<* endif *>
```

Also `==` and `!=` automatically replaces to `.equals` if objects are strings.

```
<* if user.name == "Lero4ka16" *>
```

In Java:

```java
if (getUser().getName().equals("Lero4ka16"))
```

If you want to check an enums, you have to use `#` before enum name

```
<* if user.role == #ADMIN *>
  You are admin!
<* endif *>
```