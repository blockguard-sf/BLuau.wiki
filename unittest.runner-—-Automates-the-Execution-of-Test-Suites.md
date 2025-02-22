**Source code:** [BLuau/Libraries/unittest/runner.luau](https://github.com/blockguard-sf/BLuau/blob/master/BLuau/Libraries/unittest/runner.luau)

***  

[unittest.runner](https://github.com/blockguard-sf/BLuau/wiki/unittest.runner-%E2%80%94-Automates-the-Execution-of-Test-Suites) is a module within the UnitTest package that automates the execution of test suites, tracks the number of passed and failed tests, and displays the results in a structured format.

### Creating a TestRunner Instance

##### TestRunner:**new**(_verbose_)
> Creates a new instance of the TestRunner.
- **Parameters:**
  - **verbose** (_[boolean](https://create.roblox.com/docs/luau/booleans)_, optional) – If `true`, detailed test results will be printed.
- **Returns:**
  - A `TestRunner` instance.
- **Usage:**
  ```lua
  local runner = TestRunner.new(true) -- Enable verbose mode
  ```

### Running a Test Suite

##### TestRunner:**run**(_suite_)
> Executes the given test suite and prints a summary.
- **Parameters:**
  - **suite** (_TestSuite_) – A `TestSuite` instance containing test cases.
- **Returns:**
  - A table containing the results of each test case. Each result includes:
    - `test`: The name of the test.
    - `success`: `true` if the test passed, `false` otherwise.
    - `error`: (optional) An error message if the test failed.
- **Usage:**
  ```lua
  local results = runner:run(myTestSuite)
  ```

### Example Usage

```lua
local TestRunner = require(unittest.runner)
local TestLoader = require(unittest.loader)

local testModule = {
    test_addition = function()
        assert(1 + 1 == 2, "Addition test failed")
    end,
    test_subtraction = function()
        assert(5 - 3 == 3, "Subtraction test failed") -- Intentional failure
    end
}

local loader = TestLoader.new()
local suite = loader:loadTestsFromModule(testModule)

local runner = TestRunner.new(true) -- Enable verbose mode
local results = runner:run(suite)
```

### Verbose Mode

When `verbose` mode is enabled, the runner provides detailed output:
```plaintext
Test test_addition: PASSED
Test test_subtraction: FAILED
Error: Subtraction test failed
Total tests: 2, Passed: 1, Failed: 1
```

### Error Handling

- If a test fails, its error message is captured and displayed.
- If the test suite is not valid, an error may occur.
- With verbose mode enabled, detailed failure information is printed.