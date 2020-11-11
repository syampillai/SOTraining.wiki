### Recap

We briefly covered "meta-tags" in a previous section [Logic Meta-tags](https://github.com/syampillai/SOTraining/wiki/0100.-Logic-Meta-tags). You may have noticed that most "meta-tags" are used for specifying **UI Logic**.

### Classes behind Meta-tags

There is a platform class behind each meta-tag. So, when you specify a meta-tag as the Class Name in the *Logic Editor* (or *Menu Editor*), the class behind that meta-tag is used as the **Logic** to execute (in all cases, the fully-qualified name of the **Data Class** is passed as a parameter).

Meta-tag | Platform Class Used behind the Scene | Description  
---|---|---
E:|[`com.storedobject.ui.ObjectEditor`](https://storedobject.com/api/com/storedobject/ui/ObjectEditor.html)|Data entry screen - edit entry by entry
B:|[`com.storedobject.ui.ObjectBrowser`](https://storedobject.com/api/com/storedobject/ui/ObjectBrowser.html)|Data browser grid - editing and viewing possible
BE:|[`com.storedobject.ui.ObjectBrowserEditor`](https://storedobject.com/api/com/storedobject/ui/ObjectBrowserEditor.html)|Data browser grid and editor, split-view
BV:|[`com.storedobject.ui.ObjectBrowserViewer`](https://storedobject.com/api/com/storedobject/ui/ObjectBrowserViewer.html)|Data browser grid and viewer, split-view
F:|[`com.storedobject.ui.ObjectForestBrowser`](https://storedobject.com/api/com/storedobject/ui/ObjectForestBrowser.html)|Forest (master and its links) editor - (obsolete, use "FE" instead)
FE:|[`com.storedobject.ui.ObjectForestEditor`](https://storedobject.com/api/com/storedobject/ui/ObjectForestEditor.html)|Forest (master and its links) editor, split-view
FV:|[`com.storedobject.ui.ObjectForestViewer`](https://storedobject.com/api/com/storedobject/ui/ObjectForestViewer.html)|Forest (master and its links) viewer, split-view
T:|[`com.storedobject.ui.ObjectTree`](https://storedobject.com/api/com/storedobject/ui/ObjectTree.html)|Tree-style data editor
TE:|[`com.storedobject.ui.ObjectTreeEditor`](https://storedobject.com/api/com/storedobject/ui/ObjectTreeEditor.html)|Tree-style data editor, split-view
TV:|[`com.storedobject.ui.ObjectTreeViewer`](https://storedobject.com/api/com/storedobject/ui/ObjectTreeViewer.html)|Tree-style data viewer, split-view
R:|[`com.storedobject.ui.ObjectReport`](https://storedobject.com/api/com/storedobject/ui/ObjectReport.html)|Simple report

You can see that names of all the platform classes follow the pattern `com.storedobject.ui.ObjectXXX` where `XXX` is `Editor`, `BrowserViewer`, `Tree` etc.

### Customizing the Platform Classes

If you want to customize any of these platform classes when used with specific **Data Classes**, all you need to do is to extend the classes but make sure that you follow a naming convention as explained below:

> If you want the platform to use your customized class for data entry for your **Data Class**  
`com.mycompany.neem.hr.TelephoneDirectory`  
instead of the platform class  
`com.storedobject.ui.ObjectEditor`,  
you should name your class as  
`com.mycompany.neem.hr.logic.TelephoneDirectoryEditor`.

Please note that the package fragment `.logic.` is added after the package name of the **Data Class** and the `XXX` part of the `com.storedobject.ui.ObjectXXX` is appended to the name.

However, if you want to customize the classes for any of the platform **Data Classes**, the following naming convention should be followed:
 
> If you want the platform to use your customized class for data entry for the platform **Data Class**  
`com.storedobject.core.Person`,  
you should name your class as  
`com.mycompany.neem.logic.PersonEditor`.

#### Example

In this example, we are going to exclude "Date of Brith" field of `com.storedobject.core.Person` in the "data entry" screen.

```java
package com.mycompany.neem.logic;

import com.storedobject.core.Person;
import com.storedobject.ui.ObjectEditor;

public class PersonEditor extends ObjectEditor<Person> {

    private static final String DOB = "DateOfBirth";

    public PersonEditor() {
        super(Person.class);
    }

    public PersonEditor(int actions) {
        super(Person.class, actions);
    }

    public PersonEditor(int actions, String caption) {
        super(Person.class, actions, caption);
    }

    public PersonEditor(String className) throws Exception {
        super(className);
    }

    @Override
    protected boolean includeField(String fieldName) {
        if(DOB.equals(fieldName)) {
            return false;
        }
        return super.includeField(fieldName);
    }
}
```
It is important to note that all the constructors are overridden and redundant "class" parameter is eliminated.

Anyway, please don't forget that you may customize these classes, without following the naming conventions detailed above for other purposes. (Please see the [EXAMPLES](https://storedobject.com/examples) for more sample code). But, if you do follow the naming conventions, you need to remember that you are doing a system-wide replacement of its equivalent platform class.

### Using Your Customized Classes Elsewhere 

When you want to use the customized versions of these classes somewhere in your code (maybe, in other logic of yours), instead of hard-coding `new com.mycompany.neem.hr.logic.TelephoneDirectoryEditor(...)`, you can use the `static` method `ObjectEditor.create(...)` to create the instance. But, why is it needed? In some other logic, you or someone else may want to "edit" a `TelephoneDirecotory` instance and they may not be aware of the availability of the `com.mycompany.neem.hr.logic.TelephoneDirectoryEditor` class (or this class could be developed at a later date due to some specific changes in the business requirements). So, by not hard-coding this customized class name and by using the `static` method `ObjectEditor.create(...)`, you or your colleagues are making the code future-proof.


