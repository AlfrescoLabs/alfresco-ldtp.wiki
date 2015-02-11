Welcome to the Alfresco-LDTP wiki! _(work in progress)_

This will be the main source of documentation for **developers**.

## Alfresco LDTP Structure

All desktop applications are structure on two main packages ([mac](https://github.com/AlfrescoTestAutomation/alfresco-ldtp/tree/master/src/main/java/org/alfresco/os/mac) and [win](https://github.com/AlfrescoTestAutomation/alfresco-ldtp/tree/master/src/main/java/org/alfresco/os/win)). 

The classes from this packages should inherit a general [ApplicationBaseAbstract.java](https://github.com/AlfrescoTestAutomation/alfresco-ldtp/blob/master/src/main/java/org/alfresco/os/ApplicationBaseAbstract.java) object that will take care of LDTP initialisation, waitMethods,applications paths and so on.

On this github repository, you will find other packages that can be used accros the project: [exception](https://github.com/AlfrescoTestAutomation/alfresco-ldtp/tree/master/src/main/java/org/alfresco/exceptions) or [utilities](https://github.com/AlfrescoTestAutomation/alfresco-ldtp/tree/master/src/main/java/org/alfresco/utilities).

If you want to add OS related operations for applications, please create new AbplicationAbstract classes (that will inherit the ApplicationBaseAbstract class) - please take a look at this [example](https://github.com/AlfrescoTestAutomation/alfresco-ldtp/blob/master/src/main/java/org/alfresco/os/mac/ApplicationAbstract.java).


## MAC Package
As an overview of the classes that exists in MAC Package and the parent classes that this will inherit:
![test](http://s18.postimg.org/620zrdj8p/mac_package.png)
- notice that ApplicationAbstract.java (MAC OS related) inherits ApplicationBaseAbstract.java
- we created also one EditorAbstract that will handle applications that has this functionality (TextEditors, Sublime, Office, etc.)

**Note:** this class diagram is just a partial glimpse of the hole package for example purposes.