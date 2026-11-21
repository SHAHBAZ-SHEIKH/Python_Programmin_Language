# Python: for Loop

> **Note:** Is lecture mein hum **Loop** ka concept, **`for` loop** aur **`range()`** ka syntax, diagram aur dry run, aur phir **List ke sath `for` loop** seekhenge. (JavaScript ke **Array** ko Python mein **List** kehte hain.) List ki bunyad pehle ho chuki hai, is liye wahan sirf ek chhota recap hai.

---

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Loop kya hai? | Repetition ka concept |
| 2 | `for` loop aur `range()` ka Syntax | Teen cheezein samajhna: start, stop, step |
| 3 | `for` loop kaise kaam karta hai | Diagram aur dry run |
| 4 | `for` loop ke Examples | Counting, countdown, table, sum |
| 5 | List ke sath `for` loop | Dono ko mila kar use karna |
| 6 | Common Mistakes | Aam ghaltiyan |
| 7 | Practice Questions | Khud karke seekhna |

---

## Diagram kaise parhein? (Pehle yeh samjhein)

Is lecture ke diagrams isi rule par bane hain:

```
┌─────────────┐
│ condition?  │── true ──►  Yeh kaam hoga
└─────────────┘
   │
 false
   │
   ▼
 Agla step
```

**Asaan rule:** Box = sawal. **Right = Haan (true)**. **Neeche = Naa (false)**.

---

## Step 1: Loop kya hai?

### Pehle masla dekhein

Agar `"Hello"` 5 baar print karna ho:

```python
print("Hello")
print("Hello")
print("Hello")
print("Hello")
print("Hello")
```

Agar 1000 baar print karna ho to 1000 lines likhni parengi, jo mumkin nahi.

### Loop ka hal

**Loop** ek aisa tareeqa hai jis se hum **ek kaam ko bar bar (repeat)** karwate hain.

### Real life example

> Teacher kehti hain: **"10 sit-ups karo."**
>
> Aap ek sit-up karti hain, gintee badhati hain (1, 2, 3...), aur 10 par ruk jati hain.

| Real life | Loop mein |
| --- | --- |
| Gintee kahan se shuru karni hai (1) | **start** |
| "10 tak karna hai" | **stop** |
| Har sit-up ke baad gintee kitni badhani hai | **step** |
| Sit-up karna | **Loop ka kaam (body)** |

### Loop kyun use karte hain?

- Ek kaam **bohat baar** karne ke liye, kam code mein.
- List ki **saari values** ko ek ek kar ke parhne ke liye.
- Numbers ki table, counting, total nikalne ke liye.

Python mein do loops hain: `for` aur `while`. Hum sab se pehle **`for` loop** seekhenge.

---

## Step 2: `for` Loop aur `range()` ka Syntax

### `range()` kya hai?

`range()` Python ka built-in function hai jo **numbers ki ek silsila (sequence)** banata hai. `for` loop in numbers ko ek ek kar ke leta hai.

### Syntax

```python
for i in range(start, stop, step):
    # Yeh code bar bar chalega
```

| Hissa | Matlab | Default (na likhein to) |
| --- | --- | --- |
| `i` | Gintee ka variable (har chakkar mein nayi value) | |
| **start** | Kis number se shuru karna hai | `0` |
| **stop** | Kahan ruk jana hai (**yeh number shamil nahi hota**) | Zaroori hai |
| **step** | Har baar kitna badhana hai | `1` |

**Sab se zaroori baat:** `stop` wala number **kabhi shamil nahi hota**. `range(1, 6)` ka matlab hai `1, 2, 3, 4, 5` (6 nahi).

### `range()` ki teen shaklein

| Likha hua | Numbers | Matlab |
| --- | --- | --- |
| `range(5)` | `0, 1, 2, 3, 4` | 0 se shuru, 5 se pehle ruk jao |
| `range(1, 6)` | `1, 2, 3, 4, 5` | 1 se shuru, 6 se pehle ruk jao |
| `range(2, 11, 2)` | `2, 4, 6, 8, 10` | 2 se shuru, 2 ke qadam se |
| `range(5, 0, -1)` | `5, 4, 3, 2, 1` | Ulta, `-1` ke qadam se |

**Tip:** Gintee ke variable ka naam aam taur par `i` rakhte hain (iteration ke liye).

### Syntax ke rules

- `for` ki line ke aakhir mein **colon `:`** zaroori hai.
- Loop ke andar ka code **4 spaces** peeche se likhein (indentation).
- Python mein `i++` **nahi** hota, `range()` khud hi gintee badha deta hai.

### JavaScript aur Python ka farq

| | JavaScript | Python |
| --- | --- | --- |
| 1 se 5 tak | `for (var i = 1; i <= 5; i++)` | `for i in range(1, 6):` |
| Ulta 5 se 1 | `for (var i = 5; i >= 1; i--)` | `for i in range(5, 0, -1):` |
| 2 ke qadam | `i += 2` | `range(2, 11, 2)` |
| Block | `{ }` | `:` aur indentation |

### Pseudo Code

```text
START
  HAR i KE LIYE jo 1 se 5 tak hai:
      "Hello" dikhao
  END
END
```

---

## Step 3: `for` Loop kaise kaam karta hai?

### Diagram

```
   START
     │
     ▼
 range(1, 6) numbers banata hai: 1, 2, 3, 4, 5
     │
     ▼
┌─────────────────────────┐
│ Kya agla number baqi hai?│── false ──►  Loop khatam, aage ka code
└─────────────────────────┘
     │
   true
     │
     ▼
 i = agla number
     │
     ▼
 Body: print(i)
     │
     └────────────►  wapas "agla number baqi hai?" par jao
```

**Diagram kaise parhein:**

1. `range(1, 6)` pehle se numbers `1, 2, 3, 4, 5` taiyaar rakhta hai.
2. Loop poochta hai: **"Kya koi number baqi hai?"**
3. **Haan** to `i` mein wo number aa jata hai aur body chalti hai.
4. Body ke baad wapas sawal par jate hain.
5. Jab koi number **baqi na ho**, loop ruk jata hai.

### Pehla Example

```python
for i in range(1, 6):
    print(i)
```

**Output:**

```text
1
2
3
4
5
```

### Dry Run (har chakkar ka hisaab)

| Chakkar | `i` ki value | Action |
| --- | --- | --- |
| 1 | 1 | `1` print |
| 2 | 2 | `2` print |
| 3 | 3 | `3` print |
| 4 | 4 | `4` print |
| 5 | 5 | `5` print |
| (khatam) | | Numbers khatam, **loop ruk gaya** |

**Dhyan dein:** `6` kabhi `i` mein nahi aaya, kyun ke `stop` wala number shamil nahi hota.

---

## Step 4: `for` Loop ke Examples

### Example 1: "Hello" 3 baar

Jab sirf **kitni baar** chalana hai wo pata ho, to `range(3)` kafi hai.

```python
for i in range(3):
    print("Hello")
```

**Output:**

```text
Hello
Hello
Hello
```

### Example 2: Ginti ulti (Countdown)

Yahan `step` `-1` hai.

```python
for i in range(5, 0, -1):
    print(i)
```

**Output:**

```text
5
4
3
2
1
```

**Dhyan dein:** Stop `0` hai, is liye `0` shamil nahi hota aur countdown `1` par ruk jata hai.

### Example 3: Number ki Table (2 ki table)

```python
for i in range(1, 6):
    print(f"2 x {i} = {2 * i}")
```

**Output:**

```text
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
2 x 4 = 8
2 x 5 = 10
```

**Tip:** `f"..."` (f-string) mein `{ }` ke andar variable ya hisaab likh sakte hain.

### Example 4: Even numbers (2 ke qadam se)

```python
for i in range(2, 11, 2):
    print(i)
```

**Output:**

```text
2
4
6
8
10
```

### Example 5: 1 se 5 tak ka Total

```python
total = 0

for i in range(1, 6):
    total = total + i

print(total)
```

**Output:**

```text
15
```

**Dry Run:**

| Chakkar | `i` | `total = total + i` | `total` ki nayi value |
| --- | --- | --- | --- |
| Shuru mein | | | `0` |
| 1 | 1 | `0 + 1` | `1` |
| 2 | 2 | `1 + 2` | `3` |
| 3 | 3 | `3 + 3` | `6` |
| 4 | 4 | `6 + 4` | `10` |
| 5 | 5 | `10 + 5` | `15` |

**Real life:** Piggy bank mein roz paise daalna. `total` piggy bank hai aur `i` har roz ke paise.

**Zaroori:** `total` ko loop se **pehle** `0` par set karein, loop ke **andar** nahi.

**Shortcut:** `total = total + i` ko `total += i` bhi likh sakte hain.

**Dhyan dein:** Variable ka naam `sum` na rakhein, kyun ke `sum` Python ka apna built-in function hai. Is liye hum `total` use kar rahe hain.

### Example 6: Loop ke andar `if` (sirf ek condition)

1 se 6 tak mein se sirf **even** numbers print karein.

```python
for i in range(1, 7):
    if i % 2 == 0:
        print(i)
```

**Output:**

```text
2
4
6
```

**Dhyan dein:** `if` ka code loop ke andar hai, is liye woh **8 spaces** (do level indentation) par likha jata hai.

---

## Step 5: List ke sath `for` Loop

### Pehle yaad karein (List ka recap)

Python mein JavaScript ke Array ko **List** kehte hain. Sirf teen baatein yaad rakhein:

| Baat | Matlab | Example |
| --- | --- | --- |
| List | Ek variable mein kayi values | `fruits = ["Apple", "Banana", "Mango"]` |
| Index | Position number, **0 se shuru** | `fruits[0]` yaani `"Apple"` |
| `len()` | List mein kitni values hain | `len(fruits)` yaani `3` |

List aur loop ek dusre ke **sab se achhe saathi** hain.

Python mein list par loop chalane ke **do tareeqe** hain.

---

### Tareeqa 1: Seedha value par loop (sab se asaan)

Python mein list ki values seedha ek ek kar ke mil sakti hain, index ki zaroorat nahi.

```python
for item in list_name:
    print(item)
```

**Pseudo Code:**

```text
START
  list banao
  HAR item KE LIYE jo list mein hai:
      item dikhao
  END
END
```

#### Example 1: Saari fruits print karna

```python
fruits = ["Apple", "Banana", "Mango"]

for fruit in fruits:
    print(fruit)
```

**Output:**

```text
Apple
Banana
Mango
```

#### Dry Run

| Chakkar | `fruit` | Output |
| --- | --- | --- |
| 1 | `"Apple"` | Apple |
| 2 | `"Banana"` | Banana |
| 3 | `"Mango"` | Mango |
| (khatam) | | List khatam, loop ruk gaya |

#### Diagram

```
 fruits = ["Apple", "Banana", "Mango"]
     │
     ▼
┌─────────────────────────────┐
│ Kya list mein value baqi hai?│── false ──►  Loop khatam
└─────────────────────────────┘
     │
   true
     │
     ▼
 fruit = agli value
     │
     ▼
 print(fruit)
     │
     └────────────►  wapas sawal par
```

---

### Tareeqa 2: Index ke sath `range(len())`

Jab **index (position)** bhi chahiye ho, ya list ko ulta chalana ho, to yeh tareeqa use hota hai.

```python
for i in range(len(list_name)):
    print(list_name[i])
```

| Hissa | Wajah |
| --- | --- |
| `len(list_name)` | List ki lambai (jaise 3) |
| `range(len(...))` | `0, 1, 2`, yaani saare indexes, bilkul sahi (aakhri index `len - 1` hi hota hai) |
| `list_name[i]` | Is waqt ke index ki value |

**Faida:** `range(len(fruits))` mein `stop` shamil nahi hota, is liye aakhri index khud sahi aata hai. Yahan JavaScript ki tarah `<` ya `<=` ka jhanjhat nahi.

#### Example 2: Index ke sath

```python
fruits = ["Apple", "Banana", "Mango"]

for i in range(len(fruits)):
    print(i, fruits[i])
```

**Output:**

```text
0 Apple
1 Banana
2 Mango
```

#### Dry Run

| Chakkar | `i` | `fruits[i]` | Output |
| --- | --- | --- | --- |
| 1 | 0 | `"Apple"` | 0 Apple |
| 2 | 1 | `"Banana"` | 1 Banana |
| 3 | 2 | `"Mango"` | 2 Mango |

### Kaun sa tareeqa kab?

| Zaroorat | Tareeqa |
| --- | --- |
| Sirf values chahiye | `for item in list_name:` |
| Index bhi chahiye | `for i in range(len(list_name)):` |
| Ulta chalana hai | `for i in range(len(list_name) - 1, -1, -1):` |

---

### Example 3: Marks ka Total

```python
marks = [78, 85, 62, 90, 55]
total = 0

for m in marks:
    total = total + m

print(total)
```

**Output:**

```text
370
```

**Hisaab:** `78 + 85 + 62 + 90 + 55 = 370`

### Example 4: Marks ka Average

```python
marks = [78, 85, 62, 90, 55]
total = 0

for m in marks:
    total = total + m

average = total / len(marks)
print(average)
```

**Output:**

```text
74.0
```

**Dhyan dein:** Python mein `/` hamesha **float** deta hai, is liye `74` ki jagah `74.0` aata hai.

### Example 5: Sab se zyada marks (Highest)

```python
marks = [45, 82, 67, 91, 58]
highest = marks[0]

for m in marks:
    if m > highest:
        highest = m

print(highest)
```

**Output:**

```text
91
```

**Kaise kaam karta hai:** Pehle pehli value ko sab se bara maan lete hain. Phir har agli value ka muqabla karte hain. Jo value bari ho, usay `highest` bana dete hain.

**Bonus:** Python mein yahi kaam `max(marks)` bhi kar deta hai. Lekin loop se seekhna zaroori hai taake logic samajh aaye.

### Example 6: Pass hone wale students ginna (Counting)

```python
marks = [45, 72, 38, 66, 90, 49]
passed = 0

for m in marks:
    if m >= 50:
        passed = passed + 1

print(passed)
```

**Output:**

```text
3
```

**Wajah:** Sirf `72`, `66` aur `90` ke marks `50` ya us se zyada hain.

### Example 7: List ulta (Reverse) print karna

```python
days = ["Mon", "Tue", "Wed", "Thu"]

for i in range(len(days) - 1, -1, -1):
    print(days[i])
```

**Output:**

```text
Thu
Wed
Tue
Mon
```

**Dhyan dein:** Ulta chalne ke liye `len - 1` se shuru karte hain, `stop` `-1` rakhte hain (taake `0` shamil ho jaye), aur `step` `-1` hota hai.

---

## Step 6: Common Mistakes (Aam Ghaltiyan)

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `for i in range(1, 5):` (1 se 5 chahiye) | `for i in range(1, 6):` | `stop` wala number shamil **nahi** hota |
| `for i in range(5, 1):` (ulta chahiye) | `for i in range(5, 0, -1):` | Ulta chalne ke liye `step` `-1` dena zaroori hai, warna kuch print nahi hota |
| `for i in range(1, 6)` (colon nahi) | `for i in range(1, 6):` | `for` ki line ke aakhir mein `:` zaroori hai |
| Loop ki body bina indentation ke | Body ko 4 spaces andar likhein | Warna `IndentationError` aata hai |
| `for i in range(1, 6): i++` | `total += 1` ya `i` khud badhta hai | Python mein `i++` hota hi nahi |
| `fruits = ("Apple", "Banana")` | `fruits = ["Apple", "Banana"]` | List ke liye **square brackets** `[ ]` use hote hain |
| `fruits[1]` ko pehli value samajhna | `fruits[0]` pehli value hai | Index **0 se** shuru hota hai |
| `fruits.length` | `len(fruits)` | Python mein `.length` nahi, `len()` function hota hai |
| `for i in range(len(fruits) + 1):` | `for i in range(len(fruits)):` | Bahar ka index maangne se `IndexError` aata hai |
| `total = 0` loop ke **andar** likhna | `total = 0` loop se **pehle** likhna | Warna har chakkar mein total dobara `0` ho jata hai |
| `for i in range(2.5):` | `for i in range(3):` | `range()` mein **decimal number** nahi chalta (`TypeError`) |

### IndexError kya hai?

List mein jo index maujood nahi, usay maangne par yeh error aata hai.

```python
fruits = ["Apple", "Banana", "Mango"]

for i in range(len(fruits) + 1):
    print(fruits[i])
```

```text
Apple
Banana
Mango
IndexError: list index out of range
```

**Hal:** `range(len(fruits))` likhein, `+ 1` na lagayein. Ya seedha `for fruit in fruits:` use karein, is mein yeh ghalti ho hi nahi sakti.

### Kya `for` loop kabhi infinite ho sakta hai?

JavaScript mein `i--` ghalat lagane se loop kabhi nahi rukta tha. Python ka `for` loop `range()` ke saath **hamesha ruk jata hai**, kyun ke numbers pehle se tay hote hain. Kabhi na rukne wala (infinite) loop Python mein `while` loop se banta hai, jo hum agle lecture mein seekhenge.

### `range()` mein `stop` kya rakhein?

| Situation | Code |
| --- | --- |
| Numbers 1 se 5 tak (5 bhi shamil) | `range(1, 6)`, yaani `5 + 1` |
| List ke saare indexes | `range(len(list_name))` |
| Countdown 5 se 1 | `range(5, 0, -1)` |

---

## Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| Loop | Kaam ko bar bar chalana |
| `for` loop ka syntax | `for i in range(start, stop, step):` |
| Colon aur indentation | `:` zaroori, body 4 spaces andar |
| `range(5)` | `0, 1, 2, 3, 4` |
| `range(1, 6)` | `1, 2, 3, 4, 5` |
| `stop` | **Kabhi shamil nahi hota** |
| `step` | Kitne ke qadam se (default `1`) |
| Ulta chalna | `range(5, 0, -1)` |
| Chakkar (Iteration) | Loop ka ek baar chalna |
| Total nikalna | `total` ko loop se pehle `0` par set karein |
| Guna (product) nikalna | `fact` ko loop se pehle `1` par set karein |
| List par loop (value) | `for item in list_name:` |
| List par loop (index) | `for i in range(len(list_name)):` |
| List ulta | `range(len(a) - 1, -1, -1)` |
| List ki lambai | `len(list_name)` |
| `i++` | Python mein nahi hota |
| `for` loop aur infinite | `range()` ke sath hamesha ruk jata hai |

---

## Practice Questions (Students ke liye)

**Hidayat:** Har question mein output dikhane ke liye `print()` use karein. Agar ek question mein kayi lines ka output ho to har value alag line mein print hogi.

### Section A: `for` Loop ki Bunyad

**Question 1: Attendance Counting**

- **Scenario:** Teacher roll call mein 1 se 10 tak roll numbers parhti hain.
- **Task:** `for` loop se `1` se `10` tak ke numbers print karein.
- **Expected Output:**

```text
1
2
3
4
5
6
7
8
9
10
```

**Question 2: Rocket Countdown**

- **Scenario:** Ek rocket launch se pehle countdown 5 se shuru ho kar 1 tak jata hai.
- **Task:** `for` loop se `5` se `1` tak ulti ginti print karein (`step` `-1` use karein).
- **Expected Output:**

```text
5
4
3
2
1
```

**Question 3: Table of 3**

- **Scenario:** Ek primary class mein bachon ko 3 ki table yaad karwani hai.
- **Task:** `for` loop se 3 ki table (`1` se `10` tak) is format mein print karein: `3 x 1 = 3` (f-string use karein).
- **Expected Output:**

```text
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
3 x 4 = 12
3 x 5 = 15
3 x 6 = 18
3 x 7 = 21
3 x 8 = 24
3 x 9 = 27
3 x 10 = 30
```

**Question 4: Even Numbers**

- **Scenario:** Ek math teacher ko 2 se 20 tak ke even numbers board par likhne hain.
- **Task:** `range()` mein `step` `2` use kar ke `2` se `20` tak ke even numbers print karein.
- **Expected Output:**

```text
2
4
6
8
10
12
14
16
18
20
```

**Question 5: Daily Savings**

- **Scenario:** Maryam roz piggy bank mein utne rupay daalti hai jitni tareekh hoti hai (pehle din 1 rupay, doosre din 2 rupay, aur isi tarah 10 din tak).
- **Given:** `savings = 0`
- **Task:** `for` loop se 1 se 10 tak ke numbers `savings` mein jama karein aur aakhir mein `savings` print karein.
- **Expected Output:**

```text
55
```

**Question 6: Odd Numbers**

- **Scenario:** Ek math teacher ko board par 1 se 15 tak ke taaq (odd) numbers likhne hain.
- **Task:** `range()` mein `start` `1` aur `step` `2` use kar ke `15` tak ke odd numbers print karein.
- **Expected Output:**

```text
1
3
5
7
9
11
13
15
```

**Question 7: Multiples of 5**

- **Scenario:** Ek dukan mein har 5 rupay ke sikkon ka hisaab rakhna hai.
- **Task:** `for` loop se `5` se `50` tak ke 5 ke multiples (`5, 10, 15, ...`) print karein.
- **Expected Output:**

```text
5
10
15
20
25
30
35
40
45
50
```

**Question 8: Hundred Sum**

- **Scenario:** Ek student ko 1 se 100 tak ke saare numbers ka total nikalna hai.
- **Given:** `total = 0`
- **Task:** `for` loop se `1` se `100` tak ke numbers `total` mein jama karein aur aakhir mein `total` print karein.
- **Expected Output:**

```text
5050
```

**Question 9: Factorial**

- **Scenario:** Math mein 5 ka factorial `5 x 4 x 3 x 2 x 1` hota hai. Ek calculator app yeh hisaab loop se karti hai.
- **Given:** `fact = 1`
- **Task:** `for` loop se `1` se `5` tak ke numbers ko `fact` mein guna (`fact = fact * i`) karein aur aakhir mein `fact` print karein.
- **Expected Output:**

```text
120
```

**Question 10: Star Line**

- **Scenario:** Ek teacher bachon ko pattern sikhana chahti hai. Har line mein pichli line se ek sitara zyada hona chahiye.
- **Given:** `line = ""`
- **Task:** `for` loop mein `i` ko `1` se `5` tak chalayein. Har chakkar mein `line = line + "*"` karein aur phir `line` print karein.
- **Expected Output:**

```text
*
**
***
****
*****
```

**Question 11: Predict the Output (Bina run kiye batayein)**

- **Scenario:** Neeche diye gaye code ko dhyan se parhein.

```python
for i in range(3):
    print("Hello", i)
```

- **Task:** Output kya hoga? Dry run table bana kar batayein.
- **Expected Output:**

```text
Hello 0
Hello 1
Hello 2
```

### Section B: List ke sath `for` Loop

**Question 12: Student List**

- **Scenario:** Class teacher ko attendance sheet par har student ka naam alag line mein dikhana hai.
- **Given:** `students = ["Ayesha", "Sana", "Hira", "Noor"]`
- **Task:** `for` loop se saare naam print karein.
- **Expected Output:**

```text
Ayesha
Sana
Hira
Noor
```

**Question 13: Total Marks**

- **Scenario:** Ek teacher ko 5 students ke marks ka total nikalna hai.
- **Given:** `marks = [78, 85, 62, 90, 55]`
- **Task:** `for` loop se saare marks ka total nikal kar print karein.
- **Expected Output:**

```text
370
```

**Question 14: Class Average**

- **Scenario:** Principal ko class ka average marks dekhna hai.
- **Given:** `marks = [78, 85, 62, 90, 55]`
- **Task:** Total nikalein, phir `total / len(marks)` se average print karein.
- **Expected Output:**

```text
74.0
```

**Question 15: Shopping Bill**

- **Scenario:** Hira ne ek dukan se 4 cheezein khareedi hain aur cashier ko poora bill banana hai.
- **Given:** `prices = [250, 400, 150, 300]`
- **Task:** `for` loop se saari qeematon ka total bill nikal kar print karein.
- **Expected Output:**

```text
1100
```

**Question 16: Topper Marks**

- **Scenario:** School ko sab se zyada marks wale student ke marks announce karne hain.
- **Given:** `marks = [45, 82, 67, 91, 58]`
- **Task:** `for` loop aur `if` se sab se zyada marks (highest) dhoondh kar print karein (`max()` use na karein).
- **Expected Output:**

```text
91
```

**Question 17: Passed Students**

- **Scenario:** Ek teacher ko batana hai ke kitne students pass huye. Pass hone ke liye marks 50 ya us se zyada hone chahiye.
- **Given:** `marks = [45, 72, 38, 66, 90, 49]`
- **Task:** `for` loop aur `if` se pass hone wale students ki tadaad print karein.
- **Expected Output:**

```text
3
```

**Question 18: Reverse Order**

- **Scenario:** Ek app haftay ke dinon ki list ulti tarteeb mein dikhana chahti hai.
- **Given:** `days = ["Mon", "Tue", "Wed", "Thu"]`
- **Task:** `for` loop aur `range(len(days) - 1, -1, -1)` se list ko ulta (aakhri se pehli value tak) print karein.
- **Expected Output:**

```text
Thu
Wed
Tue
Mon
```

**Question 19: Predict the Output (Bina run kiye batayein)**

- **Scenario:** Neeche diye gaye code ko dhyan se parhein.

```python
nums = [2, 4, 6]
total = 0

for n in nums:
    total = total + n
    print(total)
```

- **Task:** Teeno lines ka output likhein aur dry run table se wajah batayein.
- **Expected Output:**

```text
2
6
12
```

### Section C: Debugging Challenge (Ghalti dhundein)

**Question 20: IndexError**

- **Scenario:** Ek student ne fruits print karne ka code likha, lekin aakhir mein error aa gaya.

```python
fruits = ["Apple", "Banana", "Mango"]

for i in range(len(fruits) + 1):
    print(fruits[i])
```

- **Task:** Ghalti dhundein, usay theek karein, aur batayein ke ghalti kyun thi.
- **Hint:** List ka aakhri index `len - 1` hota hai. `range()` mein `+ 1` lagane se kya hota hai?
- **Expected Output (theek code ke baad):**

```text
Apple
Banana
Mango
```

**Question 21: Aakhri Number Gayab (Off-by-one)**

- **Scenario:** Ek student ne 1 se 5 tak ginti print karne ka code likha, lekin `5` print nahi hua.

```python
for i in range(1, 5):
    print(i)
```

- **Task:** Ghalti dhundein, usay theek karein, aur batayein ke `5` kyun print nahi hua.
- **Hint:** `range()` mein `stop` wala number shamil hota hai ya nahi?
- **Expected Output (theek code ke baad):**

```text
1
2
3
4
5
```