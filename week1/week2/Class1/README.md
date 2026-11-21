# Python: Conditional Statements (if, elif, else)

> **Note:** Step 1 se Step 5 tak har example aur har question mein sirf **ek single condition** use hui hai. Jab yeh pakka ho jaye, tab **Step 6** mein **multiple conditions** (`and` aur `or`) sikhayi gayi hain.

---

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Decision Making kya hai? | Concept samajhna |
| 2 | `if` statement | Sirf ek raasta |
| 3 | `if ... else` | Do raaste |
| 4 | `elif` | Kayi raaste |
| 5 | `if / elif / else` | Sab ko mila kar use karna |
| 6 | Multiple Conditions (`and`, `or`) | Ek se zyada conditions ek sath check karna |

---

## Diagram kaise parhein? (Pehle yeh samjhein)

Is lecture ke saare diagrams isi rule par bane hain:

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

| Nishan | Matlab |
| --- | --- |
| **Box** `┌───┐` | Yahan condition **check** hoti hai (sawal puchha jata hai) |
| **`── true ──►`** (right side) | Condition **sahi** nikli, to is raaste par jao |
| **`false` aur `▼`** (neeche) | Condition **ghalat** nikli, to neeche wale step par jao |

**Asaan rule:** Box = sawal. **Right = Haan (true)**. **Neeche = Naa (false)**.

---

## Step 1: Decision Making kya hai?

Hum apni zindagi mein har roz **faislay (decisions)** lete hain:

- **Agar** baarish ho rahi hai, **to** chhatri le jao.
- **Warna** (otherwise) chhatri ki zaroorat nahi.

Programming mein bhi computer ko faislay lene hote hain. Python mein yeh kaam **Conditional Statements** karte hain.

**Conditional Statement ka matlab:** Computer pehle ek **condition check** karta hai. Condition **True** ho to ek kaam karta hai, **False** ho to doosra kaam (ya kuch nahi).

### Yaad rakhein: Condition hamesha True ya False hoti hai

```python
marks = 70

print(marks >= 50)   # True
print(marks >= 90)   # False
```

Pichle lecture mein humne **Comparison Operators** (`>`, `<`, `>=`, `<=`, `==`) seekhe the. Yahi operators conditions banane ke liye use hote hain.

### Python ki 2 khaas baatein (shuru mein hi yaad kar lein)

| Cheez | JavaScript | Python |
| --- | --- | --- |
| Code ka block | `{ }` curly braces | **Colon `:` aur indentation** (4 spaces) |
| Barabar check karna | `===` | `==` |
| Else if | `else if` | **`elif`** |
| Boolean | `true` / `false` | **`True` / `False`** (pehla harf capital) |

---

## Step 2: `if` Statement

### Real life example

> **Agar** aap ki attendance 75% ya us se zyada hai, **to** aap exam mein baith sakti hain.

Yahan sirf ek hi kaam hai: condition sahi ho to kaam hoga, warna kuch nahi hoga.

### Pseudo Code

Pseudo code asal code nahi hota, yeh aam zubaan mein steps likhne ka tareeqa hai taake logic samajh aaye.

```text
START
  attendance ki value lo
  IF attendance >= 75 THEN
      "You can sit in the exam" dikhao
  END IF
END
```

### Diagram

```
   START
     │
     ▼
┌────────────────────┐
│ attendance >= 75 ? │── true ──►  Print "You can sit in the exam"
└────────────────────┘
     │
   false
     │
     ▼
 Kuch nahi hoga (if block skip), program aage barh jayega
```

### Python Syntax

```python
if condition:
    # Yeh code tab chalega jab condition True ho
```

| Hissa | Matlab |
| --- | --- |
| `if` | Keyword: "agar" |
| `condition` | Woh sawal jis ka jawab `True` ya `False` ho (brackets zaroori nahi) |
| `:` | **Colon**, condition ke baad lagana zaroori hai |
| **Indentation** | Andar wala code **4 spaces** peeche se likhte hain, yahi batata hai ke code `if` ka hissa hai |

**Bohat zaroori:** Python mein `{ }` nahi hote. **Indentation hi block banati hai.**

### Example 1

```python
attendance = 80

if attendance >= 75:
    print("You can sit in the exam")
```

**Output:**

```text
You can sit in the exam
```

### Step by step execution (kaise kaam karta hai)

1. Python `attendance = 80` store karti hai.
2. `if` mein condition check hoti hai: `80 >= 75`.
3. Result **True** aata hai.
4. Indentation wala code chal jata hai.

### Agar condition False ho to?

```python
attendance = 60

if attendance >= 75:
    print("You can sit in the exam")

print("Program finished")
```

**Output:**

```text
Program finished
```

Condition `60 >= 75` **False** hai, is liye `if` ka block **skip** ho gaya. Sirf woh line chali jo indentation ke **bahar** hai.

### Example 2: Weather

```python
temperature = 38

if temperature > 35:
    print("It is very hot. Drink water!")
```

### Example 3: Shopping

```python
wallet_amount = 1500

if wallet_amount >= 1000:
    print("You can buy the dress")
```

### Common Mistakes (aam ghaltiyan)

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `if marks = 50:` | `if marks == 50:` | `=` value assign karta hai, muqabla nahi karta |
| `If marks > 50:` | `if marks > 50:` | Python **case-sensitive** hai, `if` chhote letters mein likhein |
| `if marks > 50` (colon nahi) | `if marks > 50:` | Condition ke baad **colon `:`** zaroori hai |
| `if marks > 50:` ke neeche `print()` bina space ke | `print()` ko 4 spaces andar likhein | Warna `IndentationError` aata hai |

### Practice Questions: `if` (Students ke liye)

**Question 1: Age Check**

- **Scenario:** Ayesha ki age 20 saal hai. Program ko check karna hai ke woh adult hai ya nahi.
- **Given:** `age = 20`
- **Task:** Agar `age` ki value `18` ya us se zyada hai to `You are an adult` print karein.
- **Expected Output:** `You are an adult`

**Question 2: Exam Result**

- **Scenario:** Fatima ne exam diya hai aur uske marks 65 aaye hain. Pass hone ke liye marks 50 se zyada hone chahiye.
- **Given:** `marks = 65`
- **Task:** Agar `marks` ki value `50` se zyada hai to `You passed the exam` print karein.
- **Expected Output:** `You passed the exam`

**Question 3: ATM Machine**

- **Scenario:** Maryam ke bank account mein 5000 rupay hain. ATM sirf tab paise nikalne deta hai jab balance 1000 se zyada ho.
- **Given:** `balance = 5000`
- **Task:** Agar `balance` ki value `1000` se zyada hai to `You can withdraw money` print karein.
- **Expected Output:** `You can withdraw money`

**Question 4: Jacket Reminder**

- **Scenario:** Aaj ka temperature 15 degree hai. Jab temperature 20 se kam ho to jacket pehenna chahiye.
- **Given:** `temperature = 15`
- **Task:** Agar `temperature` ki value `20` se kam hai to `Wear a jacket` print karein.
- **Expected Output:** `Wear a jacket`

**Bonus Question: Think and Explain**

- **Scenario:** Question 2 mein Fatima ke marks 65 ki jagah sirf 40 hain.
- **Task:** Code mein `marks = 40` likh kar run karein. Kya output aaya? Aisa kyun hua? Apne alfaaz mein explain karein.
- **Expected Answer:** Kuch bhi print nahi hoga, kyun ke condition `40 > 50` **False** hai aur `if` ka block skip ho jata hai.

---

## Step 3: `if ... else` Statement

### Masla (Problem)

`if` sirf **True** hone par kaam karta hai. Agar condition **False** ho to kuch bhi nahi hota. Lekin real life mein aksar hamein **dono surtoon (cases)** mein kuch na kuch karna hota hai.

### Real life example

> **Agar** aap ke marks 50 ya zyada hain, **to** "Pass". **Warna** "Fail".

Yahan do raaste hain, aur ek raasta zaroor chalega.

### Pseudo Code

```text
START
  marks ki value lo
  IF marks >= 50 THEN
      "Pass" dikhao
  ELSE
      "Fail" dikhao
  END IF
END
```

### Diagram

```
   START
     │
     ▼
┌───────────────┐
│ marks >= 50 ? │── true ──►  Print "Pass"
└───────────────┘
     │
   false
     │
     ▼
 Print "Fail"
```

**Dhyan dein:** Dono mein se **sirf ek** kaam hota hai, kabhi dono ek sath nahi.

### Python Syntax

```python
if condition:
    # Condition True ho to yeh chalega
else:
    # Condition False ho to yeh chalega
```

**Dhyan dein:** `else` ke baad bhi **colon `:`** lagta hai, aur `else` ko `if` ke bilkul **seedh mein (same alignment)** likhte hain.

### Example 1: Pass or Fail

```python
marks = 45

if marks >= 50:
    print("Pass")
else:
    print("Fail")
```

**Output:**

```text
Fail
```

**Explanation:** `45 >= 50` False hai, is liye `else` ka block chala.

### Example 2: Voting Eligibility

```python
age = 17

if age >= 18:
    print("You can vote")
else:
    print("You cannot vote yet")
```

### Example 3: Even ya Odd number

```python
number = 7

if number % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

**Tip:** `%` (modulus) baqi (remainder) deta hai. Agar kisi number ko 2 se taqseem karne par baqi `0` bache to woh **even** hai.

### Problem Questions: `if ... else` (Students ke liye)

**Problem 1: Pass or Fail**

- **Scenario:** Zainab ke exam mein 72 marks aaye hain. Pass hone ke liye kam az kam 50 marks chahiye.
- **Given:** `marks = 72`
- **Task:** Agar `marks` ki value `50` ya us se zyada hai to `Pass` print karein, warna `Fail` print karein.
- **Expected Output:** `Pass`

**Problem 2: Shopping Discount**

- **Scenario:** Ek clothing store par Hira ka bill 3000 rupay bana hai. Store ka rule hai ke 2000 rupay se zyada ke bill par discount milta hai.
- **Given:** `bill_amount = 3000`
- **Task:** Agar `bill_amount` ki value `2000` se zyada hai to `Discount available` print karein, warna `No discount` print karein.
- **Expected Output:** `Discount available`

**Problem 3: CNIC Eligibility**

- **Scenario:** Sana ki age 16 saal hai. CNIC banwane ke liye age 18 saal ya us se zyada honi chahiye.
- **Given:** `age = 16`
- **Task:** Agar `age` ki value `18` ya us se zyada hai to `Eligible for CNIC` print karein, warna `Not eligible yet` print karein.
- **Expected Output:** `Not eligible yet`

**Problem 4: Even or Odd**

- **Scenario:** Teacher ne ek number diya hai aur students ko batana hai ke woh even hai ya odd.
- **Given:** `number = 10`
- **Task:** Agar `number % 2 == 0` hai to `Even number` print karein, warna `Odd number` print karein.
- **Expected Output:** `Even number`

**Problem 5: Predict the Output (Bina run kiye batayein)**

- **Scenario:** Neeche diye gaye code ko dhyan se parhein.

```python
temperature = 25

if temperature > 30:
    print("Hot day")
else:
    print("Pleasant day")
```

- **Task:** Code run kiye baghair batayein ke output kya hoga aur kyun.
- **Expected Output:** `Pleasant day` (kyun ke `25 > 30` False hai).

---

## Step 4: `elif` Statement

### Masla (Problem): Do se zyada raaste

`if ... else` sirf **do** raaste deta hai. Lekin kabhi kabhi hamein **kayi options** chahiye hote hain.

**Real life example: Grade system**

| Marks | Grade |
| --- | --- |
| 80 ya zyada | A |
| 60 ya zyada | B |
| 40 ya zyada | C |
| Is se kam | Fail |

Yahan chaar raaste hain, is liye sirf `if ... else` kafi nahi. Isi liye hum **`elif`** use karte hain.

**Yaad rakhein:** `elif` ka matlab **"else if"** hai. Python mein `else if` nahi likhte, sirf **`elif`** likhte hain.

### `elif` kyun use karte hain?

- Jab **do se zyada** options (cases) hon.
- Jab ek ke baad ek condition **order mein** check karni ho.
- Code saaf (clean) aur samajhne mein asaan rehta hai.

### `elif` kaise kaam karta hai?

Python conditions ko **upar se neeche (top to bottom)** check karti hai. Jo condition sab se pehle **True** ho jaye, uska block chal kar baqi sab conditions **skip** ho jati hain.

### Pseudo Code

```text
START
  marks ki value lo
  IF marks >= 80 THEN
      Grade "A"
  ELSE IF marks >= 60 THEN
      Grade "B"
  ELSE IF marks >= 40 THEN
      Grade "C"
  ELSE
      "Fail"
  END IF
END
```

### Diagram 1: General Structure

```
┌─────────────┐
│ condition1? │── true ──►  Task A
└─────────────┘
   │
 false
   │
   ▼
┌─────────────┐
│ condition2? │── true ──►  Task B
└─────────────┘
   │
 false
   │
   ▼
┌─────────────┐
│ condition3? │── true ──►  Task C
└─────────────┘
   │
 false
   │
   ▼
 Task D  (yeh `else` hai, jab upar ki koi bhi condition true na ho)
```

**Yaad rakhein:** Jaise hi koi condition **True** hoti hai, us ka task chal kar program wahin ruk jata hai. Neeche wali conditions check hi nahi hoti.

### Diagram 2: Grade System (marks = 65)

```
┌───────────────┐
│ marks >= 80 ? │── true ──►  Grade A
└───────────────┘
   │
 false   (65 >= 80 ghalat hai)
   │
   ▼
┌───────────────┐
│ marks >= 60 ? │── true ──►  Grade B   ◄── yahan true mila, program yahin ruk gaya
└───────────────┘
   │
 false
   │
   ▼
┌───────────────┐
│ marks >= 40 ? │── true ──►  Grade C
└───────────────┘
   │
 false
   │
   ▼
 Fail
```

### Python Syntax

```python
if condition1:
    # condition1 True ho to yeh chalega
elif condition2:
    # condition1 False aur condition2 True ho to yeh chalega
elif condition3:
    # condition3 True ho to yeh chalega
else:
    # upar ki koi bhi condition True na ho to yeh chalega
```

### Example 1: Grade System

```python
marks = 65

if marks >= 80:
    print("Grade A")
elif marks >= 60:
    print("Grade B")
elif marks >= 40:
    print("Grade C")
else:
    print("Fail")
```

**Output:**

```text
Grade B
```

### Step by step execution (marks = 65)

| Step | Condition | Result | Action |
| --- | --- | --- | --- |
| 1 | `65 >= 80` | False | Aage jao |
| 2 | `65 >= 60` | **True** | `Grade B` print, **baqi sab skip** |
| 3 | `65 >= 40` | (check nahi hui) | Skip |

### Example 2: Traffic Light

```python
light = "yellow"

if light == "red":
    print("Stop")
elif light == "yellow":
    print("Get ready")
elif light == "green":
    print("Go")
else:
    print("Invalid light colour")
```

### Example 3: Temperature Message

```python
temperature = 28

if temperature >= 40:
    print("Extreme heat")
elif temperature >= 30:
    print("Hot")
elif temperature >= 20:
    print("Pleasant")
else:
    print("Cold")
```

### Order ki ahmiyat (Important Concept)

Conditions ka **order** bohat zaroori hai. Is example ko dekhein:

```python
marks = 85

# Ghalat order
if marks >= 40:
    print("Grade C")
elif marks >= 60:
    print("Grade B")
elif marks >= 80:
    print("Grade A")
```

**Output:** `Grade C`, jo ghalat hai, kyun ke `85 >= 40` sab se pehle True ho gayi aur baqi conditions check hi nahi hui.

**Rule:** Hamesha **sab se bari (strict) condition pehle** likhein, phir kam strict.

### `if` + `if` aur `if` + `elif` mein farq

```python
x = 10

# Alag alag if
if x > 5:
    print("One")
if x > 8:
    print("Two")
```

```text
One
Two
```

```python
x = 10

# if aur elif
if x > 5:
    print("One")
elif x > 8:
    print("Two")
```

```text
One
```

| | Alag alag `if` | `if` + `elif` |
| --- | --- | --- |
| Conditions | **Har ek** check hoti hai | Pehli `True` ke baad **ruk jati hai** |
| Output | Ek se zyada ho sakte hain | Sirf ek |

### Practice Questions: `elif` (Students ke liye)

**Question 1: Grade Calculator**

- **Scenario:** Ek school mein result card ke liye marks ke hisaab se grade dena hai. Areeba ke marks 55 hain.
- **Given:** `marks = 55`
- **Task:** Neeche diye gaye rules ke mutabiq grade print karein.

| Marks | Print karein |
| --- | --- |
| `80` ya zyada | `Grade A` |
| `60` ya zyada | `Grade B` |
| `40` ya zyada | `Grade C` |
| Is se kam | `Fail` |

- **Expected Output:** `Grade C`

**Question 2: Weather Report**

- **Scenario:** Weather app aaj ke temperature ke hisaab se message dikhati hai. Aaj ka temperature 33 degree hai.
- **Given:** `temperature = 33`
- **Task:** Neeche diye gaye rules ke mutabiq message print karein.

| Temperature | Print karein |
| --- | --- |
| `35` se zyada | `Very hot` |
| `25` se zyada | `Warm` |
| `15` se zyada | `Cool` |
| Is se kam ya barabar | `Cold` |

- **Expected Output:** `Warm`

**Question 3: Day Message**

- **Scenario:** Ek planner app din ke naam ke hisaab se message dikhati hai. Aaj ka din Friday hai.
- **Given:** `day = "Friday"`
- **Task:** Neeche diye gaye rules ke mutabiq message print karein (`==` use karein).

| Agar day yeh ho | Print karein |
| --- | --- |
| `"Saturday"` | `Weekend` |
| `"Friday"` | `Almost weekend` |
| `"Monday"` | `Start of the week` |
| Koi aur din | `Normal day` |

- **Expected Output:** `Almost weekend`

**Question 4: Predict the Output (Bina run kiye batayein)**

- **Scenario:** Neeche diye gaye code ko dhyan se parhein.

```python
score = 50

if score >= 90:
    print("Excellent")
elif score >= 70:
    print("Good")
elif score >= 50:
    print("Average")
else:
    print("Poor")
```

- **Task:** Output kya hoga? Step by step explain karein ke kaun si condition True hui.
- **Expected Output:** `Average` (kyun ke `50 >= 90` False, `50 >= 70` False, `50 >= 50` **True**).

---

## Step 5: `if / elif / else` (Complete Problem Solving)

### Teeno ka khulasa (Summary)

| Statement | Kab use karein | Kitne raaste |
| --- | --- | --- |
| `if` | Sirf ek condition par ek kaam | 1 |
| `if ... else` | Do surtein (True ya False) | 2 |
| `if ... elif ... else` | Kayi options (3 ya zyada) | 3 ya zyada |

### Quick Rules (Yaad rakhne wali baatein)

1. `if` hamesha **sab se pehle** aata hai.
2. `elif` aur `else` hamesha `if` ke **baad** aate hain.
3. `else` ke sath **condition nahi** likhte.
4. `elif` kitne bhi ho sakte hain, lekin `if` aur `else` sirf **ek ek** dafa.
5. Sirf **ek block** execute hota hai (jo pehle True ho).
6. Condition ke liye `==` use karein, `=` nahi.
7. Har `if`, `elif`, `else` ke baad **colon `:`** aur andar ka code **indent** karna zaroori hai.

### Complete Example: Online Shopping Discount

```python
total_bill = 7500

if total_bill >= 10000:
    print("30% discount")
elif total_bill >= 5000:
    print("20% discount")
elif total_bill >= 2000:
    print("10% discount")
else:
    print("No discount")
```

**Output:**

```text
20% discount
```

### Diagram (total_bill = 7500)

```
┌───────────────────────┐
│ total_bill >= 10000 ? │── true ──►  30% discount
└───────────────────────┘
   │
 false   (7500 >= 10000 ghalat hai)
   │
   ▼
┌──────────────────────┐
│ total_bill >= 5000 ? │── true ──►  20% discount   ◄── yahan true mila, program yahin ruk gaya
└──────────────────────┘
   │
 false
   │
   ▼
┌──────────────────────┐
│ total_bill >= 2000 ? │── true ──►  10% discount
└──────────────────────┘
   │
 false
   │
   ▼
 No discount
```

### Final Problem Questions (Students ke liye)

**Problem 1: Result System**

- **Scenario:** Ek college mein final result ke marks ke hisaab se remarks diye jate hain. Rida ke marks 78 hain.
- **Given:** `marks = 78`
- **Task:** Neeche diye gaye rules ke mutabiq remarks print karein.

| Marks | Print karein |
| --- | --- |
| `90` ya zyada | `Outstanding` |
| `75` ya zyada | `Very Good` |
| `50` ya zyada | `Good` |
| Is se kam | `Needs improvement` |

- **Expected Output:** `Very Good`

**Problem 2: Mobile Battery**

- **Scenario:** Ek mobile phone battery percentage ke hisaab se message dikhata hai. Aaj Sidra ke phone ki battery 35 percent hai.
- **Given:** `battery = 35`
- **Task:** Neeche diye gaye rules ke mutabiq message print karein.

| Battery | Print karein |
| --- | --- |
| `80` se zyada | `Battery is full` |
| `50` se zyada | `Battery is okay` |
| `20` se zyada | `Battery is low` |
| Is se kam ya barabar | `Please charge your phone` |

- **Expected Output:** `Battery is low`

**Problem 3: Library Fine**

- **Scenario:** College library mein kitab late wapas karne par fine lagta hai. Hania ne kitab 6 din late wapas ki hai.
- **Given:** `late_days = 6`
- **Task:** Neeche diye gaye rules ke mutabiq fine print karein.

| Late Days | Print karein |
| --- | --- |
| `15` se zyada | `Fine: Rs. 500` |
| `7` se zyada | `Fine: Rs. 200` |
| `0` se zyada | `Fine: Rs. 50` |
| Is se kam ya barabar | `No fine` |

- **Expected Output:** `Fine: Rs. 50`

**Problem 4: Age Category**

- **Scenario:** Ek survey form mein age ke hisaab se category likhni hai. Noor ki age 14 saal hai.
- **Given:** `age = 14`
- **Task:** Neeche diye gaye rules ke mutabiq category print karein.

| Age | Print karein |
| --- | --- |
| `60` ya zyada | `Senior citizen` |
| `18` ya zyada | `Adult` |
| `13` ya zyada | `Teenager` |
| Is se kam | `Child` |

- **Expected Output:** `Teenager`

**Problem 5: Speed Check**

- **Scenario:** Motorway par speed camera gaari ki speed check karta hai. Ek gaari 65 km/h par chal rahi hai.
- **Given:** `speed = 65`
- **Task:** Neeche diye gaye rules ke mutabiq message print karein.

| Speed | Print karein |
| --- | --- |
| `100` se zyada | `Danger: Too fast` |
| `80` se zyada | `Warning: Slow down` |
| `40` se zyada | `Normal speed` |
| Is se kam ya barabar | `Very slow` |

- **Expected Output:** `Normal speed`

**Challenge Question: Debugging (Ghalti dhundein)**

- **Scenario:** Ek student ne marks ke hisaab se grade dene wala code likha, lekin 90 marks par bhi ghalat grade aa raha hai.

```python
marks = 90

if marks >= 40:
    print("Grade C")
elif marks >= 60:
    print("Grade B")
elif marks >= 80:
    print("Grade A")
```

- **Task:** Code ki ghalti dhundein, usay theek karein, aur batayein ke ghalti kyun thi.
- **Hint:** Conditions ka order dekhein.
- **Expected Output (theek code ke baad):** `Grade A`

---

## Step 6: Multiple Conditions (`and` aur `or` ke sath)

### Masla (Problem): Ek se zyada conditions

Ab tak har `if` mein sirf **ek** condition thi. Lekin real life mein aksar faisla **do conditions** par hota hai:

> Gaari chalane ki ijazat tab hai jab age 18 se zyada ho **aur** driving license ho.
>
> School band hoga agar aaj Sunday ho **ya** public holiday ho.

Aise mein hum **Logical Operators** use karte hain, jo hum pehle seekh chuke hain. Python mein yeh **lafz (words)** hote hain, symbols nahi.

| Operator | Naam | Urdu mein | `if` kab chalega? |
| --- | --- | --- | --- |
| `and` | AND | **Aur** | Jab **dono** conditions True hon |
| `or` | OR | **Ya** | Jab **koi ek** condition True ho |

**Dhyan dein:** JavaScript ke `&&` aur `||` Python mein **nahi** chalte. Python mein `and` aur `or` likhte hain.

### Truth Table (Yaad rakhein)

| Condition 1 | Condition 2 | `and` | `or` |
| --- | --- | --- | --- |
| True | True | **True** | **True** |
| True | False | False | **True** |
| False | True | False | **True** |
| False | False | False | False |

**Yaad rakhne ka asaan tareeqa:**

- **AND (`and`)** = "Sab chahiye". Ek bhi False hui to poora False.
- **OR (`or`)** = "Ek kafi hai". Ek bhi True hui to poora True.

### Syntax

```python
# AND: dono conditions True hon
if condition1 and condition2:
    # Yeh code tab chalega jab DONO True hon
else:
    # Warna yeh chalega

# OR: koi ek condition True ho
if condition1 or condition2:
    # Yeh code tab chalega jab KOI EK True ho
else:
    # Warna yeh chalega
```

**Bohat zaroori:** Dono taraf **poori condition** likhni hoti hai.

```python
# Ghalat
if age >= 18 and <= 60:
    pass

# Sahi
if age >= 18 and age <= 60:
    pass
```

---

### Part A: `if` ke sath AND (`and`)

#### Real life example

> Gaari chalane ke liye age 18 ya zyada ho **aur** driving license bhi ho. Dono zaroori hain.

#### Pseudo Code

```text
START
  age aur has_license ki values lo
  IF age >= 18 AND has_license THEN
      "You can drive" dikhao
  ELSE
      "You cannot drive" dikhao
  END IF
END
```

#### Diagram (age = 20, has_license = True)

```
   START
     │
     ▼
┌─────────────┐
│ age >= 18 ? │── false ──►  Result FALSE  ──►  else block: Print "You cannot drive"
└─────────────┘
   │
  true
   │
   ▼
┌──────────────┐
│ has_license ?│── false ──►  Result FALSE  ──►  else block: Print "You cannot drive"
└──────────────┘
   │
  true
   │
   ▼
 Result TRUE  ──►  if block: Print "You can drive"
```

**Diagram kaise parhein:** AND mein har box ek condition hai. Agar **koi bhi box false** nikla (right side), to seedha **FALSE** aur `else` chalega. Agar **saare boxes true** hon (neeche jate jao), tab hi **TRUE** milta hai aur `if` chalega.

#### Example 1: Driving

```python
age = 20
has_license = True

if age >= 18 and has_license:
    print("You can drive")
else:
    print("You cannot drive")
```

**Output:**

```text
You can drive
```

**Step by step:**

| Step | Condition | Result |
| --- | --- | --- |
| 1 | `age >= 18` yaani `20 >= 18` | True |
| 2 | `has_license` | True |
| 3 | `True and True` | **True**, is liye `if` chala |

#### Example 2: Scholarship (jab ek condition False ho)

```python
marks = 90
income = 60000

if marks >= 85 and income < 50000:
    print("Scholarship approved")
else:
    print("Scholarship not approved")
```

**Output:**

```text
Scholarship not approved
```

| Step | Condition | Result |
| --- | --- | --- |
| 1 | `marks >= 85` yaani `90 >= 85` | True |
| 2 | `income < 50000` yaani `60000 < 50000` | **False** |
| 3 | `True and False` | **False**, is liye `else` chala |

**Wajah:** Marks sahi hain lekin income zyada hai. AND mein **dono** sahi hone chahiye.

#### Example 3: Range Check (ek hi variable par do conditions)

```python
age = 15

if age >= 13 and age <= 19:
    print("Teenager")
else:
    print("Not a teenager")
```

**Output:** `Teenager`

**Tip:** Jab koi value **do hadood (limits) ke beech** check karni ho (jaise 13 se 19), to AND use hota hai.

**Python ki khaas sahulat:** Yahi kaam aise bhi likh sakte hain:

```python
if 13 <= age <= 19:
    print("Teenager")
```

---

### Part B: `if` ke sath OR (`or`)

#### Real life example

> Aaj school band hoga agar Sunday ho **ya** public holiday ho. Dono mein se ek wajah kafi hai.

#### Pseudo Code

```text
START
  day aur is_public_holiday ki values lo
  IF day is "Sunday" OR is_public_holiday THEN
      "School is closed" dikhao
  ELSE
      "School is open" dikhao
  END IF
END
```

#### Diagram (day = "Monday", is_public_holiday = True)

```
   START
     │
     ▼
┌────────────────────┐
│ day == "Sunday" ?  │── true ──►  Result TRUE  ──►  if block: Print "School is closed"
└────────────────────┘
   │
 false   ("Monday" == "Sunday" ghalat hai)
   │
   ▼
┌─────────────────────┐
│ is_public_holiday ? │── true ──►  Result TRUE  ──►  if block: Print "School is closed"
└─────────────────────┘
   │
 false
   │
   ▼
 Result FALSE  ──►  else block: Print "School is open"
```

**Diagram kaise parhein:** OR mein jis box mein bhi condition **true** nikli, seedha right side par **TRUE** mil gaya aur aage dekhne ki zaroorat nahi. Sirf tab **FALSE** milta hai jab **saare boxes false** hon.

#### Example 1: School Holiday

```python
day = "Monday"
is_public_holiday = True

if day == "Sunday" or is_public_holiday:
    print("School is closed")
else:
    print("School is open")
```

**Output:**

```text
School is closed
```

**Step by step:**

| Step | Condition | Result |
| --- | --- | --- |
| 1 | `day == "Sunday"` yaani `"Monday" == "Sunday"` | False |
| 2 | `is_public_holiday` | **True** |
| 3 | `False or True` | **True**, is liye `if` chala |

#### Example 2: Payment

```python
has_cash = False
has_card = True

if has_cash or has_card:
    print("You can pay the bill")
else:
    print("Payment not possible")
```

**Output:** `You can pay the bill`

#### Example 3: Discount (Student ya Senior Citizen)

```python
is_student = False
age = 65

if is_student or age >= 60:
    print("Discount applied")
else:
    print("No discount")
```

**Output:** `Discount applied`

**Wajah:** Student nahi hai (False), lekin age 60 se zyada hai (True). OR mein ek True kafi hai.

---

### Part C: AND aur OR mein farq (ek hi situation)

Ek cinema mein entry ke liye `has_ticket` aur `has_invitation` hain. Dekhein dono operators ka alag result:

```python
has_ticket = True
has_invitation = False

# AND: dono chahiye
if has_ticket and has_invitation:
    print("AND: Entry allowed")
else:
    print("AND: Entry denied")

# OR: ek kafi hai
if has_ticket or has_invitation:
    print("OR: Entry allowed")
else:
    print("OR: Entry denied")
```

**Output:**

```text
AND: Entry denied
OR: Entry allowed
```

| | AND (`and`) | OR (`or`) |
| --- | --- | --- |
| Urdu mein | **Aur** | **Ya** |
| `if` kab chalta hai? | Jab **sab** True hon | Jab **koi ek** True ho |
| `else` kab chalta hai? | Jab **koi ek** False ho | Jab **sab** False hon |
| Mizaj | Sakht (strict) | Naram (flexible) |
| Real life | License: age **aur** license | Payment: cash **ya** card |

---

### Part D: `elif` ke sath Multiple Conditions

`elif` mein bhi `and` aur `or` bilkul usi tarah use hote hain. Har `elif` ki apni conditions hoti hain.

#### Example 1: Scholarship Category (AND)

**Rules:**

| Category | Shart (dono sahi hon) |
| --- | --- |
| Full scholarship | Marks `85` ya zyada **aur** income `50000` se kam |
| Half scholarship | Marks `70` ya zyada **aur** income `80000` se kam |
| No scholarship | Upar ki koi bhi shart poori na ho |

```python
marks = 75
income = 60000

if marks >= 85 and income < 50000:
    print("Full scholarship")
elif marks >= 70 and income < 80000:
    print("Half scholarship")
else:
    print("No scholarship")
```

**Output:**

```text
Half scholarship
```

#### Diagram (marks = 75, income = 60000)

```
┌───────────────────────────────────┐
│ marks >= 85 and income < 50000 ?  │── true ──►  Full scholarship
└───────────────────────────────────┘
   │
 false   (75 >= 85 ghalat hai, is liye AND false)
   │
   ▼
┌───────────────────────────────────┐
│ marks >= 70 and income < 80000 ?  │── true ──►  Half scholarship   ◄── yahan true mila (75 >= 70 aur 60000 < 80000)
└───────────────────────────────────┘
   │
 false
   │
   ▼
 No scholarship
```

**Step by step:**

| Step | Condition | Result |
| --- | --- | --- |
| 1 | `75 >= 85 and 60000 < 50000` yaani `False and False` | False |
| 2 | `75 >= 70 and 60000 < 80000` yaani `True and True` | **True**, `Half scholarship` print, baqi skip |

#### Example 2: Ticket Price (OR)

**Rules:**

| Ticket | Shart (koi ek sahi ho) |
| --- | --- |
| Free ticket | Age `5` se kam **ya** age `60` ya zyada |
| Half ticket | Age `18` se kam **ya** student ho |
| Full ticket | Upar ki koi bhi shart poori na ho |

```python
age = 16
is_student = False

if age < 5 or age >= 60:
    print("Free ticket")
elif age < 18 or is_student:
    print("Half ticket")
else:
    print("Full ticket")
```

**Output:**

```text
Half ticket
```

**Step by step:**

| Step | Condition | Result |
| --- | --- | --- |
| 1 | `16 < 5 or 16 >= 60` yaani `False or False` | False |
| 2 | `16 < 18 or is_student` yaani `True or False` | **True**, `Half ticket` print |

---

### Common Mistakes (Multiple Conditions)

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `if age >= 18 and <= 60:` | `if age >= 18 and age <= 60:` | Dono taraf **poori condition** likhein |
| `if day = "Sunday" or is_holiday:` | `if day == "Sunday" or is_holiday:` | `=` value assign karta hai, muqabla `==` se hota hai |
| `if a && b:` ya `if a \|\| b:` | `if a and b:` ya `if a or b:` | Python mein `&&` aur `\|\|` nahi, **`and`** aur **`or`** likhte hain |
| `if day == "Sat" or "Sun":` | `if day == "Sat" or day == "Sun":` | Har taraf poori condition likhein |
| `if is_teacher and has_coupon:` jab "koi ek" chahiye | `if is_teacher or has_coupon:` | "Aur" ke liye `and`, "ya" ke liye `or` |

**Abhi ke liye:** Ek hi `if` mein `and` aur `or` ko **mix na karein**. Woh agle advanced lecture mein sikhaya jayega.

---

### Practice Questions: Multiple Conditions (Students ke liye)

#### Section A: `if ... else` ke sath AND (`and`)

**Problem 1: Library Membership**

- **Scenario:** Library mein membership tab milti hai jab student ki age 15 se zyada ho **aur** uske paas student card ho. Hira ki age 17 saal hai aur uske paas student card hai.
- **Given:** `age = 17` aur `has_student_card = True`
- **Task:** Agar dono conditions True hon to `Membership approved` print karein, warna `Membership denied` print karein.
- **Expected Output:** `Membership approved`

**Problem 2: Online Class**

- **Scenario:** Online class join karne ke liye internet chal raha ho **aur** laptop ki battery 20% se zyada ho. Sana ka internet chal raha hai lekin battery sirf 15% hai.
- **Given:** `internet_on = True` aur `battery = 15`
- **Task:** Agar dono conditions True hon to `Join class` print karein, warna `Cannot join` print karein.
- **Expected Output:** `Cannot join`

**Problem 3: Free Delivery**

- **Scenario:** Online store par free delivery tab milti hai jab order 3000 rupay ya us se zyada ka ho **aur** customer store ka member ho. Maryam ka order 3500 rupay ka hai lekin woh member nahi hai.
- **Given:** `order_amount = 3500` aur `is_member = False`
- **Task:** Agar dono conditions True hon to `Free delivery` print karein, warna `Delivery charges apply` print karein.
- **Expected Output:** `Delivery charges apply`

**Problem 4: Teenager Check**

- **Scenario:** Ek survey mein check karna hai ke koi larki teenager hai ya nahi. Teenager woh hai jis ki age 13 se 19 saal ke beech ho (13 aur 19 bhi shamil). Noor ki age 15 saal hai.
- **Given:** `age = 15`
- **Task:** Agar `age >= 13` **aur** `age <= 19` dono True hon to `Teenager` print karein, warna `Not a teenager` print karein.
- **Expected Output:** `Teenager`

#### Section B: `if ... else` ke sath OR (`or`)

**Problem 5: Cafeteria Discount**

- **Scenario:** Cafeteria mein discount unhein milta hai jo teacher hon **ya** jinke paas discount coupon ho. Zainab teacher nahi hai lekin uske paas coupon hai.
- **Given:** `is_teacher = False` aur `has_coupon = True`
- **Task:** Agar koi ek bhi condition True ho to `Discount applied` print karein, warna `No discount` print karein.
- **Expected Output:** `Discount applied`

**Problem 6: Weekend Trip**

- **Scenario:** Ayesha ki family trip tab hoti hai jab din Saturday ho **ya** Sunday ho. Aaj Sunday hai.
- **Given:** `day = "Sunday"`
- **Task:** Agar `day == "Saturday"` **ya** `day == "Sunday"` True ho to `Family trip` print karein, warna `Normal day` print karein.
- **Expected Output:** `Family trip`

**Problem 7: Concert Entry**

- **Scenario:** Concert mein entry ke liye ticket ho **ya** invitation card ho. Hania ke paas na ticket hai na invitation card.
- **Given:** `has_ticket = False` aur `has_invitation = False`
- **Task:** Agar koi ek bhi True ho to `Entry allowed` print karein, warna `Entry denied` print karein.
- **Expected Output:** `Entry denied`

**Problem 8: Competition Eligibility**

- **Scenario:** Ek competition mein shamil hone ke liye Maths mein 40 marks **ya** English mein 40 marks hone chahiye (koi ek kafi hai). Areeba ke Maths mein 35 aur English mein 55 marks hain.
- **Given:** `math_marks = 35` aur `english_marks = 55`
- **Task:** Agar `math_marks >= 40` **ya** `english_marks >= 40` True ho to `Eligible for competition` print karein, warna `Not eligible` print karein.
- **Expected Output:** `Eligible for competition`

#### Section C: `elif` ke sath Multiple Conditions

**Problem 9: Scholarship Category**

- **Scenario:** College scholarship marks aur family income dono dekh kar deta hai. Rida ke marks 72 hain aur family income 90000 rupay hai.
- **Given:** `marks = 72` aur `income = 90000`
- **Task:** Neeche diye gaye rules ke mutabiq message print karein (`and` use karein).

| Category | Shart (dono sahi hon) | Print karein |
| --- | --- | --- |
| Full | Marks `85` ya zyada **aur** income `50000` se kam | `Full scholarship` |
| Half | Marks `70` ya zyada **aur** income `80000` se kam | `Half scholarship` |
| Baqi sab | Upar ki koi shart poori na ho | `No scholarship` |

- **Expected Output:** `No scholarship`

**Problem 10: Ticket Price**

- **Scenario:** Ek zoo mein ticket ki qeemat age aur student status par hoti hai. Sidra ki age 25 saal hai aur woh university student hai.
- **Given:** `age = 25` aur `is_student = True`
- **Task:** Neeche diye gaye rules ke mutabiq message print karein (`or` use karein).

| Ticket | Shart (koi ek sahi ho) | Print karein |
| --- | --- | --- |
| Free | Age `5` se kam **ya** age `60` ya zyada | `Free ticket` |
| Half | Age `18` se kam **ya** student ho | `Half ticket` |
| Baqi sab | Upar ki koi shart poori na ho | `Full ticket` |

- **Expected Output:** `Half ticket`

**Problem 11: Grade with Attendance**

- **Scenario:** Ek school mein grade marks aur attendance dono dekh kar milta hai. Sara ke marks 85 hain aur attendance 80% hai.
- **Given:** `marks = 85` aur `attendance = 80`
- **Task:** Neeche diye gaye rules ke mutabiq grade print karein (`and` use karein).

| Grade | Shart (dono sahi hon) | Print karein |
| --- | --- | --- |
| A | Marks `80` ya zyada **aur** attendance `90` ya zyada | `Grade A` |
| B | Marks `60` ya zyada **aur** attendance `75` ya zyada | `Grade B` |
| Baqi sab | Upar ki koi shart poori na ho | `Grade C` |

- **Expected Output:** `Grade B`

#### Section D: Predict the Output (Bina run kiye batayein)

**Problem 12:**

```python
age = 20
has_id = False

if age >= 18 and has_id:
    print("Entry allowed")
else:
    print("Entry denied")
```

- **Task:** Output kya hoga aur kyun?
- **Expected Output:** `Entry denied` (kyun ke `age >= 18` True hai lekin `has_id` False hai, aur AND mein dono True chahiye).

**Problem 13:**

```python
day = "Friday"
is_holiday = True

if day == "Sunday" or is_holiday:
    print("Holiday")
else:
    print("Working day")
```

- **Task:** Output kya hoga aur kyun?
- **Expected Output:** `Holiday` (kyun ke din Sunday nahi hai lekin `is_holiday` True hai, aur OR mein ek True kafi hai).

#### Section E: Debugging Challenge (Ghalti dhundein)

**Problem 14: Cafeteria Discount**

- **Scenario:** Cafeteria ka rule hai ke teacher **ya** coupon wale ko discount milega. Zainab teacher nahi hai lekin uske paas coupon hai, phir bhi program `No discount` dikha raha hai.

```python
is_teacher = False
has_coupon = True

if is_teacher and has_coupon:
    print("Discount applied")
else:
    print("No discount")
```

- **Task:** Ghalti dhundein, usay theek karein, aur batayein ke ghalti kyun thi.
- **Hint:** "Ya" ke liye kaun sa operator use hota hai?
- **Expected Output (theek code ke baad):** `Discount applied`

---

## Final Revision

| Concept | Yaad rakhein |
| --- | --- |
| Condition | Hamesha `True` ya `False` result deti hai |
| `if` | Condition True ho to code chalta hai |
| `else` | Condition False ho to code chalta hai (condition nahi likhte) |
| `elif` | Do se zyada options ke liye (`else if` nahi, **`elif`**) |
| Colon `:` | Har `if`, `elif`, `else` ke baad zaroori |
| Indentation | Andar ka code 4 spaces peeche se, yahi block banati hai |
| Order | Conditions upar se neeche check hoti hain |
| Execution | Sirf **ek** block chalta hai |
| Comparison | `==` use karein, `=` nahi |
| `and` | "Aur": `if` tab chalta hai jab **dono** conditions True hon |
| `or` | "Ya": `if` tab chalta hai jab **koi ek** condition True ho |
| Multiple conditions | Dono taraf **poori condition** likhein (`age >= 18 and age <= 60`) |
| `and` aur `or` | Abhi ek hi `if` mein mix na karein |
| Boolean | `True` / `False` (pehla harf capital) |

---

## Teacher Solutions (Answer Key)

### `if` Questions

```python
# Question 1
age = 20
if age >= 18:
    print("You are an adult")

# Question 2
marks = 65
if marks > 50:
    print("You passed the exam")

# Question 3
balance = 5000
if balance > 1000:
    print("You can withdraw money")

# Question 4
temperature = 15
if temperature < 20:
    print("Wear a jacket")
```

### `if ... else` Problems

```python
# Problem 1
marks = 72
if marks >= 50:
    print("Pass")
else:
    print("Fail")

# Problem 2
bill_amount = 3000
if bill_amount > 2000:
    print("Discount available")
else:
    print("No discount")

# Problem 3
age = 16
if age >= 18:
    print("Eligible for CNIC")
else:
    print("Not eligible yet")

# Problem 4
number = 10
if number % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

Problem 5 ka answer: `Pleasant day`.

### `elif` Questions

```python
# Question 1
marks = 55
if marks >= 80:
    print("Grade A")
elif marks >= 60:
    print("Grade B")
elif marks >= 40:
    print("Grade C")
else:
    print("Fail")

# Question 2
temperature = 33
if temperature > 35:
    print("Very hot")
elif temperature > 25:
    print("Warm")
elif temperature > 15:
    print("Cool")
else:
    print("Cold")

# Question 3
day = "Friday"
if day == "Saturday":
    print("Weekend")
elif day == "Friday":
    print("Almost weekend")
elif day == "Monday":
    print("Start of the week")
else:
    print("Normal day")
```

Question 4 ka answer: `Average`.

### Final Problems

```python
# Problem 1
marks = 78
if marks >= 90:
    print("Outstanding")
elif marks >= 75:
    print("Very Good")
elif marks >= 50:
    print("Good")
else:
    print("Needs improvement")

# Problem 2
battery = 35
if battery > 80:
    print("Battery is full")
elif battery > 50:
    print("Battery is okay")
elif battery > 20:
    print("Battery is low")
else:
    print("Please charge your phone")

# Problem 3
late_days = 6
if late_days > 15:
    print("Fine: Rs. 500")
elif late_days > 7:
    print("Fine: Rs. 200")
elif late_days > 0:
    print("Fine: Rs. 50")
else:
    print("No fine")

# Problem 4
age = 14
if age >= 60:
    print("Senior citizen")
elif age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")
else:
    print("Child")

# Problem 5
speed = 65
if speed > 100:
    print("Danger: Too fast")
elif speed > 80:
    print("Warning: Slow down")
elif speed > 40:
    print("Normal speed")
else:
    print("Very slow")
```

### Debugging Challenge (Theek code)

```python
marks = 90

if marks >= 80:
    print("Grade A")
elif marks >= 60:
    print("Grade B")
elif marks >= 40:
    print("Grade C")
```

**Wajah:** Pehle code mein sab se choti condition (`>= 40`) sab se upar thi, is liye `90` bhi wahin True ho gaya. Theek code mein **sab se bari condition pehle** rakhi gayi hai.

### Step 6 Solutions: Multiple Conditions

#### Section A: AND (`and`)

```python
# Problem 1
age = 17
has_student_card = True
if age > 15 and has_student_card:
    print("Membership approved")
else:
    print("Membership denied")

# Problem 2
internet_on = True
battery = 15
if internet_on and battery > 20:
    print("Join class")
else:
    print("Cannot join")

# Problem 3
order_amount = 3500
is_member = False
if order_amount >= 3000 and is_member:
    print("Free delivery")
else:
    print("Delivery charges apply")

# Problem 4
age = 15
if age >= 13 and age <= 19:
    print("Teenager")
else:
    print("Not a teenager")
```

#### Section B: OR (`or`)

```python
# Problem 5
is_teacher = False
has_coupon = True
if is_teacher or has_coupon:
    print("Discount applied")
else:
    print("No discount")

# Problem 6
day = "Sunday"
if day == "Saturday" or day == "Sunday":
    print("Family trip")
else:
    print("Normal day")

# Problem 7
has_ticket = False
has_invitation = False
if has_ticket or has_invitation:
    print("Entry allowed")
else:
    print("Entry denied")

# Problem 8
math_marks = 35
english_marks = 55
if math_marks >= 40 or english_marks >= 40:
    print("Eligible for competition")
else:
    print("Not eligible")
```

#### Section C: `elif` ke sath Multiple Conditions

```python
# Problem 9
marks = 72
income = 90000
if marks >= 85 and income < 50000:
    print("Full scholarship")
elif marks >= 70 and income < 80000:
    print("Half scholarship")
else:
    print("No scholarship")
# Wajah: 72 >= 70 True hai, lekin 90000 < 80000 False hai, is liye AND False.

# Problem 10
age = 25
is_student = True
if age < 5 or age >= 60:
    print("Free ticket")
elif age < 18 or is_student:
    print("Half ticket")
else:
    print("Full ticket")
# Wajah: pehli condition False, doosri mein is_student True hai, is liye OR True.

# Problem 11
marks = 85
attendance = 80
if marks >= 80 and attendance >= 90:
    print("Grade A")
elif marks >= 60 and attendance >= 75:
    print("Grade B")
else:
    print("Grade C")
# Wajah: pehli mein attendance 80 >= 90 False hai, doosri mein dono True hain.
```

#### Section D: Predict the Output

- **Problem 12:** `Entry denied`
- **Problem 13:** `Holiday`

#### Section E: Debugging Challenge (Theek code)

```python
is_teacher = False
has_coupon = True

if is_teacher or has_coupon:
    print("Discount applied")
else:
    print("No discount")
```

**Wajah:** "Teacher **ya** coupon" ka matlab hai ke koi ek kafi hai, is liye **OR (`or`)** use hona chahiye. `and` mein dono True hone zaroori hain, aur Zainab ke case mein `is_teacher` False hai, is liye woh `else` mein chala gaya.