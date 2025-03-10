C 언어의 주요 문법을 간단히 정리해 드리겠습니다. C 언어는 구조적이고 절차적 언어로, 대부분의 다른 프로그래밍 언어의 기초가 되는 문법을 가지고 있습니다. 아래는 C 언어의 주요 문법 요소들입니다:

### 1. **주석 (Comment)**
- **한 줄 주석**: `//` 뒤에 오는 내용은 한 줄 주석입니다.
- **여러 줄 주석**: `/*`로 시작하고 `*/`로 끝나는 구간은 여러 줄 주석입니다.
```c
// 이건 한 줄 주석
/*
  이것은 여러 줄 주석입니다.
  여러 줄을 쓸 수 있습니다.
*/
```

### 2. **변수 선언 (Variable Declaration)**
- C 언어에서 변수를 사용하기 전에 반드시 선언해야 합니다.
```c
int age;     // 정수형 변수 선언
float height; // 실수형 변수 선언
char grade;  // 문자형 변수 선언
```

### 3. **데이터 타입 (Data Types)**
- `int` : 정수형
- `float` : 실수형 (단정도)
- `double` : 실수형 (배정도)
- `char` : 문자형
- `void` : 반환값이 없는 함수에서 사용

### 4. **연산자 (Operators)**
- **산술 연산자**: `+`, `-`, `*`, `/`, `%` (덧셈, 뺄셈, 곱셈, 나눗셈, 나머지)
- **비교 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`
- **논리 연산자**: `&&` (AND), `||` (OR), `!` (NOT)
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`

### 5. **제어문 (Control Statements)**

#### 조건문 (if, if-else, switch)
```c
if (x > 10) {
    printf("x는 10보다 큽니다.\n");
} else {
    printf("x는 10 이하입니다.\n");
}

switch (x) {
    case 1:
        printf("x는 1입니다.\n");
        break;
    case 2:
        printf("x는 2입니다.\n");
        break;
    default:
        printf("x는 1 또는 2가 아닙니다.\n");
}
```

#### 반복문 (for, while, do-while)
```c
// for문 예시
for (int i = 0; i < 5; i++) {
    printf("%d ", i);
}

// while문 예시
int i = 0;
while (i < 5) {
    printf("%d ", i);
    i++;
}

// do-while문 예시
int j = 0;
do {
    printf("%d ", j);
    j++;
} while (j < 5);
```

### 6. **배열 (Array)**
- C 언어에서 배열은 동일한 데이터 타입의 변수들을 연속적으로 저장할 수 있는 자료형입니다.
```c
int arr[5] = {1, 2, 3, 4, 5};  // 정수형 배열
printf("%d", arr[2]);  // 배열의 3번째 요소 출력
```

### 7. **포인터 (Pointer)**
- 포인터는 다른 변수의 메모리 주소를 저장하는 변수입니다.
```c
int x = 10;
int *ptr = &x;  // ptr은 x의 메모리 주소를 가리킴
printf("%d", *ptr);  // ptr이 가리키는 값 (x의 값)을 출력
```

### 8. **함수 (Function)**
- C 언어에서 함수는 특정 작업을 수행하는 코드 블록입니다.
```c
#include <stdio.h>

void greet() {
    printf("Hello, World!\n");
}

int add(int a, int b) {
    return a + b;
}

int main() {
    greet();  // greet 함수 호출
    int result = add(3, 5);  // add 함수 호출
    printf("결과: %d\n", result);
    return 0;
}
```

### 9. **구조체 (Struct)**
- 구조체는 서로 다른 데이터 타입을 묶어서 하나의 단위로 만들 수 있는 사용자 정의 자료형입니다.
```c
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p1 = {"John", 30};
    printf("%s, %d\n", p1.name, p1.age);
    return 0;
}
```

### 10. **파일 입출력 (File I/O)**
- 파일을 열고, 읽고, 쓰는 작업을 할 수 있습니다.
```c
#include <stdio.h>

int main() {
    FILE *file = fopen("test.txt", "w");  // 파일 열기 (쓰기 모드)
    if (file != NULL) {
        fprintf(file, "Hello, File!\n");  // 파일에 쓰기
        fclose(file);  // 파일 닫기
    }
    return 0;
}
```

### 11. **메모리 할당 (Dynamic Memory Allocation)**
- 동적 메모리 할당은 `malloc`, `calloc`, `free` 등을 사용하여 런타임에 메모리를 동적으로 할당할 수 있습니다.
```c
#include <stdlib.h>

int main() {
    int *arr = (int *)malloc(5 * sizeof(int));  // 메모리 할당
    if (arr != NULL) {
        arr[0] = 10;  // 배열에 값 저장
        free(arr);     // 메모리 해제
    }
    return 0;
}
```

### 12. **헤더 파일 (Header Files)**
- C 언어에서 외부 라이브러리나 기능을 사용하려면 `#include` 지시어를 통해 헤더 파일을 포함시켜야 합니다.
```c
#include <stdio.h>  // 표준 입력/출력 함수 사용
#include <stdlib.h> // 표준 라이브러리 함수 사용
```

이 외에도 C 언어에는 다양한 기능과 문법이 있지만, 위에 나열된 것들이 가장 기본적이고 중요한 문법입니다. C 언어를 잘 이해하고 사용하기 위해서는 이들 기본적인 문법을 숙지하는 것이 중요합니다.