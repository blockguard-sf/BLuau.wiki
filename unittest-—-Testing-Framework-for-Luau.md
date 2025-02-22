**Source code:** [BLuau/Libraries/unittest/__init.luau](https://github.com/blockguard-sf/BLuau/blob/master/BLuau/Libraries/unittest/__init.luau)

***

[UnitTest](https://github.com/blockguard-sf/BLuau/wiki/unittest-%E2%80%94-Testing-Framework-for-Luau) is a simple and efficient testing framework for Luau.
It allows developers to write structured test cases, organize them into test suites, and execute them to validate code functionality.

##### unittest:**run**(_testInput, verbose_)
> Executes a given test suite or test case.

- **Parameters**:
   - **testInput** (_[table](https://create.roblox.com/docs/luau/tables)_) – A test suite or test case object containing a `run` method.
   - **verbose** (_[boolean](https://create.roblox.com/docs/luau/booleans)_, optional) – If `true`, prints detailed test output.

- **Returns**:
   - A table containing test results.

- **Usage**:
    ```lua
    local results = UnitTest.run(myTestSuite, true)
    ```

##### unittest:**assertEqual**(_actual, expected, message_)
> Checks if two values are equal.

- **Parameters**:
   - **actual** (_any_) – The actual value.
   - **expected** (_any_) – The expected value.
   - **message** (_[string](https://create.roblox.com/docs/luau/strings)_, optional) – A custom error message.

- **Usage**:
    ```lua
    UnitTest.assertEqual(2 + 2, 4, "Addition test failed")
    ```

##### unittest:**assertNotEqual**(_actual, expected, message_)
> Ensures that two values are different.

- **Usage**:
    ```lua
    UnitTest.assertNotEqual(3 * 3, 10, "Multiplication test failed")
    ```

##### unittest:**assertTrue**(_value, message_)
> Verifies that a value is `true`.

- **Usage**:
    ```lua
    UnitTest.assertTrue(5 > 2, "Comparison failed")
    ```

##### unittest:**assertFalse**(_value, message_)
> Ensures that a value is `false`.

- **Usage**:
    ```lua
    UnitTest.assertFalse(1 == 2, "Comparison failed")
    ```

### Example Usage

Example of defining and running a test case:

```lua
local UnitTest = require(unittest.__init)

-- Define a simple test case
local MyTest = {}
function MyTest.run()
    UnitTest.assertEqual(2 + 2, 4, "Addition test failed")
    UnitTest.assertNotEqual(3 * 3, 10, "Multiplication test failed")
    UnitTest.assertTrue(true, "Boolean test failed")
    UnitTest.assertFalse(false, "Boolean test failed")
end

-- Run the test case
UnitTest.run(MyTest, true)
```

### Error Handling
- If `testInput` does not contain a `run` function, an error is raised.
- Assertions output warnings when they fail, but execution continues.
