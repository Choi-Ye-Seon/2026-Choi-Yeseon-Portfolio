# [AI헬스케어 CV] Python Day6. 변수의 범위 연습 문제 10개

> 📅 2026년 12월 30일 (수)
> 📚 AI헬스케어 기반 Computer Vision 과정 - 연습 문제
> 🏷️ 범위: LEGB 규칙, 전역 변수 변경, 내장 함수 이름 덮어쓰기

## 👀 푸는 방법

1. 코드를 **실행하지 않고** 눈으로 읽으며 답을 먼저 적는다.
2. Colab에서 직접 실행해 내 답과 비교한다. 문제마다 **런타임을 다시 시작**하면 앞 문제의 변수가 남지 않는다.
3. 맨 아래 "정답과 해설"에서 이유를 확인한다.

| 난이도 | 문제 |
|---|---|
| ⭐ 기본 | 1 ~ 4번 |
| ⭐⭐ 응용 | 5 ~ 8번 |
| ⭐⭐⭐ 종합 | 9 ~ 10번 |

---

## 문제 1. 같은 이름, 다른 변수 ⭐

출력되는 두 줄을 순서대로 적어 보자.

```python
status = "대기"

def examine():
    status = "진료 중"
    print(status)

examine()  # 진료 중 | 지역변수
print(status)  # 대기 (함수 밖의 출력문)
```

---

## 문제 2. 함수 밖에서 불러 보기 ⭐

아래 코드는 어떻게 될까? 오류가 난다면 **몇 번째 줄**에서 **어떤 오류**가 나는지 적어 보자.

```python
def measure():
    temp = 38.2
    print("측정 완료")

measure()
print(temp)
```
NameError: name 'temp' is not defined 발생
temp 변수가 measure()에서만 정의된 지역변수이기 때문에 
print(temp)는 measure()안으로 들어가지 못함

---

## 문제 3. L, E, G, B 중 어디일까? ⭐

`inner()` 안의 `print()` 줄에서 쓰인 이름들이 각각 어느 범위에서 찾아지는지 표를 채워 보자.

```python
limit = 38.0

def outer():
    name = "이영희"

    def inner():
        temps = [37.5, 38.4]
        print(name, max(temps), limit)

    inner()

outer()
```

| 이름 | 범위 (L / E / G / B) |
|---|---|
| `temps` | L | 지역변수
| `name` | E | inner()를 감싸는 outer() 안에서 만들었다.
| `limit` | G | 전역변수
| `max` | B | 내장함수

---

## 문제 4. 세 겹의 이름 ⭐

(1) 출력되는 세 줄을 순서대로 적어 보자. 
검사실
진료실
로비

(2) 맨 아래에 `inner()`를 한 줄 추가하면 어떻게 될까?
NameError: name 'inner' is not defined 발생
밖에서 안으로 들어갈 수 없음.

```python
room = "로비"

def outer():
    room = "진료실"

    def inner():
        room = "검사실"
        print(room)

    inner()
    print(room)

outer()
print(room)
```

---

## 문제 5. 매개변수는 어느 범위일까? ⭐⭐

출력되는 두 줄을 순서대로 적어 보자.
200 (double_dose()는 전역변수 dose=100을 가져올 수 있음)
100 (전역변수의 100)

```python
dose = 100

def double_dose(dose):
    dose = dose * 2
    return dose

print(double_dose(dose))
print(dose)
```

---

## 문제 6. 한 줄 차이 ⭐⭐

A와 B는 `total = 0` 한 줄만 다르다. 각각 어떻게 될까? 그 이유도 적어 보자.

```python
# A
total = 10

def show():
    print(total)

show()
```

```python
# B
total = 10

def show():
    print(total)
    total = 0

show()
```

---

## 문제 7. global 없이 고치기 ⭐⭐

환자가 올 때마다 대기 인원을 1명 늘리려고 했는데 오류가 난다. **`global`을 쓰지 않고** `2`가 출력되도록 고쳐 보자.

```python
waiting = 0

def add_patient():
    waiting = waiting + 1

add_patient()
add_patient()
print(waiting)
```

---

## 문제 8. 범인은 몇 번째 줄? ⭐⭐

혈당 평균을 구하려고 한다.

(1) 오류가 나는 줄은 어디이고, 어떤 오류일까?
(2) 오류의 **진짜 원인**이 되는 줄은 어디일까?
(3) 코드를 고쳐 보자.

```python
glucose = [90, 110, 130]

sum = 0
for g in glucose:
    sum = sum + g
print(sum)

average = sum(glucose) / len(glucose)
print(average)
```

---

## 문제 9. del을 두 번 하면? ⭐⭐⭐

①, ②, ③에서 각각 어떤 일이 일어날까? 출력값이나 오류 이름을 적어 보자.

```python
len = 5
print(len)         # ①

del len
print(len("폐렴"))  # ②

del len            # ③
```

---

## 문제 10. 종합: 버그 찾아 고치기 ⭐⭐⭐

체온 목록에서 최고 체온을 찾고, 발열 환자 수를 세는 코드다. 변수의 범위와 관련된 **문제점 두 가지**를 찾고, `global` 없이 고쳐서 아래처럼 출력되게 해 보자.

```python
temps = [36.5, 38.2, 37.0, 38.9]
fever_count = 0
max = 0

def count_fever(values):
    for v in values:
        if v >= 38.0:
            fever_count += 1

count_fever(temps)
print("최고 체온:", max(temps))
print("발열 환자 수:", fever_count)
```

원하는 출력:

```text
최고 체온: 38.9
발열 환자 수: 2
```

---

## 🛑 여기서 멈추기

아래부터는 정답이다. 10문제를 다 풀어 본 뒤에 내려간다.

---

## 정답과 해설

### 정답 1

```text
진료 중
대기
```

함수 안의 `status = "진료 중"`은 전역 변수를 바꾼 것이 아니라 **같은 이름의 지역 변수를 새로 만든 것**이다. 그래서 함수가 끝난 뒤에도 전역 변수는 "대기" 그대로다.

### 정답 2

```text
측정 완료
NameError: name 'temp' is not defined
```

6번째 줄 `print(temp)`에서 `NameError`가 난다. `temp`는 `measure()` 안의 지역 변수라서 밖에서는 보이지 않는다. 앞에서 `measure()`는 정상으로 실행되므로 "측정 완료"는 출력된다.

### 정답 3

| 이름 | 범위 | 이유 |
|---|---|---|
| `temps` | L | `inner()` 안에서 만들었다. |
| `name` | E | `inner()`를 감싸는 `outer()` 안에서 만들었다. |
| `limit` | G | 모든 함수의 밖에서 만들었다. |
| `max` | B | 직접 만든 적이 없는 내장 함수다. |

실행하면 다음과 같이 나온다.

```text
이영희 38.4 38.0
```

### 정답 4

(1)

```text
검사실
진료실
로비
```

`print(room)`마다 **자기가 있는 곳에서 가장 가까운** `room`을 찾는다. 이름은 같지만 서로 다른 변수 세 개다.

(2) 세 줄이 출력된 뒤 `NameError: name 'inner' is not defined`가 난다. `inner`는 `outer()` 안에서 정의한 **지역 이름**이라서 밖에서는 부를 수 없다.

### 정답 5

```text
200
100
```

**매개변수도 지역 변수다.** 전역 변수 `dose`의 값 100이 매개변수 `dose`로 전달되고, 함수 안에서는 매개변수만 바뀐다. 전역 변수도 바꾸고 싶다면 `dose = double_dose(dose)`처럼 돌려받은 값을 다시 담아야 한다.

### 정답 6

A는 `10`이 출력된다. 함수 안에 `total`이 없으니 전역 변수를 읽는다.

B는 `print(total)`에서 오류가 난다.

```text
UnboundLocalError: cannot access local variable 'total' where it is not associated with a value
```

함수 안 **어디든** `total = ...`이 있으면 `total`은 **그 함수 전체에서** 지역 변수가 된다. 값을 넣는 줄이 `print()`보다 아래에 있어도 마찬가지다. 그래서 전역 변수의 10을 읽지 않고, 아직 값이 없는 지역 변수를 읽으려다 오류가 난다.

### 정답 7

매개변수로 받고 `return`으로 돌려준 뒤, 그 값을 다시 `waiting`에 담는다.

```python
waiting = 0

def add_patient(waiting):
    return waiting + 1

waiting = add_patient(waiting)
waiting = add_patient(waiting)
print(waiting)
```

```text
2
```

`add_patient(waiting)`만 쓰고 결과를 담지 않으면 전역 변수는 0 그대로다.

### 정답 8

(1) `average = sum(glucose) / len(glucose)` 줄에서 오류가 난다. 그 전에 `print(sum)`은 정상으로 실행된다.

```text
330
TypeError: 'int' object is not callable
```

(2) 진짜 원인은 `sum = 0`이다. 이 줄에서는 오류가 나지 않지만, 이때부터 전역 변수 `sum`이 내장 함수 `sum()`을 가린다.

(3) 변수 이름을 `total`처럼 내장 함수와 겹치지 않게 바꾼다.

```python
glucose = [90, 110, 130]

total = 0
for g in glucose:
    total = total + g
print(total)

average = sum(glucose) / len(glucose)
print(average)
```

```text
330
110.0
```

Colab에서는 코드를 고쳐도 앞서 만든 `sum` 변수가 남아 있다. `del sum`을 한 번 실행하거나 런타임을 다시 시작해야 한다.

### 정답 9

```text
5
2
NameError: name 'len' is not defined
```

- ① 전역 변수 `len`의 값 5가 출력된다.
- ② `del len`으로 전역 변수를 지웠으므로 내장 함수 `len()`이 다시 보인다. "폐렴"은 두 글자라서 2다.
- ③ 지울 **전역 변수 `len`이 이미 없어서** `NameError`가 난다. `del`은 내장 함수까지 찾아가 지우지 않는다. 오류가 나도 내장 함수 `len()`은 그대로 쓸 수 있다.

### 정답 10

1. `fever_count += 1`은 `fever_count = fever_count + 1`과 같다. 함수 안에서 값을 넣으므로 지역 변수로 판단되어 `UnboundLocalError`가 난다.
2. `max = 0`이 내장 함수 `max()`를 가린다. 1번만 고치면 `max(temps)`에서 `TypeError`가 난다.

```python
temps = [36.5, 38.2, 37.0, 38.9]

def count_fever(values):
    count = 0  # 지역 변수로 새로 만든다
    for v in values:
        if v >= 38.0:
            count += 1
    return count  # 결과를 돌려준다

fever_count = count_fever(temps)
print("최고 체온:", max(temps))
print("발열 환자 수:", fever_count)
```

```text
최고 체온: 38.9
발열 환자 수: 2
```

`max = 0`은 쓸 곳이 없으므로 지웠다. 함수가 바깥 변수를 건드리지 않고 **받은 값으로 계산해 결과만 돌려주면** 이런 오류가 생기지 않는다.
