**Source code:** [BLuau/Libraries/unittest/loader.luau](https://github.com/blockguard-sf/BLuau/blob/master/BLuau/Libraries/unittest/loader.luau)

***  

[unittest.loader](https://github.com/blockguard-sf/BLuau/wiki/unittest.loader-%E2%80%94-Dynamically-loading-test-cases) is a module within the UnitTest package responsible for dynamically loading test cases from a given module. It scans a module for functions whose names start with `"test_"` and groups them into a TestSuite.


### Creating a TestLoader Instance

##### TestLoader:**new**()
> Creates a new instance of the TestLoader.
- **Returns:**
  - A `TestLoader` instance.
- **Usage:**
  ```lua
  local loader = TestLoader.new()
  ```

### Loading Tests from a Module

##### TestLoader:**loadTestsFromModule**(_module_)
> Scans the provided module for functions starting with `"test_"` and loads them into a TestSuite.
- **Parameters:**
  - **module** (_table_) – A table representing the module containing test functions.
- **Returns:**
  - A `TestSuite` containing all discovered test cases.
- **Usage:**
  ```lua
  local testSuite = loader:loadTestsFromModule(myTestModule)
  ```

### Example Usage

```lua
local TestLoader = require(unittest.loader)

local testModule = {
    test_addition = function()
        assert(1 + 1 == 2, "Addition test failed")
    end,
    test_subtraction = function()
        assert(5 - 3 == 2, "Subtraction test failed")
    end,
    helperFunction = function()
        print("This is not a test and won't be loaded")
    end
}

local loader = TestLoader.new()
local suite = loader:loadTestsFromModule(testModule)

-- Run the loaded test suite
local TestRunner = require(unittest.runner)
local runner = TestRunner.new()
runner:run(suite)
```

### Error Handling

- Functions that do not start with `"test_"` are ignored.
- The module must be a table; otherwise, an error may occur during the loading process.