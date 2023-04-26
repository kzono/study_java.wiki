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

# String インスタンスのメモリレイアウト
Stringのインスタンスを作ると、どれだけメモリを確保するのか疑問に思い、Stringクラスのインスタンスフィールドを調べた。
-[String クラスのソースコード](https://developer.classpath.org/doc/java/lang/String-source.html)

static final なフィールドは以下のとおり。これはクラスをロードするときにメモリを確保される。
```
 101:   private static final long serialVersionUID = -6849794470754667710L;

 108:   private static final char[] upperExpand
 109:     = zeroBasedStringValue(CharData.UPPER_EXPAND);

 116:   private static final char[] upperSpecial
 117:       = zeroBasedStringValue(CharData.UPPER_SPECIAL);
 118:   
```

インスタンスフィールドは以下のとおり。
```
 123:   final char[] value;

 130:   final int count;

 136:   private int cachedHashCode;

 143:   final int offset;
```

コンストラクタの引数として文字列リテラルを渡した場合に呼び出されるコンストラクタは
```
 225:   public String(char[] data)
 226:   {
 227:     this(data, 0, data.length, false);
 228:   }
 229: 
```
ここで呼び出しているコンストラクタは、
```
 527:   /**
 528:    * Special constructor which can share an array when safe to do so.
 529:    *
 530:    * @param data the characters to copy
 531:    * @param offset the location to start from
 532:    * @param count the number of characters to use
 533:    * @param dont_copy true if the array is trusted, and need not be copied
 534:    * @throws NullPointerException if chars is null
 535:    * @throws StringIndexOutOfBoundsException if bounds check fails
 536:    */
 537:   String(char[] data, int offset, int count, boolean dont_copy)
 538:   {
 539:     if (offset < 0)
 540:       throw new StringIndexOutOfBoundsException("offset: " + offset);
 541:     if (count < 0)
 542:       throw new StringIndexOutOfBoundsException("count: " + count);
 543:     // equivalent to: offset + count < 0 || offset + count > data.length
 544:     if (data.length - offset < count)
 545:       throw new StringIndexOutOfBoundsException("offset + count: "
 546:                         + (offset + count));
 547:     if (dont_copy)
 548:       {
 549:         value = data;
 550:         this.offset = offset;
 551:       }
 552:     else
 553:       {
 554:         value = new char[count];
 555:         VMSystem.arraycopy(data, offset, value, 0, count);
 556:         this.offset = 0;
 557:       }
 558:     this.count = count;
 559:   }
```
4つめのパラメータがﾌ false なので、定数リテラルの文字列リテラルをヒープ領域へのコピーは行わない。

コンストラクタの引数としてString を取る場合は以下のような処理を行う。
```
 210:   public String(String str)
 211:   {
 212:     value = str.value;
 213:     offset = str.offset;
 214:     count = str.count;
 215:     cachedHashCode = str.cachedHashCode;
 216:   }
```
