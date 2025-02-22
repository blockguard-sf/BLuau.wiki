**Source code:** [BLuau/Libraries/unittest/case.luau](https://github.com/blockguard-sf/BLuau/blob/master/BLuau/Libraries/unittest/case.luau)

***  

[unittest.case](https://github.com/blockguard-sf/BLuau/wiki/unittest.case-%E2%80%94-Defining-and-Executing-Individual-Test-Cases) is a core component of the UnitTest package, providing a structure for defining and executing individual test cases in Luau. Each instance represents a single test with the ability to set up and tear down test conditions before and after execution.

### Creating a Test Case

##### TestCase:**new**(_name_)
> Creates a new test case instance.
- **Parameters:**
  - **name** (_[string](https://create.roblox.com/docs/luau/strings)_) – The name of the test case.
- **Returns:**
  - A `TestCase` instance.
- **Usage:**
  ```lua
  local myTest = TestCase.new("MyTest")
  ```

### Running a Test Method

##### TestCase:**runTest**(_methodName_)
> Executes a specific test method by its name.
- **Parameters:**
  - **methodName** (_[string](https://create.roblox.com/docs/luau/strings)_) – The name of the test method to execute.
- **Returns:**
  - `boolean`: `true` if the test succeeds, `false` if it fails.
  - `string?`: An error message if the test fails.
- **Usage:**
  ```lua
  local success, errorMessage = myTest:runTest("testExample")
  ```

##### TestCase:**run**()
> Runs the test case using its defined test methods.
- **Returns:**
  - `boolean`: `true` if the test passes, `false` otherwise.
  - `string?`: An error message if the test fails.
- **Usage:**
  ```lua
  local success, errorMessage = myTest:run()
  ```

### Lifecycle Methods

- **TestCase:**setUp**()  
  A setup method executed before each test run. By default, it does nothing but can be overridden.
  
- **TestCase:**tearDown**()  
  A teardown method executed after each test run. By default, it does nothing but can be overridden.
  
- **Usage:**
  ```lua
  function myTest:setUp()
      -- Initialize test state
  end

  function myTest:tearDown()
      -- Clean up after test
  end
  ```

### Example Usage

```lua
local TestCase = require(unittest.case)

-- Define a test case
local MyTest = TestCase.new("MyTest")

function MyTest:setUp()
    print("Setting up test...")
end

function MyTest:testExample()
    assert(1 + 1 == 2, "Math test failed")
end

function MyTest:tearDown()
    print("Tearing down test...")
end

-- Run the test case
local success, errorMessage = MyTest:run()

if success then
    print("Test passed!")
else
    print("Test failed: " .. tostring(errorMessage))
end
```

### Error Handling

- If the specified test method does not exist, `runTest` will fail.
- Errors raised inside the test method are caught and returned as error messages.