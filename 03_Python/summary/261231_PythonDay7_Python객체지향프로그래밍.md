# [AI헬스케어 CV] Python Day7. 객체지향 프로그래밍 I

> 📅 2026년 12월 31일 (목)
> 📚 AI헬스케어 기반 Computer Vision 과정 - 스터디노트
> 🏷️ 수업명: Python Day7. 객체지향 프로그래밍 I

## 👀 오늘 수업 한눈에 보기

함수를 포장해 기능을 덧붙이는 **데코레이터**를 먼저 배우고, 데이터와 기능을 하나로 묶는 **클래스와 객체**로 넘어갔다. 객체를 만들 때 자동으로 실행되는 **`__init__`**, 객체 자신을 가리키는 **`self`**, 그리고 **속성 2종류와 메서드 3종류**의 차이를 익혔다.

---

## 1. 데코레이터 준비 운동: 함수도 값이다

데코레이터가 어렵게 느껴지는 이유는 **함수를 숫자나 문자열처럼 주고받기** 때문이다. 아래 세 가지를 하나씩 이해하고 나면 데코레이터는 이 셋을 합친 것뿐이다.

### ① 함수를 변수에 담을 수 있다

| 쓰는 방법 | 뜻 |
|---|---|
| `greet` (괄호 없음) | 함수 **그 자체**. 실행되지 않는다. |
| `greet()` (괄호 있음) | 함수를 **실행**하라는 뜻 |

```python
def greet():
    print("안녕하세요!")

run = greet  # 괄호 없음: 함수 자체를 담기만 한다 (실행 X)
run()        # 괄호 있음: 이때 실행된다
```

```text
안녕하세요!
```

`run`과 `greet`는 **같은 함수에 붙은 두 개의 이름**이다. 그래서 `run()`을 불러도 `greet()`를 부른 것과 같다.

### ② 함수를 다른 함수에 넘길 수 있다

```python
def greet():
    print("안녕하세요!")

def run_twice(func):  # func 자리에 함수가 들어온다
    func()
    func()

run_twice(greet)      # 괄호 없이 함수 자체를 넘긴다
```

```text
안녕하세요!
안녕하세요!
```

`func`에 `greet`가 담겼으니 `func()`는 곧 `greet()`다. JS에서 `button.addEventListener("click", greet)`처럼 **괄호 없이 함수를 넘기던 것**과 같다.

### ③ 함수가 함수를 돌려줄 수 있다

```python
def make_hello():
    def hello():
        print("반가워요!")
    return hello          # 괄호 없음: 실행하지 않고 함수 자체를 돌려준다

my_func = make_hello()    # 아직 아무것도 출력되지 않는다
my_func()                 # 이때 hello가 실행된다
```

```text
반가워요!
```

`make_hello()`를 부르면 안에서 `hello`가 **만들어지기만** 하고, 그 함수가 `my_func`에 담긴다. 실제로 실행되는 것은 `my_func()`를 부를 때다.

---

## 2. 데코레이터: 함수를 포장하는 함수 ⭐

### 개념

데코레이터(decorator)는 **원래 함수는 그대로 두고 앞뒤에 기능을 덧붙여 주는 함수**다. 선물 포장과 비슷하다.

| 선물 포장 | 코드에서 |
|---|---|
| 선물 | 원래 함수 `greet` |
| 포장해 주는 사람 | 데코레이터 `timer` |
| 포장된 선물 | 새 함수 `wrapper` |

포장을 해도 안에 든 선물은 바뀌지 않는다.

### 예시: 실행 시간을 재는 timer

`timer`는 함수를 받아서, 그 함수의 실행 시간을 재서 출력하는 **새 함수를 돌려준다.**

```python
import time

def greet():
    print("안녕하세요!")

def timer(func):             # ① 포장할 함수를 받는다
    def wrapper():           # ② 포장된 새 함수를 만든다
        start = time.time()  #    시작 시각 기록
        func()               # ③ 원래 함수 실행
        end = time.time()    #    끝난 시각 기록
        print(f"실행 시간: {end - start:.5f}초")
    return wrapper           # ④ 새 함수를 돌려준다 (괄호 없음!)

new_greet = timer(greet)     # 포장하기
new_greet()                  # 포장된 함수 실행하기
```

```text
안녕하세요!
실행 시간: 0.00001초
```

`time.time()`은 지금 시각을 초 단위 숫자로 돌려준다. 그래서 `끝난 시각 - 시작 시각`이 걸린 시간이다. 실행 시간은 컴퓨터마다, 실행할 때마다 조금씩 다르게 나온다.

### 한 단계씩 따라가기

헷갈리지 않으려면 **포장하는 순간**과 **실행하는 순간**을 나눠서 봐야 한다.

**1단계. 포장하기: `new_greet = timer(greet)`**

1. `timer`가 실행되고, `func`에 `greet` 함수가 담긴다. 앞의 ②와 같다.
2. `wrapper` 함수가 만들어진다. **만들기만 하고 실행하지는 않는다.**
3. `return wrapper`로 `wrapper` 함수 자체를 돌려준다. 앞의 ③과 같다.
4. 돌려받은 `wrapper`가 `new_greet`에 담긴다. 앞의 ①과 같다.

여기까지는 **화면에 아무것도 출력되지 않는다.** 포장만 끝난 상태다.

**2단계. 실행하기: `new_greet()`**

1. `new_greet`에는 `wrapper`가 담겨 있으니 `wrapper`가 실행된다.
2. 시작 시각을 기록한다.
3. `func()`를 실행한다. `func`는 `greet`이므로 `안녕하세요!`가 출력된다.
4. 끝난 시각을 기록하고, 걸린 시간을 출력한다.

> 💡 **wrapper는 func를 어떻게 기억할까?** `func`는 `wrapper`를 감싸는 함수 `timer`의 변수다. 어제 배운 LEGB 규칙의 **E(Enclosing)** 에 해당한다. `timer`의 실행이 끝난 뒤에도 `wrapper`는 자기를 감싸던 함수의 변수를 계속 기억한다.

> 💡 **포인트**: `timer`가 돌려주는 것은 걸린 시간이 아니라 **`wrapper` 함수**다. 걸린 시간은 `wrapper`가 `print()`로 화면에 보여 줄 뿐이다.

---

## 3. `@`로 간단하게 붙이기

### 개념

`@`는 **데코레이터를 함수에 붙이는 문법**이다. 데코레이터는 `timer` 함수이고, `@`는 그것을 짧게 쓰게 해 주는 기호다. 아래 두 코드는 같은 일을 한다.

```python
# 직접 포장하기
def greet():
    print("안녕하세요!")

greet = timer(greet)
```

```python
# @로 포장하기
@timer
def greet():
    print("안녕하세요!")
```

앞에서는 포장된 함수를 `new_greet`라는 새 이름에 담았다. `@timer`는 **원래 이름 `greet`에 다시 담는다**는 점만 다르다. 이제 `greet()`를 부르면 포장된 함수가 실행된다.

```python
import time

def timer(func):
    def wrapper():
        start = time.time()
        func()
        end = time.time()
        print(f"실행 시간: {end - start:.5f}초")
    return wrapper

@timer             # greet = timer(greet)와 같다
def greet():
    print("안녕하세요!")

greet()
```

```text
안녕하세요!
실행 시간: 0.00001초
```

다른 함수의 시간을 재고 싶을 때도 `@timer` 한 줄만 붙이면 된다. 시간 재는 코드를 함수마다 복사할 필요가 없다.

> 💡 **주의**: `@timer()`처럼 괄호를 붙이면 `timer`가 포장할 함수를 받지 못한 채 먼저 실행되어 `TypeError`가 난다. 뒤에 나올 `@torch.no_grad()`처럼 **괄호를 붙여 쓰도록 만들어진 데코레이터**도 있으니, 사용법에 나온 모양 그대로 쓰면 된다.

### 매개변수가 있는 함수도 포장하려면

위의 `wrapper()`는 인수를 받지 않아서 **매개변수가 없는 함수에만** 쓸 수 있다. 어제 배운 `*args`와 `**kwargs`로 인수를 모두 받아 그대로 넘겨주면 어떤 함수든 포장할 수 있다.

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):       # 어떤 인수든 받아서
        start = time.time()
        result = func(*args, **kwargs)  # 원래 함수에 그대로 넘긴다
        end = time.time()
        print(f"실행 시간: {end - start:.5f}초")
        return result                   # 원래 함수의 결과도 돌려준다
    return wrapper

@timer
def add(a, b):
    return a + b

print(add(3, 5))
```

```text
실행 시간: 0.00001초
8
```

### 앞으로 만날 데코레이터 🎯

지금은 "`@`가 붙어 있으면 함수에 기능을 덧씌운 것"이라고 읽을 수 있으면 충분하다.

| 데코레이터 | 쓰는 곳 | 하는 일 |
|---|---|---|
| `@property` | 클래스 | 메서드를 괄호 없이 값처럼 읽는다. |
| `@staticmethod` | 클래스 | 객체의 데이터가 필요 없는 메서드를 만든다. |
| `@classmethod` | 클래스 | 클래스 자체를 전달받는 메서드를 만든다. |
| `@st.cache_data` | Streamlit | 데이터 처리 결과를 저장해 두고 다시 쓴다(캐싱). |
| `@st.cache_resource` | Streamlit | 모델이나 DB 연결 같은 리소스를 저장해 두고 다시 쓴다. |
| `@torch.no_grad()` | PyTorch | 예측할 때 학습용 계산을 끈다. |

`@classmethod`와 `@staticmethod`는 오늘 뒤에서 바로 써 본다.

---

## 4. 객체란?

### 개념

숫자, 문자열, 리스트처럼 **Python에서 다루는 데이터 하나하나를 객체(object)** 라고 부른다. 변수는 객체를 담는 상자라기보다 **객체에 붙인 이름표**에 가깝다.

```python
age = 30         # 30이라는 객체에 age라는 이름표를 붙인다
name = "홍길동"  # "홍길동"이라는 객체에 name이라는 이름표를 붙인다
```

`id()`는 객체의 고유 번호를 알려 준다. 두 이름표가 같은 객체에 붙어 있으면 `id` 값도 같다.

```python
a = 10
b = a
print(id(a) == id(b))  # a와 b는 같은 객체(10)를 가리킨다
```

```text
True
```

### 객체는 데이터와 기능을 함께 가진다

객체가 가진 기능을 **메서드**라고 한다. 문자열의 `upper()`, 리스트의 `append()`가 메서드다. 잘 쓰지 않을 뿐 **숫자에도 메서드가 있다.**

```python
print("hello".upper())      # 문자열의 메서드: 대문자로 바꾸기
print((10).bit_length())    # 정수의 메서드: 2진수로 썼을 때의 자릿수
```

```text
HELLO
4
```

---

## 5. 클래스란?

### 개념

클래스(class)는 **객체를 만들기 위한 설계도**다. 어떤 데이터(속성)를 가지고 어떤 기능(메서드)을 할 수 있는지 한곳에 적어 둔 틀이다.

| 용어 | 뜻 | 예 |
|---|---|---|
| 클래스 | 객체를 만드는 설계도 | `class Animal:` |
| 객체 | 클래스로 만든 실제 대상 | `dog1` |
| 인스턴스 | 객체와 같은 대상. **어느 클래스에서 만들어졌는지** 강조할 때 쓴다. | `dog1`은 `Animal`의 인스턴스 |
| 속성 | 객체가 가진 데이터. **괄호 없이** 쓴다. | `dog1.name` |
| 메서드 | 클래스 안에 정의한 함수. **괄호를 붙여** 부른다. | `dog1.human_age()` |

### 클래스가 필요한 이유

동물병원에서 반려동물 정보를 관리한다고 해 보자.

| 방법 | 특징 |
|---|---|
| 변수로 하나씩 관리 | `dog1_name`, `dog1_age`처럼 변수가 계속 늘어난다. 100마리면 감당하기 어렵다. |
| 딕셔너리와 함수로 관리 | 데이터와 기능이 **따로 떨어져** 있다. 함수를 부를 때마다 데이터를 넘겨야 하고, 어떤 함수에 어떤 데이터를 써야 하는지 헷갈린다. key 이름도 틀리기 쉽다. |
| **클래스로 관리** | 데이터와 기능이 **하나로 묶여** 있다. 객체가 자기 데이터를 알고 있어서 메서드만 부르면 된다. |

```python
# 딕셔너리와 함수: 매번 데이터를 넘겨야 한다
dog = {"name": "초코", "age": 3}

def human_age(animal):
    return animal["age"] * 7

print(human_age(dog))

# 클래스: 객체가 자기 데이터를 알고 있다
class Animal:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def eat(self):
        return f"{self.name}가 밥을 먹습니다."

    def human_age(self):
        return self.age * 7

dog1 = Animal("초코", 3)
print(dog1.eat())
print(dog1.human_age())
```

```text
21
초코가 밥을 먹습니다.
21
```

`__init__`과 `self`는 바로 뒤에서 설명한다.

> 💡 **포인트**: 관련된 데이터와 기능을 묶어서 만드는 방식을 **객체지향 프로그래밍**이라고 한다. AI 개발에서는 데이터 처리, 모델, 예측 결과 관리 등 여러 기능을 함께 쓰는데, 클래스로 묶으면 체계적으로 관리하고 코드를 재사용할 수 있다. 앞으로 배울 AI 라이브러리도 클래스로 만들어진 것이 많다. 🎯

---

## 6. 클래스와 객체 만들기

### 클래스 정의하기

```text
class 클래스이름:
    클래스에 속한 코드
```

클래스 이름은 **단어마다 첫 글자를 대문자로** 쓴다. 이런 표기법을 **PascalCase**라고 한다. 예: `Animal`, `AnimalManager`

### 객체 만들기

클래스 이름 뒤에 **괄호를 붙이면** 객체가 만들어진다.

```python
class Animal:
    pass  # 아직 내용 없음

dog1 = Animal()
cat1 = Animal()

print(type(dog1))
print(isinstance(dog1, Animal))  # dog1은 Animal의 인스턴스인가?
print(dog1 is cat1)              # 둘은 같은 객체인가?
```

```text
<class '__main__.Animal'>
True
False
```

- `type(dog1)`의 결과는 "`dog1`은 `Animal` 클래스로 만든 객체다", 즉 **"`dog1`은 `Animal`의 인스턴스다"** 라는 뜻이다. `__main__`은 지금 실행 중인 파일을 가리킨다.
- 같은 설계도로 만들었어도 `dog1`과 `cat1`은 **서로 다른 객체**다.

---

## 7. 생성자 `__init__`과 `self` ⭐

### 개념

| 이름 | 뜻 |
|---|---|
| `__init__` | 객체가 만들어진 직후 **자동으로 한 번 실행되는 메서드**. 속성의 초기값을 정한다. 생성자(constructor)라고 부른다. |
| `self` | 메서드를 호출한 **그 객체 자신**을 가리키는 매개변수 |

```python
class Animal:
    def __init__(self, name):
        self.name = name  # 이 객체의 name 속성에 저장한다

dog1 = Animal("초코")     # __init__이 자동으로 실행된다
cat1 = Animal("나비")
print(dog1.name)
print(cat1.name)
```

```text
초코
나비
```

`Animal("초코")`를 실행할 때 `self`에는 **새로 만들어진 객체**가, `name`에는 `"초코"`가 들어간다. `self` 덕분에 객체마다 자기 정보를 따로 가진다.

### `self`의 특징

- 메서드의 **첫 번째 매개변수**로 쓴다.
- 직접 넣지 않아도 **Python이 객체를 자동으로 전달**한다. `dog1.human_age()`를 부르면 `self`에 `dog1`이 들어간다.
- `self.name`처럼 써서 그 객체의 **속성을 저장하거나 가져온다.**
- `self.human_age()`처럼 써서 그 객체의 **다른 메서드를 부를 수** 있다.
- `self`는 예약어가 아니라서 다른 이름도 쓸 수 있지만, **`self`로 쓰는 것이 관례**다.

### 생성자의 특징

**1. 필수 매개변수에는 꼭 인수를 넣어야 한다.** `self`는 자동으로 전달되니 빼고 센다.

```python
class Animal:
    def __init__(self, name):
        self.name = name

dog1 = Animal()  # ❌ name을 넣지 않았다
```

```text
TypeError: Animal.__init__() missing 1 required positional argument: 'name'
```

오류가 나는 것이 오히려 도움이 된다. 이름처럼 꼭 필요한 값이 없는 객체가 만들어지는 실수를 막아 준다.

**2. 기본값을 줄 수 있다.** 함수의 기본값 매개변수와 같은 방식이다.

```python
class Animal:
    def __init__(self, name, age=0, species="강아지"):
        self.name = name
        self.age = age
        self.species = species
        print(f"{name} ({age}살), {species} 등록 완료!")

dog1 = Animal("초코")               # 나머지는 기본값 사용
dog2 = Animal("보리", age=1)        # 키워드 인수도 가능
cat1 = Animal("나비", "고양이", 5)  # ⚠️ 순서가 바뀌었다
```

```text
초코 (0살), 강아지 등록 완료!
보리 (1살), 강아지 등록 완료!
나비 (고양이살), 5 등록 완료!
```

> 💡 **주의**: 순서를 바꿔 넣어도 **오류 없이 잘못된 값이 저장된다.** `Animal("나비", species="고양이", age=5)`처럼 키워드 인수를 쓰면 안전하다.

**3. 매개변수로 받지 않은 속성도 만들 수 있다.** 아래에서 따로 살펴본다.

**4. `return`으로 값을 돌려주지 않는다.** `__init__`은 객체를 준비하기만 하고, 만들어진 객체는 Python이 알아서 돌려준다.

### 매개변수로 받지 않은 속성도 생성될까?

**생성된다.** `self.이름 = 값`이 실행되기만 하면 속성은 만들어진다. 매개변수로 받았는지는 상관없다.

```python
class Animal:
    def __init__(self, name):
        self.name = name
        self.vaccines = []     # 처음엔 누구나 빈 접종 기록
        self.is_adult = False  # 처음엔 성체가 아님

dog1 = Animal("초코")
cat1 = Animal("나비")
print(dog1.vaccines, dog1.is_adult)  # 넘기지 않았는데도 있다

dog1.vaccines.append("광견병")       # 나중에 바꿀 수 있다
dog1.is_adult = True
print(dog1.vaccines, dog1.is_adult)
print(cat1.vaccines, cat1.is_adult)  # cat1은 그대로다
```

```text
[] False
['광견병'] True
[] False
```

매개변수의 기본값과 다른 점은 **객체를 만들 때 값을 넘길 수 있는지**다.

| 방법 | 만들 때 다른 값 넣기 | 어울리는 값 |
|---|---|---|
| 매개변수 기본값: `def __init__(self, name, age=0)` | ✅ `Animal("초코", 3)` | 객체마다 다를 수 있는 값 |
| 안에서 바로 저장: `self.vaccines = []` | ❌ 모두 같은 값으로 시작 | 처음에는 누구나 똑같은 값 |

### 생성자에서 자주 하는 실수

| 실수 | 결과 |
|---|---|
| `name = name` | `self.`이 없어서 함수가 끝나면 사라지는 **지역 변수**가 된다. 객체를 만들 때는 조용하다가 `dog1.name`을 읽을 때 `AttributeError`가 난다. |
| `def __init__(name):` | `self`가 없다. `Animal("초코")`를 실행하면 `TypeError`가 난다. |
| `def _init_(self, name):` | 밑줄이 하나씩이라 평범한 메서드가 된다. **자동으로 실행되지 않아** `Animal("초코")`에서 `TypeError`가 난다. |

```python
class Animal:
    def __init__(self, name):
        name = name       # ❌ self.name = name이라고 써야 한다

dog1 = Animal("초코")     # 여기서는 오류가 나지 않는다
print(dog1.name)          # 여기서 오류가 난다
```

```text
AttributeError: 'Animal' object has no attribute 'name'
```

---

## 8. 속성: 인스턴스 속성과 클래스 속성

### 개념

| 구분 | 인스턴스 속성 | 클래스 속성 |
|---|---|---|
| 특징 | 객체마다 따로 가진다. | 모든 객체가 공유한다. |
| 만드는 위치 | 메서드 안 (주로 `__init__`) | 클래스 안, **메서드 바깥** |
| 만드는 방법 | `self.name = name` | `clinic = "새싹 동물병원"` |
| 저장 개수 | 객체마다 1개씩 | 클래스에 1개 |
| 접근 방법 | `dog1.name` (객체로만) | `Animal.clinic` 또는 `dog1.clinic` |
| 언제 쓰나 | 객체마다 다른 값 | 모든 객체에 공통인 값, 전체 개수 세기 |

클래스 속성은 `def`와 **같은 들여쓰기 위치**에 쓴다.

### 예시

```python
class Animal:
    clinic = "새싹 동물병원"  # 클래스 속성: 모두 공유

    def __init__(self, name):
        self.name = name      # 인스턴스 속성: 각자 따로

dog1 = Animal("초코")
cat1 = Animal("나비")
dog2 = Animal("보리")

print(dog1.clinic, cat1.clinic, dog2.clinic)
print(dog1.name, cat1.name, dog2.name)
```

```text
새싹 동물병원 새싹 동물병원 새싹 동물병원
초코 나비 보리
```

### 활용: 객체의 개수 세기

객체가 만들어질 때마다 `__init__`이 실행되므로, 그 안에서 클래스 속성을 1씩 늘리면 전체 개수를 셀 수 있다.

```python
class Animal:
    count = 0             # 등록된 반려동물 수

    def __init__(self, name):
        self.name = name
        Animal.count += 1  # 클래스 이름으로 접근해서 1 증가

dog1 = Animal("초코")
cat1 = Animal("나비")
dog2 = Animal("보리")
print(Animal.count)
```

```text
3
```

### 클래스 속성을 바꿀 때 주의할 점

클래스 속성은 **클래스 이름으로** 바꿔야 모든 객체에 반영된다. 객체를 통해 값을 넣으면 클래스 속성은 바뀌지 않는다.

```python
class Animal:
    clinic = "새싹 동물병원"

dog1 = Animal()
cat1 = Animal()

Animal.clinic = "튼튼 동물병원"  # 클래스 이름으로 바꾸기
print(dog1.clinic, cat1.clinic)

dog1.clinic = "하늘 동물병원"    # 객체를 통해 값 넣기
print(dog1.clinic, cat1.clinic, Animal.clinic)
```

```text
튼튼 동물병원 튼튼 동물병원
하늘 동물병원 튼튼 동물병원 튼튼 동물병원
```

`dog1.clinic = ...`은 클래스 속성을 고치는 것이 아니라 **`dog1`에만 같은 이름의 인스턴스 속성을 새로 만드는 것**이다. Python은 `dog1.clinic`을 읽을 때 **객체를 먼저 보고, 없으면 클래스에서** 찾는다. 그래서 `dog1`에서는 새로 만든 값이 나오고, 나머지는 여전히 클래스 속성을 본다.

---

## 9. 메서드의 종류

### 개념

| 구분 | 인스턴스 메서드 | 클래스 메서드 | 정적 메서드 |
|---|---|---|---|
| 표시 | 없음 | `@classmethod` | `@staticmethod` |
| 자동으로 받는 첫 매개변수 | `self` (이 객체) | `cls` (클래스 자신) | 없음 |
| 사용하는 데이터 | 객체의 속성, 클래스 속성 | 클래스 속성 (객체 속성은 접근 불가) | 객체와 클래스의 데이터를 쓰지 않음 |
| 호출 방법 | `dog1.human_age()` | `Animal.total_count()` | `Animal.is_valid_age(5)` |
| 언제 쓰나 | 이름, 나이처럼 **객체마다 다른 데이터**를 쓸 때 | **클래스 전체**와 관련된 일을 할 때 | 클래스와 관련은 있지만 **객체의 데이터가 필요 없을 때** |

### 정적 메서드는 왜 있을까?

> ✍️ **내 경험**: 처음 봤을 때는 혼자 동떨어진 낙동강 오리알 같은 느낌이었다.

실제로 정적 메서드는 `self`도 `cls`도 받지 않아서 **평범한 함수와 똑같이** 동작한다. 클래스 밖에 함수로 만들어도 된다. 그래도 클래스 안에 두는 이유는 두 가지다.

1. **관련된 기능을 한곳에 모을 수 있다.** `Animal.is_valid_age(5)`라고 쓰면 "반려동물의 나이를 검사하는 기능"이라는 것이 이름에서 바로 보인다.
2. **객체가 없어도 쓸 수 있다.** 나이가 올바른지는 객체를 만들기 **전에** 확인해야 하는데, 이때는 `self`로 쓸 객체가 아직 없다.

---

## 10. Animal 클래스 메서드 만들기 실습

### 클래스 정의하기

세 가지 메서드를 모두 넣은 클래스를 만들고 하나씩 불러 본다.

```python
class Animal:
    count = 0  # 클래스 속성

    def __init__(self, name, age):
        self.name = name
        self.age = age
        Animal.count += 1

    # 1) 인스턴스 메서드: self로 이 객체의 데이터를 사용
    def human_age(self):
        return self.age * 7

    # 2) 클래스 메서드: cls로 클래스 자신을 사용
    @classmethod
    def total_count(cls):
        return cls.count

    # 3) 정적 메서드: 나이가 정수이고 0~30 사이인지 확인
    @staticmethod
    def is_valid_age(age):
        return isinstance(age, int) and 0 <= age <= 30

dog1 = Animal("초코", 3)
print(dog1.human_age())         # 인스턴스 메서드
print(Animal.total_count())     # 클래스 메서드

cat1 = Animal("나비", 5)
print(cat1.name, cat1.age)
print(Animal.total_count())     # 객체가 하나 늘었다

print(Animal.is_valid_age(50))  # 정적 메서드
print(dog1.is_valid_age(3))     # 객체로도 부를 수 있다
```

```text
21
1
나비 5
2
False
True
```

> 💡 **포인트**: 클래스 메서드와 정적 메서드는 객체로도 부를 수 있지만, **클래스 이름으로 부르는 것이 더 명확하다.** 특정 객체의 데이터를 쓰지 않는다는 것이 바로 보이기 때문이다.

---

## 11. 수강 후 느낀 점

이론이 진짜 어렵다. 쌤이랑 같이 할 때는 이해가 잘 되는 것 같은데, 막상 혼자 풀어 보려고 하면 막막하다. 지금은 물론 일부 코드 몇 글자만 입력하는 것이 전부인데, 과연 전체 코드를 내가 짤 수 있을까 하는 걱정이 들기 시작한다. 근데 나만 그런 게 아닌 것 같아 보임..ㅎ 쌤께서는 어차피 코드는 클로드가 만들어 주는 것이 10할이 될 듯하니, 지금은 클로드가 짠 코드를 읽는 힘을 기르는 것이 중요하다고 하셨음!
