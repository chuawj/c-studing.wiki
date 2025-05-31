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