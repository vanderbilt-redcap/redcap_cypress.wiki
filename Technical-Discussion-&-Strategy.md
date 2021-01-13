# Topics

### Seeding Strategy

We need to look at where we want to perform the setup and teardown of database seeds within the framework.  This will help to shape a standard for core testing and define how we will structure tests moving forward.

There are basically three different ways we can seed the database.

1. Before Every Assertion
2. Before Specific Group of Assertions
3. Before Test Suite Begins


Setup & Teardown of Database Seeds on ...

Before Every Assertion (e.g. before every single assertion - it() block - in /integration/core/data/compare.js)
|   | Pro | Con |
|---|-----|-----|
|   |     |     |
|   |     |     |
|   |     |     |



Before Specific Group of Assertions (e.g. within before block of /integration/core/data/compare.js)
|   | Pro | Con |
|---|-----|-----|
|   |     |     |
|   |     |     |
|   |     |     |


Before Test Suite Begins (before block of /support/index.js)

|   | Pro | Con |
|---|-----|-----|
|   |     |     |
|   |     |     |
|   |     |     |


