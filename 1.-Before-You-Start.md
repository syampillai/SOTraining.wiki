# Welcome
Welcome to the SO Training! Before you start the training programme, make sure that you have set up your development environment as follows:

(Please make sure that you install 64bit versions wherever relevant).
#### Step 1:
Install Linux on your machine (preferably Ubuntu - most recent version https://ubuntu.com/download/desktop).
#### Step 2:
Install Java (You can download it from https://openjdk.java.net/). Java 11 or later version should be installed. (However, in your IDE's project settings, please make sure that you select Java 11). 
#### Step 3:
Install the IntelliJ IDEA (Community edition will do https://www.jetbrains.com/idea/download/#section=linux).
#### Step 4:
Open IntelliJ IDEA and install "SO Development" plug-in from the plug-ins market place.
#### Step 5:
Create a maven Java project in IntelliJ IDEA from the POM file that can be downloaded from this site.
## Package Names
In this training, we are assuming that you have a company called ***My Company*** and you are developing a package called **neem**. The domain name of ***My Company*** is **mycompany.com**. So, the base name of your package as per the Java coding standard is:  

`com.mycompany.neem`  

When you develop any packages, it is a good idea to develop it as modules. For each module, we give a short name that can be used as part of the package name. So, if you are developing a module called **Human Resources** module, you may use a short name ***hr*** for that and the classes you develop in that module will be under:  

`com.mycompany.neem.hr`  

In *SO Platform*, you typically write 2 categories of classes viz. **Data Classes**, **Logic Classes**. **Data Classes** are classes to represent **data** of your application. **Logic Classes** can be further divided into 3 categories: **(1) UI (User interaction) Classes, (2) Reporting Classes, (3) Processing Classes**. However, a **Logic Class** could be a mix too. For example, a **Reporting Logic** may require some **UI**. Anyway, **Data Classes** will not get mixed up with **Logic Classes**.  

In a module, all **Data Classes** will use the package name of the module itself and all **Logic Classes** will use the package name of the module plus the word *"logic"*. So, in our ***hr*** module, all **Data Classes** will go under:  

`com.mycompany.neem.hr`  

and all **Logic Classes** will go under:  

`com.mycompany.neem.hr.logic`  

*It is important that you follow this naming convention in your code because certain features of the **SO Platform** will not be applicable or available if you don't follow this naming pattern.*  

As part of this training, an instance of the *SO Platform* is will be available to you to play with. The instance can be accessed via the link: https://storedobject.com/training. You are free to try out anything you want there. 

Since this is an informal training programme and many of you may have different levels of development experience, all of you may not want to follow this programme at the same speed. Also, some of you want to do more than that is possible with this training programme. One of the constraints you may face with would be the risk of someone else changing your code you are trying out and you may feel that you want to have a private instance of the platform. Or, you may want a separate instance of the platform because you feel that you have acquired enough knowledge to develop a full-fledged application. If you thank so, please let us know so that will consider that.