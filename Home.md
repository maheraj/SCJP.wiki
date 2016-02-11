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

### Quiz3: Method overloading
```java
public class Quiz3 {
    public static String getValue(Integer value) {
        return "integer";
    }

    public static String getValue(Object value) {
        return "object";
    }

    public static void process() {
        System.out.println(getValue(null));
    }

    public static void main(String[] args) {
        process();
    }
}
```
Answer:?

### Quiz4: Main method
```java
public class Quiz4 {
    public static void main(String[] args) {
        String[] integers = {"1", "2", "3"};
        Quiz4_2.main(integers);
    }
}

class Quiz4_2 {
    public static void main(String[] args) {
        for (String s : args)
            System.out.print(s);
        System.out.print(4);
    }
}
```
Answer:?


### Quiz5: Foreach Loop
```java
public class Quiz5 {

    public static void process() {
        int[] arr = {1, 2, 3};
        for (int element : arr) {
            System.out.print(element);
            element = element + 5;
        }

        for (int element : arr) {
            System.out.print(element);
        }
    }

    public static void main(String[] args) {
        process();
    }
}
```
Answer:?

### Quiz6: Switch statement
```java
public class Quiz6 {
    public static void process() {
        int x = 0;
        int[] nums = {1, 2, 3, 5};

        for (int i : nums)
            switch (i) {
                case 1:
                    x += i;
                case 5:
                    x += i;
                default:
                    x += i;
                case 2:
                    x += i;
            }
        System.out.println(x);
    }
}

```
Answer:?