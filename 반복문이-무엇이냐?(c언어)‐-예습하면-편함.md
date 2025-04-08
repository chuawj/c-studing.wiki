# 1,반복문이 뭐이얏?!
- 내가 이해하고 알고 있는 바로는 똑같은 행위를 반복해서 처리하려는 경우에 사용되는것이 바로 반복문이다.이말이야 뭐 예를 들어보자면 printf를 10번 해서 "Hello world"를 출력하려고 할때
```c
#include <stdio.h>

int main(){
   printf("Hello world");
   printf("Hello world");
   printf("Hello world");
   printf("Hello world");
   printf("Hello world");
   printf("Hello world");
   printf("Hello world");
   printf("Hello world");
   printf("Hello world");
   printf("Hello world");
}
```
- 평소에는 printf를 10번 써서 출력 시켜 왔겠지만 반복문을 아는 너는 저딴식으로 쓰면 따귀 맞는거여 알았어?
# 2,반복문 쓰는법(for문)
- 반복문중에 그나마 내 기준에 쉽다고 생각이 드는 for문에 대해 알아보자고 가즈아!!!!
## - for문의 기본 구조->for (초기화; 조건문; 증가 감소식){//...}
- 이게 뭔소리여 초기화는 뭐고 조건문은 뭐고 증가 감소식이 뭔지 몰라서 어리바리 타고 있는 당신들을 위해 설명 들어간다 귀구멍 열엇!!!!
```c
#include <stdio.h>

int main(){
   for(i=0; i<10; i++){
     printf("Hello World")
    }
}
```
-위의 코드를 한번 봐보자고 for의 괄호안에 i라는 이상한 놈이 하나 있지? 그거 변수야 변수,변수가 뭔지는 안다고 치고 넘어갈겨 알아서 공부해와,그리고 옆에 있는게 조건문이야 조건문은 따로 한번도 설명하긴 할거야 대충설명하면 반복문이 끝날지 말지 결정하게 하는 거라고 생각하면 되고 그럼 위의 코드에서는 10번 반복하겠지? i=0부터 시작이니까? 옆에있는 놈이 증가 감소식이야 수업을 집중해서 들었다면 기억하고 있을거라고 믿는다 저거는 i에 +1을 해준다는 거야 한번 반복할때 마다 알았지?
# 3,for 반복문과 break
### -???? 아니 break는 또 뭐야?
-break는 반복문을 중간에 뛰쳐나오고 싶을때, 혹은 반복문을 중간에 멈추고 나오고 싶은경험이 있을때 바로 그 때 사용하는 키워드가 break다 이말이야
## break 사용예제
```c
#include<stdio.h>
 
int main(void)
{
    for (int i = 0; i < 10; ++i)
    {
        // i가 4보다 크면 for 문을 그만 나오너라.
        if (i > 4) break;
 
        printf("%d ", i);
    }
 
    return 0;
}
```
-예제 보면 머리가 띵하지? 내가 알려주지 원래 라면 0 1 2 3 4 5 6 7 8 9가 나와야 겠지만 실행하면 0 1 2 3 4가 나오지렁 왜그러냐면  if (i > 4) break; 이거 때문임 이게 바로 조건문의 대표주자 if지만 여기서는 패스 대충 4가 되면 탈출 이라고 생각하면 됨 
## 4, for 반복문과 continue
### -나도 이건 처음보는거 같어 한번 공부해봐야디
## continue란?
-continue는 반복문이 진행하다가 더 이상 코드를 수행하지 않고 다기 맨 위로 돌려보네 증가 감소식을 진행한후 조건문을 판단해 다시 for문을 진행시키는 것이다 이것이여
```c
#include<stdio.h>
 
int main(void)
{
    // for 반복문 continue 예제
    printf("for 반복문 continue 예제.\n");
    for (int i = 0; i < 10; ++i)
    {
        // i를 2로 나누었을때 나머지가 0이면 continue를 타라.
        if (i % 2 == 0) continue;
 
        printf("%d ", i);
    }
    printf("\n");
 
    return 0;
}
```

- 코드의 흐름을 봐보면 i가 0일때 continue가 되어서 출력이 안되고 i가 1일때는 출력이 되고 i가 2일때 다시 continue에 걸려서 for문으로 올라가게 됩니다.i가 3이 되어서 다시 출력이 되고 계속 반복하면서 출력이된다 이말이야 즉 continue를 사용한다면 반복문 내부에서 중간에 흐름을 변경할수있다는 것이제.

## 3,반복문(while문)
-for도 겨우했는데 젠장!!!!
## while문 이란?
-while문은 조건식이 true일 경우에 계속해서 반복하는 놈이다.조건식에는 비교 또는 논리 연산식이 줄로 오게 되는데 조건식이 false가 되면 반복이 멈추는 놈이지 
### while문의 실행 순서에 대해 알아보자
```
while( ①조건식){
        ㄴ>조건식이 true인경우에만 ②실행문로 감 false인경우는 안감 
       ②실행문
        ㄴ>다시 ①조건식로 반복
     }
```
1. ①조건식을 평가합니다. 평가 결과가 true이면 ②실행문을 실행합니다. 

2, ②실행문이 모두 실행되면 다시 ①조건식으로 되돌아가서 다시 검사합니다. 

3. 만약 ①조건식이 true라면 1,2번 순서를 다시 반복하고 아니면 while문을 종료합니다. 


- 코드도 한번 봐보자
## while문 예제(구구단)
```
#include <stdio.h>
int main(){
	int i=1;
	
	while(i<10){
		int j=1;
		while(j<10){
			printf("%d * %d = %d\n",i,j,i*j);
			j++;	
		}
		i++;
		printf("\n");
	}
}
```
## return에 대해 
-위에 있었던 continue나 break도 while에 쓸수있다 이자슥들아

- return은 break랑 좀 비슷함 적어도 반복문에서는 ㅇㅇ 탈출이냐 종료나의 차이다. 알아둬라
### 예제(return)

```c
#include
int main(){
	while(1){
		printf("while문 실행\n");
		return 0;
	}
	printf("return문은 프로그램을 종료합니다.라는 문구가 찍히기 전에 프로그램이 종료됩니다.");
}
```

## 출력 결과
```
while문 실행 
----------
Process exited after 0.695 seconds with return value 0
```
-딱 보면 "return문은 프로그램을 종료합니다.라는 문구가 찍히기 전에 프로그램이 종료됩니다.이게 안나오고 그냥 정지되지? 이게 뭔뜻이냐면 그냥 종료라는 뜻임 알아두시오

-이게 반복문의 끝이다 한번 훌터 보고 모르는 점이나 궁금한점 카독에 보내면 알려줄게 연락해
