## Files and types
### Global rules

* File should contain only one type definition (there may be exceptions)
* Type name should be the same as file name

## Type names
### Global rules
Any type name should be started with a capital letter in Pascal case form.

**Example:**

``` swift
class ExampleClassName { }
struct ExampleStructName { }
protocol ExampleProtocolName: class { }
```

## Variable names
### Global rules
The names should be used in camel case form

**Example:**

``` swift
let exampleVariableName = 0
```

### Boolean (Bool) types

The names should be like a question.

**Example:**

``` swift
let isChecked = true
let wereAllElementsChecked = false
var hasInternalPoints = false
```

### Enumerations

All cases are only in the camel case format.

``` swift
enum BreakfastFruit {
    case simple
    case complexCase
}
```

## Comments

### MARKS

Rules:

* Each type definition should be provided by MARK: - TypeName
* There is only one empty line before mark and only one after.

**Example**

``` swift
// MARK: - TypeName

final class TypeName { }
```

* All extensions should have a mark according to protocol:

**Example**

``` swift
// MARK: - ExampleProtocol

extension ExampleClass: ExampleProtocol { }
```

### Types

* All types should have a clear little comment about the purpose of this type

**Example**

``` swift
// MARK: - TypeName

/// Represents car data structure
struct Car { }
```

* All cases in enumerations should have a clear description if it is not clear from the enumeration name

**Example**

``` swift
enum AuthorisationType {
    /// Identifies that password is used for authorisation
    case password
    /// Identifies that oAuth is used for authorisation
    case oAuth
}
```