# Welcome to the SCJP wiki!

### Quiz1: Boolean Test

```java
public class Quiz1 {
    static String str;
    public static boolean test1() {
        return new Boolean("1");
    }
    public static boolean test2() {
        return new Boolean(str);
    }
    public static void process() {
        if (test1())
            System.out.print("1");
        if (!test2())
            System.out.print("2");
        if (test1() != test2())
            System.out.print("3");
    }
}

```
Answer:?

### Quiz2: Collection and Data Type
```java
public class Quiz2 {
    public static void process() {
        Set<Short> set = new HashSet<>();
        for (short i = 0; i < 10; i++) {
            set.add(i);
            set.remove(i - 1);
        }
        System.out.println(set.size());
    }
}
```
Answer:?