**Note: _This page is a work in progress._**
## Introduction

Template-based report generation is used to generate highly customized short reports as per specific customer needs. A typical example is an **invoice** generated as per the format provided by a customer. Normally, one can not write generic code for each of the customers of the same application. However, in **SO Platform**, this is possible and that is where you can use the Template-based Reporting feature of the platform.

## Template
A report format is defined using an ODT file and it can be created using any open-source applications such as [LibreOffice](https://www.libreoffice.org/) or [OpenOffice](https://www.openoffice.org/). You customers can dictate the exact format in which they want the output by providing an ODT file. Some customers may already have their format as a Microsoft Word document and in that case, you could get the ODT version by loading that into one of the open-source Office packages and saving it in ODT format.

Inside the template file, you can define **"template variables"** by providing a **variable name** for each piece of data you want to programmatic ally insert.

For example:

Let's say the template contains the following text:

_The total amount is € 1,250.00._

This should be replaced with:

_The total amount is `${TotalAmount}`._

So, we have defined a variable called `TotalAmount`. When this template is processed by the platform, it will check your logic to determine the actually value for that variable. In your logic, you can decide the value to be used for substituting every variable in the template.

