# 21. 조건 연산자

**난이도:** ★★☆☆☆

## 문제

두 정수 a, b를 입력받아 조건 연산자를 사용해 더 큰 수를 출력하세요.

[입력] 정수 a, b (공백 구분)
[출력]
더 큰 수: (큰 값)

## 내 코드

```c
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt();
        int b = sc.nextInt();
        System.out.println("더 큰 수: " + (a > b ? a : b));
    }
}

```

## 모범 답안

```java
import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt(), b = sc.nextInt();
        System.out.println("더 큰 수: " + ((a > b) ? a : b));
    }
}
```

_해결일: 2026-12-28_