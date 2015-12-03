> [Home](Home) ▸ **1-Pager: Limit Deployment Serialization**  
`2015-12-03`

### Overview

#### Problem
The main problem is described here: [BZ-1125077](https://bugzilla.redhat.com/show_bug.cgi?id=1125077).

In short, all classes from both the (kjar) deployment and  it's dependencies are currently added 
to the list of classes used for serialization. 

However, when those classes are interfaces, or otherwise not suited for serialization, this causes a 
problem. 

#### Solution

The solution is of course to limit the classes added to the deployment serialization mechanism. 

Specifically, when the `KModuleDeploymentService` class is processing a deployment, classes are
added in 3 different places: 

1. Classes in the kjar being deployed
2. Classes from the kjar depdencies
3. Classes listed (as a String) in the deployment descriptor's 'classes' field. These classes
   must of course also be available on the kjar/project's classpath. 

The classes are limited based on whether or not they're annotated with 1 of 3 (type) annotations: 

* `@XmlRootElement`
* `@XmlType`
* `@Remotable`

If classes 

1. **from one of 3 sources above**
2. **are annotated with any of the annotations**
3. **and are normal classes (and not interfaces, local, member or anonymous classes)**

then these classes are added: this our solution. 

#### JAXBContext and the classpath

The `JAXBContext` adds classes using the (class owner) classpath and we can not 
provide a classloader to the `JAXBContext` to use for resolving the classes added. 

Furthermore, simply adding correctly (JAXB) annotated classes in a kjar/deployment to the `JAXBContext`
is not sufficient, since the `JAXBContext` code will transitively resolve and add all classes referenced
in the JAXB annotation classes if appropriate. 

The question then becomes: *How can we be sure that transitively resolved classes added to the `JAXBContext`
are correctly resolved?*

If we assume that 

1. the `JAXBContext` is simply using the class owner classloader, which seems to be the case
2. a kjar/deployment class returns the correct `ProjectClassLoader` instance when `getClassLoader()`

is called, then we should be fine. 

(2) seems to be true, based on modifications to the drools-core 
[`ClassBuidlerTest`](https://github.com/droolsjbpm/drools/blob/7d9451e4e46d23026187f91b00e9ca68397bd7fc/drools-core/src/test/java/org/drools/core/factmodel/ClassBuilderTest.java#L89).

(*Note*: with XStream, this is not a problem as we can provide XStream with the project/kjar 
`Classloader` and not worry about it anymore.)

**For example:**

For example, let's say we have a correcly annotated @XmlRootElement class (`Parent.class`) that
refers to a another class (`Child.class`) via a correctly annotated @XmlElement field, 
and the *unannotated* `Child.class` contains field referencing another *unannotated* class
(`GrandChaild.class`). For the heck of it, let's have `GrandChild` also have a field that references
a `GreatGrandChild` class. 

The object tree looks like this: 

```
@XmlRootElement
Parent
  @XmlElement
  Child child 

Child
  GrandChild grandChild 

GrandChild
  GreatGrandChild greatGrandChild

GreatGrandChild
  String name
  Integer numPresents
            
```

If we then execute the following code: 

``` java
  Class [] boundClasses = {
          Parent.class
  };
  JAXBContext ctx = JAXBContext.newInstance(boundClasses);
```

Then **all 4 of the above classes** are added to the `JAXBContext` (at least, in the RI
implementation), which can be shown by using the `JAXBContext.toString()` method.

(For more info about the `JAXBContext.toString()` method, see the 
[JAXB Users Guide on Kenai](https://jaxb.java.net/2.2.6/docs/ch03.html#Check_if_your_JAXBContext_is_correct)
while Kenai is still there.. :/ ).

**JVM Class resolution**

The "*`Child`" classes are found and resolved using what the JLS specification calls class
resolution. Class resolution is the process of translating the binary class reference in the class
bytecode to an actual link to the other class in the JVM. 

Regarding resolution, the JLS 3 (SE 6), [says the
following](https://docs.oracle.com/javase/specs/jls/se6/html/execution.html#12.3): 

> For example, an implementation may choose to resolve each symbolic reference in a class or 
>  interface individually, only when it is used (lazy or late resolution), or to resolve them all 
>  at once while the class is being verified (static resolution). This means that the resolution 
>  process may continue, in some implementations, after a class or interface has been initialized.

### Goals

- Fix the BZ

#### Primary 6.4.x goals
- goals

#### Nice-to-have
- nice to have

### Current Status

### Work Plan
GET IT DONE

### Deadlines

January, 2016

### Task Breakdown

### Coordination with other teams
- QA 
  - share documentation of features
  - show tests
- Documentation
- Product 
  - inform about new modules
