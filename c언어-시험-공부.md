```
#include <stdio.h>
int main()
{
  printf("* * 100\n");
  printf("* * %d\n", 100);
  printf("* * %d %d\n", 100, 200);
  printf("* * %d %g\n", 100, 200.123);
  printf("* * %d %s\n", 100, "200.123");
  printf("* * %c %p\n", 100, "200.123");
  printf("* * %c %s\n", 65, "A");
}
```
C언어에서 printf의 형식 지정자들을 실험한 거예요:

%d: 정수

%g: 실수

%s: 문자열

%c: 문자

%p: 포인터(주소)