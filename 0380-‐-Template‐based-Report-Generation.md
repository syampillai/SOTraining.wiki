**Note: _This page is a work in progress._**
## Introduction

Template-based report generation is used to generate highly customized short reports as per specific customer needs. A typical example is an **invoice** generated as per the format provided by a customer. Normally, one can not write generic code for each of the customers of the same application. However, in **SO Platform**, this is possible and that is where you can use the Template-based Reporting feature of the platform.

Even though this feature can be used to generate any sort of reports, we will look at the most frequent use-case you come across. As mentioned above, you may want print an invoice. That means, you have an instance of a [StoredObject](https://storedobject.com/api/com/storedobject/core/StoredObject.html), in this case an **Invoice**. Let us call this object instance the *Reporting Object*.

## Template
A report format is defined using an ODT file and it can be created using any open-source applications such as [LibreOffice](https://www.libreoffice.org/) or [OpenOffice](https://www.openoffice.org/). You customers can dictate the exact format in which they want the output by providing an ODT file. Some customers may already have their format as a Microsoft Word document and in that case, you could get the ODT version by loading that into one of the open-source Office packages and saving it in ODT format.

Inside the template file, you can define **"template variables"** by providing a **variable name** for each piece of data you want to programmatically insert.

For example:

Let's say the template contains the following text:

_The total amount is € 1,250.00._

This should be replaced with:

_The total amount is `${TotalAmount}`._

So, we have defined a variable called `TotalAmount`. When this template is processed by the platform, it will check your logic to determine the actually value for that variable. In your logic, you can decide the value to be used for substituting every variable in the template.

The variable name should be a Java language compliant variable name but it should start with a capital letter rather than a small letter to look more human readable. You can think of it as an *attribute* you define in the *data class*. The name should be put within a pair of curly brackets prefixed with a dollar ('$') symbol as shown in the example above. In most cases, this can be an attribute of the *Reporting Object*. That means, you may have a method called `getTotalAmount()` in the *Reporting Object* class but this is not mandatory. If you have such a method in the *Reporting Object*, the internal platform logic will do the needful to extract that value and you don't have to handle that in your logic. So, if each of the variables used in the template has a corresponding `get...` method in the *Reporting Logic* class, you don't need to write any Java code for that report! If you have other variables to fill in, you can write a *report logic* to handle those variables only. 

## Report Logic
The *report logic* is an instance of the [`Filler`](https://storedobject.com/api/com/storedobject/office/Filler.html) class and this can be used for creating output for any sort of *Reporting Object*s, not necessarily a [`StoredObject`](https://storedobject.com/api/com/storedobject/core/StoredObject.html) instance. However, for [`StoredObject`](https://storedobject.com/api/com/storedobject/core/StoredObject.html) instances, you can use an instance of the [`ObjectFiller`](https://storedobject.com/api/com/storedobject/office/ObjectFiller.html) class. If all of the *template variables* have corresponding `get...` method, then, you can directly use an instance of the [`ObjectFiller`](https://storedobject.com/api/com/storedobject/office/ObjectFiller.html) class. Otherwise, you can extend it to create your own custom logic.

There are different ways of specifying the associated template. The template file must be available when the report is processed. So, it must have been uploaded and saved as part of some other **data-class**.

When the template is processed for generating the output, the platform evaluates each of the variables defined in the template by invoking the method [`evaluate`](https://storedobject.com/api/com/storedobject/office/Filler.html#evaluate(java.lang.Object,java.lang.String)) of the *report logic*. The default implementation looks for a `get...` method to obtain the value. However, you can override it to return a custom value as per your logic. The `evaluate` method is called with 2 parameters (Note: there is another [`evaluate`](https://storedobject.com/api/com/storedobject/office/Filler.html#evaluate(com.storedobject.office.ODT.Element,java.lang.String)) method and it is discussed later). The fist parameter typically the *Reporting Object* (we will discuss other cases later) and the second object is the *variable name*.

For example, for the variable `${TotalAmount}`, it will look for a method named `getTotalAmount()`. The return value of such a method can be of any type other than `void`. Generally, you don't have to format the value returned by such method and the platform knows how to format them to generate a human-friendly output. However, if you want any custom-formatting, you can handle that in your logic.

### Dot Notations in Variable Names
You know that the platform support *Dot* notations when accessing information via *data class* attributes. The same mechanism can be utilized when using variable names. For example, if the *Reporting Object* is an instance of the [`SystemUser`](https://storedobject.com/api/com/storedobject/core/SystemUser.html) class, the following variables are possible: `${Login}`, `${Person.FirstName}`, `${Person.DateOfBirth}`, `${Person.Age}` etc.

## Tables in Templates
A template may contain *tables*. When you use *variable names* in *tables*, they can be treated differently when generating the output. A *table* can contain one or more *rows* and each *row* can contain one or more *cells*. Your variables appear within some *cells*, within certain *rows* of the *table*.

If you don't want to do any special processing of *variables* within the *table*, you don't have to do anything further in your logic. The *table* will appear as such with all the *variables* evaluated and substituted with their values via the [`evaluate`](https://storedobject.com/api/com/storedobject/office/Filler.html#evaluate(java.lang.Object,java.lang.String)) method as described in the previous section.

A specific use-case of a *table* is to produce output from a specific *link* of the *Reporting Object*. In the *Invoice* example described earlier, you may want a *table* with all the line-items of the *invoice*. Let's assume that the *Invoice* data-class is `com.mycompany.neem.sales.Invoice` and the line-items data-class (a [`Detail`](https://storedobject.com/api/com/storedobject/core/Detail.html) class of `com.mycompany.neem.sales.Invoice`) is `com.mycompany.neem.sales.InvoiceDetail`. To generate *rows* as per the data of the `com.mycompany.neem.sales.InvoiceDetail`, you just have to specify the *table's* name as `L:com.mycompany.neem.sales.InvoiceDetail` (the prefix `L:` stands for the link).

The *table* should be created with zero or more headers and a *row* for the data as the last *row*. The *last row* will be automatically replicated for each *link object*. Also, the same [`evaluate`](https://storedobject.com/api/com/storedobject/office/Filler.html#evaluate(java.lang.Object,java.lang.String)) method is invoked to determine the values of the *variables* within the *data row*. However, the instead of the *Reporting Object*, it will be called with the *Link Object*.

Sometimes, you may want to set the *Reporting Object* of the table to be changed to some other related object of the currently reporting object. There are 3 options available for that.
* Use "A:attribute" to set the attribute value of the currently reporting object.
* Use "M:master class name" to set the master object of the currently reporting object.
* Use "A:L:link details" to set the first link object of the currently reporting object.
