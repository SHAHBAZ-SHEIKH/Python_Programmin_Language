# Python: Functions, Parameters aur Return

Dec 15, 2026 · @Shahbaz Ahmed

> **Note:** Is lecture mein hum **Functions** ko bunyad se seekhenge: function kya hai, kyun use karte hain, **parameter**, **argument** aur **return** kya hote hain. Har topic real-life example, chhote sawal (jaise area nikalna) aur dry run ke sath hai. Har step pichle step par bana hai, is liye tarteeb se parhein.

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Function kya hai? | Zaroorat aur fayde samajhna |
| 2 | Define aur Call | Function banana aur chalana |
| 3 | Parameters aur Arguments | Function ko data dena |
| 4 | `return` | Function se jawab wapas lena |
| 5 | Chhote Sawal | Area, perimeter, interest, temperature, even/odd |
| 6 | Default aur Keyword Arguments | Arguments dene ke aur tareeqe, multiple return |
| 7 | Scope | Local aur Global variable |
| 8 | Collections ke sath Functions | List, dictionary aur `*args` |
| 9 | Solved Problems | Concepts ko istemal karna |
| 10 | Mistakes aur Revision | Aam ghaltiyon se bachna |
| 11 | Practice Questions | Khud practice karna |

## Step 1: Function kya hai?

### Pehle masla dekhein

Farz karein hamein program mein ek welcome message dikhana hai:

```python
print("----------")
print("Welcome")
print("----------")
```

Agar yehi message program mein **10 jagah** chahiye to ye 3 lines **10 baar** likhni parengi. Aur agar message badalna ho to **10 jagah** tabdeeli karni hogi. Is se code lamba, ghalti ka khatra zyada aur maintenance mushkil ho jati hai.

### Hal: Function

**Function** code ka ek **naam wala block** hai jo **ek khaas kaam** karta hai. Hum use **ek baar** banate hain aur jitni baar chahein **call** karte hain.

```python
def show_welcome():
    print("----------")
    print("Welcome")
    print("----------")

show_welcome()
show_welcome()
```

**Output:**

```
----------
Welcome
----------
----------
Welcome
----------
```

> **Real-life example:** **Juicer machine.** Machine ek baar banti hai. Jab bhi juice chahiye, phal daalte hain (input), button dabate hain (call) aur juice milta hai (output). Har baar machine dobara nahi banani parti.

*Diagram: Function: input leta hai, kaam karta hai, output deta hai (function machine · input, function, output)*

Juicer ki tarah function bhi input leta hai, kaam karta hai aur output deta hai.

### Function kyun use karte hain?

| Fayda | Matlab |
| --- | --- |
| **Reusability** | Ek baar likhein, baar baar istemal karein |
| **Organized code** | Bara program chhote hisson mein taqseem ho jata hai |
| **Easy maintenance** | Tabdeeli sirf ek jagah karni parti hai |
| **Easy testing** | Har function alag check kiya ja sakta hai |

### Functions ki do qismein

| Qism | Matlab | Misaal |
| --- | --- | --- |
| **Built-in** | Python mein pehle se tayyar | `print()`, `len()`, `sum()` |
| **User-defined** | Jo hum khud banate hain | `show_welcome()` |

## Step 2: Function Define aur Call karna

### Syntax

```python
def function_name():
    # function ki body
```

| Hissa | Matlab |
| --- | --- |
| `def` | Function banane ka keyword |
| `function_name` | Function ka naam |
| `()` | Parameters yahan likhte hain (abhi khali) |
| `:` | Body shuru hone ki nishani |
| Indentation | Body 4 spaces ke sath likhte hain |

### Step A: Function define karein

```python
def greet():
    print("Assalam o Alaikum")
```

Sirf yeh likhne se **kuch print nahi hota**. Function sirf **bana** hai, chala nahi.

### Step B: Function call karein

```python
greet()
greet()
```

**Output:**

```
Assalam o Alaikum
Assalam o Alaikum
```

**Function call** ka matlab hai Python ko kehna: "ab is function ki body chalao". Call ke liye naam ke baad **`()`** zaroori hai.

### Program ka flow

```python
print("Start")
greet()
print("End")
```

**Output:**

```
Start
Assalam o Alaikum
End
```

**Dry Run:**

| Step | Kya hota hai |
| --- | --- |
| 1 | `print("Start")` chalta hai: Start |
| 2 | `greet()` call hui, Python function ki body mein jata hai |
| 3 | Body ki line chali: Assalam o Alaikum |
| 4 | Body khatam, Python wapas call wali jagah aata hai |
| 5 | `print("End")` chalta hai: End |

### Naam rakhne ke rules

| Sahi | Ghalat | Wajah |
| --- | --- | --- |
| `show_total` | `show total` | Space nahi chalta |
| `add2` | `2add` | Naam number se shuru nahi ho sakta |
| `print_name` | `def` | Keyword naam nahi ban sakta |

Naam aisa rakhein jo **kaam bataye**, chhote letters mein aur lafzon ke darmiyan `_` ke sath.

> **Scenario:** Ek school ke har report card ke upar school ka naam aur logo ki line print karni hai. Kya aap ek function banayenge ya 100 baar print likhenge? Kyun?

## Step 3: Parameters aur Arguments

### Zaroorat kyun?

`greet()` har baar **ek hi** message dikhata hai. Agar har student ka **alag naam** chahiye to function ko bahar se **data** dena hoga.

> **Real-life example:** **Chai banane wali machine.** Machine mein ek khali **khana** hai jahan cheeni ki miqdar likhni hoti hai (parameter). Har customer apni pasand ki miqdar (argument) deta hai: kisi ko 1 chamach, kisi ko 3.

| Lafz | Kahan likhte hain? | Matlab |
| --- | --- | --- |
| **Parameter** | `def` wali line mein | Khali jagah (variable) jis ka naam hum rakhte hain |
| **Argument** | Function call mein | Asal value jo parameter ko di jati hai |

### Ek Parameter

```python
def greet_student(name):
    print("Hello", name)

greet_student("Ayesha")
greet_student("Sana")
```

**Output:**

```
Hello Ayesha
Hello Sana
```

| Hissa | Matlab |
| --- | --- |
| `name` | **Parameter** (def ki line mein) |
| `"Ayesha"`, `"Sana"` | **Arguments** (call mein) |

*Diagram: Call ka argument, def ke parameter mein jata hai (argument to parameter)*

Call mein likhi value **argument** hai, aur `def` mein likha naam **parameter**.

**Dry Run:**

| Call | `name` ki value | Output |
| --- | --- | --- |
| `greet_student("Ayesha")` | `"Ayesha"` | Hello Ayesha |
| `greet_student("Sana")` | `"Sana"` | Hello Sana |

### Do Parameters

Parameters comma `,` se alag karte hain. Arguments **usi tarteeb** mein jate hain.

```python
def introduce(name, age):
    print(name, "ki umar", age, "hai")

introduce("Ayesha", 20)
```

**Output:**

```
Ayesha ki umar 20 hai
```

### Tadaad barabar honi chahiye

Jitne parameters, utne hi arguments dene parte hain.

```python
introduce("Ayesha")
```

**Output:**

```
TypeError: introduce() missing 1 required positional argument: 'age'
```

> **Scenario:** Ek restaurant ke order slip par customer ka naam aur table number print karna hai. Function ke kitne parameters honge aur unke naam kya rakhenge?

## Step 4: `return`: Function se jawab wapas lena

**`return`** function ka jawab **call karne wali jagah par wapas** bhejta hai. Is jawab ko variable mein rakh kar aage istemal kiya ja sakta hai.

> **Real-life example:** **ATM machine.** Screen par balance **dikhana** `print` jaisa hai. Haath mein **paise dena** `return` jaisa hai, kyun ke paise aap aage istemal kar sakte hain.

### Pehle `print` wala function

```python
def add_print(a, b):
    print(a + b)

result = add_print(5, 3)
print(result)
```

**Output:**

```
8
None
```

Function ne 8 sirf **screen par dikhaya**, wapas nahi bheja. Isliye `result` mein `None` (kuch nahi) aaya.

*Diagram: print sirf dikhata hai, return value wapas deta hai (print vs return)*

Upar wali row mein `result` khali raha, neeche wali row mein 8 mila jo aage istemal ho sakta hai.

### Ab `return` wala function

```python
def add(a, b):
    return a + b

result = add(5, 3)
print(result)
print(result * 2)
```

**Output:**

```
8
16
```

**Dry Run:**

| Step | Kya hua? |
| --- | --- |
| `add(5, 3)` | `a = 5`, `b = 3` |
| `return a + b` | `8` wapas call wali jagah gaya |
| `result = ...` | `result = 8` |
| `result * 2` | `16` |

### `return` function ko khatam kar deta hai

```python
def check():
    return "Done"
    print("Yeh line nahi chalegi")

print(check())
```

**Output:**

```
Done
```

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

```
Pass
Fail
```

|  | `print` | `return` |
| --- | --- | --- |
| Kaam | Screen par dikhana | Value wapas bhejna |
| Value aage istemal ho sakti hai? | Nahi | Haan |
| Function khatam hota hai? | Nahi | Haan |

> **Scenario:** Ek shop ke bill ka total nikal kar aap ko discount bhi lagana hai. Total nikalne wala function `print` kare ya `return`? Kyun?

## Step 5: Chhote Sawal (Parameters aur `return` ke sath)

Ab tak jo seekha, usay chhote real-life sawalon par lagate hain. Har sawal mein pehle **formula**, phir **function** aur phir **output** hai.

### Sawal 1: Rectangle ka Area

> **Real-life:** Kamre ke farsh par tiles lagwani hain, is liye kamre ka area chahiye.

**Formula:** Area = length × width

```python
def rectangle_area(length, width):
    return length * width

print(rectangle_area(12, 10))
```

**Output:**

```
120
```

**Dry Run:**

| Call | `length` | `width` | Return |
| --- | --- | --- | --- |
| `rectangle_area(12, 10)` | 12 | 10 | `12 * 10 = 120` |

### Sawal 2: Square ka Area (ek parameter)

```python
def square_area(side):
    return side * side

print(square_area(5))
```

**Output:**

```
25
```

### Sawal 3: Circle ka Area

> **Real-life:** Gol table ka upar wala hissa dhakne ke liye kapre ka size.

**Formula:** Area = 3.14 × radius × radius

```python
def circle_area(radius):
    return 3.14 * radius * radius

print(circle_area(7))
```

**Output:**

```
153.86
```

### Sawal 4: Triangle ka Area

**Formula:** Area = 0.5 × base × height

```python
def triangle_area(base, height):
    return 0.5 * base * height

print(triangle_area(10, 6))
```

**Output:**

```
30.0
```

### Sawal 5: Rectangle ka Perimeter

> **Real-life:** Plot ki fencing lagwani hai, to poori boundary ki lambai chahiye.

**Formula:** Perimeter = 2 × (length + width)

```python
def rectangle_perimeter(length, width):
    return 2 * (length + width)

print(rectangle_perimeter(12, 10))
```

**Output:**

```
44
```

### Sawal 6: Simple Interest

> **Real-life:** Bank mein 10000 rupay 2 saal ke liye 5 percent rate par jama kiye. Munafa kitna hoga?

**Formula:** Interest = (principal × rate × time) / 100

```python
def simple_interest(principal, rate, time):
    return principal * rate * time / 100

print(simple_interest(10000, 5, 2))
```

**Output:**

```
1000.0
```

### Sawal 7: Temperature: Celsius se Fahrenheit

**Formula:** F = C × 9 / 5 + 32

```python
def celsius_to_fahrenheit(c):
    return c * 9 / 5 + 32

print(celsius_to_fahrenheit(100))
print(celsius_to_fahrenheit(37))
```

**Output:**

```
212.0
98.6
```

### Sawal 8: Even ya Odd

```python
def check_number(num):
    if num % 2 == 0:
        return "Even"
    return "Odd"

print(check_number(8))
print(check_number(7))
```

**Output:**

```
Even
Odd
```

**Dry Run:**

| `num` | `num % 2` | Return |
| --- | --- | --- |
| 8 | 0 | Even |
| 7 | 1 | Odd |

### Sawal 9: Do numbers mein se bara

```python
def bigger(a, b):
    if a > b:
        return a
    return b

print(bigger(10, 25))
```

**Output:**

```
25
```

| Sawal | Parameters | Return |
| --- | --- | --- |
| Rectangle area | `length`, `width` | Area |
| Circle area | `radius` | Area |
| Simple interest | `principal`, `rate`, `time` | Interest |
| Even / Odd | `num` | `"Even"` ya `"Odd"` |

## Step 6: Default aur Keyword Arguments, Multiple Return

### Default Arguments

Parameter ko pehle se value de dete hain. Argument na diya jaye to **default** value istemal hoti hai.

> **Real-life:** Delivery ka aam charge 200 rupay hai, lekin kisi khaas offer par 0 bhi ho sakta hai.

```python
def total_bill(amount, delivery=200):
    return amount + delivery

print(total_bill(1000))
print(total_bill(1000, 0))
```

**Output:**

```
1200
1000
```

```python
def greet_user(name, message="Welcome"):
    print(message, name)

greet_user("Sara")
greet_user("Sara", "Good morning")
```

**Output:**

```
Welcome Sara
Good morning Sara
```

**Rule:** `def` mein bina default wale parameters **pehle** likhein, default wale baad mein.

### Positional aur Keyword Arguments

**Positional:** value **tarteeb (position)** ke hisaab se jati hai. **Keyword:** call mein **parameter ka naam** likhte hain, phir tarteeb ki pabandi nahi rehti.

```python
def info(name, city):
    print(name, "-", city)

info("Ali", "Karachi")
info("Karachi", "Ali")
info(city="Karachi", name="Ali")
```

**Output:**

```
Ali - Karachi
Karachi - Ali
Ali - Karachi
```

Dusri call mein tarteeb badalne se **matlab badal gaya**, jabke keyword wali call mein nahi badla.

| Qism | Syntax | Faida |
| --- | --- | --- |
| Positional | `info("Ali", "Karachi")` | Chhota aur seedha |
| Keyword | `info(city="Karachi", name="Ali")` | Parameters zyada hon to code saaf parha jata hai |
| Default | `def f(a, b=5)` | Argument na dein to `5` |

### Ek se zyada values return karna

```python
def calculate(a, b):
    return a + b, a - b

total, difference = calculate(10, 4)
print(total, difference)
print(calculate(10, 4))
```

**Output:**

```
14 6
(14, 6)
```

Python dono values ko **ek tuple** bana kar bhejta hai, aur hum use **unpack** karke alag alag variables mein rakh lete hain.

> **Scenario:** Ek shop ke bill mein item ki price aur quantity di jati hai. GST aam taur par 17 percent hai lekin kabhi kam bhi ho sakta hai. Function mein kaun sa parameter default hoga?

## Step 7: Scope (Local aur Global)

**Scope** batata hai ke variable program ke **kis hisse mein** istemal ho sakta hai.

> **Real-life example:** School ki **ghanti** poore school mein sunai deti hai (global). Class ke board par likhi baat sirf **usi class** mein nazar aati hai (local).

```python
school = "City School"      # global

def show():
    student = "Ayesha"      # local
    print(student)
    print(school)

show()
```

**Output:**

```
Ayesha
City School
```

| Variable | Kahan banaya | Kahan istemal ho sakta hai |
| --- | --- | --- |
| `school` | Function ke bahar | Poore program mein |
| `student` | Function ke ander | Sirf usi function mein |

*Diagram: Function andar ka bahar dekh sakta hai, bahar andar ka nahi (global aur local scope)*

Local variable sirf apne function ke andar nazar aata hai.

Function ke bahar `print(student)` likhein to error aata hai:

```python
print(student)
```

**Output:**

```
NameError: name 'student' is not defined
```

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

```
Andar: 50
Bahar: 10
```

Function wala `score` **alag local variable** hai, is liye bahar wala `score` nahi badla.

> **Professional mashwara:** Function ke andar bahar wala variable badalne ke bajaye **parameter se value lein aur `return` karein**:

```python
def increase_value(number):
    return number + 1

counter = 0
counter = increase_value(counter)
print(counter)
```

**Output:**

```
1
```

> **Scenario:** Ek function ke andar aap ne `discount = 100` banaya. Kya function ke bahar `print(discount)` chalega? Kyun?

## Step 8: Collections ke sath Functions

List aur dictionary bhi function ko **argument** ke taur par di ja sakti hain.

### List aur `for` loop

```python
def print_all(data):
    for item in data:
        print(item)

print_all([82, 45, 91])
```

**Output:**

```
82
45
91
```

### List ka Average

```python
def average(marks):
    return sum(marks) / len(marks)

print(average([70, 80, 90]))
```

**Output:**

```
80.0
```

### Dictionary

```python
def show_student(student):
    print(student["name"], student["marks"])

show_student({"name": "Sana", "marks": 77})
```

**Output:**

```
Sana 77
```

### Zaroori: List function ke andar badal sakti hai

```python
def add_item(cart):
    cart.append("Eggs")

my_cart = ["Milk"]
add_item(my_cart)
print(my_cart)
```

**Output:**

```
['Milk', 'Eggs']
```

Function ko **wahi list** milti hai, is liye asal list badal gayi. Asal ko bachana ho to copy bhejein: `add_item(my_cart.copy())`.

### `*args`: kitne bhi arguments

Jab pata na ho ke **kitne** arguments aayenge, to `*numbers` likhte hain. Python unhein **tuple** mein jama karta hai.

```python
def total(*numbers):
    print(numbers)
    return sum(numbers)

print(total(10, 20))
print(total(1, 2, 3, 4))
```

**Output:**

```
(10, 20)
30
(1, 2, 3, 4)
10
```

> **Scenario:** Ek teacher ko class ke kisi bhi tadaad ke students ke marks ka total nikalna hai. Kaun sa tareeqa (list parameter ya `*args`) behtar hoga?

## Step 9: Solved Problems (Aasan Sawal)

Har problem mein 3 cheezein dekhein: **parameters kya hain**, **function kya return karta hai**, aur **output kya aaya**.

### Problem 1: Do numbers ka Sum

> **Real-life:** Do dukanon ke bill ka total.

```python
def add(a, b):
    return a + b

print(add(10, 20))
```

**Dry Run:**

| `a` | `b` | `a + b` | Return |
| --- | --- | --- | --- |
| 10 | 20 | 30 | 30 |

**Output:**

```
30
```

### Problem 2: Percentage nikalna

> **Real-life:** 500 mein se 450 marks aaye. Percentage kitni hui?

**Formula:** Percentage = (obtained ÷ total) × 100

```python
def percentage(obtained, total):
    return obtained / total * 100

print(percentage(450, 500))
```

**Output:**

```
90.0
```

### Problem 3: Discount ke baad Price

> **Real-life:** 2000 rupay ki cheez par 10 percent discount hai. Ab qeemat kya hogi?

**Formula:** Final price = price − (price × discount ÷ 100)

```python
def final_price(price, discount):
    return price - price * discount / 100

print(final_price(2000, 10))
```

**Dry Run:**

| Step | Value |
| --- | --- |
| `price * discount / 100` | `2000 * 10 / 100 = 200.0` |
| `price - 200.0` | `1800.0` |

**Output:**

```
1800.0
```

### Problem 4: Positive, Negative ya Zero

```python
def check_sign(n):
    if n > 0:
        return "Positive"
    if n < 0:
        return "Negative"
    return "Zero"

print(check_sign(5), check_sign(-3), check_sign(0))
```

**Output:**

```
Positive Negative Zero
```

### Problem 5: Pura Naam banana

```python
def full_name(first, last):
    return first + " " + last

print(full_name("Ayesha", "Khan"))
```

**Output:**

```
Ayesha Khan
```

### Problem 6: 3 numbers ka Average

```python
def average3(a, b, c):
    return (a + b + c) / 3

print(average3(60, 70, 80))
```

**Output:**

```
70.0
```

### Problem 7: Table print karna (ek chhota loop)

```python
def print_table(n):
    for i in range(1, 6):
        print(n, "x", i, "=", n * i)

print_table(2)
```

**Output:**

```
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
2 x 4 = 8
2 x 5 = 10
```

Yahan function `return` nahi karta, sirf screen par dikhata hai, is liye `print` kaafi hai.

## Step 10: Common Mistakes aur Final Revision

### Common Mistakes

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `def greet()` | `def greet():` | Colon zaroori hai |
| `greet` likh kar chalne ki umeed | `greet()` | `()` ke baghair function call nahi hota |
| Define se pehle call | Pehle `def`, phir call | Tab tak function bana nahi hota |
| `print` kar ke jawab aage istemal karna | `return` karein | Warna `None` milta hai |
| `return` ke baad code likhna | `return` aakhir mein | Baad wali line nahi chalti |
| `def f(a=1, b):` | `def f(b, a=1):` | Default wale parameters baad mein aate hain |
| Arguments kam ya zyada dena | Parameters ke barabar dena | Warna `TypeError` aata hai |
| Function ke andar bana variable bahar istemal karna | `return` se wapas lein | Local variable bahar nazar nahi aata |

### Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| Function | Naam wala reusable code block |
| Define / Call | `def name():` / `name()` |
| Parameter / Argument | `def` mein naam / call mein asal value |
| `return` | Value wapas bhejta hai aur function khatam |
| `print` vs `return` | Dikhana vs wapas dena |
| Default argument | Argument na dein to default value |
| Local / Global | Function ke andar / bahar |
| `*args` | Kitne bhi arguments, tuple mein |
| Multiple return | Tuple ki shakal mein, unpack karein |

## Step 11: Practice Questions

**Hidayat:** Har sawal mein function banayein aur use call karein. Pehle `def`, phir `return`, phir `print(...)` likhein.

### Question 1: Welcome Message

**Scenario:** Har naye student ko welcome message dena hai.

**Given:** naam `"Noor"`

**Task:** `welcome(name)` banayein jo `Welcome` aur naam print kare.

**Expected Output:**

```
Welcome Noor
```

### Question 2: Double

**Scenario:** Ek dukan mein har cheez ki qeemat double karni hai.

**Given:** `15`

**Task:** `double(n)` banayein jo `n` ka double `return` kare.

**Expected Output:**

```
30
```

### Question 3: Rectangle ka Area

**Given:** length `8`, width `5`

**Task:** `rectangle_area(l, w)` banayein jo area `return` kare.

**Expected Output:**

```
40
```

### Question 4: Triangle ka Area

**Formula:** Area = 0.5 × base × height

**Given:** base `8`, height `5`

**Task:** `triangle_area(b, h)` banayein.

**Expected Output:**

```
20.0
```

### Question 5: Square ka Perimeter

**Scenario:** Square plot ke charon taraf fencing karni hai.

**Formula:** Perimeter = 4 × side

**Given:** side `6`

**Task:** `square_perimeter(s)` banayein.

**Expected Output:**

```
24
```

### Question 6: Circle ka Area

**Formula:** Area = 3.14 × radius × radius

**Given:** radius `10`

**Task:** `circle_area(r)` banayein.

**Expected Output:**

```
314.0
```

### Question 7: Even ya Odd

**Task:** `is_even(n)` banayein jo `True` ya `False` `return` kare. `10` aur `7` par call karein.

**Expected Output:**

```
True
False
```

### Question 8: Chhota Number

**Given:** `8` aur `3`

**Task:** `smaller(a, b)` banayein jo chhota number `return` kare.

**Expected Output:**

```
3
```

### Question 9: Temperature

**Formula:** F = C × 9 / 5 + 32

**Given:** `0` degree Celsius

**Task:** `c_to_f(c)` banayein.

**Expected Output:**

```
32.0
```

### Question 10: Delivery Charges (default value)

**Scenario:** Delivery ka aam charge 100 rupay hai, lekin kabhi free bhi hoti hai.

**Task:** `total_bill(amount, delivery=100)` banayein. `total_bill(500)` aur `total_bill(500, 0)` print karein.

**Expected Output:**

```
600
500
```
