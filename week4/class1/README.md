# Python: Functions

> **Note:** Is lecture mein hum **Functions** ko bunyad se seekhenge. Har step pehle wale step par bana hai, is liye tarteeb se parhein.

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Function kya hai? | Zaroorat aur fayde samajhna |
| 2 | Define aur Call | Function banana aur chalana |
| 3 | Parameters aur Arguments | Function ko data dena |
| 4 | `return` | Function se jawab wapas lena |
| 5 | Arguments ki qismein | Positional, keyword, default, `*args`, `**kwargs` |
| 6 | Scope | Local aur Global variable |
| 7 | Collections ke sath Functions | List, Tuple, Set aur Dictionary dena |
| 8 | Mazeed Concepts | Function se function, docstring, `pass`, type hints |
| 9 | Lambda, `map`, `filter`, `sorted` | Function ko value ki tarah istemal karna |
| 10 | Recursion | Function ka khud ko call karna |
| 11 | Solved Problems | Concepts ko istemal karna |
| 12 | Mistakes aur Revision | Aam ghaltiyon se bachna |
| 13 | Practice Questions | Khud mashq karna |

## Step 1: Function kya hai?

### Pehle masla dekhein

```python
print("----------")
print("Welcome")
print("----------")
```

Agar yeh message program mein 10 jagah chahiye to yehi 3 lines **10 baar** likhni parengi. Aur koi lafz badalna ho to 10 jagah badalna hoga.

### Function ka hal

**Function** code ka ek **naam wala block** hai jo **ek khaas kaam** karta hai. Use ek baar banate hain aur jitni baar chahein **call** karte hain.

> **Real life:** **Juicer machine.** Machine ek baar banti hai. Jab bhi juice chahiye, phal daalte hain, button dabate hain aur juice mil jata hai.

### Function kyun use karte hain?

| Fayda | Matlab |
| --- | --- |
| **Reusability** | Ek baar likhein, baar baar istemal karein |
| **Organized code** | Bara program chhote hisson mein |
| **Easy maintenance** | Tabdeeli sirf ek jagah |
| **Easy testing** | Har hissa alag check ho sakta hai |

### Functions ki do qismein

| Qism | Matlab | Misaal |
| --- | --- | --- |
| **Built-in** | Python mein pehle se tayyar | `print()`, `len()`, `sum()` |
| **User-defined** | Jo hum khud banate hain | `greet()` |

## Step 2: Define aur Call

### Syntax

```python
def function_name():
    # function ki body
```

| Hissa | Matlab |
| --- | --- |
| `def` | Function banane ka keyword |
| `function_name` | Function ka naam |
| `()` | Parameters yahan likhte hain |
| `:` | Body shuru hone ki nishani |
| Indentation | Body ko 4 spaces andar likhte hain |

### Step A: Function banayein (define)

```python
def greet():
    print("Assalam o Alaikum")
```

Sirf yeh likhne se **kuch print nahi hota**.

### Step B: Function call karein

```python
greet()
greet()
```

**Output:**

```text
Assalam o Alaikum
Assalam o Alaikum
```

**Function call** ka matlab hai: Python ko kehna ke "ab is function ki body chalao". Call ke liye naam ke baad **`()`** zaroori hai.

&#91;embedded content: Function call ka safar\]

```python
print("Start")
greet()
print("End")
```

**Output:**

```text
Start
Assalam o Alaikum
End
```

### Naam rakhne ke rules

| Sahi | Ghalat | Wajah |
| --- | --- | --- |
| `show_total` | `show total` | Space nahi chalta |
| `add2` | `2add` | Number se shuru nahi |
| `print_name` | `def` | Keyword naam nahi ban sakta |

Naam aisa rakhein jo **kaam bataye**, aur chhote letters ke sath `_` lagayein.

## Step 3: Parameters aur Arguments

### Zaroorat kyun?

`greet()` har baar **ek hi** message dikhata hai. Agar har student ka **alag naam** chahiye to function ko bahar se **data** dena hoga.

| Lafz | Kahan likhte hain? | Matlab |
| --- | --- | --- |
| **Parameter** | `def` wali line mein | Khali dabba jis ka naam hum rakhte hain |
| **Argument** | Function call mein | Asal value jo dabbe mein jati hai |

### Ek Parameter

```python
def greet_student(name):
    print("Hello", name)

greet_student("Ayesha")
greet_student("Sana")
```

**Output:**

```text
Hello Ayesha
Hello Sana
```

**Dry Run:**

| Call | `name` ki value | Output |
| --- | --- | --- |
| `greet_student("Ayesha")` | `"Ayesha"` | Hello Ayesha |
| `greet_student("Sana")` | `"Sana"` | Hello Sana |

### Do Parameters

```python
def introduce(name, age):
    print(name, "ki umar", age, "hai")

introduce("Ayesha", 20)
```

**Output:** `Ayesha ki umar 20 hai`

&#91;embedded content: Arguments se parameters tak\]

### Tadaad barabar honi chahiye

```python
introduce("Ayesha")
```

**Output:** `TypeError`, kyun ke `age` ke liye argument nahi diya gaya.

## Step 4: `return`

**`return`** function ka jawab **call karne wali jagah par wapas** bhejta hai. Is jawab ko variable mein rakh kar aage istemal kar sakte hain.

> **Real life:** **ATM machine.** Screen par balance **dikhana** `print` jaisa hai. Haath mein **paise dena** `return` jaisa hai, kyun ke paise aap aage istemal kar sakti hain.

### Pehle `print` wala function

```python
def add_print(a, b):
    print(a + b)

result = add_print(5, 3)
print(result)
```

**Output:**

```text
8
None
```

### Ab `return` wala function

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)
print(result * 2)
```

**Output:**

```text
8
16
```

&#91;embedded content: print aur return ka farq\]

**Dry Run:**

| Step | Kya hua? |
| --- | --- |
| `add(5, 3)` | `a = 5`, `b = 3` |
| `return a + b` | `8` wapas gaya |
| `result = ...` | `result = 8` |
| `result * 2` | `16` |

### `return` function ko khatam kar deta hai

```python
def check():
    return "Done"
    print("Yeh line nahi chalegi")

print(check())
```

**Output:** `Done`

### `if` ke sath `return`

```python
def get_result(marks):
    if marks >= 50:
        return "Pass"
    return "Fail"

print(get_result(75))
print(get_result(30))
```

**Output:**

```text
Pass
Fail
```

### Ek se zyada values return karna

```python
def calculate(a, b):
    return a + b, a - b

total, difference = calculate(10, 4)

print(total)
print(difference)
```

**Output:**

```text
14
6
```

Python dono values ko **ek tuple** bana kar bhejta hai, aur hum use **unpack** karte hain.

|  | `print` | `return` |
| --- | --- | --- |
| Kaam | Screen par dikhana | Value wapas bhejna |
| Value aage istemal? | Nahi | Haan |
| Function khatam? | Nahi | Haan |

## Step 5: Arguments ki Qismein

### 1. Positional Arguments

Value **position (tarteeb)** ke hisaab se parameter mein jati hai.

```python
def info(name, city):
    print(name, "-", city)

info("Ali", "Karachi")
info("Karachi", "Ali")
```

**Output:**

```text
Ali - Karachi
Karachi - Ali
```

Tarteeb badalne se **matlab badal gaya**.

### 2. Keyword Arguments

Call karte waqt **parameter ka naam** likhte hain. Phir tarteeb ki pabandi nahi rehti.

```python
info(city="Karachi", name="Ali")
```

**Output:** `Ali - Karachi`

**Rule:** Dono sath hon to **positional pehle**, keyword baad mein. `info(name="Ali", "Karachi")` **`SyntaxError`** hai.

### 3. Default Arguments

Parameter ko pehle se value de dete hain. Argument na diya jaye to **default** istemal hoti hai.

```python
def greet_user(name, message="Welcome"):
    print(message, name)

greet_user("Sara")
greet_user("Sara", "Good morning")
```

**Output:**

```text
Welcome Sara
Good morning Sara
```

**Rule:** `def` mein bina default wale parameters **pehle** likhein.

### 4. `*args`: kitne bhi positional arguments

Jab pata na ho ke **kitne** arguments aayenge. Python unhein **tuple** mein jama karta hai.

```python
def total(*numbers):
    print(numbers)
    return sum(numbers)

print(total(10, 20))
print(total(1, 2, 3, 4))
```

**Output:**

```text
(10, 20)
30
(1, 2, 3, 4)
10
```

### 5. `**kwargs`: kitne bhi keyword arguments

Python unhein **dictionary** mein jama karta hai.

```python
def show_profile(**details):
    for key, value in details.items():
        print(key, ":", value)

show_profile(name="Hira", age=21)
```

**Output:**

```text
name : Hira
age : 21
```

**Yaad rakhein:** asal cheez `*` aur `**` hain. `args` aur `kwargs` sirf riwayati naam hain.

### Sab ek sath (tarteeb)

```python
def order(customer, *items, payment="Cash", **extra):
    print(customer)
    print(items)
    print(payment)
    print(extra)

order("Ali", "Burger", "Fries", payment="Card", note="Spicy")
```

**Output:**

```text
Ali
('Burger', 'Fries')
Card
{'note': 'Spicy'}
```

### Sirf keyword se dena (`*`)

`*` ke baad wale parameters **sirf naam ke sath** diye ja sakte hain.

```python
def transfer(amount, *, to):
    print(amount, "bheje:", to)

transfer(500, to="Sana")
```

**Output:** `500 bheje: Sana`

### List ya Dictionary ko khol kar dena

```python
def add_three(a, b, c):
    return a + b + c

values = [1, 2, 3]
data = {"a": 4, "b": 5, "c": 6}

print(add_three(*values))
print(add_three(**data))
```

**Output:**

```text
6
15
```

| Qism | Syntax | Andar kya milta hai? |
| --- | --- | --- |
| Positional | `f(1, 2)` | Tarteeb se values |
| Keyword | `f(b=2, a=1)` | Naam se values |
| Default | `def f(a, b=5)` | Na dein to `5` |
| `*args` | `def f(*args)` | Tuple |
| `**kwargs` | `def f(**kwargs)` | Dictionary |

## Step 6: Scope (Local aur Global)

**Scope** batata hai ke variable program ke **kis hisse mein** istemal ho sakta hai.

> **Real life:** School ki **ghanti** poore school mein sunai deti hai (global). Class ke board par likhi baat sirf **usi class** mein nazar aati hai (local).

&#91;embedded content: Local aur Global scope\]

```python
school = "City School"      # global

def show():
    student = "Ayesha"      # local
    print(student)
    print(school)

show()
```

**Output:**

```text
Ayesha
City School
```

Function ke bahar `print(student)` likhein to **`NameError`** aayega.

### Ek jaise naam

```python
score = 10

def change():
    score = 50
    print("Andar:", score)

change()
print("Bahar:", score)
```

**Output:**

```text
Andar: 50
Bahar: 10
```

Andar wala `score` **alag local variable** hai.

### `global` keyword

```python
counter = 0

def increase():
    global counter
    counter = counter + 1

increase()
increase()
print(counter)
```

**Output:** `2`

**Professional mashwara:** `global` kam se kam use karein. Behtar tareeqa hai: **parameter se value lein aur `return` karein**.

```python
def increase_value(number):
    return number + 1

counter = 0
counter = increase_value(counter)
print(counter)
```

**Output:** `1`

## Step 7: Collections ke sath Functions

List, Tuple, Set aur Dictionary bhi **argument** ke taur par di ja sakti hain.

### List aur `for` loop

`data` parameter hai aur `marks` argument.

```python
def print_all(data):
    for item in data:
        print(item)

marks = [82, 45, 91]
print_all(marks)
```

**Output:**

```text
82
45
91
```

### Tuple aur Set

```python
def count_items(data):
    return len(data)

print(count_items((1, 2, 3)))
print(count_items({5, 5, 6}))
```

**Output:**

```text
3
2
```

### Dictionary

```python
def show_student(student):
    print(student["name"], student["marks"])

record = {"name": "Sana", "marks": 77}
show_student(record)
```

**Output:** `Sana 77`

### Zaroori: List function ke andar badal sakti hai

```python
def add_item(cart):
    cart.append("Eggs")

my_cart = ["Milk"]
add_item(my_cart)
print(my_cart)
```

**Output:** `['Milk', 'Eggs']`

Function ko **wahi list** milti hai, is liye asal list badal gayi. Asal ko bachana ho to **copy** bhejein: `add_item(my_cart.copy())`.

## Step 8: Mazeed Zaroori Concepts

### Function ke andar doosra function call karna

```python
def square(number):
    return number * number

def sum_of_squares(a, b):
    return square(a) + square(b)

print(sum_of_squares(3, 4))
```

**Output:** `25`

| Step | Call | Jawab |
| --- | --- | --- |
| 1 | `square(3)` | 9 |
| 2 | `square(4)` | 16 |
| 3 | `9 + 16` | 25 |

### Docstring

Function ki pehli line mein `""" """` ke andar likhi **wazahat**.

```python
def area(length, width):
    """Rectangle ka area return karta hai."""
    return length * width

print(area.__doc__)
```

**Output:** `Rectangle ka area return karta hai.`

### `pass`

Jab function ki body **baad mein** likhni ho:

```python
def coming_soon():
    pass

print(coming_soon())
```

**Output:** `None`

### Type Hints

Yeh batate hain ke **kis qism** ka data expected hai. Python inhein **zabardasti check nahi karta**.

```python
def multiply(a: int, b: int) -> int:
    return a * b

print(multiply(4, 5))
```

**Output:** `20`

### Function bhi ek value hai

```python
def shout(text):
    return text.upper()

def apply(action, word):
    return action(word)

print(apply(shout, "python"))
```

**Output:** `PYTHON`

Yahan `shout` **bina `()`** ke diya gaya hai. `apply` use andar call karta hai. Aise function ko **callback** kehte hain.

## Step 9: Lambda, `map`, `filter`, `sorted`

### Lambda kya hai?

**Lambda** ek chhota, **bina naam** wala function hai jo **ek line** (ek expression) mein likha jata hai.

```python
lambda parameters: expression
```

Pehle aam function:

```python
def double(x):
    return x * 2

print(double(5))
```

**Output:** `10`

Ab wahi kaam lambda se:

```python
print((lambda x: x * 2)(5))
```

**Output:** `10`

Lambda mein `return` **nahi likhte**. Expression ka jawab khud wapas aata hai.

### `map()`: har item ko badalna

**Do cheezein deni hain:** function, phir collection.

```python
prices = [100, 200, 300]

doubled = list(map(lambda p: p * 2, prices))
print(doubled)
```

**Output:** `[200, 400, 600]`

| `p` | Jawab |
| --- | --- |
| 100 | 200 |
| 200 | 400 |
| 300 | 600 |

### `filter()`: condition wale items

```python
marks = [82, 45, 91, 38]

passed = list(filter(lambda m: m >= 50, marks))
print(passed)
```

**Output:** `[82, 91]`

| `m` | `m >= 50` | Shamil? |
| --- | --- | --- |
| 82 | True | Haan |
| 45 | False | Nahi |
| 91 | True | Haan |
| 38 | False | Nahi |

`map` aur `filter` seedha list nahi dete, is liye `list()` lagaya.

### `sorted()` aur `key`

`key` batata hai ke **kis cheez ki bunyad** par tarteeb deni hai.

```python
students = [("Ali", 70), ("Sara", 95), ("Hira", 60)]

result = sorted(students, key=lambda s: s[1], reverse=True)
print(result)
```

**Output:** `[('Sara', 95), ('Ali', 70), ('Hira', 60)]`

|  | `def` | `lambda` |
| --- | --- | --- |
| Naam | Hota hai | Aam taur par nahi |
| Lines | Kai | Sirf ek expression |
| Kab use karein? | Bara ya baar baar wala kaam | Chhota, ek baar ka kaam |

## Step 10: Recursion

**Recursion** ka matlab hai function ka **khud ko call karna**.

> **Real life:** **Dabbe ke andar dabba.** Aap dabba kholti hain, andar ek aur dabba milta hai. Yeh tab tak chalta hai jab tak aisa dabba na aaye jis ke andar koi dabba nahi.

### Do zaroori hisse

| Hissa | Matlab |
| --- | --- |
| **Base case** | Woh condition jahan function ruk jata hai |
| **Recursive case** | Function khud ko **chhoti value** ke sath call karta hai |

### Simple Example: Countdown

```python
def countdown(n):
    if n == 0:
        print("Go!")
        return
    print(n)
    countdown(n - 1)

countdown(3)
```

**Output:**

```text
3
2
1
Go!
```

| Call | `n == 0` ? | Action |
| --- | --- | --- |
| `countdown(3)` | False | 3 print, phir `countdown(2)` |
| `countdown(2)` | False | 2 print, phir `countdown(1)` |
| `countdown(1)` | False | 1 print, phir `countdown(0)` |
| `countdown(0)` | True | Go! aur `return` |

### Factorial

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(4))
```

**Output:** `24`

&#91;embedded content: factorial(4) ki recursion\]

**Zaroori:** Base case na ho to calls rukte nahi aur **`RecursionError`** aata hai.

## Step 11: Solved Problems

### Problem 1: Even ya Odd

```python
def check_number(num):
    if num % 2 == 0:
        return "Even"
    return "Odd"

print(check_number(8))
print(check_number(7))
```

**Dry Run:**

| `num` | `num % 2` | Return |
| --- | --- | --- |
| 8 | 0 | Even |
| 7 | 1 | Odd |

**Output:**

```text
Even
Odd
```

### Problem 2: Sab se bara number (`max` ke baghair)

```python
def find_largest(numbers):
    largest = numbers[0]
    for num in numbers:
        if num > largest:
            largest = num
    return largest

print(find_largest([12, 45, 7, 30]))
```

Yeh function **khali list** ke liye nahi hai, kyun ke `numbers[0]` error dega.

**Dry Run:**

| `num` | `num > largest` ? | `largest` |
| --- | --- | --- |
| Shuru |  | 12 |
| 12 | False | 12 |
| 45 | True | 45 |
| 7 | False | 45 |
| 30 | False | 45 |

**Output:** `45`

### Problem 3: Prime Number (count ka tareeqa)

```python
def is_prime(number):
    count = 0
    for i in range(1, number + 1):
        if number % i == 0:
            count = count + 1
    return count == 2

print(is_prime(7))
print(is_prime(9))
```

**Dry Run (number = 7):**

| `i` | `7 % i` | `count` |
| --- | --- | --- |
| 1 | 0 | 1 |
| 2 | 1 | 1 |
| 3 | 1 | 1 |
| 4 | 3 | 1 |
| 5 | 2 | 1 |
| 6 | 1 | 1 |
| 7 | 0 | 2 |

**Dry Run (number = 9):**

| `i` | `9 % i` | `count` |
| --- | --- | --- |
| 1 | 0 | 1 |
| 2 | 1 | 1 |
| 3 | 0 | 2 |
| 4 | 1 | 2 |
| 5 | 4 | 2 |
| 6 | 3 | 2 |
| 7 | 2 | 2 |
| 8 | 1 | 2 |
| 9 | 0 | 3 |

**Output:**

```text
True
False
```

### Problem 4: Palindrome

```python
def is_palindrome(word):
    reversed_word = ""
    for ch in word:
        reversed_word = ch + reversed_word
    return word == reversed_word

print(is_palindrome("madam"))
print(is_palindrome("python"))
```

**Dry Run (`madam`):**

| `ch` | `reversed_word` |
| --- | --- |
| m | m |
| a | am |
| d | dam |
| a | adam |
| m | madam |

**Output:**

```text
True
False
```

### Problem 5: Bill with Discount

**Sawal:** Total 1000 ya zyada ho to 10 percent discount dein.

```python
def get_total(cart):
    total = 0
    for price in cart.values():
        total = total + price
    return total

def apply_discount(amount):
    if amount >= 1000:
        return amount - amount * 10 / 100
    return amount

cart = {"bag": 900, "book": 300}

total = get_total(cart)
final = apply_discount(total)

print(total)
print(final)
```

**Dry Run:**

| Step | Value |
| --- | --- |
| `get_total` mein `bag` ke baad | 900 |
| `book` ke baad | 1200 |
| `1200 >= 1000` | True |
| `1200 - 120` | 1080.0 |

**Output:**

```text
1200
1080.0
```

## Step 12: Common Mistakes aur Final Revision

### Common Mistakes

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `def greet()` | `def greet():` | Colon zaroori hai |
| `greet` likh kar chalne ki umeed | `greet()` | `()` ke baghair call nahi hota |
| Define se pehle call | Pehle `def`, phir call | Tab tak function bana nahi hota |
| `print` kar ke jawab aage istemal karna | `return` karein | Warna `None` milta hai |
| `return` ke baad code likhna | `return` aakhir mein | Baad wali line nahi chalti |
| `def f(a=1, b):` | `def f(b, a=1):` | Default wale baad mein |
| `def f(items=[]):` | `def f(items=None):` | Default list calls ke darmiyan **share** hoti hai |
| Recursion bina base case | Base case likhein | Warna `RecursionError` |

### Mutable Default wali ghalti

```python
def add_bad(item, items=[]):
    items.append(item)
    return items

print(add_bad("A"))
print(add_bad("B"))
```

**Output:**

```text
['A']
['A', 'B']
```

**Sahi tareeqa:**

```python
def add_good(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

print(add_good("A"))
print(add_good("B"))
```

**Output:**

```text
['A']
['B']
```

### Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| Function | Naam wala reusable code block |
| Define / Call | `def name():` / `name()` |
| Parameter / Argument | `def` mein naam / call mein value |
| `return` | Value wapas aur function khatam |
| `*args` / `**kwargs` | Tuple / Dictionary |
| Local / Global | Function ke andar / bahar |
| Docstring | Function ki wazahat |
| Lambda | Ek expression wala chhota function |
| `map` / `filter` | Badalna / chunna |
| Recursion | Khud ko call karna, base case zaroori |

**Aage ke advanced topics:** closures, decorators aur generators. Yeh is lecture ki bunyad pakki hone ke baad alag lecture mein parhaye jayein.

## Step 13: Practice Questions

**Hidayat:** Har solution mein function banayein aur use call karein.

**Question 1: Welcome Message**

- **Scenario:** Har naye student ko welcome message dena hai.
- **Task:** `welcome(name)` banayein aur `"Noor"` ke sath call karein.
- **Expected Output:** `Welcome Noor`

**Question 2: Rectangle Area**

- **Scenario:** Kamre ka area maloom karna hai.
- **Given:** length `12`, width `10`
- **Task:** Aisa function banayein jo area `return` kare.
- **Expected Output:** `120`

**Question 3: Delivery Charges**

- **Scenario:** Aam tor par delivery `200` hai, lekin kabhi alag ho sakti hai.
- **Task:** `total_bill(amount, delivery=200)` banayein. `total_bill(1000)` aur `total_bill(1000, 0)` print karein.
- **Expected Output:** `1200`, phir `1000`

**Question 4: Average (`*args`)**

- **Scenario:** Kitne bhi marks ka average chahiye.
- **Task:** `average(*marks)` banayein aur `average(70, 80, 90)` print karein.
- **Expected Output:** `80.0`

**Question 5: Pass List**

- **Scenario:** Sirf pass marks (50 ya zyada) chahiye.
- **Given:** `[35, 72, 49, 88]`
- **Task:** Function mein loop aur `append` use karein aur nayi list return karein.
- **Expected Output:** `[72, 88]`

**Question 6: Min aur Max**

- **Scenario:** Ek hi function se sab se chhoti aur bari qeemat chahiye.
- **Given:** `[450, 199, 320]`
- **Task:** Dono values `return` karein aur unpack kar ke print karein.
- **Expected Output:** `199`, phir `450`

**Question 7: Square List (`map` aur lambda)**

- **Scenario:** Har number ka square chahiye.
- **Given:** `[2, 3, 4]`
- **Task:** `map` aur `lambda` use karein.
- **Expected Output:** `[4, 9, 16]`

**Question 8: Sum with Recursion**

- **Scenario:** 1 se `n` tak ka sum chahiye.
- **Task:** `total(n)` recursion se banayein aur `total(5)` print karein.
- **Expected Output:** `15`
