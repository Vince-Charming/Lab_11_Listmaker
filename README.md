# Lab 11: ListMaker

A menu-driven list editor built on an ArrayList.

Java coursework from my university programming class.

## Programs

- **`ListMaker`**: Menu: A (add an item), D (delete), I (insert at a position), P (print the numbered list), Q (quit, with confirmation). Menu input is checked with a regular expression.

## Run it

Needs a JDK (compiled and tested with JDK 25) and nothing else. From the repository root:

```bash
javac -d out src/*.java
java -cp out ListMaker
```

## Notes

- `SafeInput.java` is a reusable input-validation helper (`getNonZeroLenString`, `getInt`, `getDouble`, `getRangedInt`, `getRangedDouble`, `getYNConfirm`, `getRegExString`, `prettyHeader`). It was written in Lab 08 and is copied into the later labs that need it.
