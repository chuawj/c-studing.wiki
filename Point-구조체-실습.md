```c
#include <stdio.h>
#include <math.h>

typedef struct {
    float x;
    float y;
} Point;

int getIntersection(Point a1, Point a2, Point b1, Point b2, Point *intersection) {
    float dx1 = a2.x - a1.x;
    float dy1 = a2.y - a1.y;
    float dx2 = b2.x - b1.x;
    float dy2 = b2.y - b1.y;

    float denom = dx1 * dy2 - dy1 * dx2;

    if (fabs(denom) < 1e-6) {
        return -1;
    }

    float dx = b1.x - a1.x;
    float dy = b1.y - a1.y;
    float t = (dx * dy2 - dy * dx2) / denom;
    float u = (dx * dy1 - dy * dx1) / denom;

    if (t < 0 || t > 1 || u < 0 || u > 1)
        return 0;

    intersection->x = a1.x + t * dx1;
    intersection->y = a1.y + t * dy1;
    return 1;
}

int main() {
    Point a1, a2, b1, b2, inter;
    printf("첫 번째 선의 두 점 입력 (x1 y1 x2 y2): ");
    scanf("%f %f %f %f", &a1.x, &a1.y, &a2.x, &a2.y);
    printf("두 번째 선의 두 점 입력 (x1 y1 x2 y2): ");
    scanf("%f %f %f %f", &b1.x, &b1.y, &b2.x, &b2.y);

    FILE *fp = fopen("result.txt", "w");
    if (!fp) {
        printf("파일 열기 실패\n");
        return 1;
    }

    fprintf(fp, "%.2f %.2f %.2f %.2f\n", a1.x, a1.y, a2.x, a2.y);
    fprintf(fp, "%.2f %.2f %.2f %.2f\n", b1.x, b1.y, b2.x, b2.y);

    int res = getIntersection(a1, a2, b1, b2, &inter);
    if (res == 1) {
        fprintf(fp, "%.2f %.2f\n", inter.x, inter.y);
        printf("교점: (%.2f, %.2f)\n", inter.x, inter.y);
    } else if (res == -1) {
        fprintf(fp, "Parallel\n");
        printf("선분들이 평행합니다.\n");
    } else {
        fprintf(fp, "None\n");
        printf("선분끼리 교점 없음\n");
    }

    fclose(fp);
    return 0;
}
```


```c
#include <stdio.h>
```
*   `#include <stdio.h>`: 표준 입출력 라이브러리(Standard Input/Output Library)를 포함합니다. 이 라이브러리는 `printf`(출력), `scanf`(입력), `fopen`(파일 열기), `fclose`(파일 닫기), `fprintf`(파일 출력)와 같은 기본적인 입출력 함수들을 사용하기 위해 필요합니다.

```c
#include <math.h>
```
*   `#include <math.h>`: 수학 함수 라이브러리(Math Library)를 포함합니다. 이 라이브러리는 `fabs`(절댓값)와 같은 수학 함수들을 사용하기 위해 필요합니다. 여기서는 부동 소수점 숫자의 절댓값을 계산하는 데 사용되었습니다.

```c
typedef struct {
    float x;
    float y;
} Point;
```
*   `typedef struct { ... } Point;`: 새로운 데이터 타입 `Point`를 정의합니다. 이 타입은 두 개의 `float` 형 변수 `x`와 `y`를 멤버로 가집니다. `Point` 타입은 2차원 평면 상의 한 점을 나타내기 위해 사용됩니다.

```c
int getIntersection(Point a1, Point a2, Point b1, Point b2, Point *intersection) {
```
*   `int getIntersection(...)`: `getIntersection`이라는 이름의 함수를 정의합니다. 이 함수는 정수(`int`) 값을 반환합니다.
    *   `Point a1, Point a2`: 첫 번째 선분의 시작점과 끝점을 `Point` 타입으로 인자로 받습니다.
    *   `Point b1, Point b2`: 두 번째 선분의 시작점과 끝점을 `Point` 타입으로 인자로 받습니다.
    *   `Point *intersection`: 교점의 좌표를 저장할 `Point` 타입 변수의 포인터를 인자로 받습니다. 함수 내부에서 이 포인터를 통해 교점 값을 변경하게 됩니다.

```c
    float dx1 = a2.x - a1.x;
    float dy1 = a2.y - a1.y;
```
*   `float dx1 = a2.x - a1.x;`: 첫 번째 선분의 x 좌표 변화량(`델타 x`)을 계산하여 `dx1` 변수에 저장합니다.
*   `float dy1 = a2.y - a1.y;`: 첫 번째 선분의 y 좌표 변화량(`델타 y`)을 계산하여 `dy1` 변수에 저장합니다.

```c
    float dx2 = b2.x - b1.x;
    float dy2 = b2.y - b1.y;
```
*   `float dx2 = b2.x - b1.x;`: 두 번째 선분의 x 좌표 변화량을 계산하여 `dx2` 변수에 저장합니다.
*   `float dy2 = b2.y - b1.y;`: 두 번째 선분의 y 좌표 변화량을 계산하여 `dy2` 변수에 저장합니다.

```c
    float denom = dx1 * dy2 - dy1 * dx2;
```
*   `float denom = dx1 * dy2 - dy1 * dx2;`: 두 선분의 방향 벡터로 이루어진 행렬식의 값을 계산합니다. 이 값은 두 선분의 기울기가 같은지(즉, 평행한지) 여부를 판단하는 데 사용됩니다.

```c
    if (fabs(denom) < 1e-6) {
        return -1;
    }
```
*   `if (fabs(denom) < 1e-6)`: 계산된 `denom` 값의 절댓값(`fabs`)이 아주 작은 값(여기서는 `1e-6`, 즉 0.000001)보다 작으면, 두 선분은 거의 평행하다고 판단합니다. 부동 소수점 계산의 오차를 감안하여 완전히 0인지 확인하는 대신 작은 값과의 비교를 사용합니다.
*   `return -1;`: 선분이 평행하면 `-1`을 반환하여 함수를 종료합니다.

```c
    float dx = b1.x - a1.x;
    float dy = b1.y - a1.y;
```
*   `float dx = b1.x - a1.x;`: 첫 번째 선분의 시작점 `a1`에서 두 번째 선분의 시작점 `b1`까지의 x 좌표 차이를 계산합니다.
*   `float dy = b1.y - a1.y;`: 첫 번째 선분의 시작점 `a1`에서 두 번째 선분의 시작점 `b1`까지의 y 좌표 차이를 계산합니다.

```c
    float t = (dx * dy2 - dy * dx2) / denom;
    float u = (dx * dy1 - dy * dx1) / denom;
```
*   `float t = (dx * dy2 - dy * dx2) / denom;`: 첫 번째 선분을 따라 이동해야 하는 비율 `t`를 계산합니다. 두 선분의 매개변수 방정식 `P = a1 + t(a2 - a1)`와 `P = b1 + u(b2 - b1)`이 같아지는 지점(교점)에서의 `t` 값을 구하는 공식의 일부입니다.
*   `float u = (dx * dy1 - dy * dx1) / denom;`: 두 번째 선분을 따라 이동해야 하는 비율 `u`를 계산합니다. 위와 유사하게 두 선분의 교점에서의 `u` 값을 구합니다.

```c
    if (t < 0 || t > 1 || u < 0 || u > 1)
        return 0;
```
*   `if (t < 0 || t > 1 || u < 0 || u > 1)`: 계산된 `t`와 `u` 값이 각각 0보다 작거나 1보다 큰지 확인합니다.
    *   `t`와 `u` 값이 0과 1 사이에 있어야만 두 선분이 실제로 **선분의 범위 내에서** 교차하는 것입니다.
    *   만약 `t` 또는 `u` 값이 이 범위를 벗어나면, 두 선분이 연장되었을 때(직선일 때)는 만나지만, 주어진 **선분 자체**는 서로 만나지 않는 경우입니다.
*   `return 0;`: 선분의 범위 밖에서 만나거나 만나지 않으면 `0`을 반환하여 함수를 종료합니다.

```c
    intersection->x = a1.x + t * dx1;
    intersection->y = a1.y + t * dy1;
```
*   `intersection->x = a1.x + t * dx1;`: `t` 값을 사용하여 첫 번째 선분의 시작점 `a1`에서 `t` 비율만큼 이동한 교점의 x 좌표를 계산합니다. 계산된 값을 `intersection` 포인터가 가리키는 구조체의 x 멤버에 저장합니다. (`a1.x + t * (a2.x - a1.x)` 와 같음)
*   `intersection->y = a1.y + t * dy1;`: `t` 값을 사용하여 첫 번째 선분의 시작점 `a1`에서 `t` 비율만큼 이동한 교점의 y 좌표를 계산합니다. 계산된 값을 `intersection` 포인터가 가리키는 구조체의 y 멤버에 저장합니다. (`a1.y + t * (a2.y - a1.y)` 와 같음)

```c
    return 1;
}
```
*   `return 1;`: 교점이 성공적으로 계산되고 선분 범위 내에 있으면 `1`을 반환하여 함수를 종료합니다.
*   `}`: `getIntersection` 함수의 끝을 나타냅니다.

```c
int main() {
```
*   `int main() {`: 프로그램의 시작점인 `main` 함수를 정의합니다. 이 함수는 정수(`int`) 값을 반환합니다.

```c
    Point a1, a2, b1, b2, inter;
```
*   `Point a1, a2, b1, b2, inter;`: `Point` 타입 변수들을 선언합니다.
    *   `a1`, `a2`: 첫 번째 선분의 시작점과 끝점을 저장할 변수.
    *   `b1`, `b2`: 두 번째 선분의 시작점과 끝점을 저장할 변수.
    *   `inter`: 교점의 좌표를 저장할 변수.

```c
    printf("첫 번째 선의 두 점 입력 (x1 y1 x2 y2): ");
```
*   `printf(...)`: 콘솔에 메시지를 출력하여 사용자에게 첫 번째 선분의 두 점 좌표를 입력하도록 안내합니다.

```c
    scanf("%f %f %f %f", &a1.x, &a1.y, &a2.x, &a2.y);
```
*   `scanf(...)`: 사용자로부터 네 개의 부동 소수점 숫자를 입력받아 각각 `a1.x`, `a1.y`, `a2.x`, `a2.y` 변수에 저장합니다. 변수 이름 앞에 `&`는 해당 변수의 메모리 주소를 `scanf` 함수에 전달하여 입력값을 저장할 수 있도록 합니다.

```c
    printf("두 번째 선의 두 점 입력 (x1 y1 x2 y2): ");
```
*   `printf(...)`: 콘솔에 메시지를 출력하여 사용자에게 두 번째 선분의 두 점 좌표를 입력하도록 안내합니다.

```c
    scanf("%f %f %f %f", &b1.x, &b1.y, &b2.x, &b2.y);
```
*   `scanf(...)`: 사용자로부터 네 개의 부동 소수점 숫자를 입력받아 각각 `b1.x`, `b1.y`, `b2.x`, `b2.y` 변수에 저장합니다.

```c
    FILE *fp = fopen("result.txt", "w");
```
*   `FILE *fp = fopen("result.txt", "w");`: "result.txt" 파일을 열고 파일 포인터 `fp`에 저장합니다. 두 번째 인자인 `"w"`는 파일을 쓰기 모드(write mode)로 연다는 것을 의미합니다. 파일이 이미 존재하면 내용을 지우고 새로 씁니다. 존재하지 않으면 파일을 새로 생성합니다.

```c
    if (!fp) {
        printf("파일 열기 실패\n");
        return 1;
    }
```
*   `if (!fp)`: `fopen` 함수 호출 결과가 `NULL` (또는 0)이면 파일을 여는 데 실패했다는 의미입니다. `!fp`는 `fp`가 `NULL`일 때 참이 됩니다.
*   `printf("파일 열기 실패\n");`: 파일 열기에 실패했을 경우 콘솔에 오류 메시지를 출력합니다.
*   `return 1;`: 파일 열기 실패를 나타내기 위해 `1`을 반환하며 프로그램을 종료합니다. (일반적으로 `0`은 성공, `0`이 아닌 값은 실패를 나타냅니다.)

```c
    fprintf(fp, "%.2f %.2f %.2f %.2f\n", a1.x, a1.y, a2.x, a2.y);
```
*   `fprintf(fp, ...)`: `fp`가 가리키는 파일(`result.txt`)에 데이터를 출력합니다.
    *   `"%.2f %.2f %.2f %.2f\n"`: 출력 형식 지정자입니다. 네 개의 부동 소수점 숫자를 소수점 둘째 자리까지(`%.2f`) 출력하고, 공백으로 구분하며, 마지막에 줄 바꿈 문자(`\n`)를 추가합니다.
    *   `a1.x, a1.y, a2.x, a2.y`: 첫 번째 선분의 좌표 값들입니다.

```c
    fprintf(fp, "%.2f %.2f %.2f %.2f\n", b1.x, b1.y, b2.x, b2.y);
```
*   `fprintf(fp, ...)`: `result.txt` 파일에 두 번째 선분의 좌표 값들을 위와 동일한 형식으로 출력합니다.

```c
    int res = getIntersection(a1, a2, b1, b2, &inter);
```
*   `int res = getIntersection(...)`: `getIntersection` 함수를 호출하여 두 선분의 교차 여부와 교점 좌표를 계산합니다.
    *   `a1, a2, b1, b2`: 함수의 인자로 선분들의 시작점과 끝점 변수들을 값으로 전달합니다.
    *   `&inter`: 교점 좌표를 저장할 `inter` 변수의 주소를 포인터로 전달합니다. 함수 내부에서 이 주소를 이용해 `inter` 변수에 값을 저장하게 됩니다.
    *   함수의 반환 값(`1`, `0`, `-1`)을 `res` 변수에 저장합니다.

```c
    if (res == 1) {
        fprintf(fp, "%.2f %.2f\n", inter.x, inter.y);
        printf("교점: (%.2f, %.2f)\n", inter.x, inter.y);
    } else if (res == -1) {
        fprintf(fp, "Parallel\n");
        printf("선분들이 평행합니다.\n");
    } else { // res == 0
        fprintf(fp, "None\n");
        printf("선분끼리 교점 없음\n");
    }
```
*   `if (res == 1) { ... }`: `res` 값이 `1` (교차)이면 실행되는 블록입니다.
    *   `fprintf(fp, "%.2f %.2f\n", inter.x, inter.y);`: 계산된 교점(`inter`)의 x, y 좌표를 `result.txt` 파일에 소수점 둘째 자리까지 출력합니다.
    *   `printf("교점: (%.2f, %.2f)\n", inter.x, inter.y);`: 계산된 교점의 x, y 좌표를 콘솔에 출력합니다.
*   `else if (res == -1) { ... }`: `res` 값이 `-1` (평행)이면 실행되는 블록입니다.
    *   `fprintf(fp, "Parallel\n");`: `result.txt` 파일에 "Parallel" 문자열을 출력합니다.
    *   `printf("선분들이 평행합니다.\n");`: 콘솔에 "선분들이 평행합니다." 메시지를 출력합니다.
*   `else { ... }`: 위 조건들에 해당하지 않으면 (`res` 값이 `0`, 교점 없음) 실행되는 블록입니다.
    *   `fprintf(fp, "None\n");`: `result.txt` 파일에 "None" 문자열을 출력합니다.
    *   `printf("선분끼리 교점 없음\n");`: 콘솔에 "선분끼리 교점 없음" 메시지를 출력합니다.

```c
    fclose(fp);
```
*   `fclose(fp);`: `fopen`으로 열었던 파일 `fp`를 닫습니다. 이는 파일에 쓰여진 내용이 실제로 디스크에 저장되도록 하고 시스템 자원을 해제하는 중요한 과정입니다.

```c
    return 0;
}
```
*   `return 0;`: `main` 함수의 실행이 성공적으로 완료되었음을 나타내기 위해 `0`을 반환하며 프로그램을 종료합니다.
*   `}`: `main` 함수의 끝을 나타냅니다.

***

```py
import matplotlib.pyplot as plt

# 파일에서 좌표 읽기
with open("result.txt", "r") as f:
    lines = f.readlines()

# 선분 좌표 파싱
a1x, a1y, a2x, a2y = map(float, lines[0].split())
b1x, b1y, b2x, b2y = map(float, lines[1].split())

# 교점 확인
intersection = None
is_parallel = False
line2 = lines[2].strip()
if line2 == "Parallel":
    is_parallel = True
elif line2 != "None":
    ix, iy = map(float, line2.split())
    intersection = (ix, iy)

# 시각화
plt.axhline(0, color='black', linewidth=1)  # x축
plt.axvline(0, color='black', linewidth=1)  # y축

# 선분 그리기
plt.plot([a1x, a2x], [a1y, a2y], 'r-', label="Line 1")
plt.plot([b1x, b2x], [b1y, b2y], 'b-', label="Line 2")

# 교점 표시
if intersection:
    plt.plot(ix, iy, 'ko', label='Intersection')
    plt.annotate(f"({ix:.2f}, {iy:.2f})", (ix, iy), textcoords="offset points", xytext=(10,10))
elif is_parallel:
    plt.text(0.5, 0.95, "Lines are Parallel", ha='center', va='center', 
             transform=plt.gca().transAxes, fontsize=14, color='purple')

# 그래프 범위 자동 설정 + 여유 여백 추가
all_x = [a1x, a2x, b1x, b2x]
all_y = [a1y, a2y, b1y, b2y]
if intersection:
    all_x.append(ix)
    all_y.append(iy)

padding = 1
x_min, x_max = min(all_x) - padding, max(all_x) + padding
y_min, y_max = min(all_y) - padding, max(all_y) + padding
plt.xlim(x_min, x_max)
plt.ylim(y_min, y_max)

# 그래프 설정
plt.grid(True, which='both', linestyle='--', linewidth=0.5)
plt.legend()
plt.gca().set_aspect('equal', adjustable='box')
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Intersection of Two Lines (Quadrant View)")
plt.show()
```

```python
import matplotlib.pyplot as plt
```
*   `import matplotlib.pyplot as plt`: 그래프 그리는 데 필요한 matplotlib 라이브러리를 불러옵니다.

```python
# 파일에서 좌표 읽기
with open("result.txt", "r") as f:
    lines = f.readlines()
```
*   `# 파일에서 좌표 읽기`: 파일 읽기 시작을 알리는 주석입니다.
*   `with open("result.txt", "r") as f:`: "result.txt" 파일을 읽기 모드로 열고 `f`로 사용합니다.
*   `lines = f.readlines()`: 파일의 모든 줄을 읽어와서 `lines` 리스트에 저장합니다.

```python
# 선분 좌표 파싱
a1x, a1y, a2x, a2y = map(float, lines[0].split())
b1x, b1y, b2x, b2y = map(float, lines[1].split())
```
*   `# 선분 좌표 파싱`: 선분 좌표를 처리하는 부분 주석입니다.
*   `a1x, ... = map(float, lines[0].split())`: 첫 번째 줄에서 첫 번째 선분의 두 점 좌표를 읽어 실수로 변환하여 변수에 저장합니다.
*   `b1x, ... = map(float, lines[1].split())`: 두 번째 줄에서 두 번째 선분의 두 점 좌표를 읽어 실수로 변환하여 변수에 저장합니다.

```python
# 교점 확인
intersection = None
is_parallel = False
line2 = lines[2].strip()
if line2 == "Parallel":
    is_parallel = True
elif line2 != "None":
    ix, iy = map(float, line2.split())
    intersection = (ix, iy)
```
*   `# 교점 확인`: 교점 정보를 확인하는 부분 주석입니다.
*   `intersection = None`: 교점 변수를 초기화합니다.
*   `is_parallel = False`: 평행 여부 변수를 초기화합니다.
*   `line2 = lines[2].strip()`: 세 번째 줄(교점 정보)을 읽어와 공백을 제거합니다.
*   `if line2 == "Parallel":`: 세 번째 줄이 "Parallel"인지 확인합니다.
*   `is_parallel = True`: 평행하면 `is_parallel`을 `True`로 설정합니다.
*   `elif line2 != "None":`: "Parallel"이 아니고 "None"이 아닌 경우 (교점 좌표가 있는 경우)를 확인합니다.
*   `ix, iy = map(float, line2.split())`: 세 번째 줄에서 교점 좌표를 읽어 실수로 변환하여 변수에 저장합니다.
*   `intersection = (ix, iy)`: 교점 좌표를 `intersection` 변수에 튜플로 저장합니다.

```python
# 시각화
plt.axhline(0, color='black', linewidth=1)  # x축
plt.axvline(0, color='black', linewidth=1)  # y축
```
*   `# 시각화`: 그래프 그리기 시작 주석입니다.
*   `plt.axhline(...)`: x축 역할을 하는 가로선을 그립니다.
*   `plt.axvline(...)`: y축 역할을 하는 세로선을 그립니다.

```python
# 선분 그리기
plt.plot([a1x, a2x], [a1y, a2y], 'r-', label="Line 1")
plt.plot([b1x, b2x], [b1y, b2y], 'b-', label="Line 2")
```
*   `# 선분 그리기`: 선분을 그리는 부분 주석입니다.
*   `plt.plot(..., 'r-', ...)`: 첫 번째 선분을 빨간색 실선으로 그립니다.
*   `plt.plot(..., 'b-', ...)`: 두 번째 선분을 파란색 실선으로 그립니다.

```python
# 교점 표시
if intersection:
    plt.plot(ix, iy, 'ko', label='Intersection')
    plt.annotate(f"({ix:.2f}, {iy:.2f})", (ix, iy), textcoords="offset points", xytext=(10,10))
elif is_parallel:
    plt.text(0.5, 0.95, "Lines are Parallel", ha='center', va='center',
             transform=plt.gca().transAxes, fontsize=14, color='purple')
```
*   `# 교점 표시`: 교점 또는 상태를 표시하는 부분 주석입니다.
*   `if intersection:`: 교점이 존재하면 다음을 실행합니다.
*   `plt.plot(ix, iy, 'ko', ...)`: 교점을 검정색 원으로 표시합니다.
*   `plt.annotate(...)`: 교점 위치에 좌표 텍스트를 추가합니다.
*   `elif is_parallel:`: 선분이 평행하면 다음을 실행합니다.
*   `plt.text(...)`: 그래프 상단 중앙에 "Lines are Parallel" 텍스트를 표시합니다.

```python
# 그래프 범위 자동 설정 + 여유 여백 추가
all_x = [a1x, a2x, b1x, b2x]
all_y = [a1y, a2y, b1y, b2y]
if intersection:
    all_x.append(ix)
    all_y.append(iy)

padding = 1
x_min, x_max = min(all_x) - padding, max(all_x) + padding
y_min, y_max = min(all_y) - padding, max(all_y) + padding
plt.xlim(x_min, x_max)
plt.ylim(y_min, y_max)
```
*   `# 그래프 범위 자동 설정 ...`: 그래프 축 범위를 설정하는 부분 주석입니다.
*   `all_x = [...]`: 모든 점의 x 좌표를 리스트로 만듭니다.
*   `all_y = [...]`: 모든 점의 y 좌표를 리스트로 만듭니다.
*   `if intersection:`: 교점이 있으면 리스트에 교점 좌표를 추가합니다.
*   `padding = 1`: 여백 크기를 설정합니다.
*   `x_min, x_max = ...`: x축 최소/최대 범위를 계산합니다.
*   `y_min, y_max = ...`: y축 최소/최대 범위를 계산합니다.
*   `plt.xlim(...)`: 계산된 값으로 x축 범위를 설정합니다.
*   `plt.ylim(...)`: 계산된 값으로 y축 범위를 설정합니다.

```python
# 그래프 설정
plt.grid(True, which='both', linestyle='--', linewidth=0.5)
plt.legend()
plt.gca().set_aspect('equal', adjustable='box')
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Intersection of Two Lines (Quadrant View)")
plt.show()
```
*   `# 그래프 설정`: 그래프의 추가 설정을 하는 부분 주석입니다.
*   `plt.grid(...)`: 그래프에 격자를 표시합니다.
*   `plt.legend()`: 범례를 표시합니다.
*   `plt.gca().set_aspect(...)`: x, y 축의 스케일을 같게 설정합니다.
*   `plt.xlabel(...)`: x축 라벨을 설정합니다.
*   `plt.ylabel(...)`: y축 라벨을 설정합니다.
*   `plt.title(...)`: 그래프 제목을 설정합니다.
*   `plt.show()`: 최종 그래프를 화면에 보여줍니다.
