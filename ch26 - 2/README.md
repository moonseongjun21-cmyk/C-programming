# 실습과제1

매크로 함수를 왜 사용해야 하는지 설명하라.

매크로 함수는 일반 함수에 비해 실행속도가 빠르다.

자료형에 따라서 별도로 함수를 정의하지 않아도 된다.

매크로 함수를 동시에 사용한 예제를 인터넷에서 찾아서 실행해보고 소스코드를 자세히 설명하라.
```
#include <stdio.h>

#define MIN(a, b) (((a) < (b)) ? (a) : (b))
#define MAX(a, b) (((a) > (b)) ? (a) : (b))

int main(void)
{
    int x = 10;
    int y = 20;
    int z = 15;

    int minimum = MIN(MIN(x, y), z);
    int maximum = MAX(MAX(x, y), z);

    printf("최솟값 : %d\n", minimum);
    printf("최댓값 : %d\n", maximum);

    return 0;
}
```
# 실습과제2

헤더파일의 중복 포함문제 왜 발생하는지 설명하라.

헤더파일 안에서 또 다른 헤더파일을 include할 수 있다.

헤더파일의 중복 포함을 방지하는 방법을 설명하라.

ifndef ~endif를 사용한다.

# 실습과제3

#if ~#elif~ #endif 지시자를 사용하는 구체적인 사례를 설명하라.

디버그(Debug) 버전과 릴리즈(Release) 버전 구분

운영체제별 코드 선택

기능별 프로그램 버전 구분

프로그램 난이도 선택

하드웨어 환경에 따른 코드 선택

위 사례에 맞는 예제를 인터넷에서 찾아서 실행해보고 소스코드를 자세히 설명하라.

프로그램 난이도 선택
```
#include <stdio.h>

#define LEVEL 2

int main(void)
{
#if LEVEL == 1
    printf("쉬운 난이도입니다.\n");

#elif LEVEL == 2
    printf("보통 난이도입니다.\n");

#elif LEVEL == 3
    printf("어려운 난이도입니다.\n");

#else
    printf("난이도 설정 오류!\n");

#endif

    return 0;
}
```

# 실습과제4

#ifdef ~ #endif 지시자를 사용하는 구체적인 사례를 설명하라.

디버그(Debug) 메시지 출력

운영체제별 코드 작성

테스트용 코드 삽입

특정 기능 활성화/비활성화

헤더 파일 중복 포함 방지

위 사례에 맞는 예제를 인터넷에서 찾아서 실행해보고 소스코드를 자세히 설명하라.

디버그(Debug) 메시지 출력
```
#include <stdio.h>

#define DEBUG

int main(void)
{
    int total = 0;

#ifdef DEBUG
    printf("디버그 모드가 활성화되었습니다.\n");
#endif

    for (int i = 1; i <= 5; i++)
    {
        total += i;

#ifdef DEBUG
        printf("i = %d, total = %d\n", i, total);
#endif
    }

    printf("합계 = %d\n", total);

    return 0;
}
```











