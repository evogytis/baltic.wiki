# `convertDate()` Function

## Description

The `convertDate()` function in BALTIC converts calendar dates between given formats. It provides a flexible way to transform date strings from one format to another.

## Syntax

```python
def convertDate(date_string, start, end)
```

## Parameters

- `date_string` (str): The date string to be converted.
- `start` (str): The format of the input date string.
- `end` (str): The desired format of the output date string.

## Return Value

- str: The date converted to the new format.

## Functionality

1. Parses the input date string according to the `start` format.
2. Converts the parsed date to a datetime object.
3. Formats the datetime object according to the `end` format.
4. Returns the formatted date string.

## Use Cases

1. Standardizing date formats in datasets.
2. Preparing dates for different analysis tools that require specific formats.
3. Changing date representations for output or visualization purposes.
4. Extracting specific components of dates (e.g., getting just the year from a full date).

## Example

```python
import baltic as bt

# Basic format conversion
print(bt.convertDate('23-05-2023', '%d-%m-%Y', '%Y/%m/%d'))
# Output: '2023/05/23'

# Converting to a more readable format
print(bt.convertDate('2023/05/23', '%Y/%m/%d', '%B %d, %Y'))
# Output: 'May 23, 2023'

# Extracting year from a full date
print(bt.convertDate('23-05-2023', '%d-%m-%Y', '%Y'))
# Output: '2023'

# Changing order of date components
print(bt.convertDate('05/23/2023', '%m/%d/%Y', '%Y-%d-%m'))
# Output: '2023-23-05'
```

## Notes

- The function uses Python's `datetime.strptime()` and `datetime.strftime()` methods for parsing and formatting dates.
- If the input date string doesn't match the specified `start` format, a `ValueError` will be raised with a descriptive error message.
- The function can handle a wide range of date format specifiers. Refer to Python's `datetime` module documentation for a full list of format codes.
- Be cautious when converting between formats with different levels of precision (e.g., from a format with only year and month to a format that includes day). The function will use default values (usually the first of the month or January 1st) for missing components.
- This function is particularly useful when working with datasets that have inconsistent date formats or when preparing data for specific analysis tools or visualization libraries.