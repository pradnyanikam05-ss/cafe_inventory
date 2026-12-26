### 1. What did you predict for Warmup.java, and what did it actually print?

**My prediction:** I guessed 7 for `a`, `d` and `b`, and `Two` and `Three` for the `switch`. The `byte` line surprised me the most, because `b` printed -126 instead of 7.

**Actual output:**

```
7 5.0 -126
Two
Three
```

`d` prints 5.0 because the int 5 is widened to a `double`. A `byte` only holds values from -128 to 127, so casting 130 wraps around to 130 - 256 = -126. `Three` is also printed because the `switch` has no `break`, so after matching `case 2` it falls through into `case 3`.

### 2. What is the difference between the static variable totalProducts and the instance variable name?

`totalProducts` belongs to the `Product` class, so there is one copy shared by all products, and every constructor increases it. `name` belongs to each object, so every product stores its own value.

### 3. What does the copy constructor do, and why does changing p2.name not change p1.name?

The copy constructor creates a new `Product` and copies the name, price and quantity from an existing one. `p1` and `p2` are separate objects with their own fields, so setting `p2.name = "Coffee"` only makes `p2`'s field point to a different String, and `p1.name` is still `"Tea"`.

### 4. Why does Java force you to write (int) average, and what happens to the decimal part?

Converting a `double` to an `int` is a narrowing conversion that can lose data, so Java requires an explicit cast to show that it is intentional. The decimal part is dropped, not rounded, so 12.75 becomes 12.
