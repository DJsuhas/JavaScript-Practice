#  JavaScript Practice - Strings

This repository contains beginner-level JavaScript string practice problems.

---

##  Topics Covered

- String declaration
- String length
- Accessing first character
- Accessing last character
- String concatenation
- Empty string vs space string

---

##  Practice Questions

1. Declare your name as a string and print its length.
2. Declare your first name and print its first character.
3. Declare your first name and print its last character.
4. What is the output of: `"apnacollege" + 123`
5. What are lengths of:
   - Empty string `""`
   - String with single space `" "`

---

##  Code Example

```javascript
let name = "Suhas";
console.log("Length:", name.length);

let firstName = "Suhas";
console.log("First Character:", firstName[0]);
console.log("Last Character:", firstName[firstName.length - 1]);

console.log("apnacollege" + 123);
console.log("".length);
console.log(" ".length);
