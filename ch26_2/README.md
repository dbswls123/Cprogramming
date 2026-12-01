# 실습과제 1

## 1. 매크로 함수를 왜 사용해야 하는지 설명하시오.

매크로 함수는 일반 함수와 달리 전처리 단계에서 코드가 치환되는 방식으로 동작한다.

- **실행 속도 향상:** 일반 함수처럼 호출과 복귀 과정이 필요하지 않아 함수 호출에 따른 오버헤드를 줄일 수 있다.
- **자료형에 따른 중복 방지:** 별도로 자료형마다 함수를 정의하지 않아도 동일한 매크로를 여러 자료형에 활용할 수 있다.
- **코드 재사용성:** 자주 사용하는 연산이나 코드를 매크로로 정의하여 반복 작성을 줄일 수 있다.

## 2. 매크로 함수를 동시에 사용한 예제를 인터넷에서 찾아서 실행해보고 소스코드를 자세히 설명하시오.

### 매크로 함수와 일반 함수 함께 사용하기

#### 1) 소스 코드

```c
#include <stdio.h>

// 매크로 함수 정의: 두 수 중 더 큰 값을 반환
#define MAX(a, b) ((a) > (b) ? (a) : (b))

// 일반 함수 정의: 두 수의 합을 계산하여 반환
int add(int a, int b) {
    return a + b;
}

int main(void) {
    // 두 개의 정수 변수 선언 및 초기화
    int x = 10, y = 20;

    // 일반 함수 add()를 호출하여 두 수의 합 출력
    printf("두 수의 합: %d\n", add(x, y));

    // 매크로 함수 MAX()를 사용하여 두 수 중 큰 값 출력
    printf("두 수 중 큰 값: %d\n", MAX(x, y));

    return 0;
}
```

#### 2) 실행 결과

```text
두 수의 합: 30
두 수 중 큰 값: 20
```

#### 3) 소스 코드 설명

**① 헤더 파일 선언**

```c
#include <stdio.h>
```
- `printf()` 함수를 사용하기 위해 표준 입출력 헤더 파일을 포함한다.

**② 매크로 함수 정의**

```c
#define MAX(a, b) ((a) > (b) ? (a) : (b))
```
- `#define`을 사용하여 매크로 함수 MAX를 정의한다.
- 두 값을 비교하여 더 큰 값을 선택한다.
- 삼항 연산자 `? :`를 사용하여 조건에 따라 결과를 반환한다.
- 일반 함수처럼 호출되는 것이 아니라 전처리 단계에서 코드가 치환된다.

**③ 일반 함수 정의**

```c
int add(int a, int b) {
    return a + b;
}
```
- 두 개의 정수를 매개변수로 전달받는다.
- 두 수를 더한 결과를 `return`을 이용하여 반환한다.

**④ main 함수**

```c
int main(void) {
    int x = 10, y = 20;
```
- 프로그램의 실행이 시작되는 함수이다.
- 정수형 변수 x와 y를 선언하고 각각 10과 20으로 초기화한다.

**⑤ 일반 함수 호출**

```c
printf("두 수의 합: %d\n", add(x, y));
```
- 일반 함수 add()에 x와 y를 전달한다.
- 계산된 합계 30을 반환받아 출력한다.

**⑥ 매크로 함수 호출**

```c
printf("두 수 중 큰 값: %d\n", MAX(x, y));
```
- 매크로 함수 MAX()에 x와 y를 전달한다.
- 두 값을 비교하여 더 큰 값인 20을 출력한다.

**⑦ 프로그램 종료**

```c
return 0;
```
- 프로그램이 정상적으로 종료되었음을 나타낸다.

#### 4) 핵심 정리

| 구분 | 매크로 함수 | 일반 함수 |
|---|---|---|
| 정의 방법 | `#define` | 반환형과 함수명 사용 |
| 처리 시점 | 전처리 단계 | 실행 단계에서 호출 |
| 동작 방식 | 코드 치환 | 함수 호출 |
| 자료형 | 별도 자료형 지정 없음 | 매개변수 자료형 지정 |
| 예시 | `MAX(x, y)` | `add(x, y)` |

**결론:** 매크로 함수와 일반 함수는 하나의 프로그램에서 함께 사용할 수 있다. 매크로 함수는 코드 치환을 통해 함수 호출 오버헤드를 줄일 수 있고, 일반 함수는 명확한 자료형 검사와 구조적인 코드 작성에 유리하다.


# 실습과제 2

## 1. 헤더 파일의 중복 포함 문제가 왜 발생하는지 설명하시오.

`#include`는 전처리기가 지정한 헤더 파일의 내용을 **그대로 복사해서 그 자리에 붙여 넣는** 지시자이다. 그래서 같은 헤더 파일이 한 번의 컴파일 안에서 두 번 이상 붙여지면 같은 내용이 두 번 나타난다.

중복 포함은 주로 아래와 같은 상황에서 발생한다.

- `main.c`가 `point.h`를 포함하고, 또 `point.h`를 포함하는 `shape.h`도 함께 포함하는 경우 (헤더가 다른 헤더를 포함하는 구조)
- 여러 헤더 파일이 공통으로 쓰는 헤더를 각각 포함하고, 소스 파일이 그 헤더들을 모두 포함하는 경우

중복되었을 때 문제가 되는 것은 **구조체·공용체·열거형의 정의, 전역 변수의 정의, 값이 다른 매크로 재정의**이다. 같은 정의가 두 번 나오면 컴파일러가 "재정의(redefinition)" 오류를 낸다. (함수 원형 선언처럼 같은 선언을 반복해도 되는 것은 오류가 나지 않는다.)

### 1) 중복 포함으로 오류가 발생하는 예제

**point.h** (중복 방지 장치가 없는 헤더)

```c
struct Point {
    int x;
    int y;
};
```

**shape.h** (point.h를 포함하는 헤더)

```c
#include "point.h"

struct Line {
    struct Point start;
    struct Point end;
};
```

**main.c**

```c
#include <stdio.h>
#include "point.h"   /* 1번째 포함 */
#include "shape.h"   /* 내부에서 point.h를 2번째로 포함 */

int main(void) {
    struct Line line = { {0, 0}, {3, 4} };
    printf("끝점: (%d, %d)\n", line.end.x, line.end.y);
    return 0;
}
```

**컴파일 결과 (오류 발생)**

```text
In file included from shape.h:1,
                 from main.c:3:
point.h:2:8: error: redefinition of 'struct Point'
    2 | struct Point {
      |        ^~~~~
In file included from main.c:2:
point.h:2:8: note: originally defined here
```

- `main.c`에서 `point.h`를 직접 한 번 포함하고, `shape.h`를 포함하면서 `point.h`가 한 번 더 포함된다.
- 그 결과 `struct Point`의 정의가 두 번 나타나 `redefinition of 'struct Point'` 오류가 발생한다.

## 2. 헤더 파일의 중복 포함을 방지하는 방법을 설명하시오.

### 방법 1) 인클루드 가드 (`#ifndef` ~ `#define` ~ `#endif`)

헤더 파일 전체를 조건부 컴파일로 감싸는 가장 일반적인 방법이다. 표준 C 문법이라 모든 컴파일러에서 사용할 수 있다.

**point.h**

```c
#ifndef POINT_H
#define POINT_H

struct Point {
    int x;
    int y;
};

#endif /* POINT_H */
```

**shape.h**

```c
#ifndef SHAPE_H
#define SHAPE_H

#include "point.h"

struct Line {
    struct Point start;
    struct Point end;
};

#endif /* SHAPE_H */
```

(`main.c`는 위의 중복 오류 예제와 같다.)

**실행 결과**

```text
끝점: (3, 4)
```

동작 원리는 다음과 같다.

1. 헤더가 처음 포함될 때는 `POINT_H`가 정의되어 있지 않으므로(`#ifndef`가 참) 내용이 포함되고, 동시에 `#define POINT_H`로 매크로가 정의된다.
2. 같은 헤더가 두 번째로 포함될 때는 `POINT_H`가 이미 정의되어 있으므로(`#ifndef`가 거짓) `#endif`까지의 내용이 모두 무시된다.
3. 따라서 `struct Point`의 정의는 한 번만 남는다. 전처리 결과(`gcc -E`)를 보면 `struct Point`가 한 번만 나타난다.

> 가드 매크로의 이름은 다른 헤더와 겹치지 않도록 `파일이름_H`처럼 파일마다 고유하게 정한다.

### 방법 2) `#pragma once`

헤더 파일의 맨 위에 한 줄만 쓰는 방법이다.

```c
#pragma once

struct Point {
    int x;
    int y;
};
```

- 이 지시자가 있는 파일은 한 번만 포함되도록 컴파일러가 처리한다.
- 코드가 짧고 가드 매크로 이름이 겹칠 걱정이 없다.
- 표준 C 문법은 아니지만 GCC, Clang, Visual Studio 등 대부분의 컴파일러가 지원한다.
- 위의 예제에 적용해 실행하면 방법 1과 같은 결과 `끝점: (3, 4)`가 출력된다.

### 방법 3) 헤더 작성 습관

- 헤더 파일에는 **선언**을 두고, 변수·함수의 **정의**는 `.c` 파일에 둔다.
- 헤더 안에서 꼭 필요한 헤더만 포함하여 포함 관계를 단순하게 만든다.

### 핵심 정리

| 구분 | 인클루드 가드 | `#pragma once` |
|---|---|---|
| 사용 방법 | `#ifndef` / `#define` / `#endif` | 헤더 맨 위에 한 줄 |
| 표준 문법 여부 | 표준 C | 비표준 (대부분의 컴파일러가 지원) |
| 매크로 이름 | 파일마다 고유하게 지정해야 함 | 필요 없음 |
| 코드 길이 | 3줄 | 1줄 |

---

# 실습과제 3

## 1. `#if ~ #elif ~ #endif` 지시자를 사용하는 구체적인 사례를 설명하시오.

`#if`는 **정수 상수식의 값이 참(0이 아님)인지** 검사해서 컴파일할 코드를 고르는 조건부 컴파일 지시자이다. `#elif`는 `else if`와 같은 역할이고, `#else`는 앞의 조건이 모두 거짓일 때 선택되며, `#endif`로 반드시 끝을 표시한다.

실행 시간에 조건을 검사하는 `if`문과 달리, **컴파일 전(전처리 단계)에 조건을 판단**한다. 선택되지 않은 코드는 컴파일 대상에서 아예 빠지므로 실행 파일에 포함되지 않는다.

구체적인 사용 사례는 다음과 같다.

- **운영체제·컴파일러별 코드 분리:** Windows, Linux, macOS에 따라 서로 다른 헤더나 명령어를 사용해야 할 때
- **로그(디버그) 수준 선택:** 숫자로 된 수준 값(0, 1, 2 ...)에 따라 출력하는 정보의 양을 조절할 때
- **버전·기능 선택:** 제품 버전이나 언어 설정 값에 따라 서로 다른 코드를 컴파일할 때
- **설정 값 검사:** 허용되지 않은 값이 지정되면 `#error`로 컴파일을 중단시킬 때

## 2. 위 사례에 맞는 예제를 실행해보고 소스 코드를 자세히 설명하시오.

### 예제 1) 로그 수준에 따라 출력 내용 선택하기

#### 1) 소스 코드 (level.c)

```c
#include <stdio.h>

/* 컴파일할 때 -DLOG_LEVEL=n 으로 지정하고, 지정하지 않으면 1로 한다. */
#ifndef LOG_LEVEL
#define LOG_LEVEL 1
#endif

#if LOG_LEVEL == 0
    #define LEVEL_NAME "로그 없음"
#elif LOG_LEVEL == 1
    #define LEVEL_NAME "오류만 출력"
#elif LOG_LEVEL == 2
    #define LEVEL_NAME "오류와 경고 출력"
#else
    #error "LOG_LEVEL은 0, 1, 2 중 하나여야 합니다."
#endif

int main(void) {
    printf("현재 로그 수준: %d (%s)\n", LOG_LEVEL, LEVEL_NAME);

#if LOG_LEVEL >= 1
    printf("[오류] 파일을 열 수 없습니다.\n");
#endif
#if LOG_LEVEL >= 2
    printf("[경고] 메모리 사용량이 많습니다.\n");
#endif
    return 0;
}
```

#### 2) 실행 결과

`LOG_LEVEL`을 지정하지 않은 경우 (`gcc level.c -o level`)

```text
현재 로그 수준: 1 (오류만 출력)
[오류] 파일을 열 수 없습니다.
```

`gcc -DLOG_LEVEL=0 level.c -o level`

```text
현재 로그 수준: 0 (로그 없음)
```

`gcc -DLOG_LEVEL=2 level.c -o level`

```text
현재 로그 수준: 2 (오류와 경고 출력)
[오류] 파일을 열 수 없습니다.
[경고] 메모리 사용량이 많습니다.
```

`gcc -DLOG_LEVEL=5 level.c -o level` (허용되지 않은 값, 컴파일 오류)

```text
level.c:15:6: error: #error "LOG_LEVEL은 0, 1, 2 중 하나여야 합니다."
   15 |     #error "LOG_LEVEL은 0, 1, 2 중 하나여야 합니다."
      |      ^~~~~
```

#### 3) 소스 코드 설명

**① 기본값 지정**

```c
#ifndef LOG_LEVEL
#define LOG_LEVEL 1
#endif
```
- `LOG_LEVEL`이 아직 정의되지 않은 경우에만 기본값 1로 정의한다.
- 컴파일 옵션 `-DLOG_LEVEL=n`으로 값을 지정하면 이 부분은 건너뛴다.

**② `#if ~ #elif ~ #else ~ #endif`로 수준 이름 선택**

```c
#if LOG_LEVEL == 0
    #define LEVEL_NAME "로그 없음"
#elif LOG_LEVEL == 1
    #define LEVEL_NAME "오류만 출력"
#elif LOG_LEVEL == 2
    #define LEVEL_NAME "오류와 경고 출력"
#else
    #error "LOG_LEVEL은 0, 1, 2 중 하나여야 합니다."
#endif
```
- `LOG_LEVEL`의 값을 위에서부터 차례로 비교하여 처음 참이 되는 한 가지에서만 `LEVEL_NAME`을 정의한다.
- 0, 1, 2가 모두 아니면 `#else`로 가서 `#error`가 컴파일을 중단시키고 메시지를 출력한다.

**③ `#if LOG_LEVEL >= 1`**

```c
#if LOG_LEVEL >= 1
    printf("[오류] 파일을 열 수 없습니다.\n");
#endif
```
- 수준이 1 이상일 때만 오류 메시지 출력문이 컴파일에 포함된다. 비교 연산자(`==`, `>=` 등)를 사용할 수 있는 것이 `#ifdef`와의 차이점이다.
- 수준이 0이면 이 출력문은 실행 파일에서 아예 사라진다.

**④ `main` 함수**
- 현재 로그 수준과 이름을 출력하고, 수준에 따라 포함된 출력문만 실행된다.

### 예제 2) 운영체제에 따라 코드 선택하기

#### 1) 소스 코드 (os.c)

```c
#include <stdio.h>

#if defined(_WIN32)
    #define OS_NAME "Windows"
    #define CLEAR_CMD "cls"
#elif defined(__linux__)
    #define OS_NAME "Linux"
    #define CLEAR_CMD "clear"
#elif defined(__APPLE__)
    #define OS_NAME "macOS"
    #define CLEAR_CMD "clear"
#else
    #define OS_NAME "알 수 없는 운영체제"
    #define CLEAR_CMD ""
#endif

int main(void) {
    printf("이 프로그램은 %s용으로 컴파일되었습니다.\n", OS_NAME);
    printf("화면 지우기 명령어: %s\n", CLEAR_CMD);
    return 0;
}
```

#### 2) 실행 결과 (Linux에서 컴파일한 경우)

```text
이 프로그램은 Linux용으로 컴파일되었습니다.
화면 지우기 명령어: clear
```

#### 3) 소스 코드 설명

- `_WIN32`, `__linux__`, `__APPLE__`는 컴파일러가 운영체제에 맞게 **미리 정의해 두는 매크로**이다.
- `#if defined(매크로)`는 그 매크로가 정의되어 있는지를 검사한다. `#elif`로 운영체제를 차례로 확인하여 해당하는 `OS_NAME`과 `CLEAR_CMD`만 정의한다.
- 같은 소스를 Windows에서 컴파일하면 `Windows`와 `cls`가 출력되므로, 소스를 고치지 않고 여러 운영체제에서 사용할 수 있다.

### 핵심 정리

| 지시자 | 의미 |
|---|---|
| `#if 조건식` | 조건식이 참이면 아래 코드를 컴파일에 포함 |
| `#elif 조건식` | 앞의 조건이 거짓일 때 다음 조건을 검사 (`else if`) |
| `#else` | 위의 조건이 모두 거짓일 때 포함 |
| `#endif` | 조건부 컴파일의 끝 (반드시 필요) |

- `#if`에서는 정수 상수식과 비교·논리 연산자를 사용할 수 있고, 정의되지 않은 매크로는 0으로 계산된다.
- 선택되지 않은 코드는 컴파일에서 제외되므로 실행 파일 크기와 속도에 영향을 주지 않는다.

---

# 실습과제 4

## 1. `#ifdef ~ #endif` 지시자를 사용하는 구체적인 사례를 설명하라.

`#ifdef 매크로`는 **그 매크로가 정의되어 있으면** `#endif`(또는 `#else`)까지의 코드를 컴파일에 포함하는 지시자이다. 값이 아니라 **정의되었는지 여부**만 검사한다. 반대로 `#ifndef`는 정의되어 있지 않을 때 포함한다.

구체적인 사용 사례는 다음과 같다.

- **디버그 모드:** 개발 중에만 변수 값을 확인하는 출력문을 넣고, 완성된 프로그램(릴리스)에서는 빼야 할 때. `#define DEBUG`를 추가하거나 `-DDEBUG` 옵션을 주면 디버그 코드가 켜진다.
- **헤더 파일 중복 방지:** `#ifndef 헤더이름_H`를 이용하는 인클루드 가드 (실습과제 2)
- **기능 사용 여부 선택:** 특정 기능을 포함할지 말지를 매크로 정의 여부로 결정할 때
- **기본값 지정:** 매크로가 정의되지 않은 경우에만 기본값을 정의할 때 (실습과제 3의 `#ifndef LOG_LEVEL`)

## 2. 위 사례에 맞는 예제를 실행해보고 소스 코드를 자세히 설명하시오.

### 디버그 모드에서만 중간 값 출력하기

#### 1) 소스 코드 (debug.c)

```c
#include <stdio.h>

/* 디버그 모드를 켜려면 아래 줄의 주석을 풀거나, 컴파일할 때 -DDEBUG 를 붙인다. */
/* #define DEBUG */

int sum(int n) {
    int s = 0;
    for (int i = 1; i <= n; i++) {
        s += i;
#ifdef DEBUG
        printf("[DEBUG] i = %d, s = %d\n", i, s);
#endif
    }
    return s;
}

int main(void) {
#ifdef DEBUG
    printf("[디버그 모드] 프로그램 시작\n");
#else
    printf("[릴리스 모드] 프로그램 시작\n");
#endif
    printf("1부터 5까지의 합: %d\n", sum(5));
    return 0;
}
```

#### 2) 실행 결과

`DEBUG`를 정의하지 않은 경우 (`gcc debug.c -o debug`)

```text
[릴리스 모드] 프로그램 시작
1부터 5까지의 합: 15
```

`DEBUG`를 정의한 경우 (`gcc -DDEBUG debug.c -o debug`)

```text
[디버그 모드] 프로그램 시작
[DEBUG] i = 1, s = 1
[DEBUG] i = 2, s = 3
[DEBUG] i = 3, s = 6
[DEBUG] i = 4, s = 10
[DEBUG] i = 5, s = 15
1부터 5까지의 합: 15
```

#### 3) 소스 코드 설명

**① DEBUG 매크로**

```c
/* #define DEBUG */
```
- 주석 처리되어 있으므로 기본적으로 `DEBUG`는 정의되지 않은 상태이다. 주석을 풀거나 컴파일 옵션 `-DDEBUG`를 사용하면 정의된다. 값은 필요 없고, 정의되었는지만 중요하다.

**② `sum` 함수 안의 `#ifdef DEBUG`**

```c
#ifdef DEBUG
        printf("[DEBUG] i = %d, s = %d\n", i, s);
#endif
```
- `DEBUG`가 정의된 경우에만 반복할 때마다 `i`와 `s`의 값을 출력하는 문장이 컴파일에 포함된다.
- 정의되지 않으면 이 문장은 전처리 단계에서 삭제된다. 전처리 결과(`gcc -E`)를 보면 `s += i;` 아래가 빈 줄로 바뀌어 있는 것을 확인할 수 있다.

**③ `main` 함수의 `#ifdef ~ #else ~ #endif`**

```c
#ifdef DEBUG
    printf("[디버그 모드] 프로그램 시작\n");
#else
    printf("[릴리스 모드] 프로그램 시작\n");
#endif
```
- `DEBUG`가 정의되어 있으면 위의 출력문이, 정의되어 있지 않으면 `#else` 아래의 출력문이 선택된다. 두 문장 중 하나만 컴파일된다.

**④ 결과 확인**
- `sum(5)`의 값 1+2+3+4+5 = 15는 두 모드에서 같고, 디버그 모드에서만 중간 과정이 추가로 출력된다. 즉 **프로그램의 동작은 그대로 두고 확인용 코드만 켜고 끌 수 있다.**

> Visual Studio에서는 `-D` 옵션 대신 [프로젝트 속성] → [C/C++] → [전처리기] → [전처리기 정의]에 `DEBUG`를 추가하면 같은 효과를 얻을 수 있다.

### 핵심 정리

| 구분 | `#ifdef 매크로` | `#ifndef 매크로` | `#if 조건식` |
|---|---|---|---|
| 검사 내용 | 정의되어 있는가 | 정의되어 있지 않은가 | 식의 값이 참인가 |
| 대표 사용 | 디버그 코드 켜기 | 헤더 가드, 기본값 지정 | 값(숫자) 비교, 여러 조건 |
| 값 사용 | 값은 상관없음 | 값은 상관없음 | 값을 비교할 수 있음 |

**결론:** `#ifdef`는 매크로의 정의 여부로 코드를 포함하거나 제외하는 지시자이며, 디버그용 출력처럼 개발 중에만 필요한 코드를 소스에 남겨 두고 컴파일할 때 켜고 끌 때 유용하다.
