## JetBrains Academy: File hierarchies

**Find all empty directories:**

_Download and unpack the following archive: https://stepik.org/media/attachments/lesson/91407/basedir.zip._

_If you open it, you will see a lot of directories containing subdirectories or/and files. A subdirectory may be empty or may contain some files._

_Your task is to write a program that finds all empty subdirectories in this hierarchy._

_Enter the names of the directories separated by spaces in any order._
```java
    private static void getEmptyDir(File directory) {
        File[] folders = directory.listFiles();

        if (folders.length == 0) {
            System.out.println(directory.getName());
        }

        for (File folder : folders) {
            if (folder.listFiles() != null) {
                getEmptyDir(folder);
            }
        }
    }
```
***

**Task:**


```java

```
***

**Task:**


```java

```
***

**Task:**


```java

```
***