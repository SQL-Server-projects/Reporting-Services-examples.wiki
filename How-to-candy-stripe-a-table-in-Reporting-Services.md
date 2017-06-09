Change the background color in the properties of the row to an expression.

```
=iif(RunningValue(Fields!YourField.value,CountDistinct,Nothing) Mod 2, "Beige", "White")
```