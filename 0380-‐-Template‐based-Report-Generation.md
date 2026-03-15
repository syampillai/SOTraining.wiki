**Note: _This page is a work in progress._**
## Introduction

Template-based report generation is used to generate highly customized short reports as per specific customer needs. A typical example is an **invoice** generated as per the format provided by a customer. Normally, one can not write generic code for each of the customers of the same application. However, in **SO Platform**, this is possible and that is where you can use the Template-based Reporting feature of the platform.

## Template
A report format is defined using an ODT file and it can be created using any open-source applications such as [LibreOffice](https://www.libreoffice.org/) or [OpenOffice](https://www.openoffice.org/). You customers can dictate the exact format in which they want the output by providing an ODT file. Some customers may already have their format as a Microsoft Word document and in that case, you could get the ODT version by loading that into one of the open-source Office packages and saving it in ODT format.

Inside the template file, you can define **"template variables"** by providing a **variable name** for each piece of data you want to programmatically insert.

For example:

Let's say the template contains the following text:

_The total amount is € 1,250.00._

This should be replaced with:

_The total amount is `${TotalAmount}`._

So, we have defined a variable called `TotalAmount`. When this template is processed by the platform, it will check your logic to determine the actually value for that variable. In your logic, you can decide the value to be used for substituting every variable in the template.

The of the variable should be a Java language compliant variable name but the it can start with a capital letter rather than a small letter to look more human readable. The name should be put within a pair of curly brackets prefixed with a dollar ('$') symbol as shown in the example above. 

## Report Logic
The report logic is written mostly by extending the class [`com.storedobject.office.ODTReport`](https://storedobject.com/api/com/storedobject/office/ODTReport.html). There are different ways of specifying the associated template. The template file must be available when the report is processed. So, it must have been uploaded and saved as part of some other **data-class**.

When the template is processed, the platform looks for values for the variables in the report logic. If you define a `fill` method for the variable, it will be invoked to get the value.

For example, for the variable `${TotalAmount}`, it will look for a method named `fillTotalAmount()`. The return value of such a method can be of any type other than `void`.

If the platform doesn't find such a method, it checks if it provides a simple `fill` method that takes a `String` parameter. If found, it will be invoked as `fill("TotalAmount")`.

## Tables in Templates
A template may contain tables. 
