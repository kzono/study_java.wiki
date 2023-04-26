Welcome to the study_java wiki!

- [String Constant Pool in Java](https://www.geeksforgeeks.org/string-constant-pool-in-java/)
- [The JVM Architecture Explained](https://dzone.com/articles/jvm-architecture-explained)
- [5.1. The Run-Time Constant Pool](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-5.html#jvms-5.1)

- [Strint s = "abc" と String s = new String("abc") の違い](https://wandbox.org/permlink/PskKbCybY96dS81z)

- [Is Method area still present in Java 8?](https://stackoverflow.com/questions/50163218/is-method-area-still-present-in-java-8)
- [Java Memory Management for Java Virtual Machine (JVM)](https://www.betsol.com/blog/java-memory-management-for-java-virtual-machine-jvm/)

String の比較：　"==" と equals()
https://wandbox.org/permlink/EiKXADzYgFSBIubv

# String のインスタンスを作るとき、文字列リテラルのコピーを作るか？
Stringは immutable。文字列リテラルは定数プールに存在する。なので、
```
String s1 = new String("abc");
```
のとき、
- s1: 参照型変数。スタックに存在する。
- s2: 右辺のStringインスタンスはヒープに存在する。Stringインスタンスが参照している文字列リテラルは定数プールに存在する。
![Java_String_MemoryImage](https://user-images.githubusercontent.com/5336084/234717225-c5f00aee-2f44-4e31-a4ed-e3291546e75c.png)
