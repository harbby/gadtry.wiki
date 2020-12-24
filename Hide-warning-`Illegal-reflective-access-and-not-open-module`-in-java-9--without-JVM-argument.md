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

#### 0. maven dep
```
<dependency>
  <groupId>com.github.harbby</groupId>
  <artifactId>gadtry</artifactId>
  <version>1.8.1</version>
</dependency>
```
#### 1. Defining interfaces
```
    public static interface Java11PrivateApi
    {
        /**
         * not printWarring
         * Make this method get permission to `FilterOutputStream.class`
         */
        @Privilege(FilterOutputStream.class)
        public OutputStream getSystemOut()
                throws Exception;

        /**
         * not --add-opens=java.base/jdk.internal.ref=ALL-UNNAMED
         * Make this method get permission to `ByteBuffer.class`
         */
        @Privilege(ByteBuffer.class)
        public Object createCleaner(Object ob, Runnable thunk)
                throws Exception;
    }
```
#### 2. Implementation method
```
    /* warring: Don't rely on any user classes here  */

    public static class JvmPrivilegeFunctionDemo
            implements Java11PrivateApi
    {
        @Override
        public OutputStream getSystemOut()
                throws Exception
        {
            Field field = FilterOutputStream.class.getDeclaredField("out");
            field.setAccessible(true);
            return (OutputStream) field.get(System.out);
        }

        @Override
        public Object createCleaner(Object ob, Runnable thunk)
                throws Exception
        {
            Method method = Class.forName("jdk.internal.ref.Cleaner").getDeclaredMethod("create", Object.class, Runnable.class);
            method.setAccessible(true);
            return method.invoke(null, ob, thunk);
        }
    }
```
#### 3. Use
```
        Java11PrivateApi api = Platform.doPrivileged(Java11PrivateApi.class, new JvmPrivilegeFunctionDemo());
        // show
        OutputStream outputStream = api.getSystemOut();
        Assert.assertNotNull(outputStream);
        Object cleaner = api.createCleaner(null, () -> System.out.println("hello java 11"));
        Assert.assertEquals("jdk.internal.ref.Cleaner", cleaner.getClass().getName());

```

## Notes:
* Put all the bad methods together as much as possible
* ***The implementation class cannot depend on any user class***

## Other Uses
```
    /* use Platform.doPrivileged(hostClass, userAction)
    *  userAction will run with the permissions of hostClass
    */

    Class<T> aClass = Platform.doPrivileged(Unsafe.class, new PrivilegedAction<Class<T>>()
    {
        @Override
        public Class<T> run()
                throws Exception
        {
            Object theInternalUnsafe = Class.forName("jdk.internal.misc.Unsafe")
                    .getMethod("getUnsafe")
                    .invoke(null);
            return (Class<T>) Class.forName("jdk.internal.misc.Unsafe").getMethod("defineClass",
                    String.class, byte[].class, int.class, int.class, ClassLoader.class, ProtectionDomain.class)
                    .invoke(theInternalUnsafe, null, classBytes, 0, classBytes.length, classLoader, defaultDomain);
        }
    });
```

## Details
sun.misc.Unsafe can be still accessed in JDK 9 - 15 without warnings.

Register the user code as an anonymous inner class of the host class via the 'Unsafe.defineAnonymousClass(hostClass, useMethodCode)' method. You can then obtain host class permissions.
