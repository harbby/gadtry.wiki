## Java 9+ An illegal reflective access operation has occurred

```
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by com.github.harbby.gadtry.base.Java11ApiPrivilegedTest (file:build/classes/java/test/) to field java.io.FilterOutputStream.out
WARNING: Please consider reporting this to the maintainers of com.github.harbby.gadtry.base.Java11ApiPrivilegedTest
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release

or
throw java.lang.reflect.InaccessibleObjectException
accessible: module java.base does not "exports jdk.internal.ref" to unnamed module
```

### You can eliminate the warning using the following method
supported:
* no An illegal reflective Warring
* not add jvm options --add-opens= 


## Notes:
* Put all the bad methods together as much as possible
* ***The implementation class cannot depend on any user class***


## Details
sun.misc.Unsafe can be still accessed in JDK 9 - 15 without warnings.

Register the user code as an anonymous inner class of the host class via the 'Unsafe.defineAnonymousClass(hostClass, useMethodCode)' method. You can then obtain host class permissions.
