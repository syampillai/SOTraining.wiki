## Introduction

**Note:** _**This page is a work in progress. You may come back later for more updated information.**_

The **Data Class Development Tool** is used to define **data classes**. In a development environment, it is typically available as a menu option named **"Data Class Development"**. The logic class behind it is `com.storedobject.ui.tools.TableDefinitionEditor`.  

When you run the **Data Class Development Tool**, you will see an editor screen with 4 major sections viz. *Data Class*, *Attributes*, *Indices*, *Links*.  

## Data Class

The main details including its name, parent class along with other details can be input in this section. Other than the class name, all other details can be ignored in most cases and an appropriate default value will be set tool.

## Attributes

Each attribute of the data class is specified in this section. Each attribute should have a name and data-type as minimum details. Some data-types require certain mandatory parameters.

### Parameters

The parameter to be provided is dependent on the data type. The following table shows examples for various data types that accept parameters and a brief description. A parameter is mandatory for certain data types. Some of the data types accepts more options and are described under further sections below.

Data Type | Mandatory | Parameter Example | Brief Description  
---|---|---|---
Integer|No|3|The maximum number of digits allowed. This is applicable to other numeric types too.
Long|No|9||
Double|No|8, 2|The first parameter is the total width including decimals if any and the second parameter is the number of decimal digits (applicable only to numeric types supporting fractions).
Decimal Number|No|8, 2|
Rate|No|9, 3||
Choice|Yes|One, Two, Three|List of allowed choices.
Choices|Yes|One, Two, Three|List of allowed choices.
Object|Yes|`com.storedobject.core.Person`|Name of the data class.
Quantity|No|km|The default unit to be used. This is applicable to other quantity types too.
Weight Rate|No|MT||
Volume Rate|No|L||
Area|No|m2||
Distance|No|m||
Count|No|DZ||
Fractional Count|No|EC||
Time Duration|No|min||
Percentage|No|ppm||
Weight Rate|No|kg/h||
Volume Rate|No|L/s||
Angle|No|rad||
Temperature|No|K||
Pressure|No|psi||
Speed|No|knots||
Weight/Volume|No|lbs||
Integer Serial|Yes|InvoiceNo|The name of the serial tag.|
Long Serial|Yes|InvoiceNo|The name of the serial tag.|
### Parameter Options
#### Data Type: Object

Object data type takes a another data class name as its parameter. However, further options can be added to customize it. Options are added to the data class name after a slash ('/') character. If more than one option are added, they must be separated by a slash ('/') character and they may be specified in any order.  

Examples:
Parameter | Explanation
---|---
`com.storedobject.core.Person`|No additional options specified.
`com.storedobject.core.Name/any`|Either the Name data class or any data class that is extended form it.
`com.storedobject.core.Person/2`|Person data class having link type = 2
`com.storedobject.core.Person/any/2`|Example of multiple options.
`com.storedobject.core.Person/cache`|Cache the Person instance so that it is not read from the database every time it is accessed.

#### Data Types: Choice, Choices

Typically, these types take a comma-separated list of values as their parameter. However, some variations are also supported.  

Examples:

Parameter | Explanation
---|---
One, Two, Three|A typical list.
`com.mycompany.neem.hr.DesignationType.getTypeValues()`|Take the list of values from another class where such a list already exists. The method - in this example `getTypeValues()` - must be a static public method in that class returning `String[]`.
One \| Two \| Three|Instead of commas, you could use the vertical bar as a separator.
One \| Two \| Three|Instead of commas, you could use the vertical bar as a separator.
One, Two, Three \| Four, Five, Six \| Seven, Eight, Nine | Since vertical bar used as the separator, commas could exist as part of the list elements. 

### Display Styles

Display styles are style tag names to indicate that when the field values is displayed, it should be formatted in a certain way. In some cases, it is an indication of the type of field to be used.  

If multiple style tags are required, they must be separated with a vertical bar characters ('|'). For example, "large|span:2" contains 2 style tags viz. "large", "span:2".  

Some style tags support an optional parameter. For such case, the parameter can be specified after the tag separated by a colon character. Examples: "span:3", "section:New section".  

Certain style tags are data-type specific and if you specify such style tags for other data-types, it will be ignored.  

The following is a comprehensive list of all supported style tags.

Style Tag / Example | Explanation | Applicable Data Types
---|---|---
span|Span the display to multiple columns. The number of columns depends on the configured number of columns of the form displayed on the screen.|All
span:3|Span the display to 3 columns|All
section|Start another section. The previous portion of the screen (fields above this field) will be separated by a horizontal line.|All
section:New Section|Start another section and show "New Section" as its caption.|All
section-end|Ends a section. A horizontal line will be drawn below this field to indicate the section separation.|All
span:4\|section:Patient Details|Example of specifying more than one style tags|All
height:60|Specifies the height of the section separator in pixels|All but applicable only when a section is specified.
large|Use multi-line editor for the text|Text
lower|Convert to lowercase while inputting data|Text
upper|Convert to uppercase while inputting data|Text
camel|Convert to camel-case while inputting data|Text
code|Convert to code (example part number of an inventory) when saved|Text
encrypt|Encrypt the text when saved|Text
secret|Encrypt the text when saved|Text
strip|Strip the seconds, milliseconds and nanoseconds parts from the timestamp value|Timestamp 
 
## Indices

Indices are defined in this section.

## Links

Links are definef in this section.