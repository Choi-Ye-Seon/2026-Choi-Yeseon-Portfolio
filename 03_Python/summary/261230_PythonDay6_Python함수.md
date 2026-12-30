# [AI헬스케어 CV] Python Day6. Python 함수

> 📅 2026년 12월 30일 (수)
> 📚 AI헬스케어 기반 Computer Vision 과정 - 스터디노트
> 🏷️ 수업명: Python Day6. Python 함수

## 👀 오늘 수업 한눈에 보기

자주 쓰는 코드를 묶어 이름을 붙이는 **함수**를 배웠다. 값을 주고받는 **매개변수와 `return`**, 입력과 출력의 타입을 적어 두는 **타입 힌트**, 변수 이름을 찾는 순서인 **LEGB 규칙**을 익혔다. 이어서 한 줄 함수인 **`lambda`** 문법과 함께 쓰는 `sorted()`, `max()`, `map()`, `filter()`까지 다뤘다.

---

## 1. 함수란?

### 개념

함수는 **자주 쓰는 코드를 하나로 묶어 이름을 붙인 것**이다. 한 번 만들어 두면 이름만 불러서 몇 번이든 다시 쓸 수 있다. `sum()`, `len()`, `max()`처럼 Python이 미리 만들어 둔 함수는 **내장 함수**라고 한다.

### 함수 정의하기

```text
def 함수이름(매개변수):
    실행할 코드
    return 결과
```

| 요소 | 설명 |
|---|---|
| `def` | 함수를 만들 때 쓰는 키워드다. |
| 함수 이름 | 함수를 실행할 때 부르는 이름이다. 변수 이름과 같은 규칙을 따르고, 하는 일이 드러나도록 보통 **동사로 시작**한다. 예: `calculate_bmi`, `classify_bp` |
| 매개변수 | 함수를 실행할 때 전달받은 값을 담아 두는 변수다. 필요 없으면 괄호를 비워 둔다. |
| `return` | 함수가 처리한 결과를 함수 바깥으로 돌려준다. |

`if`문, `for`문과 마찬가지로 **콜론(`:`)과 들여쓰기**가 꼭 필요하다.

> 💡 **def는 함수 선언문일까?** 비슷하다. `def`는 키워드이고, `def`로 시작하는 구문 전체를 **함수 정의문**이라고 부른다. 자바스크립트의 `function` 선언문과 같은 역할이다. 다만 자바스크립트의 함수 선언문은 선언보다 위에서도 부를 수 있지만, Python은 **정의한 뒤에만** 부를 수 있다.

### 함수 호출하기

함수는 정의만 해서는 실행되지 않는다. `함수이름()`으로 **호출해야** 실행된다.

```python
def say_hello():
    print("안녕하세요!")

say_hello()
say_hello()  # 몇 번이든 호출할 수 있다
```

```text
안녕하세요!
안녕하세요!
```

### 아직 내용을 정하지 못했다면 pass

함수 본문을 비워 두면 오류가 난다. `pass`는 **아무 일도 하지 않고 자리만 채우는** 키워드라서, 나중에 구현할 함수의 틀만 먼저 만들어 둘 수 있다.

```python
def predict_disease():
    pass  # 나중에 구현할 예정
```

---

## 2. 매개변수와 인수

### 개념

함수를 호출할 때 넣은 **인수**를 함수의 **매개변수**가 받는다.

| 용어 | 뜻 | 아래 예시에서 |
|---|---|---|
| 매개변수(parameter) | 함수를 **만들 때** 괄호 안에 쓰는 변수 이름. 전달받은 값을 담는다. | `name` |
| 인수(argument) | 함수를 **부를 때** 넣는 실제 값 | `"김철수"` |

```python
def call_patient(name):       # name: 매개변수
    print(f"{name}님, 들어오세요.")

call_patient("김철수")        # "김철수": 인수
```

```text
김철수님, 들어오세요.
```

---

## 3. return: 결과 돌려주기

### print와 return의 차이

| 구분 | `print()` | `return` |
|---|---|---|
| 하는 일 | 값을 화면에 보여 주기만 한다. | 결과를 **호출한 곳으로 돌려준다.** |
| 결과를 변수에 저장 | ❌ | ✅ |
| 결과를 다른 계산에 사용 | ❌ | ✅ |

```python
def add_print(a, b):
    print(a + b)      # 화면에 출력하기만 함

def add_return(a, b):
    return a + b      # 결과를 돌려줌

result1 = add_print(1, 1)   # 여기서 2가 출력된다
result2 = add_return(2, 2)  # 화면에는 아무것도 나오지 않는다

print(result1)
print(result2)
```

```text
2
None
4
```

`add_print()`에는 `return`이 없어서 `result1`에 `None`이 담겼다. **`return`이 없는 함수는 `None`(값이 없음)을 돌려준다.**

> 💡 **포인트**: `return`이 실행되면 값을 돌려주고 **함수가 바로 끝난다.** 그 아래 코드는 실행되지 않는다. 반복문을 끝내는 `break`와 비슷하다.

### 여러 값을 한 번에 돌려주기 🎯

`return` 뒤에 값을 쉼표로 이어 쓰면 **튜플로 묶여** 돌아온다. 받을 때는 언패킹하면 된다.

```python
def min_max(values):
    return min(values), max(values)

print(min_max([160, 153, 178, 143, 182]))    # 튜플로 돌아온다
low, high = min_max([160, 153, 178, 143, 182])  # 언패킹
print(low, high)
```

```text
(143, 182)
143 182
```

Computer Vision 코드에서도 이런 모양을 정말 자주 본다. 아래는 모양만 보는 미리보기다.

```python
image, label = load_sample(index)  # 영상과 정답을 함께 돌려받기
height, width = get_size(image)    # 높이와 너비를 함께 돌려받기
```

---

## 4. 기본값과 키워드 인수

### 매개변수에 기본값 지정하기

매개변수에 기본값을 정해 두면, 호출할 때 **인수를 생략해도 기본값이 자동으로 쓰인다.**

```python
def greet(name, message="안녕하세요"):
    print(f"{message}, {name}님!")

greet("철수")                # message 생략: 기본값 사용
greet("영희", "반갑습니다")  # message를 직접 지정
```

```text
안녕하세요, 철수님!
반갑습니다, 영희님!
```

> 💡 **주의**: 기본값이 있는 매개변수는 **기본값이 없는 매개변수보다 뒤에** 써야 한다. 위 예시에서 `message`가 `name`보다 먼저 출력된 것은 매개변수 순서와 상관이 없다. **f-string 안에 `{message}`를 먼저 썼기 때문**이다.

### 키워드 인수

키워드 인수(keyword argument)는 `weight=70`처럼 **매개변수 이름을 함께 적어 넣는 인수**다. 이름이 있으니 순서가 바뀌어도 값이 정확히 전달된다. 이름 없이 순서대로 넣는 인수는 **위치 인수**라고 한다.

```python
def calculate_bmi(weight, height):
    return weight / height ** 2

print(calculate_bmi(70, 1.75))                # 위치 인수
print(calculate_bmi(weight=70, height=1.75))  # 키워드 인수
print(calculate_bmi(height=1.75, weight=70))  # 순서가 바뀌어도 OK
```

```text
22.857142857142858
22.857142857142858
22.857142857142858
```

두 가지를 섞어 쓸 때는 **키워드 인수를 위치 인수보다 뒤에** 쓴다.

```python
calculate_bmi(weight=70, 1.75)  # ❌ 키워드 인수가 앞에 있음
```

```text
SyntaxError: positional argument follows keyword argument
```

### 라이브러리 함수에서 활용하기 🎯

라이브러리 함수는 기본값이 많아서, **바꾸고 싶은 것만 키워드 인수로** 넣는다. 이것도 모양만 보는 미리보기다.

```python
resized = cv2.resize(image, (224, 224), interpolation=cv2.INTER_AREA)
model = train(data, epochs=50, learning_rate=0.001, batch_size=32)
```

---

## 5. 개수가 정해지지 않은 인수 받기: `*args`와 `**kwargs`

### 개념

| 형태 | 받는 인수 | 모으는 형태 |
|---|---|---|
| `*args` | 위치 인수 여러 개 | 튜플 |
| `**kwargs` | 키워드 인수(`key=value`) 여러 개 | 딕셔너리 |

중요한 것은 **별표의 개수**다. `args`와 `kwargs`라는 이름은 관습일 뿐이라 다른 이름을 써도 된다.

### 예시: `*`로 받아 튜플로 모으기

```python
def average(*values):   # 별표 하나
    print(values)       # 튜플로 들어온다
    return sum(values) / len(values)

avg = average(120, 125, 130, 128)
print(avg)
```

```text
(120, 125, 130, 128)
125.75
```

### 예시: `**`로 받아 딕셔너리로 모으기

`"P001"`은 `patient_id`가 받고, **나머지 키워드 인수는 모두 `info`에** 딕셔너리로 모인다.

```python
def make_record(patient_id, **info):  # 별표 두 개
    record = {"id": patient_id}
    for key, value in info.items():
        record[key] = value
    return record

r = make_record("P001", age=45, sex="M", allergy="penicillin")
print(r)
```

```text
{'id': 'P001', 'age': 45, 'sex': 'M', 'allergy': 'penicillin'}
```

> 💡 **주의**: 별표는 매개변수를 적을 때 붙이고, 함수 안에서 모인 값을 쓸 때는 `values`, `info`처럼 **이름만** 쓴다. 참고로 함수를 호출할 때 `average(*my_list)`처럼 별표를 붙이면 반대로 리스트를 **풀어서** 하나씩 넣어 준다.

---

## 6. 타입 힌트와 docstring

### 타입 힌트란?

함수를 쓰다 보면 숫자를 넣어야 하는지 문자열을 넣어야 하는지 헷갈릴 때가 있다. **타입 힌트(type hint)** 는 매개변수와 반환값이 **어떤 타입인지 적어 두는 표시**다.

```text
def 함수이름(매개변수: 타입, 매개변수: 타입) -> 반환타입:
    ...
```

```python
def calculate_bmi(weight: float, height: float) -> float:
    return weight / height ** 2

def greet_patient(name: str) -> str:
    return f"{name}님, 진료실로 들어오세요."
```

> 💡 **포인트**: 함수의 첫 줄만 읽어도 "실수 2개를 받아 실수 1개를 돌려주는구나"를 알 수 있다. 타입 힌트가 없으면 작성자에게 물어보거나 직접 실행해 봐야 한다.

### 타입 힌트는 강제가 아니다

타입 힌트는 **참고용 설명**이다. 힌트와 다른 타입을 넣어도 Python이 막지 않는다.

```python
def greet_patient(name: str) -> str:
    return f"{name}님, 진료실로 들어오세요."

print(greet_patient(123))  # str 자리에 int를 넣어도 실행된다
```

```text
123님, 진료실로 들어오세요.
```

> 💡 **주의**: 힌트 때문에 오류가 나지는 않지만, **함수 안의 계산이 불가능하면 오류가 난다.** 예를 들어 `calculate_bmi("70", 1.75)`는 문자열을 숫자로 나눌 수 없어서 `TypeError`가 난다.

### 자주 쓰는 타입 힌트

| 타입 힌트 | 뜻 | 예시 값 |
|---|---|---|
| `int` | 정수 | `20`, `-3` |
| `float` | 실수 | `36.5`, `1.75` |
| `str` | 문자열 | `"김철수"` |
| `bool` | 참/거짓 | `True`, `False` |
| `list[int]` | 정수가 들어 있는 리스트 | `[120, 125, 130]` |
| `dict[str, float]` | key는 문자열, value는 실수인 딕셔너리 | `{"정상": 0.08, "폐렴": 0.71}` |
| `tuple[int, int]` | 정수 2개짜리 튜플 | `(224, 224)` |
| `None` | 돌려주는 값이 없음 | `print()`만 하는 함수 |

나이나 개수처럼 **항상 정수인 값은 `int`**, 체온이나 키처럼 **소수점이 나올 수 있는 값은 `float`** 로 적는다.

### 예시: 여러 가지 타입 힌트

```python
# 타입 힌트 + 기본값
def check_temp(temp: float, threshold: float = 38.0) -> str:
    if temp >= threshold:
        return "발열"
    return "정상"

# 여러 값을 돌려줄 때: 튜플
def min_max(values: list[int]) -> tuple[int, int]:
    return min(values), max(values)

# 돌려주는 값이 없을 때
def show_info(name: str, age: int) -> None:
    print(f"{name}, {age}세")

# 문자열 또는 None을 돌려줄 때
def find_patient(patients: dict[str, str], patient_id: str) -> str | None:
    return patients.get(patient_id)  # key가 없으면 None

print(check_temp(38.5))
print(min_max([120, 125, 130]))
show_info("김철수", 45)
print(find_patient({"P001": "김철수"}, "P999"))
```

```text
발열
(120, 130)
김철수, 45세
None
```

`str | None`은 "문자열이거나 `None`"이라는 뜻이다.

### docstring: 함수 설명 적어 두기

docstring은 **함수 첫 줄 바로 아래에 큰따옴표 세 개(`"""`)로 적는 설명**이다. 여러 줄로 쓸 수 있다.

```python
def calculate_bmi(weight: float, height: float) -> float:
    """체질량지수(BMI)를 계산한다.

    weight: 체중(kg)
    height: 키(m). cm가 아니라 m 단위로 넣는다.
    """
    return weight / height ** 2
```

> 💡 **포인트**: 시간이 지나 다시 보거나 다른 사람이 쓸 때 입력값의 의미와 반환값을 빠르게 이해할 수 있다. 특히 **단위나 사용 조건**을 적어 두면 잘못된 입력을 줄일 수 있다.

---

## 7. 변수의 범위: LEGB 규칙 ⭐

### 개념

코드에서 이름을 쓰면 Python은 그 이름을 **L → E → G → B 순서로** 찾는다. 가장 먼저 찾은 것을 쓰고, 끝까지 못 찾으면 `NameError`가 난다.

| 순서 | 범위 | 뜻 | 예 |
|---|---|---|---|
| 1 | **L**ocal (지역) | 지금 실행 중인 함수 안 | 함수 안에서 만든 변수, 매개변수 |
| 2 | **E**nclosing (감싸는 함수) | 함수 안에 함수가 있을 때, 바깥쪽 함수 안 | `outer()` 안의 변수 |
| 3 | **G**lobal (전역) | 파일의 맨 바깥 | 함수 밖에서 만든 변수와 함수 |
| 4 | **B**uilt-in (내장) | Python이 미리 만들어 둔 이름 | `print`, `len`, `max`, `sum`, `list` |

### 그림으로 보기

상자 안에 상자가 들어 있는 모양이다. **가장 안쪽 상자에서 출발해** 찾는 이름이 없으면 한 겹씩 바깥으로 나간다.

```text
┌─ ④ Built-in (내장) : print, len, max, sum ...
│
│   ┌─ ③ Global (전역) : 파일의 맨 바깥
│   │
│   │   ┌─ ② Enclosing (감싸는 함수) : outer() 안
│   │   │
│   │   │   ┌─ ① Local (지역) : inner() 안
│   │   │   │
│   │   │   │   🔍 여기서부터 찾기 시작!
│   │   │   │
│   │   │   └─ 없으면 ②로 나간다
│   │   │
│   │   └─ 없으면 ③으로 나간다
│   │
│   └─ 없으면 ④로 나간다
│
└─ 여기에도 없으면 ❌ NameError
```

### 예시: 네 가지 범위를 한 번에 보기

```python
hospital = "서울병원"          # ③ Global

def outer():
    ward = "내과"              # ② Enclosing

    def inner():
        name = "김철수"        # ① Local
        print(name)            # ①에서 찾음
        print(ward)            # ① → ②에서 찾음
        print(hospital)        # ① → ② → ③에서 찾음
        print(len(name))       # len은 ① → ② → ③ → ④에서 찾음

    inner()

outer()
```

```text
김철수
내과
서울병원
3
```

### 안에서는 밖이 보이고, 밖에서는 안이 보이지 않는다

찾는 방향은 **안쪽 → 바깥쪽** 한 방향뿐이다. 그래서 전역 변수는 함수 안에서 읽을 수 있지만, 지역 변수는 함수 밖에서 쓸 수 없다.

```python
def check():
    result = "정상"  # 지역 변수

check()
print(result)        # ❌ 함수 밖에서는 보이지 않는다
```

```text
NameError: name 'result' is not defined
```

함수 안에서 정의한 함수도 마찬가지다. 위 예시의 `inner`는 `outer()` 안에서만 쓸 수 있는 **지역 이름**이라서, 밖에서 `inner()`를 부르면 `NameError`가 난다.

---

## 8. 변수의 범위에서 자주 하는 실수

### 함수 안에서 전역 변수를 바꾸려고 할 때

```python
count = 0

def add_count():
    count = count + 1  # ❌
    return count

add_count()
```

```text
UnboundLocalError: cannot access local variable 'count' where it is not associated with a value
```

1. 함수 안에 `count = ...`처럼 **값을 넣는 코드가 있으면** Python은 `count`를 이 함수의 **지역 변수로 판단**한다.
2. `count + 1`을 계산하려면 지역 변수 `count`의 값을 먼저 읽어야 한다.
3. 아직 값이 들어 있지 않으므로 `UnboundLocalError`가 난다.

`global` 키워드로 전역 변수를 바꿀 수는 있지만 권장하지 않는다. 어디서 값이 바뀌었는지 찾기 어려워지기 때문이다. 대신 **매개변수로 받고 `return`으로 돌려주면** 된다.

```python
count = 0

def add_count(count):
    return count + 1

count = add_count(count)
print(count)
```

```text
1
```

### 내장 함수 이름을 변수 이름으로 쓸 때

```python
max = 100                 # 여기서는 오류가 나지 않는다
print(max([10, 20, 30]))  # ❌ 여기서 오류가 난다
```

```text
TypeError: 'int' object is not callable
```

`max = 100`은 내장 함수를 바꾼 것이 아니라 **같은 이름의 전역 변수를 새로 만든 것**이다. Global이 Built-in보다 먼저 찾아지므로 내장 함수 `max()`가 **가려진다.** 그 상태로 `max(...)`를 부르면 숫자 100을 함수처럼 호출하는 셈이라 `TypeError`가 난다.

이미 덮어썼다면 `del`로 지우면 된다.

```python
max = 100
del max                   # 내가 만든 전역 변수 max만 지워진다
print(max([10, 20, 30]))  # 다시 내장 함수 max를 찾는다
```

```text
30
```

`del max`는 내장 함수를 지우거나 되돌리는 것이 아니다. **가리고 있던 변수를 치워서** 뒤에 있던 내장 함수가 다시 보이게 하는 것이다.

> 💡 **주의**: `max`, `min`, `sum`, `len`, `list`, `dict`, `str`, `id`, `input` 등은 변수 이름으로 쓰지 않는다.

---

## 9. 함수 조합하기

### 개념

함수 안에서 다른 함수를 부를 수 있다. **작은 함수를 여러 개 만들어 조합하면** 복잡한 작업도 깔끔하게 만들 수 있다.

### 예시: BMI 보고서 만들기

```python
def bmi(weight, height):
    return weight / height ** 2

def classify_bmi(value):
    if value >= 25:
        return "비만"
    elif value >= 23:
        return "비만전단계"
    elif value >= 18.5:
        return "정상"
    else:
        return "저체중"

def bmi_report(name, weight, height):  # 작은 함수 두 개를 조합
    value = bmi(weight, height)
    return f"{name}: BMI {value:.1f} ({classify_bmi(value)})"

print(bmi_report("김철수", 82, 1.75))
```

```text
김철수: BMI 26.8 (비만)
```

### 영상 AI 전처리 파이프라인 미리보기 🎯

실제 의료 영상 AI 코드도 이런 모양이다. **각 단계가 하나의 함수**다.

```python
image = load_image("CXR_001.png")  # 1. 불러오기
image = crop(image, ...)           # 2. 관심 영역 자르기
image = resize(image, 224, 224)    # 3. 크기 맞추기
image = normalize(image)           # 4. 0~1로 정규화
prediction = model(image)          # 5. AI 예측
```

---

## 10. lambda: 한 줄 함수

### 개념

`lambda`는 **`def` 없이 한 줄로 만드는 간단한 함수**다. 주로 다른 함수에 **잠깐 쓸 함수를 넘겨줄 때** 쓴다.

```text
lambda 매개변수: 돌려줄 값
```

`return`을 쓰지 않아도 콜론 뒤의 값이 자동으로 반환된다. 매개변수는 여러 개여도 된다.

```python
add = lambda a, b: a + b  # def add(a, b): return a + b 와 같다
print(add(3, 5))
```

```text
8
```

> 💡 **포인트**: 함수가 복잡하거나 이름을 붙여 여러 번 쓸 것이라면 `def`를 쓴다.

### 예시: 정렬 기준 정하기

`sorted(목록, key=함수)`는 **`key` 함수가 돌려주는 값을 기준으로** 정렬한다. `lambda`를 가장 많이 활용하는 곳이다.

```python
patients = [
    {"name": "김철수", "age": 45},
    {"name": "이영희", "age": 34},
    {"name": "박민수", "age": 62},
]

for p in sorted(patients, key=lambda p: p["age"]):
    print(p["name"], p["age"])
```

```text
이영희 34
김철수 45
박민수 62
```

1. `sorted()`가 환자 정보를 하나씩 꺼내 `lambda`의 매개변수 `p`에 전달한다.
2. `lambda`가 그 환자의 나이 `p["age"]`를 돌려준다.
3. `sorted()`가 돌려받은 나이를 기준으로 환자를 정렬한다.

### 예시: 최댓값과 최솟값의 기준 정하기

`max(목록, key=함수)`와 `min(목록, key=함수)`도 같은 방식이다.

```python
patients = [
    {"name": "김철수", "age": 45},
    {"name": "이영희", "age": 34},
    {"name": "박민수", "age": 62},
]

youngest = min(patients, key=lambda p: p["age"])
print(youngest)
print(youngest["name"])
```

```text
{'name': '이영희', 'age': 34}
이영희
```

돌려받는 것은 가장 작은 나이가 아니라 **나이가 가장 적은 환자의 정보 전체**다.

### 예시: 가장 확률이 높은 진단 고르기 (argmax) 🎯

```python
probs = {"정상": 0.08, "폐렴": 0.71, "결핵": 0.15, "폐암": 0.06}
prediction = max(probs, key=lambda k: probs[k])
print(prediction)
```

```text
폐렴
```

딕셔너리를 반복하면 key가 나오므로, `k`에는 진단명이 하나씩 들어가고 `probs[k]`는 그 진단의 확률이 된다.

> 💡 **argmax란?** 값이 가장 큰 **항목(위치)** 을 고르는 것이다. 분류 AI는 진단마다 확률을 내놓고, 그중 확률이 가장 높은 진단을 최종 예측으로 고른다.

---

## 11. map()과 filter()

### 개념

| 함수 | 하는 일 | `lambda`가 돌려주는 값 |
|---|---|---|
| `map(함수, 목록)` | **모든 값에** 함수를 적용한다. | 바꾼 값 |
| `filter(함수, 목록)` | 조건에 **맞는 값만** 골라낸다. | `True` 또는 `False` |

### 예시

```python
numbers = [1, 2, 3, 4, 5, 6]

doubled = list(map(lambda n: n * 2, numbers))          # 모두 2배로
evens = list(filter(lambda n: n % 2 == 0, numbers))    # 짝수만
print(doubled)
print(evens)
```

```text
[2, 4, 6, 8, 10, 12]
[2, 4, 6]
```

> 💡 **주의**: `map()`과 `filter()`의 결과를 바로 출력하면 값 대신 `<map object at 0x...>`처럼 나온다. 값을 보려면 **`list()`로 형 변환**한다.

### 리스트 컴프리헨션과 비교하기

같은 일을 리스트 컴프리헨션으로도 할 수 있다. Python에서는 보통 **리스트 컴프리헨션을 더 많이** 쓴다.

| 하고 싶은 일 | `map()` / `filter()` | 리스트 컴프리헨션 |
|---|---|---|
| 모든 값을 2배로 | `list(map(lambda n: n * 2, numbers))` | `[n * 2 for n in numbers]` |
| 짝수만 고르기 | `list(filter(lambda n: n % 2 == 0, numbers))` | `[n for n in numbers if n % 2 == 0]` |

---

## 12. 수강 후 느낀 점

JS로 함수를 많이 다뤄 보긴 했지만, 전역 변수 같은 이론은 알지 못한 채 냅다 쓰기 바빴던 터라 '내가 맞게 쓰고 있던 건가?'라는 생각이 맴돌았다. 아무리 AI가 다 해 준다는 시대라지만, 그래도 기초를 알고 쓰는 것과 모르고 쓰는 것의 차이는 엄청 큰 듯! 더 이해가 필요한 부분은 AI에게 문제를 만들어 달라고 요청했으니, 직접 풀어 보면서 심화 학습도 해야겠다. 그리고 함수까지 배우고 나니 프로그래머스 파이썬 문제도 풀 수 있게 되었다. 이 부분도 미루지 말고 꼭 풀어 보면서 파이썬 마스터해야징 ㅠㅠ!
