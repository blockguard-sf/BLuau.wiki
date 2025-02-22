**Source code:**[BLuau/Libraries/unittest/suite.luau](https://github.com/blockguard-sf/BLuau/blob/master/BLuau/Libraries/unittest/suite.luau)

***  

[unittest.suite](https://github.com/blockguard-sf/BLuau/wiki/unittest.suite-%E2%80%94-Group-Multiple-Test-Cases-Together-and-Run.) is a module within the UnitTest package that allows developers to group multiple test cases and execute them as a batch. It keeps track of each test's results, indicating whether they passed or failed.


### Creating a TestSuite Instance

##### TestSuite:**new**()
> Creates a new, empty test suite.
- **Returns:**
  - A `TestSuite` instance.
- **Usage:**
  ```lua
  local suite = TestSuite.new()
  ```

### Adding Tests

##### TestSuite:**addTest**(_test_)
> Adds a single test case to the suite.
- **Parameters:**
  - **test** (_Test_) – A test case instance.
- **Usage:**
  ```lua
  local testCase = require(unittest.case).new("test_example")
  suite:addTest(testCase)
  ```

##### TestSuite:**addTests**(_tests_)
> Adds multiple test cases to the suite.
- **Parameters:**
  - **tests** (_[table](https://create.roblox.com/docs/luau/tables)_) – A table containing `Test` instances.
- **Usage:**
  ```lua
  local test1 = require(unittest.case).new("test_one")
  local test2 = require(unittest.case).new("test_two")
  suite:addTests({ test1, test2 })
  ```

### Running Tests

##### TestSuite:**run**()
> Executes all tests in the suite and returns a table with the results.
- **Returns:**
  - A table of test results. Each result contains:
    - `test`: The name of the test.
    - `success`: `true` if the test passed, `false` otherwise.
    - `error`: (optional) An error message if the test failed.
- **Usage:**
  ```lua
  local results = suite:run()
  for _, result in ipairs(results) do
      print(result.test, result.success and "PASSED" or "FAILED", result.error or "")
  end
  ```

### Example Usage

```lua
local TestSuite = require(unittest.suite)
local TestCase = require(unittest.case)

-- Create test cases
local test1 = TestCase.new("test_addition")
function test1:run()
    return pcall(function()
        assert(1 + 1 == 2, "Addition test failed")
    end)
end

local test2 = TestCase.new("test_subtraction")
function test2:run()
    return pcall(function()
        assert(5 - 3 == 3, "Subtraction test failed") -- Intentional failure
    end)
end

-- Create a test suite and add tests
local suite = TestSuite.new()
suite:addTests({ test1, test2 })

-- Run tests
local results = suite:run()

-- Print results
for _, result in ipairs(results) do
    print(string.format("Test %s: %s", result.test, result.success and "PASSED" or "FAILED"))
    if not result.success then
        print("Error:", result.error)
    end
end
```

### Error Handling

- If a test fails, its error message is captured and included in the results.
- If a test does not have a `run` function, an error may occur.
- Ensure that all tests added to the suite conform to the expected `Test` format.