Universal CommonFunctions are functions that can be used on any platform.

# Basic

### array(int) `myarray = array(5)`
Create an array of the specified length.  See [array](https://github.com/wysohn/TriggerReactor/wiki/Array) for more details.

### mergeArguments `mergeArguments(args, 1)`
**mergeArguments(String[])**

**mergeArguments(String[], int (start))**

**mergeArguments(String[], int (start), int (end))**

Takes an array of strings and merges them into one big string, separated by spaces.  Extra arguments can be passed in to control where the merge starts and ends.
See [Args](https://github.com/wysohn/TriggerReactor/wiki/Args) for more details.

### parseInt(String) `n = parseInt("128")`
Convert a string representing a positive or negative whole number into a number.
If the String is not a valid number, it will cause an error.

### parseDouble(String) `n = parseDouble("23.5")`
Similar to parseInt, but it also accepts numbers with decimals.

### round(number, int (precision)) `round(3.366, 2) == 3.37`
Rounds a number to a specific precision.  This is the same thing as the placeholder [$round](https://github.com/wysohn/TriggerReactor/wiki/Placeholders#special)

### sqrt(int) `sqrt(3)`
Find the square root of a number.  Only accepts whole numbers.

