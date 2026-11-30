# Python: List aur Tuple

> **Note:** Is lecture mein hum **List** aur **Tuple** seekhenge. Tarteeb yeh hai: pehle List ka concept, indexing, slicing aur methods, phir Tuple aur us ke methods, us ke baad in dono par **`for` loop**, aur aakhir mein solved problems aur practice questions.

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | List kya hai? | Ek variable mein kai values rakhna |
| 2 | Indexing aur Slicing | Values ko position se nikalna |
| 3 | List badalna aur Built-in Functions | Update, `len`, `sum`, `max`, `min`, `in` |
| 4 | List Methods | Add, remove, search aur sort karna |
| 5 | Tuple kya hai? | Aisa data jo badalna nahi chahiye |
| 6 | Tuple Methods aur farq | `count`, `index`, List vs Tuple |
| 7 | `for` loop with List aur Tuple | Har item par ek ek kar ke kaam |
| 8 | Solved Problems | Concepts ko istemal karna |
| 9 | Mistakes aur Revision | Aam ghaltiyon se bachna |
| 10 | Practice Questions | Khud mashq karna |

## Step 1: List kya hai?

### Pehle masla dekhein

Agar 4 phalon ke naam rakhne hon:

```python
fruit1 = "Apple"
fruit2 = "Mango"
fruit3 = "Banana"
fruit4 = "Orange"
```

100 naam hon to 100 variables banane parenge, jo mushkil aur be-tarteeb hai.

### List ka hal

**List** ek aisa data type hai jo **ek variable mein kai values** ko **tarteeb (order)** ke sath rakhta hai. List **square brackets `[ ]`** se banti hai.

```python
fruits = ["Apple", "Mango", "Banana", "Orange"]
print(fruits)
```

**Output:**

```text
['Apple', 'Mango', 'Banana', 'Orange']
```

&#91;embedded content: List ki banawat\]

> **Real life:** **Bazaar ki shopping list.** Ek hi kaghaz par kai cheezein tarteeb se likhi hoti hain. Aap nayi cheez likh sakte hain, kaat sakte hain ya badal sakte hain.

### List kyun use karte hain?

| Khoobi | Matlab | Misaal |
| --- | --- | --- |
| **Ordered** | Items usi tarteeb mein rehte hain | Pehla item pehla hi rehta hai |
| **Mutable (changeable)** | Banane ke baad badal sakte hain | Naya item add karna |
| **Duplicates allowed** | Ek value kai baar aa sakti hai | `[50, 50, 60]` |
| **Mixed data** | Alag alag qism ka data | `["Ali", 20, True]` |

### List banane ke tareeqe

```python
empty = []                          # khali list
marks = [82, 45, 91]                # numbers
names = ["Ayesha", "Sana"]          # strings
mixed = ["Ali", 20, 5.9, True]      # mixed data

print(type(marks))
```

**Output:** `<class 'list'>`

| Hissa | Matlab |
| --- | --- |
| `marks` | List ka naam |
| `[ ]` | List ki shuruaat aur end |
| `82`, `45`, `91` | **Items (elements)** |
| `,` | Do items ko alag karta hai |

## Step 2: Indexing aur Slicing

### Index kya hota hai?

**Index** list ke item ki **position ka number** hai. Python mein index **`0` se shuru** hota hai.

> **Real life:** Cinema ki seats par number likhe hote hain. Number se aap seedha apni seat tak pohanchte hain.

&#91;embedded content: Positive aur negative index\]

### Ek item nikalna

```python
fruits = ["Apple", "Mango", "Banana", "Orange"]

print(fruits[0])     # pehla item
print(fruits[2])     # teesra item
print(fruits[-1])    # aakhri item
```

**Output:**

```text
Apple
Banana
Orange
```

**Dhyan dein:** Is list mein index `0` se `3` tak hain. `fruits[4]` likhne par **`IndexError`** aata hai.

### Slicing kya hoti hai?

**Slicing** ka matlab hai list ka **ek hissa** nikalna. Is se **nayi list** banti hai.

```python
list_name[start:stop]
```

`range()` ki tarah yahan bhi **`stop` wala index shamil nahi hota**.

```python
numbers = [10, 20, 30, 40, 50]

print(numbers[1:4])    # index 1, 2, 3
print(numbers[:3])     # shuru se index 2 tak
print(numbers[2:])     # index 2 se aakhir tak
print(numbers[::2])    # har doosra item
```

**Output:**

```text
[20, 30, 40]
[10, 20, 30]
[30, 40, 50]
[10, 30, 50]
```

| Slice | Kaun se index? | Natija |
| --- | --- | --- |
| `numbers[1:4]` | 1, 2, 3 | `[20, 30, 40]` |
| `numbers[:3]` | 0, 1, 2 | `[10, 20, 30]` |
| `numbers[2:]` | 2, 3, 4 | `[30, 40, 50]` |
| `numbers[::2]` | 0, 2, 4 | `[10, 30, 50]` |

## Step 3: List badalna aur Built-in Functions

### Item update karna (Mutable)

List **mutable** hai, yaani us ka item badla ja sakta hai.

```python
fruits = ["Apple", "Mango", "Banana"]

fruits[1] = "Grapes"
print(fruits)
```

**Output:** `['Apple', 'Grapes', 'Banana']`

### Built-in Functions

Yeh Python ke tayyar functions hain. List ko **brackets ke andar** diya jata hai.

```python
marks = [70, 85, 60, 95]

print(len(marks))    # kitne items
print(sum(marks))    # tamam ka jama
print(max(marks))    # sab se bara
print(min(marks))    # sab se chhota
```

**Output:**

```text
4
310
95
60
```

| Function | Kaam | Natija |
| --- | --- | --- |
| `len(marks)` | Items ki tadaad | `4` |
| `sum(marks)` | Numbers ka jama | `310` |
| `max(marks)` | Sab se bari value | `95` |
| `min(marks)` | Sab se chhoti value | `60` |

### `in`: item mojood hai ya nahi?

```python
fruits = ["Apple", "Mango"]

print("Mango" in fruits)
print("Kiwi" in fruits)
```

**Output:**

```text
True
False
```

## Step 4: List Methods

### Method kya hota hai?

**Method** woh function hai jo kisi data ke sath **dot** laga kar call hota hai.

```python
list_name.method_name(argument)
```

| Hissa | Matlab |
| --- | --- |
| `list_name` | Kis list par kaam karna hai |
| `.method_name` | Kaun sa kaam karna hai |
| `argument` | Method ko di jane wali value (har method ko zaroorat nahi) |

**Function aur Method mein farq:** `len(fruits)` function hai. `fruits.append("Kiwi")` method hai.

### Tamam Methods ek nazar mein

| Method | Kitne arguments? | Kaam |
| --- | --- | --- |
| `append(item)` | 1 | Aakhir mein item add |
| `insert(index, item)` | 2 | Di gayi position par add |
| `extend(other_list)` | 1 | Doosri list ke items add |
| `remove(item)` | 1 | Value se pehla match hatana |
| `pop()` / `pop(index)` | 0 ya 1 | Item nikalna aur **wapas dena** |
| `clear()` | 0 | List khali karna |
| `index(item)` | 1 (aam istemal) | Item ki position batana |
| `count(item)` | 1 | Item kitni baar hai |
| `sort()` | 0 (aam istemal) | Tarteeb dena |
| `reverse()` | 0 | Tarteeb ulti karna |
| `copy()` | 0 | List ki alag copy banana |

&#91;embedded content: append, insert aur pop\]

### 1. `append()`: aakhir mein add karna

> **Real life:** Qatar mein naya banda **sab se peeche** khara hota hai.

```python
fruits = ["Apple", "Mango"]

fruits.append("Banana")
print(fruits)
```

**Output:** `['Apple', 'Mango', 'Banana']`

### 2. `insert()`: khaas position par add karna

**Pehla argument:** index. **Doosra argument:** item.

```python
fruits = ["Apple", "Mango"]

fruits.insert(1, "Kiwi")
print(fruits)
```

**Output:** `['Apple', 'Kiwi', 'Mango']`

Peeche wale items ek position aage khisak jate hain.

### 3. `extend()`: doosri list jorna

```python
fruits = ["Apple", "Mango"]

fruits.extend(["Banana", "Orange"])
print(fruits)
```

**Output:** `['Apple', 'Mango', 'Banana', 'Orange']`

| Likha hua | Natija |
| --- | --- |
| `a.append([3, 4])` jab `a = [1, 2]` | `[1, 2, [3, 4]]` (poori list **ek item** bani) |
| `a.extend([3, 4])` jab `a = [1, 2]` | `[1, 2, 3, 4]` (items **alag alag** jure) |

### 4. `remove()`: value se hatana

```python
fruits = ["Apple", "Mango", "Apple"]

fruits.remove("Apple")
print(fruits)
```

**Output:** `['Mango', 'Apple']`

Sirf **pehla** `Apple` hata. Value list mein na ho to **`ValueError`** aata hai.

### 5. `pop()`: position se nikalna

```python
fruits = ["Apple", "Mango", "Banana"]

last = fruits.pop()       # aakhri item
first = fruits.pop(0)     # index 0 wala item

print(last)
print(first)
print(fruits)
```

**Output:**

```text
Banana
Apple
['Mango']
```

| `remove()` | `pop()` |
| --- | --- |
| **Value** deni hoti hai | **Index** de sakte hain |
| Kuch wapas nahi deta (`None`) | Nikala hua item wapas deta hai |

### 6. `clear()`: poori list khali karna

```python
cart = ["Pen", "Book"]

cart.clear()
print(cart)
```

**Output:** `[]`

### 7. `index()`: position maloom karna

```python
cities = ["Karachi", "Lahore", "Quetta"]

print(cities.index("Lahore"))
```

**Output:** `1`

Item na mile to **`ValueError`** aata hai. Is liye pehle `in` se check kar sakte hain.

### 8. `count()`: kitni baar mojood hai

```python
votes = ["Ali", "Sara", "Ali", "Ali"]

print(votes.count("Ali"))
```

**Output:** `3`

### 9. `sort()`: tarteeb dena

```python
marks = [70, 95, 60, 85]

marks.sort()
print(marks)

marks.sort(reverse=True)
print(marks)
```

**Output:**

```text
[60, 70, 85, 95]
[95, 85, 70, 60]
```

`reverse=True` ka matlab hai **bare se chhota**.

### 10. `reverse()`: tarteeb ulti karna

```python
numbers = [3, 1, 2]

numbers.reverse()
print(numbers)
```

**Output:** `[2, 1, 3]`

`reverse()` sirf **ulta** karta hai, sort **nahi** karta.

### 11. `copy()`: alag copy banana

```python
original = [1, 2, 3]
duplicate = original.copy()

duplicate.append(4)

print(original)
print(duplicate)
```

**Output:**

```text
[1, 2, 3]
[1, 2, 3, 4]
```

`duplicate = original` likhne se **nayi list nahi banti**. Dono naam **ek hi list** ko kehte hain.

### Bohat Zaroori: `None` wali ghalti

`append`, `insert`, `extend`, `remove`, `clear`, `sort` aur `reverse` **isi list ko badalte hain** aur `None` return karte hain.

```python
numbers = [3, 1, 2]

result = numbers.sort()

print(result)
print(numbers)
```

**Output:**

```text
None
[1, 2, 3]
```

## Step 5: Tuple kya hai?

**Tuple** bhi kai values ko tarteeb se rakhta hai, lekin banne ke baad **badla nahi ja sakta**. Is khoobi ko **Immutable** kehte hain. Tuple **round brackets `( )`** se banta hai.

> **Real life:** **Date of birth** certificate par chhap jati hai. Aap use parh sakte hain, lekin apni marzi se badal nahi sakte.

&#91;embedded content: List aur Tuple ka bunyadi farq\]

### Tuple kyun use karte hain?

| Wajah | Matlab | Misaal |
| --- | --- | --- |
| **Data mehfooz** | Ghalti se tabdeeli nahi hoti | Date of birth |
| **Fixed data** | Jo values tay hain | Hafte ke dinon ke naam |
| **Wazeh irada** | Code parhne wala samajhta hai ke data nahi badlega | Location ke coordinates |

### Tuple banana

```python
days = ("Monday", "Tuesday", "Wednesday")

print(days)
print(type(days))
```

**Output:**

```text
('Monday', 'Tuesday', 'Wednesday')
<class 'tuple'>
```

### Ek item wala Tuple (zaroori baat)

```python
a = (5)
b = (5,)

print(type(a))
print(type(b))
```

**Output:**

```text
<class 'int'>
<class 'tuple'>
```

Ek item wale tuple mein **comma lagana zaroori** hai.

### Indexing aur Slicing

Tarika **bilkul List jaisa** hai. Item nikalte waqt bhi **square brackets** lagte hain.

```python
days = ("Monday", "Tuesday", "Wednesday")

print(days[0])
print(days[-1])
print(days[0:2])
```

**Output:**

```text
Monday
Wednesday
('Monday', 'Tuesday')
```

### Badalne ki koshish

```python
days[0] = "Sunday"
```

**Output:** `TypeError: 'tuple' object does not support item assignment`

Isi wajah se tuple mein `append`, `remove` aur `sort` jaise methods **nahi** hote.

### Packing aur Unpacking

**Packing:** kai values ko ek tuple mein rakhna. **Unpacking:** tuple ki values ko alag alag variables mein nikalna.

```python
student = ("Ayesha", 20, "Python")     # packing

name, age, course = student            # unpacking

print(name)
print(age)
print(course)
```

**Output:**

```text
Ayesha
20
Python
```

Variables ki tadaad aur items ki tadaad **barabar** honi chahiye, warna `ValueError` aata hai.

## Step 6: Tuple Methods aur List se farq

Tuple ke sirf **do methods** hain, kyun ke dono data ko **badalte nahi**.

| Method | Kitne arguments? | Kya return karta hai? |
| --- | --- | --- |
| `count(item)` | 1 | Item kitni baar hai |
| `index(item)` | 1 (aam istemal) | Pehle match ka index |

```python
grades = ("A", "B", "A", "C", "A")

print(grades.count("A"))
print(grades.index("C"))
```

**Output:**

```text
3
3
```

Yahan `A` **3 baar** hai, aur `C` **index 3** par hai.

### Built-in Functions bhi chalte hain

```python
prices = (250, 100, 400)

print(len(prices))
print(sum(prices))
print(max(prices))
print(min(prices))
print(100 in prices)
```

**Output:**

```text
3
750
400
100
True
```

### Tuple ko badalna zaroori ho to?

Tuple ko **list** mein badlein, tabdeeli karein, phir **naya tuple** banayein.

```python
colors = ("Red", "Green")

temp = list(colors)
temp.append("Blue")
colors = tuple(temp)

print(colors)
```

**Output:** `('Red', 'Green', 'Blue')`

### List vs Tuple

|  | List | Tuple |
| --- | --- | --- |
| Brackets | `[ ]` | `( )` |
| Badal sakte hain? | Haan (Mutable) | Nahi (Immutable) |
| Methods | Kai (add, remove, sort) | Sirf `count`, `index` |
| Kab use karein? | Data badalta ho | Data fixed ho |
| Misaal | Shopping cart | Date of birth |

## Step 7: List aur Tuple par `for` Loop

### Zaroorat kyun?

5 items ko alag alag `print` karne ke liye 5 lines chahiye. 100 items hon to 100 lines. `for` loop yehi kaam **do lines** mein karta hai.

### Syntax

```python
for item in list_name:
    # item par kaam
```

| Hissa | Matlab |
| --- | --- |
| `for` | Loop shuru |
| `item` | Har chakkar mein ek value (naam aap ki marzi) |
| `in` | "Is ke andar se" |
| `list_name` | Jis list ya tuple par loop chalana hai |

> **Real life:** Teacher attendance register se **ek ek naam** parhti hain, jab tak naam khatam na ho jayein.

&#91;embedded content: List par for loop\]

### Tareeqa 1: Seedha items par loop

```python
fruits = ["Apple", "Mango", "Banana"]

for fruit in fruits:
    print(fruit)
```

**Output:**

```text
Apple
Mango
Banana
```

**Dry Run:**

| Chakkar | `fruit` | Output |
| --- | --- | --- |
| 1 | `"Apple"` | Apple |
| 2 | `"Mango"` | Mango |
| 3 | `"Banana"` | Banana |
| (khatam) |  | Loop ruk gaya |

### Tareeqa 2: Index ke sath (`range` aur `len`)

Jab **position** bhi chahiye ho:

```python
fruits = ["Apple", "Mango", "Banana"]

for i in range(len(fruits)):
    print(i, fruits[i])
```

**Output:**

```text
0 Apple
1 Mango
2 Banana
```

`len(fruits)` `3` deta hai, is liye `range(3)` se `0, 1, 2` milte hain.

| Chakkar | `i` | `fruits[i]` |
| --- | --- | --- |
| 1 | 0 | Apple |
| 2 | 1 | Mango |
| 3 | 2 | Banana |

| Zaroorat | Tareeqa |
| --- | --- |
| Sirf value chahiye | `for fruit in fruits:` |
| Index bhi chahiye ya item update karna hai | `for i in range(len(fruits)):` |

### Tuple par loop

Tarika **bilkul wahi** hai.

```python
days = ("Monday", "Tuesday")

for day in days:
    print(day)
```

**Output:**

```text
Monday
Tuesday
```

### Loop ke sath Total

```python
prices = [100, 200, 300]
total = 0

for price in prices:
    total = total + price

print(total)
```

**Output:** `600`

| Chakkar | `price` | `total` |
| --- | --- | --- |
| Shuru |  | 0 |
| 1 | 100 | 100 |
| 2 | 200 | 300 |
| 3 | 300 | 600 |

### Loop ke andar `if`

```python
marks = [82, 45, 91, 38]

for mark in marks:
    if mark >= 50:
        print(mark, "Pass")
    else:
        print(mark, "Fail")
```

**Output:**

```text
82 Pass
45 Fail
91 Pass
38 Fail
```

### Nayi List banana (`append` ke sath)

```python
numbers = [1, 2, 3]
squares = []

for num in numbers:
    squares.append(num * num)

print(squares)
```

**Output:** `[1, 4, 9]`

| Chakkar | `num` | `squares` |
| --- | --- | --- |
| Shuru |  | `[]` |
| 1 | 1 | `[1]` |
| 2 | 2 | `[1, 4]` |
| 3 | 3 | `[1, 4, 9]` |

### List ke andar Tuples

```python
students = [("Ayesha", 82), ("Sana", 45)]

for name, marks in students:
    print(name, marks)
```

**Output:**

```text
Ayesha 82
Sana 45
```

Har chakkar mein ek tuple aata hai aur **unpack** ho kar `name` aur `marks` mein chala jata hai.

## Step 8: Solved Problems

### Problem 1: Sab se bara number (`max` ke baghair)

**Input:** `[25, 80, 12, 64]`

**Step by step soch:**

1. Pehle item ko `largest` maan lein.
2. Har number ko `largest` se compare karein.
3. Bara mile to `largest` update karein.

```python
numbers = [25, 80, 12, 64]
largest = numbers[0]

for num in numbers:
    if num > largest:
        largest = num

print("Largest:", largest)
```

**Dry Run:**

| `num` | `num > largest` ? | `largest` |
| --- | --- | --- |
| Shuru |  | 25 |
| 25 | False | 25 |
| 80 | True | 80 |
| 12 | False | 80 |
| 64 | False | 80 |

**Output:** `Largest: 80`

### Problem 2: Even numbers ki nayi list

**Input:** `[1, 2, 3, 4, 5, 6]`

```python
numbers = [1, 2, 3, 4, 5, 6]
evens = []

for num in numbers:
    if num % 2 == 0:
        evens.append(num)

print(evens)
```

**Dry Run:**

| `num` | `num % 2 == 0` ? | `evens` |
| --- | --- | --- |
| 1 | False | `[]` |
| 2 | True | `[2]` |
| 3 | False | `[2]` |
| 4 | True | `[2, 4]` |
| 5 | False | `[2, 4]` |
| 6 | True | `[2, 4, 6]` |

**Output:** `[2, 4, 6]`

### Problem 3: Duplicate values hatana

**Input:** `["Ali", "Sara", "Ali", "Hira", "Sara"]`

**Soch:** Naam nayi list mein sirf tab daalein jab woh pehle se mojood **na** ho.

```python
names = ["Ali", "Sara", "Ali", "Hira", "Sara"]
unique = []

for name in names:
    if name not in unique:
        unique.append(name)

print(unique)
```

**Dry Run:**

| `name` | Pehle se mojood? | `unique` |
| --- | --- | --- |
| Ali | Nahi | `['Ali']` |
| Sara | Nahi | `['Ali', 'Sara']` |
| Ali | Haan | `['Ali', 'Sara']` |
| Hira | Nahi | `['Ali', 'Sara', 'Hira']` |
| Sara | Haan | `['Ali', 'Sara', 'Hira']` |

**Output:** `['Ali', 'Sara', 'Hira']`

### Problem 4: List mein item search karna (`break`)

**Input:** `["Pen", "Book", "Bag"]`, search `"Book"`

```python
items = ["Pen", "Book", "Bag"]
search = "Book"
found = False

for item in items:
    if item == search:
        found = True
        break

if found:
    print(search, "mil gaya")
else:
    print(search, "nahi mila")
```

**Dry Run:**

| `item` | `item == search` ? | `found` | Action |
| --- | --- | --- | --- |
| Pen | False | False | Aage |
| Book | True | True | `break` |

`Bag` check hi nahi hua.

**Output:** `Book mil gaya`

### Problem 5: Shopping Cart

**Sawal:** Cart mein item add karein, ek item hatayein, phir tamam items number ke sath print karein.

```python
cart = ["Milk", "Bread"]

cart.append("Eggs")
cart.remove("Bread")

for i in range(len(cart)):
    print(i + 1, cart[i])

print("Total items:", len(cart))
```

**Dry Run:**

| Line | `cart` / Output |
| --- | --- |
| Shuru | `['Milk', 'Bread']` |
| `append("Eggs")` | `['Milk', 'Bread', 'Eggs']` |
| `remove("Bread")` | `['Milk', 'Eggs']` |
| `i = 0` | `1 Milk` |
| `i = 1` | `2 Eggs` |

**Output:**

```text
1 Milk
2 Eggs
Total items: 2
```

## Step 9: Common Mistakes aur Final Revision

### Common Mistakes

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| 3 items wali list mein `fruits[3]` | `fruits[2]` | Index `0` se shuru hota hai |
| `fruits = fruits.append("Kiwi")` | `fruits.append("Kiwi")` | `append` `None` return karta hai |
| `x = marks.sort()` | `marks.sort()` phir `marks` use karein | `sort` `None` return karta hai |
| `fruits.remove(0)` (index hatana ho) | `fruits.pop(0)` | `remove` value leta hai |
| `fruits.append("A", "B")` | `fruits.extend(["A", "B"])` | `append` sirf ek argument leta hai |
| `t = (5)` (tuple chahiye) | `t = (5,)` | Comma ke baghair `int` banta hai |
| `days[0] = "Sunday"` (tuple) | List use karein | Tuple immutable hai |
| `for i in len(fruits):` | `for i in range(len(fruits)):` | `len` sirf ek number deta hai |
| `new = old` ko copy samajhna | `new = old.copy()` | Warna dono ek hi list hain |

### Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| List | `[ ]`, ordered, mutable |
| Tuple | `( )`, ordered, immutable |
| Index | `0` se shuru, `-1` aakhri item |
| Slicing | `[start:stop]`, `stop` shamil nahi |
| Add | `append`, `insert`, `extend` |
| Remove | `remove`, `pop`, `clear` |
| Search aur ginti | `index`, `count`, `in` |
| Tarteeb | `sort`, `reverse` |
| Tuple methods | `count`, `index` |
| Loop | `for item in list_name:` |
| Loop with index | `for i in range(len(list_name)):` |

## Step 10: Practice Questions

**Hidayat:** Har question mein output ke liye `print()` use karein.

### Section A: List ki Bunyad

**Question 1: Favourite Subjects**

- **Scenario:** Ek student apne pasandida subjects ki list banati hai.
- **Given:** `subjects = ["Math", "English", "Science"]`
- **Task:** Pehla aur aakhri subject print karein.
- **Expected Output:**

```text
Math
Science
```

**Question 2: Slicing**

- **Scenario:** Result list mein se darmiyan ke marks chahiye.
- **Given:** `marks = [40, 55, 70, 85, 90]`
- **Task:** Slicing se `55, 70, 85` nikalein.
- **Expected Output:** `[55, 70, 85]`

### Section B: List Methods

**Question 3: Queue Management**

- **Scenario:** Bank ki qatar mein naya customer aata hai aur pehle wale ka kaam ho jata hai.
- **Given:** `queue = ["Ali", "Sara"]`
- **Task:** `"Hira"` ko aakhir mein add karein, phir pehle customer ko `pop` se nikalein aur list print karein.
- **Expected Output:** `['Sara', 'Hira']`

**Question 4: Rank List**

- **Scenario:** Teacher ko marks bare se chhote ki tarteeb mein chahiye.
- **Given:** `marks = [66, 91, 78]`
- **Task:** `sort()` use karein.
- **Expected Output:** `[91, 78, 66]`

### Section C: Tuple

**Question 5: Student Record**

- **Scenario:** Student ka fixed record alag variables mein chahiye.
- **Given:** `record = ("Noor", 101, "CIT")`
- **Task:** Unpacking kar ke teeno values print karein.
- **Expected Output:**

```text
Noor
101
CIT
```

**Question 6: Attendance Count**

- **Scenario:** Hafte ki attendance tuple mein hai (`P` present, `A` absent).
- **Given:** `attendance = ("P", "A", "P", "P", "A", "P")`
- **Task:** Present ke din ginein.
- **Expected Output:** `4`

### Section D: `for` Loop

**Question 7: Bill Total**

- **Scenario:** Dukan ka total bill nikalna hai.
- **Given:** `bill = [120, 80, 300]`
- **Task:** `sum()` ke baghair loop se total nikalein.
- **Expected Output:** `500`

**Question 8: Numbered Menu**

- **Scenario:** Restaurant ka menu number ke sath dikhana hai.
- **Given:** `menu = ("Biryani", "Karahi", "Naan")`
- **Task:** `range(len(menu))` use karein.
- **Expected Output:**

```text
1 Biryani
2 Karahi
3 Naan
```

**Question 9: Pass Students**

- **Scenario:** Sirf pass marks (50 ya zyada) ki nayi list banani hai.
- **Given:** `marks = [35, 72, 49, 88]`
- **Task:** Loop, `if` aur `append` use karein.
- **Expected Output:** `[72, 88]`

**Question 10: Sab se chhoti qeemat**

- **Scenario:** Sab se sasti cheez ki qeemat maloom karni hai.
- **Given:** `prices = [450, 199, 320, 275]`
- **Task:** `min()` ke baghair loop se nikalein.
- **Expected Output:** `199`
