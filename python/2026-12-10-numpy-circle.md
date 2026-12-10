# 2026-12-10 TIL | NumPy로 원 위의 좌표 만들기

## 오늘 한 실습
반지름이 2인 원 위에 점 12개를 같은 간격으로 배치했다. 각도를 먼저 만들고, `cos`와 `sin`으로 계산한 x, y를 한 행에 한 점씩 모았다.

## 겪은 오류와 해결
- `AttributeError: 'NoneType' object has no attribute 'shape'`: `x`와 `y`가 아직 `None`이라 배열의 크기를 확인할 수 없었다. 좌표를 계산한 뒤에 `.shape`를 확인했다.
- `NameError: name 'theta' is not defined`: 각도 배열을 만들기 전에 `np.cos(theta)`를 실행했다. 노트북에서 셀을 순서대로 실행하거나, 아래처럼 한 셀에 모으면 된다.

```python
import numpy as np

r = 2.0
theta = np.linspace(0, 2 * np.pi, 12, endpoint=False)
x = r * np.cos(theta)
y = r * np.sin(theta)
points = np.column_stack((x, y))

print(x.shape, y.shape, points.shape)  # (12,) (12,) (12, 2)
print(points[:3].round(2))           # [2.00, 0.00], [1.73, 1.00], [1.00, 1.73]
print(np.allclose(np.hypot(x, y), r)) # True
```

## 배운 점
- `endpoint=False`를 쓰면 0과 같은 위치인 360°가 중복되지 않는다. NumPy의 삼각함수에는 각도를 라디안으로 넣는다.
- `np.column_stack`은 x와 y를 두 열로 묶는다. `(12, 2)`는 점이 12개이고, 각 점에 좌표가 2개라는 뜻이다.
- 배열 모양이 맞아도 점이 원 위에 있다는 보장은 없다. `np.hypot`으로 원점까지의 거리를 구하고, `np.allclose`로 작은 계산 오차를 허용하면서 모두 반지름과 같은지 확인했다.
