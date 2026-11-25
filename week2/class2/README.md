# Python: for Loop

> **Note:** Is lecture mein hum sirf **Loop** seekhenge. Tarteeb yeh hai: loop ka concept (bucket example ke sath), `for` aur `range()`, **numbers print karna**, **table** (constant aur variable ka farq), **reassignment** (`a = a + 1`) aur **natural numbers ka sum**, **factorial**, `break` aur `continue`, strings par loop, aur aakhir mein **solved problems** (Perfect Number sahi tarah samjha kar). List is lecture mein shamil nahi hai.

---

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Loop kya hai? (Bucket Example) | Repetition ka concept |
| 2 | `for` loop aur `range()` ka Syntax | start, stop, step samajhna |
| 3 | `for` loop kaise kaam karta hai | Diagram, dry run aur bucket ka code |
| 4 | `range` se Numbers Print karna | Counting, countdown, even/odd |
| 5 | Table aur Constant | Constant aur Variable ka farq |
| 6 | Reassignment aur Natural Numbers ka Sum | `a = a + 1` kyun, aur sum kaise |
| 7 | Factorial | Guna (product) ka loop |
| 8 | `break` aur `continue` | Loop rokna ya round skip karna |
| 9 | String par `for` Loop | Text ke har character par loop |
| 10 | Solved Problems (Step by Step) | Factors, Perfect, Prime, Reverse, Palindrome, Count |
| 11 | Common Mistakes | Aam ghaltiyan |
| 12 | Practice Questions | Khud karke seekhna |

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

**Loop** ek aisa tareeqa hai jis se hum **ek kaam ko bar bar (repeat)** karwate hain, kam code mein.

### Real life example 1: Bucket aur Mug

Humare paas **do balti (bucket)** hain aur **ek mug** hai.

- **Balti A** mein paani hai (10 mug).
- **Balti B** bilkul khali hai.

Ek banda kehta hai:

> **"Balti A se mug bhar kar Balti B mein paani daalo. Yeh kaam 4 baar karna hai."**

#### Diagram (shuru ki halat)

```
   Banda: "Balti A se mug bhar kar Balti B mein daalo, 4 baar!"

   ┌─────────────┐                              ┌─────────────┐
   │ ~~~~~~~~~~~ │          ┌──────┐            │             │
   │ ~~~~~~~~~~~ │ ───────► │  MUG │ ─────────► │             │
   │ ~~~~~~~~~~~ │  bharo   └──────┘   daalo    │             │
   └─────────────┘                              └─────────────┘
      Balti A                                      Balti B
   (paani wali: 10 mug)                         (khali: 0 mug)
```

Banda yahi ek kaam (mug bhar kar daalna) **4 baar dohrata hai**. Yahi **loop** hai.

#### Har round ki tasveer

| Round | Balti A | Balti B |
| --- | --- | --- |
| Shuru | `██████████` (10) | (khali) 0 |
| 1 | `█████████` (9) | `█` (1) |
| 2 | `████████` (8) | `██` (2) |
| 3 | `███████` (7) | `███` (3) |
| 4 | `██████` (6) | `████` (4) |

4 round ke baad banda **ruk jata hai**. Balti B mein bilkul 4 mug paani aa gaya.

#### Is kahani ko loop se jodein

| Kahani | Loop mein |
| --- | --- |
| Kaam 4 baar karna hai | `range(1, 5)`, yaani round 1, 2, 3, 4 |
| Round gintne ki shuruaat (1) | **start** |
| 4 round ke baad ruk jana | **stop** |
| Har baar ek round aage barhna | **step** |
| Mug se paani nikal kar daalna | **Loop ki body** |

Is ka code hum **Step 3** mein likhenge, jab `for` loop seekh lenge.

### Real life example 2: Sit-ups

> Teacher kehti hain: **"10 sit-ups karo."**
>
> Aap ek sit-up karti hain, gintee badhati hain (1, 2, 3...), aur 10 par ruk jati hain.

### Loop kyun use karte hain?

- Ek kaam **bohat baar** karne ke liye, kam code mein.
- Numbers ki table, counting, sum, factorial nikalne ke liye.
- Text ke har character ko ek ek kar ke check karne ke liye.

Python mein do loops hain: `for` aur `while`. Hum sab se pehle **`for` loop** seekhenge.

---

## Step 2: `for` Loop aur `range()` ka Syntax

### `range()` kya hai?

`range()` Python ka built-in function hai jo **numbers ka ek silsila (sequence)** banata hai. `for` loop in numbers ko ek ek kar ke leta hai.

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

### `range()` ki shaklein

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
┌──────────────────────────┐
│ Kya agla number baqi hai? │── false ──►  Loop khatam, aage ka code
└──────────────────────────┘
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

### Ab Bucket ka Code (Step 1 wali kahani)

4 baar paani daalna hai, is liye `range(1, 5)`.

```python
balti_a = 10
balti_b = 0

for round_no in range(1, 5):
    balti_a = balti_a - 1
    balti_b = balti_b + 1
    print(f"Round {round_no}: A = {balti_a}, B = {balti_b}")
```

**Output:**

```text
Round 1: A = 9, B = 1
Round 2: A = 8, B = 2
Round 3: A = 7, B = 3
Round 4: A = 6, B = 4
```

**Loop ka diagram:**

```
 round_no = 1 se shuru
      │
      ▼
┌──────────────────────────┐
│ Kya agla round baqi hai? │── false ──►  Kaam khatam (Balti B mein 4 mug)
└──────────────────────────┘
      │
    true
      │
      ▼
 Balti A se 1 mug nikalo   (balti_a - 1)
      │
      ▼
 Balti B mein 1 mug daalo  (balti_b + 1)
      │
      └──────────►  wapas sawal par
```

**Dhyan dein:** `balti_a = balti_a - 1` mein variable ki value **dobara badli** ja rahi hai. Is ko **reassignment** kehte hain, jo hum Step 6 mein tafseel se samjhenge.

---

## Step 4: `range` se Numbers Print karna

Sab se pehle hum `range()` se sirf **numbers print** karna seekhte hain.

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

### Example 2: 1 se 5 tak numbers

```python
for i in range(1, 6):
    print(i)
```

**Output:** `1`, `2`, `3`, `4`, `5` (har ek alag line mein).

### Example 3: Ginti ulti (Countdown)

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

### Example 5: Ek hi line mein print karna (`end`)

Python ka `print()` har baar nayi line shuru karta hai. Agar sab kuch **ek hi line** mein chahiye, to `end=" "` lagate hain.

```python
for i in range(1, 6):
    print(i, end=" ")
```

**Output:**

```text
1 2 3 4 5
```

| Hissa | Matlab |
| --- | --- |
| `end=" "` | Print ke baad nayi line ki jagah **ek space** lagao |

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

## Step 5: Table aur Constant

### Table kya hoti hai?

5 ki table ka matlab hai: `5 x 1 = 5`, `5 x 2 = 10`, `5 x 3 = 15` ... `5 x 10 = 50`.

Is mein **dhyan se dekhein** ke kya badal raha hai aur kya nahi:

| Line | Number (`5`) | Gunak (`1` se `10`) | Natija |
| --- | --- | --- | --- |
| `5 x 1 = 5` | 5 | **1** | 5 |
| `5 x 2 = 10` | 5 | **2** | 10 |
| `5 x 3 = 15` | 5 | **3** | 15 |
| `5 x 4 = 20` | 5 | **4** | 20 |
| ... | 5 | ... | ... |
| `5 x 10 = 50` | 5 | **10** | 50 |

- **`5`** har line mein **wohi rehta hai**. Yeh **constant** hai.
- **`1` se `10`** har line mein **badalta hai**. Yeh **variable** (`i`) hai, jo loop se aata hai.

### Constant kya hota hai?

**Constant** woh value hai jo program ke chalne ke dauran **fix (tabdeel nahi)** rehti hai.

| | Constant | Variable (jo badalta hai) |
| --- | --- | --- |
| Matlab | Value **tay** hai, badalti nahi | Value **badalti rehti hai** |
| Table mein | `number = 5` | `i` (1, 2, 3, ... 10) |
| Real life | Table ka number, ek saal ke mahine (12) | Roz ka temperature, aaj ki date |

**Real life:** School ki fees agar poore saal 5000 rupay hai, to woh **constant** hai. Lekin jama ki hui fees har mahine **badalti** hai, woh **variable** hai.

**Python mein convention:** Python mein constant ko zabardasti rokne ka koi tareeqa nahi, lekin programmers constant ka naam **BARE LETTERS** (UPPERCASE) mein likhte hain, taake pata chale ke isay badalna nahi hai.

```python
TABLE_NUMBER = 5     # constant (hum isay badalte nahi)
PI = 3.14            # constant
```

### Diagram: Constant aur Variable

```
   number = 5                    for i in range(1, 11):
   ┌──────────┐                  ┌──────────────────────────┐
   │    5     │  CONSTANT        │  i = 1, 2, 3, ... 10     │  VARIABLE
   │ (badalta │                  │  (har chakkar mein       │
   │  nahi)   │                  │   nayi value)            │
   └────┬─────┘                  └────────────┬─────────────┘
        │                                     │
        └──────────────┬──────────────────────┘
                       ▼
              number * i  ──►  5, 10, 15, ... 50   (Natija)
```

### Pseudo Code

```text
START
  number = 5                  (constant)
  HAR i KE LIYE jo 1 se 10 tak hai:
      number x i ka natija dikhao
  END
END
```

### Code: 5 ki Table

```python
number = 5

for i in range(1, 11):
    print(f"{number} x {i} = {number * i}")
```

**Output:**

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

### Dry Run (number = 5)

| Chakkar | `number` (constant) | `i` (variable) | `number * i` | Output |
| --- | --- | --- | --- | --- |
| 1 | 5 | 1 | 5 | `5 x 1 = 5` |
| 2 | 5 | 2 | 10 | `5 x 2 = 10` |
| 3 | 5 | 3 | 15 | `5 x 3 = 15` |
| 4 | 5 | 4 | 20 | `5 x 4 = 20` |
| 5 | 5 | 5 | 25 | `5 x 5 = 25` |
| 6 | 5 | 6 | 30 | `5 x 6 = 30` |
| 7 | 5 | 7 | 35 | `5 x 7 = 35` |
| 8 | 5 | 8 | 40 | `5 x 8 = 40` |
| 9 | 5 | 9 | 45 | `5 x 9 = 45` |
| 10 | 5 | 10 | 50 | `5 x 10 = 50` |

### Kisi bhi number ki table

Sirf `number` ki value badalni hai, baqi code **bilkul wohi** rehta hai. Yahi constant ka fayda hai.

```python
number = 7

for i in range(1, 11):
    print(f"{number} x {i} = {number * i}")
```

**Output (shuru ki 3 lines):**

```text
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
```

### User se number lekar table

```python
number = int(input("Kis number ki table chahiye? "))

for i in range(1, 11):
    print(f"{number} x {i} = {number * i}")
```

**Chalane par (user `3` likhta hai):**

```text
Kis number ki table chahiye? 3
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
...
3 x 10 = 30
```

---

## Step 6: Reassignment aur Natural Numbers ka Sum

### Natural numbers kya hote hain?

**Natural numbers** woh gine jane wale numbers hain jo `1` se shuru hote hain: `1, 2, 3, 4, 5, ...`

**Sawal:** Pehle 5 natural numbers ka sum nikalein.

`1 + 2 + 3 + 4 + 5 = 15`

Insaan yeh ek nazar mein kar leta hai. Lekin agar sawal ho **"pehle 100 numbers ka sum"** to `1 + 2 + 3 + ... + 100` haath se likhna mushkil hai. Is ke liye **loop** aur **reassignment** chahiye.

### Reassignment kya hota hai?

**Reassignment** ka matlab hai: kisi **maujooda variable mein nayi value dobara daalna**, aur purani value **replace** ho jati hai.

```python
a = 0
a = a + 1
a = a + 1
a = a + 1
print(a)
```

**Output:**

```text
3
```

#### Step by step (a ke andar kya ho raha hai)

| Line | Kya hota hai? | `a` ki value |
| --- | --- | --- |
| `a = 0` | `a` banta hai, usmein `0` | **0** |
| `a = a + 1` | Pehle `0 + 1 = 1` hota hai, phir `1` `a` mein daal diya jata hai | **1** |
| `a = a + 1` | Pehle `1 + 1 = 2`, phir `2` `a` mein | **2** |
| `a = a + 1` | Pehle `2 + 1 = 3`, phir `3` `a` mein | **3** |

#### Diagram

```
 a = 0           a ──►  [ 0 ]
 a = a + 1       a ──►  [ 1 ]    (purani value 0 hat gayi)
 a = a + 1       a ──►  [ 2 ]    (purani value 1 hat gayi)
 a = a + 1       a ──►  [ 3 ]    (purani value 2 hat gayi)
```

**Sab se zaroori rule:** `=` ka matlab **"barabar hai"** nahi, balke **"value daal do"** hai. Python pehle **right side** ka hisaab karti hai, phir natija **left side** ke variable mein rakhti hai.

> Math mein `a = a + 1` ghalat hai (koi number khud se 1 zyada nahi ho sakta). Lekin programming mein yeh bilkul sahi hai, kyun ke yeh **"barabar"** nahi, **"update"** hai.

### Reassignment kyun use karte hain?

| Wajah | Matlab | Real life |
| --- | --- | --- |
| **1. Value ko update karna** | Naya variable banaye baghair purani value badal dena | Mobile ki battery percentage badalti rehti hai |
| **2. Total jama karna (Accumulation)** | Har chakkar mein result mein izafa karna | Piggy bank mein roz paise daalna |
| **3. Counting (Ginti)** | Kitni baar kuch hua, yeh gintna | Class mein present students ginna |
| **4. Loop mein zaroori** | Loop har baar ek hi variable ko update karta hai | Ek hi gullak, roz naye paise |

**Agar reassignment na hoti to?** Har chakkar ke liye naya variable chahiye hota (`a1`, `a2`, `a3`, ...), aur 100 chakkar ke liye 100 variables! Reassignment se **ek hi variable** 100 chakkar mein update hota rehta hai.

### Shortcut (Assignment Operators)

| Lamba tareeqa | Chhota tareeqa | Matlab |
| --- | --- | --- |
| `a = a + 1` | `a += 1` | 1 jama karo |
| `a = a - 1` | `a -= 1` | 1 kam karo |
| `a = a + i` | `a += i` | `i` jama karo |
| `a = a * i` | `a *= i` | `i` se guna karo |

### Sum ka loop banate hain

**Pehle 5 natural numbers ka sum.** Yahan `n = 5` ek **constant** hai (isay hum badalte nahi).

#### Step by step soch

1. Ek variable `total` banayein aur usmein `0` rakhein (shuru mein koi paisa jama nahi).
2. `1` se `n` tak har number `i` par loop chalayein: `range(1, n + 1)`.
3. Har chakkar mein `total = total + i` (reassignment) karein.
4. Loop ke baad `total` print karein.

#### Pseudo Code

```text
START
  n = 5
  total = 0
  HAR i KE LIYE jo 1 se n tak hai:
      total = total + i
  END
  total dikhao
END
```

#### Diagram

```
 n = 5, total = 0
        │
        ▼
┌──────────────────────────┐
│ Kya agla number baqi hai? │── false ──►  print(total)
└──────────────────────────┘
        │
      true
        │
        ▼
 i = agla number
        │
        ▼
 total = total + i     ◄── Reassignment (total update hota hai)
        │
        └──────────►  wapas sawal par
```

#### Code

```python
n = 5
total = 0

for i in range(1, n + 1):
    total = total + i

print(total)
```

**Output:**

```text
15
```

#### Dry Run (n = 5)

| Chakkar | `i` | `total = total + i` | `total` ki nayi value |
| --- | --- | --- | --- |
| Shuru mein | | | **0** |
| 1 | 1 | `0 + 1` | **1** |
| 2 | 2 | `1 + 2` | **3** |
| 3 | 3 | `3 + 3` | **6** |
| 4 | 4 | `6 + 4` | **10** |
| 5 | 5 | `10 + 5` | **15** |

Jawab `15` hai, jo `1 + 2 + 3 + 4 + 5` ke barabar hai.

#### Dusra number (n = 10)

Sirf `n` badlein, code wohi rahega:

```python
n = 10
total = 0

for i in range(1, n + 1):
    total = total + i

print(total)
```

**Output:** `55`

#### Zaroori baatein

- `total = 0` loop se **pehle** likhein. Agar loop ke **andar** likha to har chakkar mein total dobara `0` ho jayega.
- `range(1, n + 1)` isliye likha ke `stop` shamil nahi hota, aur humein `n` khud bhi chahiye.
- Variable ka naam `sum` na rakhein, kyun ke `sum` Python ka apna built-in function hai. Is liye `total` use karte hain.

**Bonus (formula se check):** Pehle `n` natural numbers ka sum `n x (n + 1) / 2` hota hai. `n = 5` ke liye `5 x 6 / 2 = 15`. Loop se bhi wohi jawab aaya.

### Sum ka doosra example: Even aur Odd numbers ka alag alag sum

**Sawal:** `1` se `10` tak ke even numbers ka sum aur odd numbers ka sum alag alag nikalein.

**Expected Output:**

```text
Even Sum = 30, Odd Sum = 25
```

**Soch:** Do alag `total` chahiye: `even_sum` aur `odd_sum`. Har number par check karein ke even hai (`i % 2 == 0`) ya odd.

```python
even_sum = 0
odd_sum = 0

for i in range(1, 11):
    if i % 2 == 0:
        even_sum = even_sum + i
    else:
        odd_sum = odd_sum + i

print(f"Even Sum = {even_sum}, Odd Sum = {odd_sum}")
```

**Dry Run:**

| `i` | Even / Odd | `even_sum` | `odd_sum` |
| --- | --- | --- | --- |
| Shuru mein | | 0 | 0 |
| 1 | Odd | 0 | 1 |
| 2 | Even | 2 | 1 |
| 3 | Odd | 2 | 4 |
| 4 | Even | 6 | 4 |
| 5 | Odd | 6 | 9 |
| 6 | Even | 12 | 9 |
| 7 | Odd | 12 | 16 |
| 8 | Even | 20 | 16 |
| 9 | Odd | 20 | 25 |
| 10 | Even | 30 | 25 |

**Output:**

```text
Even Sum = 30, Odd Sum = 25
```

### Counter (Ginti) ka example

**Sawal:** `1` se `20` tak mein 3 ke multiples kitne hain?

```python
count = 0

for i in range(1, 21):
    if i % 3 == 0:
        count = count + 1

print(count)
```

**Output:**

```text
6
```

**Wajah:** `3, 6, 9, 12, 15, 18`, yaani 6 numbers. `count = count + 1` har baar ginti mein ek ka izafa karta hai.

---

## Step 7: Factorial

### Factorial kya hota hai?

Kisi number ka **factorial** us number se le kar `1` tak **saare numbers ka guna (multiplication)** hota hai. Isay `n!` likhte hain.

```text
5! = 5 x 4 x 3 x 2 x 1 = 120
4! = 4 x 3 x 2 x 1     = 24
3! = 3 x 2 x 1         = 6
0! = 1                 (yeh math ka tay shuda usool hai)
```

**Real life:** 3 students (Ayesha, Sana, Hira) ko line mein kitni tarah se khara kiya ja sakta hai? `3! = 3 x 2 x 1 = 6` tareeqe.

### Sum aur Factorial mein farq

| | Sum | Factorial |
| --- | --- | --- |
| Kya karte hain? | **Jama (+)** | **Guna (x)** |
| Shuru ki value | `total = 0` | `fact = 1` |
| Loop ka kaam | `total = total + i` | `fact = fact * i` |
| Shuru ki value ka usool | `0` jama karne se kuch nahi badalta | `1` se guna karne se kuch nahi badalta |

### `fact = 1` kyun, `0` kyun nahi?

Agar `fact = 0` rakhein to har guna `0` hi dega (`0 x 5 = 0`), aur jawab hamesha `0` aayega. `1` se guna karne se number **badalta nahi**, is liye guna ki shuruaat `1` se hoti hai.

### Step by step soch

1. `fact = 1` rakhein.
2. `1` se `n` tak har `i` par loop chalayein: `range(1, n + 1)`.
3. Har chakkar mein `fact = fact * i` (reassignment) karein.
4. Loop ke baad `fact` print karein.

### Pseudo Code

```text
START
  n = 5
  fact = 1
  HAR i KE LIYE jo 1 se n tak hai:
      fact = fact x i
  END
  fact dikhao
END
```

### Code

```python
n = 5
fact = 1

for i in range(1, n + 1):
    fact = fact * i

print(fact)
```

**Output:**

```text
120
```

### Dry Run (n = 5)

| Chakkar | `i` | `fact = fact * i` | `fact` ki nayi value |
| --- | --- | --- | --- |
| Shuru mein | | | **1** |
| 1 | 1 | `1 x 1` | **1** |
| 2 | 2 | `1 x 2` | **2** |
| 3 | 3 | `2 x 3` | **6** |
| 4 | 4 | `6 x 4` | **24** |
| 5 | 5 | `24 x 5` | **120** |

### Dusra number (n = 4)

```python
n = 4
fact = 1

for i in range(1, n + 1):
    fact = fact * i

print(fact)
```

**Output:** `24`

**Dhyan dein:** `n = 0` ke liye `range(1, 1)` khali hota hai, loop ek baar bhi nahi chalta, aur `fact = 1` hi rehta hai. Yeh bilkul sahi hai, kyun ke `0! = 1`.

---

## Step 8: `break` aur `continue`

Kabhi kabhi loop ko **beech mein rokna** hota hai, ya kisi **ek round ko chhod kar** aage barhna hota hai. Is ke liye Python ke do keywords hain.

| Keyword | Matlab | Real life |
| --- | --- | --- |
| `break` | Loop ko **foran khatam (terminate)** kar do | Fire alarm baja, **sab bahar nikal jao** |
| `continue` | Sirf **is round ko chhodo**, agle round par jao | Gaana pasand nahi aaya, **agla gaana lagao** (playlist chalti rahti hai) |

### 1. `break`: Loop ko rok do

#### Diagram

```
 for i in range(1, 11):
        │
        ▼
┌──────────┐
│ i == 6 ? │── true ──►  break  ──►  LOOP SE BAHAR (loop khatam)
└──────────┘
        │
      false
        │
        ▼
   print(i)
        │
        └────────────►  agla i par jao
```

#### Example: 1 se 10 tak print karo, lekin 6 par ruk jao

```python
for i in range(1, 11):
    if i == 6:
        break
    print(i)

print("Loop ke baad")
```

**Output:**

```text
1
2
3
4
5
Loop ke baad
```

#### Dry Run

| Chakkar | `i` | `i == 6` ? | Action |
| --- | --- | --- | --- |
| 1 | 1 | False | `1` print |
| 2 | 2 | False | `2` print |
| 3 | 3 | False | `3` print |
| 4 | 4 | False | `4` print |
| 5 | 5 | False | `5` print |
| 6 | 6 | **True** | **`break`: loop foran khatam**, `7` se `10` kabhi nahi chale |

**Yaad rakhein:** `break` ke baad loop ke **baqi saare rounds** nahi chalte. Program loop ke **baad wali line** se jaari rehta hai.

#### Bucket ke sath `break`

Ab Balti A mein sirf **3 mug** paani hai, lekin banda 4 baar kehta hai. Jab Balti A **khali** ho jaye to **ruk jana hai**, kyun ke khali balti se paani nahi nikal sakta.

```
   Round 3 ke baad:                          Round 4:

   ┌─────────────┐   ┌─────────────┐        ┌─────────────┐
   │             │   │ ~~~~~~~~~~~ │        │             │   Balti A khali hai!
   │  (khali)    │   │ ~~~~~~~~~~~ │        │  (khali)    │   ──► break (loop terminate)
   └─────────────┘   └─────────────┘        └─────────────┘
      Balti A           Balti B (3)            Balti A
```

```python
balti_a = 3
balti_b = 0

for round_no in range(1, 5):
    if balti_a == 0:
        print("Balti A khali hai! Loop ruk gaya")
        break
    balti_a = balti_a - 1
    balti_b = balti_b + 1
    print(f"Round {round_no}: A = {balti_a}, B = {balti_b}")
```

**Output:**

```text
Round 1: A = 2, B = 1
Round 2: A = 1, B = 2
Round 3: A = 0, B = 3
Balti A khali hai! Loop ruk gaya
```

**Wajah:** Round 4 mein `balti_a == 0` `True` ho gaya, is liye `break` chala aur loop wahin khatam ho gaya.

---

### 2. `continue`: Sirf yeh round chhod do

#### Diagram

```
 for i in range(1, 11):
        │
        ▼
┌──────────┐
│ i == 5 ? │── true ──►  continue ──►  seedha AGLE i par (print skip)
└──────────┘
        │
      false
        │
        ▼
   print(i)
        │
        └────────────►  agla i par jao
```

#### Example: 1 se 10 tak print karo, lekin 5 ko chhod do

```python
for i in range(1, 11):
    if i == 5:
        continue
    print(i)
```

**Output:**

```text
1
2
3
4
6
7
8
9
10
```

#### Dry Run

| Chakkar | `i` | `i == 5` ? | Action |
| --- | --- | --- | --- |
| 1 | 1 | False | `1` print |
| 2 | 2 | False | `2` print |
| 3 | 3 | False | `3` print |
| 4 | 4 | False | `4` print |
| 5 | 5 | **True** | **`continue`: print skip**, seedha agla round |
| 6 | 6 | False | `6` print |
| 7 se 10 | | | Aam tarah print |

**Yaad rakhein:** `continue` loop ko **band nahi karta**. Sirf **us round ka baqi code** chhod kar loop agle round par chala jata hai.

#### Bucket ke sath `continue`

Banda ab **5 koshishein** karta hai, lekin **round 3 mein mug damaged (leakage) nikalta hai** aur paani zaaya (waste) ho jata hai. Is round ko **skip** karna hai, kyun ke paani Balti B mein pohncha hi nahi.

```
   Round 3:   ┌──────┐
              │ MUG  │  ← Leakage! Paani zaaya ho gaya   ──► continue (is round ko skip karo)
              └──────┘
```

```python
balti_a = 10
balti_b = 0

for round_no in range(1, 6):
    if round_no == 3:
        print("Round 3: Mug mein leakage ki wajah se paani zaaya hua (skipped)")
        continue
    balti_a = balti_a - 1
    balti_b = balti_b + 1
    print(f"Round {round_no}: A = {balti_a}, B = {balti_b}")
```

**Output:**

```text
Round 1: A = 9, B = 1
Round 2: A = 8, B = 2
Round 3: Mug mein leakage ki wajah se paani zaaya hua (skipped)
Round 4: A = 7, B = 3
Round 5: A = 6, B = 4
```

**Wajah:** Round 3 mein `continue` chala, is liye us round mein `balti_a` aur `balti_b` badle hi nahi. 5 koshishon mein sirf 4 mug Balti B mein gaye.

---

### `break` aur `continue` mein farq

| | `break` | `continue` |
| --- | --- | --- |
| Kya karta hai? | **Poora loop** khatam | Sirf **ek round** skip |
| Is ke baad loop chalta hai? | **Nahi** | **Haan**, agle round se |
| Real life | Fire alarm: sab bahar | Gaana skip: playlist jaari |
| Aam istemal | Cheez mil gayi, ab aage dhoondne ki zaroorat nahi | Faltu value ko chhodna |

### `break` aur `continue` ek sath

```python
for i in range(1, 8):
    if i == 3:
        continue
    if i == 6:
        break
    print(i)
```

**Output:**

```text
1
2
4
5
```

| `i` | Kya hua? |
| --- | --- |
| 1 | `1` print |
| 2 | `2` print |
| 3 | `continue`, skip |
| 4 | `4` print |
| 5 | `5` print |
| 6 | `break`, loop khatam |

---

## Step 9: String par `for` Loop

### String kya hai?

**String** characters (harf, number, symbol) ki ek qatar hoti hai, jaise `"Python"`. `for` loop string ke **har character** par ek ek kar ke chal sakta hai.

### Syntax

```python
for ch in text:
    print(ch)
```

| Hissa | Matlab |
| --- | --- |
| `text` | Woh string jis ke characters dekhne hain |
| `ch` | Har chakkar mein ek character (naam aap kuch bhi rakh sakti hain) |

### Example 1: Har character alag line mein

```python
text = "Cat"

for ch in text:
    print(ch)
```

**Output:**

```text
C
a
t
```

### Dry Run

| Chakkar | `ch` | Action |
| --- | --- | --- |
| 1 | `"C"` | `C` print |
| 2 | `"a"` | `a` print |
| 3 | `"t"` | `t` print |
| (khatam) | | Characters khatam, loop ruk gaya |

### Example 2: Character ginna

```python
text = "banana"
count = 0

for ch in text:
    if ch == "a":
        count = count + 1

print(count)
```

**Output:**

```text
3
```

### Character ki qism check karna

| Tool | Kab `True` deta hai? | Example |
| --- | --- | --- |
| `ch.isalpha()` | Character **harf (letter)** ho | `"a".isalpha()` yaani `True` |
| `ch.isdigit()` | Character **number (digit)** ho | `"5".isdigit()` yaani `True` |

```python
print("a".isalpha())   # True
print("5".isdigit())   # True
print("@".isalpha())   # False
print("@".isdigit())   # False
```

---

## Step 10: Solved Problems (Step by Step)

Neeche chhe (6) problems hain. Har problem mein: **sawal, logic (soch), diagram, code, dry run aur output** diya gaya hai.

---

### Problem 1: Print all factors of a number

**Sawal:** Kisi number ke saare factors print karein.

**Input:** `12`

**Expected Output:**

```text
1 2 3 4 6 12
```

**Factor kya hota hai?** Woh number jo kisi number ko **poora (baqi ke baghair)** taqseem kar de. 12 ko 3 se taqseem karein to baqi `0` bachta hai, is liye 3 factor hai.

**Step by step soch:**

1. Humein `1` se le kar `12` tak **har number** check karna hai. Is liye `for` loop `range(1, number + 1)`.
2. Har `i` ke liye puchhna hai: *"Kya `number % i == 0` hai?"*
3. **Haan** to `i` factor hai, usay print karein.
4. **Nahi** to kuch nahi karna.

**Diagram:**

```
 for i in range(1, 13)
        │
        ▼
┌──────────────────┐
│ 12 % i == 0 ?    │── true ──►  print(i)   (i factor hai)
└──────────────────┘
        │
      false
        │
        ▼
   Kuch nahi, agla i
```

**Code:**

```python
number = 12

for i in range(1, number + 1):
    if number % i == 0:
        print(i, end=" ")
```

**Dry Run (number = 12):**

| `i` | `12 % i` | `== 0` ? | Action |
| --- | --- | --- | --- |
| 1 | 0 | True | **1** print |
| 2 | 0 | True | **2** print |
| 3 | 0 | True | **3** print |
| 4 | 0 | True | **4** print |
| 5 | 2 | False | Skip |
| 6 | 0 | True | **6** print |
| 7 | 5 | False | Skip |
| 8 | 4 | False | Skip |
| 9 | 3 | False | Skip |
| 10 | 2 | False | Skip |
| 11 | 1 | False | Skip |
| 12 | 0 | True | **12** print |

**Output:**

```text
1 2 3 4 6 12
```

**Dhyan dein:** `range(1, number + 1)` isliye likha ke `stop` shamil nahi hota, aur humein `12` khud bhi chahiye.

---

### Problem 2: Check if a number is perfect

**Sawal:** Check karein ke number **Perfect Number** hai ya nahi.

**Input:** `6`

**Expected Output:**

```text
6 is a Perfect Number ✅ (1+2+3=6)
```

#### Perfect Number kya hota hai? (Pehle concept samjhein)

**Perfect Number** woh positive number hai jo **apne proper divisors ke jama (sum) ke barabar** ho.

**Proper divisor kya hota hai?** Number ke **woh saare factors jo number khud ko chhor kar hon**.

Misal ke tor par `6` ke saare factors `1, 2, 3, 6` hain. Is mein se `6` khud ko hata dein to proper divisors `1, 2, 3` bachte hain.

```
              6
        ┌─────┼─────┐
        1     2     3        ◄── Proper divisors (6 khud shamil nahi)

        1 + 2 + 3 = 6   ✅   Jama number ke BARABAR hai, is liye 6 PERFECT hai
```

**Real life example:** Aap ke paas 6 chocolates hain. Aap unhe barabar groups mein baant sakti hain: `1` ke groups, `2` ke groups, `3` ke groups. In **chhote hisson (1, 2, 3) ko jama** karein to wapas poore `6` ban jate hain. Yeh "mukammal (perfect) balance" hai.

#### Kuch numbers ko check karte hain

| Number | Proper divisors | Jama | Number ke barabar? | Natija |
| --- | --- | --- | --- | --- |
| **6** | 1, 2, 3 | `1+2+3 = 6` | Haan | **Perfect ✅** |
| **28** | 1, 2, 4, 7, 14 | `1+2+4+7+14 = 28` | Haan | **Perfect ✅** |
| 12 | 1, 2, 3, 4, 6 | `1+2+3+4+6 = 16` | Nahi (16 > 12) | Perfect nahi ❌ |
| 10 | 1, 2, 5 | `1+2+5 = 8` | Nahi (8 < 10) | Perfect nahi ❌ |
| 8 | 1, 2, 4 | `1+2+4 = 7` | Nahi (7 < 8) | Perfect nahi ❌ |

**Maloomat:** 6 aur 28 ke baad agle perfect numbers `496` aur `8128` hain. Perfect numbers bohat kam hote hain.

#### Step by step soch

1. Number ke **khud ko chhor kar** saare factors chahiye. Is liye `range(1, number)` (yahan `number` shamil nahi, jo hum chahte hain).
2. Har factor ko `total` mein jama karein (reassignment), aur `1+2+3` likhne ke liye ek string `expression` bhi banayein.
3. Loop ke baad check karein: `total == number` ?
4. **Haan** to **Perfect**, warna **NOT Perfect**.

#### Diagram

```
 total = 0, expression = ""
        │
        ▼
 for i in range(1, number)       ◄── number khud shamil nahi
        │
        ▼
┌──────────────────────┐
│ number % i == 0 ?    │── true ──►  total = total + i, expression mein i jorna
└──────────────────────┘
        │
      false ──► skip, agla i
        │
        ▼ (loop khatam hone ke baad)
┌──────────────────┐
│ total == number ?│── true ──►  "Perfect Number ✅"
└──────────────────┘
        │
      false
        ▼
   "NOT a Perfect Number ❌"
```

#### Code

```python
number = 6
total = 0
expression = ""

for i in range(1, number):
    if number % i == 0:
        total = total + i
        if expression == "":
            expression = str(i)
        else:
            expression = expression + "+" + str(i)

if total == number:
    print(f"{number} is a Perfect Number ✅ ({expression}={total})")
else:
    print(f"{number} is NOT a Perfect Number ❌")
```

#### Dry Run (number = 6)

| `i` | `6 % i` | Factor? | `total` | `expression` |
| --- | --- | --- | --- | --- |
| Shuru mein | | | 0 | `""` |
| 1 | 0 | Haan | 1 | `"1"` |
| 2 | 0 | Haan | 3 | `"1+2"` |
| 3 | 0 | Haan | 6 | `"1+2+3"` |
| 4 | 2 | Nahi | 6 | `"1+2+3"` |
| 5 | 1 | Nahi | 6 | `"1+2+3"` |

Loop ke baad: `total == number` yaani `6 == 6` **True**.

**Output:**

```text
6 is a Perfect Number ✅ (1+2+3=6)
```

#### Agar number = 12 ho

Proper divisors `1, 2, 3, 4, 6`, jama `16`. `16 == 12` **False**, is liye:

```text
12 is NOT a Perfect Number ❌
```

---

### Problem 3: Check if a number is prime

**Sawal:** Check karein ke number **prime** hai ya nahi.

**Input:** `17` aur `9`

**Expected Output:**

```text
17 is Prime ✅
9 is NOT Prime ❌
```

**Prime number kya hai?** Woh number jo sirf **1 aur khud** se taqseem ho. Jaise 17. Aur 9 prime nahi, kyun ke 9 ko 3 bhi taqseem kar deta hai.

**Step by step soch:**

1. Pehle maan lein ke number prime hai: `is_prime = True`.
2. `2` se le kar `number - 1` tak har `i` check karein (`range(2, number)`).
3. Agar koi `i` number ko **poora taqseem** kar de (`number % i == 0`), to number prime **nahi** hai: `is_prime = False`.
4. Jaise hi ek factor mil jaye, aage check karne ki zaroorat nahi, **`break`** laga dein.
5. Loop ke baad `is_prime` dekh kar jawab dein.

**Diagram:**

```
 is_prime = True
        │
        ▼
 for i in range(2, number)
        │
        ▼
┌───────────────────┐
│ number % i == 0 ? │── true ──►  is_prime = False  ──►  break
└───────────────────┘
        │
      false ──► agla i
        │
        ▼ (loop khatam hone ke baad)
┌──────────────────┐
│ is_prime == True?│── true ──►  "Prime ✅"
└──────────────────┘
        │
      false
        ▼
   "NOT Prime ❌"
```

**Code:**

```python
number = 17
is_prime = True

if number < 2:
    is_prime = False

for i in range(2, number):
    if number % i == 0:
        is_prime = False
        break

if is_prime:
    print(f"{number} is Prime ✅")
else:
    print(f"{number} is NOT Prime ❌")
```

**Dry Run (number = 17):**

| `i` | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `17 % i` | 1 | 2 | 1 | 2 | 5 | 3 | 1 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |

Kisi bhi `i` par baqi `0` nahi aaya, is liye `is_prime` `True` hi raha.

**Output:** `17 is Prime ✅`

**Dry Run (number = 9):**

| `i` | `9 % i` | `== 0` ? | Action |
| --- | --- | --- | --- |
| 2 | 1 | False | Aage |
| 3 | 0 | **True** | `is_prime = False`, **`break`** |
| 4 se 8 | | | **Kabhi check nahi hue** (break ki wajah se) |

**Output:** `9 is NOT Prime ❌`

**Dhyan dein:** `if number < 2` is liye hai ke `0` aur `1` prime nahi hote.

---

### Problem 4: Reverse a string without using built-in functions

**Sawal:** String ko ulta karein, bina `reversed()` ya `[::-1]` jaise built-in tareeqon ke.

**Input:** `"Python"`

**Expected Output:**

```text
nohtyP
```

**Step by step soch:**

1. Ek khali string `result = ""` banayein.
2. Loop se text ka **har character** `ch` lein.
3. Har naye character ko `result` ke **aage (pehle)** lagayein: `result = ch + result`.
4. Is tarah pehla character sab se peeche chala jata hai, aur aakhri character sab se aage.

**Diagram:**

```
 result = ""
      │
      ▼
 for ch in "Python"
      │
      ▼
 result = ch + result    ◄── naya character hamesha AAGE lagta hai
      │
      └──────────►  agla character
      │
      ▼ (loop khatam)
 print(result)
```

**Code:**

```python
text = "Python"
result = ""

for ch in text:
    result = ch + result

print(result)
```

**Dry Run:**

| Chakkar | `ch` | `result = ch + result` | `result` ki nayi value |
| --- | --- | --- | --- |
| Shuru mein | | | `""` |
| 1 | `P` | `"P" + ""` | `"P"` |
| 2 | `y` | `"y" + "P"` | `"yP"` |
| 3 | `t` | `"t" + "yP"` | `"tyP"` |
| 4 | `h` | `"h" + "tyP"` | `"htyP"` |
| 5 | `o` | `"o" + "htyP"` | `"ohtyP"` |
| 6 | `n` | `"n" + "ohtyP"` | `"nohtyP"` |

**Output:**

```text
nohtyP
```

**Yaad rakhein:** `result = result + ch` likhne se **seedha** hi string milti (`Python`), ulti nahi. Ulta karne ke liye `ch` pehle likha jata hai.

---

### Problem 5: Check if a string is a palindrome

**Sawal:** Check karein ke string **palindrome** hai ya nahi.

**Palindrome kya hai?** Woh text jo **seedha aur ulta, dono taraf se ek jaisa** parha jaye. Jaise `racecar`, `madam`.

**Input:** `"racecar"` aur `"hello"`

**Expected Output:**

```text
Palindrome ✅
Not a palindrome ❌
```

**Step by step soch:**

1. Pehle Problem 4 ki tarah string ko **ulta** (`reversed_text`) bana lein.
2. Phir asal string aur ulti string ko `==` se compare karein.
3. **Barabar** hon to Palindrome, warna nahi.

**Diagram:**

```
 text = "racecar"
      │
      ▼
 Loop se reversed_text banao   (Problem 4 wala tareeqa)
      │
      ▼
┌──────────────────────────┐
│ text == reversed_text ?  │── true ──►  "Palindrome ✅"
└──────────────────────────┘
      │
    false
      ▼
 "Not a palindrome ❌"
```

**Code:**

```python
text = "racecar"
reversed_text = ""

for ch in text:
    reversed_text = ch + reversed_text

if text == reversed_text:
    print("Palindrome ✅")
else:
    print("Not a palindrome ❌")
```

**Dry Run (text = "racecar"):**

| Chakkar | `ch` | `reversed_text` |
| --- | --- | --- |
| 1 | `r` | `"r"` |
| 2 | `a` | `"ar"` |
| 3 | `c` | `"car"` |
| 4 | `e` | `"ecar"` |
| 5 | `c` | `"cecar"` |
| 6 | `a` | `"acecar"` |
| 7 | `r` | `"racecar"` |

`"racecar" == "racecar"` **True**, is liye **Palindrome ✅**.

**Dry Run (text = "hello"):**

| Chakkar | `ch` | `reversed_text` |
| --- | --- | --- |
| 1 | `h` | `"h"` |
| 2 | `e` | `"eh"` |
| 3 | `l` | `"leh"` |
| 4 | `l` | `"lleh"` |
| 5 | `o` | `"olleh"` |

`"hello" == "olleh"` **False**, is liye **Not a palindrome ❌**.

---

### Problem 6: Count letters, digits, and special symbols in a string

**Sawal:** String mein kitne **letters**, kitne **digits**, aur kitne **special symbols** hain, yeh ginein.

**Input:** `"P@#yn26at^&i5ve"`

**Expected Output:**

```text
Chars=8, Digits=3, Symbols=4
```

**Step by step soch:**

1. Teen counters banayein: `letters = 0`, `digits = 0`, `symbols = 0`.
2. String ke **har character** `ch` par loop chalayein.
3. `ch.isalpha()` `True` ho to `letters` mein 1 jama karein.
4. Warna `ch.isdigit()` `True` ho to `digits` mein 1 jama karein.
5. Warna (na letter, na digit) to woh **symbol** hai, `symbols` mein 1 jama karein.

**Diagram:**

```
 for ch in text
      │
      ▼
┌──────────────────┐
│ ch.isalpha() ?   │── true ──►  letters + 1
└──────────────────┘
      │ false
      ▼
┌──────────────────┐
│ ch.isdigit() ?   │── true ──►  digits + 1
└──────────────────┘
      │ false
      ▼
 symbols + 1
```

**Code:**

```python
text = "P@#yn26at^&i5ve"
letters = 0
digits = 0
symbols = 0

for ch in text:
    if ch.isalpha():
        letters = letters + 1
    elif ch.isdigit():
        digits = digits + 1
    else:
        symbols = symbols + 1

print(f"Chars={letters}, Digits={digits}, Symbols={symbols}")
```

**Dry Run:**

| # | `ch` | Qism | letters | digits | symbols |
| --- | --- | --- | --- | --- | --- |
| 1 | `P` | Letter | 1 | 0 | 0 |
| 2 | `@` | Symbol | 1 | 0 | 1 |
| 3 | `#` | Symbol | 1 | 0 | 2 |
| 4 | `y` | Letter | 2 | 0 | 2 |
| 5 | `n` | Letter | 3 | 0 | 2 |
| 6 | `2` | Digit | 3 | 1 | 2 |
| 7 | `6` | Digit | 3 | 2 | 2 |
| 8 | `a` | Letter | 4 | 2 | 2 |
| 9 | `t` | Letter | 5 | 2 | 2 |
| 10 | `^` | Symbol | 5 | 2 | 3 |
| 11 | `&` | Symbol | 5 | 2 | 4 |
| 12 | `i` | Letter | 6 | 2 | 4 |
| 13 | `5` | Digit | 6 | 3 | 4 |
| 14 | `v` | Letter | 7 | 3 | 4 |
| 15 | `e` | Letter | 8 | 3 | 4 |

**Output:**

```text
Chars=8, Digits=3, Symbols=4
```

**Check:** `8 + 3 + 4 = 15`, aur string mein total 15 characters hain.

---

## Step 11: Common Mistakes (Aam Ghaltiyan)

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `for i in range(1, 5):` (1 se 5 chahiye) | `for i in range(1, 6):` | `stop` wala number shamil **nahi** hota |
| `for i in range(5, 1):` (ulta chahiye) | `for i in range(5, 0, -1):` | Ulta chalne ke liye `step` `-1` dena zaroori hai, warna kuch print nahi hota |
| `for i in range(1, 6)` (colon nahi) | `for i in range(1, 6):` | `for` ki line ke aakhir mein `:` zaroori hai |
| Loop ki body bina indentation ke | Body ko 4 spaces andar likhein | Warna `IndentationError` aata hai |
| `i++` | `i += 1` | Python mein `i++` hota hi nahi |
| `total = 0` loop ke **andar** likhna | `total = 0` loop se **pehle** likhna | Warna har chakkar mein total dobara `0` ho jata hai |
| Factorial mein `fact = 0` | `fact = 1` | `0` se guna karne par jawab hamesha `0` aata hai |
| Sum mein `range(1, n)` | `range(1, n + 1)` | `n` khud shamil nahi hota |
| `for i in range(2.5):` | `for i in range(3):` | `range()` mein **decimal number** nahi chalta (`TypeError`) |
| `print("Round " + i)` | `print("Round " + str(i))` ya `print(f"Round {i}")` | String aur number seedha nahi jurte (`TypeError`) |
| `if i = 5:` | `if i == 5:` | `=` value deta hai, `==` muqabla karta hai |
| Skip karna tha magar `break` likha | `continue` likhein | `break` poora loop rok deta hai, `continue` sirf ek round chhorta hai |
| Loop ke **bahar** `break` / `continue` | Sirf loop ke **andar** | Warna `SyntaxError` aata hai |
| Palindrome mein `result = result + ch` | `result = ch + result` | Pehla tareeqa string ko ulta nahi karta |
| Prime mein `range(2, number + 1)` | `range(2, number)` | Number khud se taqseem hoga to hamesha `False` aayega |
| Perfect mein `range(1, number + 1)` | `range(1, number)` | Number khud proper divisor nahi, shamil karne se jama galat hoga |

### Kya `for` loop kabhi infinite ho sakta hai?

JavaScript mein `i--` ghalat lagane se loop kabhi nahi rukta tha. Python ka `for` loop `range()` ke saath **hamesha ruk jata hai**, kyun ke numbers pehle se tay hote hain. Kabhi na rukne wala (infinite) loop Python mein `while` loop se banta hai, jo hum agle lecture mein seekhenge.

### `range()` mein `stop` kya rakhein?

| Situation | Code |
| --- | --- |
| Numbers 1 se 5 tak (5 bhi shamil) | `range(1, 6)`, yaani `5 + 1` |
| Numbers 1 se `n` tak | `range(1, n + 1)` |
| Countdown 5 se 1 | `range(5, 0, -1)` |
| Kisi number tak (khud shamil nahi) | `range(1, number)` |

---

## Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| Loop | Kaam ko bar bar chalana |
| `for` loop ka syntax | `for i in range(start, stop, step):` |
| Colon aur indentation | `:` zaroori, body 4 spaces andar |
| `range(1, 6)` | `1, 2, 3, 4, 5` |
| `stop` | **Kabhi shamil nahi hota** |
| `step` | Kitne ke qadam se (default `1`) |
| Ulta chalna | `range(5, 0, -1)` |
| Constant | Aisi value jo program mein **tabdeel nahi** hoti (jaise table ka number) |
| Variable | Aisi value jo **badalti rehti hai** (jaise `i`) |
| Table | `number` constant, `i` variable: `number * i` |
| Reassignment | Maujooda variable mein nayi value daalna: `a = a + 1` |
| `=` ka matlab | "Value daal do", "barabar" nahi |
| Reassignment kyun? | Update, total jama karna, ginti karna, loop mein ek hi variable ka istemal |
| Natural numbers | `1, 2, 3, ...` |
| Sum | `total = 0` se shuru, `total = total + i` |
| Factorial | `fact = 1` se shuru, `fact = fact * i` |
| `0!` | `1` |
| Ek line mein print | `print(i, end=" ")` |
| `break` | Poora loop foran khatam (terminate) |
| `continue` | Sirf is round ko skip karo, agle par jao |
| String par loop | `for ch in text:` |
| Letter / Digit check | `ch.isalpha()` / `ch.isdigit()` |
| Factor | `number % i == 0` |
| Perfect Number | Proper divisors (khud ko chhor kar factors) ka jama == number (6, 28, 496, ...) |
| Prime | Koi factor mile to `is_prime = False` aur `break` |
| String reverse | `result = ch + result` |
| Palindrome | Asal string == ulti string |
| `i++` | Python mein nahi hota |
| `for` loop aur infinite | `range()` ke sath hamesha ruk jata hai |

---

## Practice Questions (Students ke liye)

**Hidayat:** Har question mein output dikhane ke liye `print()` use karein. Agar ek question mein kayi lines ka output ho to har value alag line mein print hogi, jab tak `end=" "` ka zikr na ho.

### Section A: `range` se Numbers Print karna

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

**Question 3: Even Numbers**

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

**Question 4: Odd Numbers**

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

**Question 5: Multiples of 5**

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

**Question 6: Predict the Output (Bina run kiye batayein)**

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

### Section B: Table aur Constant

**Question 7: Table of 3**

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

**Question 8: Table with a Constant**

- **Scenario:** Ek teacher program banana chahti hai jis mein sirf ek number badal kar kisi bhi number ki table ban jaye.
- **Given:** `number = 9`
- **Task:** `number` ko constant rakh kar `9` ki table (`1` se `10` tak) print karein. Phir batayein is code mein constant kaun sa hai aur variable kaun sa.
- **Expected Output:**

```text
9 x 1 = 9
9 x 2 = 18
9 x 3 = 27
9 x 4 = 36
9 x 5 = 45
9 x 6 = 54
9 x 7 = 63
9 x 8 = 72
9 x 9 = 81
9 x 10 = 90
```

- **Jawab (concept):** `number` constant hai (poore loop mein 9 rehta hai), `i` variable hai (1 se 10 tak badalta hai).

**Question 9: Reverse Table**

- **Scenario:** Ek teacher bachon ko 2 ki table ulti tarteeb (10 se 1 tak) mein sunwana chahti hai.
- **Given:** `number = 2`
- **Task:** `range(10, 0, -1)` se table print karein.
- **Expected Output:**

```text
2 x 10 = 20
2 x 9 = 18
2 x 8 = 16
2 x 7 = 14
2 x 6 = 12
2 x 5 = 10
2 x 4 = 8
2 x 3 = 6
2 x 2 = 4
2 x 1 = 2
```

### Section C: Reassignment aur Sum

**Question 10: Reassignment Samjhein (Predict the Output)**

- **Scenario:** Neeche diye gaye code ko dhyan se parhein.

```python
a = 0
a = a + 1
a = a + 1
a = a + 1
print(a)
```

- **Task:** Output kya hoga? Har line ke baad `a` ki value likhein.
- **Expected Output:**

```text
3
```

- **Wajah:** Har `a = a + 1` mein pehle right side (`a + 1`) calculate hoti hai, phir natija `a` mein daal diya jata hai. `a` ki values: `0, 1, 2, 3`.

**Question 11: Sum of First 5 Natural Numbers**

- **Scenario:** Ek student ko pehle 5 natural numbers ka sum nikalna hai.
- **Given:** `n = 5` aur `total = 0`
- **Task:** `for` loop se `1` se `n` tak ke numbers `total` mein jama karein aur `total` print karein. Dry run table bhi banayein.
- **Expected Output:**

```text
15
```

**Question 12: Daily Savings**

- **Scenario:** Maryam roz piggy bank mein utne rupay daalti hai jitni tareekh hoti hai (pehle din 1 rupay, doosre din 2 rupay, aur isi tarah 10 din tak).
- **Given:** `savings = 0`
- **Task:** `for` loop se 1 se 10 tak ke numbers `savings` mein jama karein aur aakhir mein `savings` print karein.
- **Expected Output:**

```text
55
```

**Question 13: Hundred Sum**

- **Scenario:** Ek student ko 1 se 100 tak ke saare numbers ka total nikalna hai.
- **Given:** `total = 0`
- **Task:** `for` loop se `1` se `100` tak ke numbers `total` mein jama karein aur aakhir mein `total` print karein.
- **Expected Output:**

```text
5050
```

**Question 14: Even Sum aur Odd Sum**

- **Scenario:** Ek teacher ko `1` se `10` tak ke even numbers ka sum aur odd numbers ka sum alag alag chahiye.
- **Given:** `even_sum = 0` aur `odd_sum = 0`
- **Task:** `for` loop aur `if / else` se dono sum nikal kar print karein.
- **Expected Output:**

```text
Even Sum = 30, Odd Sum = 25
```

**Question 15: Counter**

- **Scenario:** Ek teacher ko `1` se `20` tak ke numbers mein se 3 ke multiples ginne hain.
- **Given:** `count = 0`
- **Task:** `for` loop aur `if` se 3 ke multiples ginein (`count = count + 1`) aur `count` print karein.
- **Expected Output:**

```text
6
```

### Section D: Factorial

**Question 16: Factorial of 5**

- **Scenario:** Ek calculator app 5 ka factorial (`5 x 4 x 3 x 2 x 1`) nikalti hai.
- **Given:** `n = 5` aur `fact = 1`
- **Task:** `for` loop se `1` se `n` tak ke numbers ko `fact` mein guna karein aur `fact` print karein.
- **Expected Output:**

```text
120
```

**Question 17: Factorial of 6**

- **Scenario:** Ek school mein 6 students ko line mein kitni tarah se khara kiya ja sakta hai? Yeh `6!` hai.
- **Given:** `n = 6` aur `fact = 1`
- **Task:** `6` ka factorial nikal kar print karein.
- **Expected Output:**

```text
720
```

**Question 18: Factorial of 0**

- **Scenario:** Ek student ne `n = 0` rakh kar factorial nikala.
- **Given:** `n = 0` aur `fact = 1`
- **Task:** Wohi factorial wala loop chalayein (`range(1, n + 1)`) aur `fact` print karein. Batayein loop ek baar bhi kyun nahi chala.
- **Expected Output:**

```text
1
```

- **Wajah:** `range(1, 1)` khali hota hai, is liye `fact = 1` hi reh jata hai. Math mein bhi `0! = 1` hota hai.

**Question 19: Predict the Output (Bina run kiye batayein)**

- **Scenario:** Neeche diye gaye code ko dhyan se parhein.

```python
n = 4
fact = 1

for i in range(1, n + 1):
    fact = fact * i
    print(fact)
```

- **Task:** Output likhein aur dry run table se wajah batayein.
- **Expected Output:**

```text
1
2
6
24
```

### Section E: Pattern, Bucket, `break` aur `continue`

**Question 20: Star Line**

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

**Question 21: Water Transfer**

- **Scenario:** Balti A mein 10 mug paani hai aur Balti B khali hai. Banda mug se 4 baar paani Balti A se Balti B mein daalta hai.
- **Given:** `balti_a = 10` aur `balti_b = 0`
- **Task:** `for` loop se 4 baar paani transfer karein. Har round ke baad `Round 1: A = 9, B = 1` jaisa message print karein.
- **Expected Output:**

```text
Round 1: A = 9, B = 1
Round 2: A = 8, B = 2
Round 3: A = 7, B = 3
Round 4: A = 6, B = 4
```

**Question 22: Stop at 6 (`break`)**

- **Scenario:** Ek counter 1 se 10 tak ginta hai, lekin 6 aate hi usay rukna hai.
- **Task:** `for` loop se `1` se `10` tak ginti print karein, lekin jab `i` `6` ho to `break` laga dein.
- **Expected Output:**

```text
1
2
3
4
5
```

**Question 23: Skip 5 (`continue`)**

- **Scenario:** Ek teacher roll call mein 1 se 10 tak numbers bolti hain, lekin roll number 5 wali student chhutti par hai.
- **Task:** `for` loop se `1` se `10` tak print karein, lekin `5` ko `continue` se chhod dein.
- **Expected Output:**

```text
1
2
3
4
6
7
8
9
10
```

**Question 24: Skip Multiples of 3**

- **Scenario:** Ek game mein 1 se 10 tak ginti hoti hai, lekin 3 ke multiples bolne nahi hain.
- **Task:** `continue` aur `%` ka istemal kar ke 3 ke multiples (`3, 6, 9`) ko chhod kar baqi numbers print karein.
- **Expected Output:**

```text
1
2
4
5
7
8
10
```

**Question 25: Wallet Empty (`break`)**

- **Scenario:** Hania ke paas 500 rupay hain. Woh roz 150 rupay kharch karti hai (10 din tak ki koshish). Agar balance 150 se kam ho jaye to woh kharch nahi kar sakti aur ruk jati hai.
- **Given:** `balance = 500`
- **Task:** `for day in range(1, 11)` loop chalayein. Agar `balance < 150` ho to `Not enough money` print kar ke `break` karein. Warna `balance` mein se 150 ghata kar `Day 1: balance = 350` jaisa message print karein.
- **Expected Output:**

```text
Day 1: balance = 350
Day 2: balance = 200
Day 3: balance = 50
Not enough money
```

**Question 26: First Match (`break`)**

- **Scenario:** Ek teacher ko 1 se 100 tak ka woh **pehla number** dhoondhna hai jo 5 aur 7 dono se taqseem ho.
- **Task:** `for` loop mein `i % 5 == 0 and i % 7 == 0` check karein. Pehla number mil jaye to usay print kar ke `break` karein.
- **Expected Output:**

```text
35
```

**Question 27: Predict the Output (Bina run kiye batayein)**

- **Scenario:** Neeche diye gaye code ko dhyan se parhein.

```python
for i in range(1, 9):
    if i == 4:
        continue
    if i == 7:
        break
    print(i)
```

- **Task:** Output likhein aur dry run table se batayein ke `4` aur `7` kyun print nahi hue.
- **Expected Output:**

```text
1
2
3
5
6
```

**Wajah:** `i = 4` par `continue` chala (sirf is round ka print skip). `i = 7` par `break` chala (poora loop khatam, `8` kabhi nahi aaya).

### Section F: Problem Solving (Solved Problems jaise)

**Question 28: Factors of 20**

- **Scenario:** Ek teacher ko 20 ke saare factors board par ek hi line mein likhne hain.
- **Given:** `number = 20`
- **Task:** `for` loop aur `end=" "` se `20` ke saare factors print karein.
- **Expected Output:**

```text
1 2 4 5 10 20
```

**Question 29: Perfect Number**

- **Scenario:** Ek math club ko check karna hai ke 28 aur 12 perfect number hain ya nahi.
- **Input:** `28` aur `12` (dono ke liye alag alag code chalayein)
- **Task:** Proper divisors (number ko chhor kar factors) ka jama nikalein aur result print karein.
- **Expected Output:**

```text
28 is a Perfect Number ✅ (1+2+4+7+14=28)
12 is NOT a Perfect Number ❌
```

**Question 30: Prime Check**

- **Scenario:** Ek app dono numbers check karti hai ke woh prime hain ya nahi.
- **Input:** `13` aur `15` (dono ke liye alag alag code chalayein)
- **Task:** `is_prime` aur `break` ka istemal kar ke result print karein.
- **Expected Output:**

```text
13 is Prime ✅
15 is NOT Prime ❌
```

**Question 31: Reverse a Word**

- **Scenario:** Ek game mein lafz ulta dikhana hai.
- **Given:** `text = "School"`
- **Task:** Bina built-in functions ke (sirf `for` loop se) string ulti karein aur print karein.
- **Expected Output:**

```text
loohcS
```

**Question 32: Palindrome Check**

- **Scenario:** Ek word game mein check karna hai ke lafz palindrome hai ya nahi.
- **Input:** `"madam"` aur `"python"` (dono ke liye alag alag code chalayein)
- **Task:** String ulti kar ke asal string se compare karein.
- **Expected Output:**

```text
Palindrome ✅
Not a palindrome ❌
```

**Question 33: Count Characters**

- **Scenario:** Ek password checker string mein letters, digits aur symbols ginta hai.
- **Given:** `text = "Hi@5#Ali9"`
- **Task:** `isalpha()` aur `isdigit()` se letters, digits aur symbols ginein.
- **Expected Output:**

```text
Chars=5, Digits=2, Symbols=2
```

### Section G: Debugging Challenge (Ghalti dhundein)

**Question 34: Aakhri Number Gayab (Off-by-one)**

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

**Question 35: `break` ya `continue`?**

- **Scenario:** Ek student ko 1 se 10 tak print karna tha, lekin sirf `5` ko chhodna tha. Lekin uska program `4` par hi ruk jata hai.

```python
for i in range(1, 11):
    if i == 5:
        break
    print(i)
```

- **Task:** Ghalti dhundein, usay theek karein, aur batayein ke `break` kyun ghalat tha.
- **Hint:** Poora loop rokna hai ya sirf ek round chhorna hai?
- **Expected Output (theek code ke baad):**

```text
1
2
3
4
6
7
8
9
10
```

**Question 36: Total Hamesha Ghalat**

- **Scenario:** Ek student ne 1 se 5 tak ka total nikalne ka code likha, lekin jawab `15` ki jagah `5` aa raha hai.

```python
for i in range(1, 6):
    total = 0
    total = total + i

print(total)
```

- **Task:** Ghalti dhundein, usay theek karein, aur batayein ke jawab `5` kyun aa raha tha.
- **Hint:** `total = 0` kahan likha hona chahiye?
- **Expected Output (theek code ke baad):**

```text
15
```

**Question 37: Factorial Hamesha Zero**

- **Scenario:** Ek student ne 5 ka factorial nikalne ka code likha, lekin jawab `0` aa raha hai.

```python
n = 5
fact = 0

for i in range(1, n + 1):
    fact = fact * i

print(fact)
```

- **Task:** Ghalti dhundein, usay theek karein, aur batayein ke jawab `0` kyun aa raha tha.
- **Hint:** Guna (multiplication) ke liye shuru ki value kya honi chahiye?
- **Expected Output (theek code ke baad):**

```text
120
```
