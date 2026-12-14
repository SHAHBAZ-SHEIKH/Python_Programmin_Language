# Python: Dictionary aur Set

Dec 14, 2026 · @Shahbaz Ahmed

> **Note:** Is lecture mein hum **Dictionary** aur **Set** seekhenge. List aur Tuple mein data **index (position)** se milta tha. Dictionary mein data **key** se milta hai, aur Set mein **sirf unique values** rehti hain. Tarteeb yeh hai: pehle Dictionary (concept, access, update, methods, `for` loop aur nested data), phir Set (concept, methods aur operations), phir dono ka comparison, aur aakhir mein solved problems aur practice questions.

## Lecture Roadmap

| Step | Topic | Maqsad |
| --- | --- | --- |
| 1 | Dictionary kya hai? | Data ko key aur value ki shakal mein store karna |
| 2 | Values access karna | `[ ]`, `get()` aur `KeyError` |
| 3 | Dictionary badalna | Add, update, delete, `in` aur `len` |
| 4 | Dictionary Methods | `keys`, `values`, `items`, `update`, `pop` aur baqi methods |
| 5 | `for` loop aur Nested Dictionary | Dictionary par loop, andar list aur dictionary |
| 6 | Set kya hai? | Unique values ka collection |
| 7 | Set Methods | `add`, `update`, `remove`, `discard`, `pop` |
| 8 | Set Operations | Union, intersection, difference, symmetric difference |
| 9 | `for` loop with Set aur Comparison | List, Tuple, Dictionary, Set ka farq |
| 10 | Solved Problems | Concepts ko istemal karna |
| 11 | Mistakes aur Revision | Aam ghaltiyon se bachna |
| 12 | Practice Questions | Khud practice karna |

## Step 1: Dictionary kya hai?

### Pehle masla dekhein

Farz karein hum ek student ka data **list** mein store karte hain:

```python
student_list = ["Ayesha", 20, "Lahore"]
print(student_list[1])
```

**Output:**

```
20
```

**Masla:** Sirf `student_list[1]` dekh kar pata nahi chalta ke index 1 par **age** hai ya **marks** ya kuch aur. Data bara ho jaye to har index yaad rakhna mushkil ho jata hai.

### Hal: Dictionary

**Dictionary** ek collection hai jisme data **key : value** pairs ki shakal mein store hota hai. **Key** ek naam (label) hota hai aur **value** us key ka actual data.

> **Real-life example:** Aap ke **ID card** par likha hota hai: Name: Ayesha, Age: 20, City: Lahore. Yahan *Name, Age, City* **keys** hain aur *Ayesha, 20, Lahore* **values**. Phone ki **contact list** bhi aisi hi hai: naam (key) se number (value) milta hai. Isi tarah Urdu/English **dictionary book** mein lafz (key) se uska matlab (value) milta hai.

&#91;embedded content: dictionary anatomy · 3 key-value pairs\]

Diagram mein highlighted boxes **keys** hain aur saade boxes **values**. Har key ek value tak pohanchati hai.

```python
student = {"name": "Ayesha", "age": 20, "city": "Lahore"}
print(student)
print(type(student))
print(student["age"])
```

**Output:**

```
{'name': 'Ayesha', 'age': 20, 'city': 'Lahore'}
<class 'dict'>
20
```

Ab `student["age"]` se seedha pata chal jata hai ke hum **age** mangwa rahe hain. Index yaad rakhne ki zaroorat nahi.

### Dictionary kyun use karte hain?

| Khasiyat | Matlab |
| --- | --- |
| Key-Value pairs | Har value ke saath ek meaningful naam (key) hota hai |
| Fast search | Key se value foran mil jati hai |
| Ordered | Python 3.7+ mein items usi tarteeb mein rehte hain jis mein add kiye gaye |
| Mutable | Banane ke baad add, update aur delete kiya ja sakta hai |
| Unique keys | Ek dictionary mein ek key sirf ek baar aa sakti hai |
| Values koi bhi type | String, number, list, dictionary, `True`/`False` sab ho sakte hain |

### Dictionary banane ke tareeqe

```python
empty = {}
person = {"name": "Ali", "age": 25}
marks = {"math": 80, "english": 70}
mixed = {"name": "Sara", "age": 21, "scores": [80, 90], "passed": True}
by_dict = dict(name="Ali", age=25)
print(empty, person, marks, mixed, by_dict, sep="\n")
print(len(student))
```

**Output:**

```
{}
{'name': 'Ali', 'age': 25}
{'math': 80, 'english': 70}
{'name': 'Sara', 'age': 21, 'scores': [80, 90], 'passed': True}
{'name': 'Ali', 'age': 25}
3
```

| Tareeqa | Misal | Istemal |
| --- | --- | --- |
| Curly braces `{ }` | `{"name": "Ali"}` | Sab se aam tareeqa |
| Empty dictionary | `{}` | Khali dictionary, baad mein data add karna |
| `dict()` function | `dict(name="Ali", age=25)` | Keys bina quotes ke likhi jati hain |
| `len()` | `len(student)` | Total key-value pairs ki ginti |

### Syntax breakdown

| Hissa | Matlab |
| --- | --- |
| `student` | Dictionary ka variable name |
| `{ }` | Curly braces, dictionary shuru aur khatam |
| `"name"` | **Key** (label) |
| `:` | Key aur value ko alag karta hai |
| `"Ayesha"` | **Value** (data) |
| `,` | Do pairs ko alag karta hai |

### Keys ke rules

**Rule 1: Key unique honi chahiye.** Agar key dobara likhi jaye to **aakhri value** rehti hai:

```python
d = {"a": 1, "a": 2}
print(d)
```

**Output:**

```
{'a': 2}
```

**Rule 2: Key immutable (na badalne wali) honi chahiye.** String, number aur tuple key ban sakte hain, lekin list nahi:

```python
bad = {[1, 2]: "x"}
```

**Output:**

```
TypeError: unhashable type: 'list'
```

```python
t = {(10, 20): "point"}
print(t)
```

**Output:**

```
{(10, 20): 'point'}
```

> **Scenario:** Ek school ke student ka record store karna hai: roll number, naam aur class. List mein index yaad rakhne parenge, dictionary mein `record["name"]` likhna kaafi hai. Aap kaun si choose karenge aur kyun?

## Step 2: Dictionary se Values access karna

### Pehle masla dekhein

List mein value lene ke liye **index** yaad rakhna parta hai. Dictionary mein hum **key** likhte hain, jo samajhna bohut aasan hai.

```python
student = {"name": "Ayesha", "age": 20, "city": "Lahore"}
lst = ["Ayesha", 20, "Lahore"]
print(lst[0], student["name"])
print(student["city"])
```

**Output:**

```
Ayesha Ayesha
Lahore
```

&#91;embedded content: list index vs dictionary key\]

Dono mein 20 hi milta hai, lekin dictionary mein key `"age"` khud batati hai ke ye kya hai.

### Tareeqa 1: Square brackets `[ ]`

| Hissa | Matlab |
| --- | --- |
| `student` | Dictionary ka naam |
| `[ ]` | Value read karne ke liye brackets |
| `"name"` | Wo **key** jis ki value chahiye |

**Masla:** Agar key maujood na ho to Python **error** de deta hai:

```python
print(student["phone"])
```

**Output:**

```
KeyError: 'phone'
```

### Tareeqa 2: `get()` method (safe tareeqa)

`get()` method key na milne par error nahi deta, balkay `None` return karta hai ya aap ki di hui **default value**.

| Parameter | Zaroori? | Matlab |
| --- | --- | --- |
| `key` | Haan | Jis key ki value chahiye |
| `default` | Nahi | Key na mile to ye value return hogi (default `None`) |

```python
print(student.get("phone"))
print(student.get("phone", "Not found"))
print(student.get("age"))
```

**Output:**

```
None
Not found
20
```

| Tareeqa | Key na mile to | Kab use karein |
| --- | --- | --- |
| `student["key"]` | `KeyError` | Jab yaqeen ho ke key maujood hai |
| `student.get("key")` | `None` | Jab key ho bhi sakti hai aur nahi bhi |
| `student.get("key", default)` | Aap ki default value | Jab missing value ke liye replacement chahiye |

### Nested value access

Agar value ke andar **list** ya **dictionary** ho to brackets ko ek ke baad ek lagate hain:

```python
s = {"name": "Sara", "scores": [80, 90], "address": {"city": "Karachi", "zip": "74000"}}
print(s["scores"][1])
print(s["address"]["city"])
```

**Output:**

```
90
Karachi
```

> **Scenario:** Ek login form mein user ne `"phone"` field nahi bhari. Agar aap `user["phone"]` likhein to program crash ho jayega. Is jagah kaun sa tareeqa behtar hai aur kyun?

## Step 3: Dictionary badalna (Add, Update, Delete)

Dictionary **mutable** hai, yani banane ke baad is mein **add**, **update** aur **delete** kiya ja sakta hai.

| Kaam | Syntax | Nateeja |
| --- | --- | --- |
| Add (nayi key) | `d["city"] = "Lahore"` | Nayi key-value pair shamil hoti hai |
| Update (purani key) | `d["age"] = 21` | Key pehle se ho to value badal jati hai |
| Delete | `del d["city"]` | Key aur us ki value remove hoti hai |
| Check | `"city" in d` | `True` ya `False` |
| Count | `len(d)` | Total pairs |
| Clear | `d.clear()` | Dictionary khali |

```python
student = {"name": "Ayesha", "age": 20}
student["city"] = "Lahore"
print(student)
student["age"] = 21
print(student)
student["age"] += 1
print(student)
del student["city"]
print(student)
```

**Output:**

```
{'name': 'Ayesha', 'age': 20, 'city': 'Lahore'}
{'name': 'Ayesha', 'age': 21, 'city': 'Lahore'}
{'name': 'Ayesha', 'age': 22, 'city': 'Lahore'}
{'name': 'Ayesha', 'age': 22}
```

> **Yaad rakhein:** Add aur update ka syntax **ek jaisa** hai: `d[key] = value`. Agar key pehle se maujood hai to **update**, warna **add** hota hai.

### `in` operator aur `len()`

`in` operator sirf **keys** check karta hai, values nahi.

```python
print("name" in student, "city" in student, "Ayesha" in student)
print(len(student))
d = {"a": 1, "b": 2}
d.clear()
print(d)
```

**Output:**

```
True False False
2
{}
```

**Dry Run:**

| Line | Code | Dictionary ki halat |
| --- | --- | --- |
| 1 | `student = {"name": "Ayesha", "age": 20}` | `{name: Ayesha, age: 20}` |
| 2 | `student["city"] = "Lahore"` | city nayi key hai, **add** hui |
| 3 | `student["age"] = 21` | age maujood hai, **update** hui |
| 4 | `student["age"] += 1` | age 21 se 22 hui |
| 5 | `del student["city"]` | city **delete** hui |

> **Scenario:** Ek online shop ke cart ko dictionary `{"apple": 2, "milk": 1}` mein store kiya gaya hai. Customer ne 3 apple aur ek bread add ki aur milk hata di. Kaun se statements likhenge?

## Step 4: Dictionary Methods

Method ek built-in function hoti hai jo dictionary ke saath `dictionary.method()` ki shakal mein chalti hai.

### `keys()`, `values()` aur `items()`

```python
s = {"name": "Ali", "age": 25, "city": "Multan"}
print(s.keys())
print(s.values())
print(s.items())
print(list(s.keys()))
```

**Output:**

```
dict_keys(['name', 'age', 'city'])
dict_values(['Ali', 25, 'Multan'])
dict_items([('name', 'Ali'), ('age', 25), ('city', 'Multan')])
['name', 'age', 'city']
```

| Method | Kya return karta hai | Parameters |
| --- | --- | --- |
| `keys()` | Sari keys | Koi nahi |
| `values()` | Sari values | Koi nahi |
| `items()` | Har pair `(key, value)` tuple ki shakal mein | Koi nahi |

&#91;embedded content: keys, values, items · 3 methods\]

Teeno methods ek hi dictionary se data dete hain: sirf keys, sirf values, ya poore pairs.

### `pop()`, `popitem()` aur `update()`

```python
print(s.pop("city"))
print(s)
s.update({"age": 26, "job": "Teacher"})
print(s)
```

**Output:**

```
Multan
{'name': 'Ali', 'age': 25}
{'name': 'Ali', 'age': 26, 'job': 'Teacher'}
```

### `setdefault()`, `popitem()`, `copy()` aur `fromkeys()`

```python
print(s.setdefault("country", "Pakistan"))
print(s.setdefault("age", 99))
print(s)
print(s.popitem())
print(s)
c = s.copy()
c["name"] = "Zed"
print(s, c)
print(dict.fromkeys(["a", "b"], 0))
```

**Output:**

```
Pakistan
26
{'name': 'Ali', 'age': 26, 'job': 'Teacher', 'country': 'Pakistan'}
('country', 'Pakistan')
{'name': 'Ali', 'age': 26, 'job': 'Teacher'}
{'name': 'Ali', 'age': 26, 'job': 'Teacher'} {'name': 'Zed', 'age': 26, 'job': 'Teacher'}
{'a': 0, 'b': 0}
```

| Method | Kaam | Parameters |
| --- | --- | --- |
| `get(key, default)` | Safe value read | key (zaroori), default (optional) |
| `pop(key)` | Key delete kar ke value return karta hai | key (zaroori) |
| `popitem()` | Aakhri pair delete kar ke return karta hai | Koi nahi |
| `update(other)` | Dusri dictionary ke pairs merge/update karta hai | other dictionary |
| `setdefault(key, value)` | Key na ho to add karta hai, warna maujooda value return karta hai | key, value |
| `copy()` | Dictionary ki alag copy banata hai | Koi nahi |
| `fromkeys(keys, value)` | Keys ki list se nayi dictionary banata hai | keys, value |
| `clear()` | Sab pairs remove karta hai | Koi nahi |

> **Scenario:** Aap ke paas ek user ki settings dictionary hai aur server se nayi settings aayi hain. Purani dictionary ko nayi values ke saath update karne ke liye kaun si method use karenge?

## Step 5: `for` loop aur Nested Dictionary

### Dictionary par loop

```python
marks = {"math": 80, "english": 70, "urdu": 90}
for k in marks:
    print(k)
for k, v in marks.items():
    print(k, "->", v)
total = 0
for v in marks.values():
    total += v
print("Total:", total)
```

**Output:**

```
math
english
urdu
math -> 80
english -> 70
urdu -> 90
Total: 240
```

| Loop | Kya milta hai |
| --- | --- |
| `for k in d` | Sirf **keys** |
| `for v in d.values()` | Sirf **values** |
| `for k, v in d.items()` | **Key aur value** dono (tuple unpacking) |

**Dry Run (`for k, v in marks.items()`):**

| Iteration | `k` | `v` | Print |
| --- | --- | --- | --- |
| 1 | math | 80 | math -> 80 |
| 2 | english | 70 | english -> 70 |
| 3 | urdu | 90 | urdu -> 90 |

### Nested Dictionary

Jab kisi dictionary ki value khud ek **dictionary** ya **list** ho, usay **nested** structure kehte hain. Real projects (MERN ki JSON data bhi) aisi hi hoti hai.

```python
students = {
    "s1": {"name": "Ayesha", "age": 20, "scores": [80, 90]},
    "s2": {"name": "Bilal", "age": 22, "scores": [70, 60]},
}
print(students["s1"]["name"])
print(students["s2"]["scores"][0])
students["s1"]["age"] = 21
print(students["s1"])
for sid, info in students.items():
    print(sid, info["name"], sum(info["scores"]))
```

**Output:**

```
Ayesha
70
{'name': 'Ayesha', 'age': 21, 'scores': [80, 90]}
s1 Ayesha 170
s2 Bilal 130
```

| Expression | Matlab | Result |
| --- | --- | --- |
| `students["s1"]` | Pehle student ka poora record | `{'name': 'Ayesha', ...}` |
| `students["s1"]["name"]` | Record se naam | `Ayesha` |
| `students["s2"]["scores"][0]` | Dusre student ka pehla score | `70` |

&#91;embedded content: nested dictionary · students > s1 > record\]

Nested data mein ek key ke peeche poora record hota hai, jis tak hum brackets ko ek ke baad ek laga kar pohanchte hain.

> **Scenario:** Ek class ke 3 students hain aur har student ke 3 subjects ke marks hain. Aap kaun sa structure choose karenge aur har student ka average kaise nikalenge?

## Step 6: Set kya hai?

### Pehle masla dekhein

Farz karein ek list mein students ne vote diye aur kuch naam **repeat** ho gaye. Hamein sirf **unique** values chahiye. List mein duplicates khud nahi hatte.

```python
nums = [1, 2, 2, 3, 3, 3]
print(list(set(nums)))
```

**Output:**

```
[1, 2, 3]
```

### Hal: Set

**Set** ek collection hai jisme **sirf unique values** hoti hain. Duplicate value automatically remove ho jati hai.

> **Real-life example:** Class ki **attendance sheet** mein ek student ka naam sirf ek baar likha hota hai, chahe wo kitni bar bhi aaye. Ya phone mein **unique contacts** ki list: ek number do baar save nahi hota.

```python
s = {1, 2, 2, 3}
print(s, type(s), len(s))
print(set("hello") == {"h", "e", "l", "o"})
print(set())
print(type({}), type(set()))
print(2 in s, 9 in s)
```

**Output:**

```
{1, 2, 3} <class 'set'> 3
True
set()
<class 'dict'> <class 'set'>
True False
```

&#91;embedded content: list to set · duplicates removed\]

Set banate hi dobara aane wali values (dashed boxes) hat jati hain.

| Khasiyat | Matlab |
| --- | --- |
| Unique | Duplicate values remove ho jati hain |
| Unordered | Koi fixed order nahi, isliye index (`s[0]`) kaam nahi karta |
| Mutable | Elements add/remove kiye ja sakte hain |
| Immutable elements | Set ke elements hashable hone chahiye (list nahi) |
| Fast membership check | `in` operator bohut tez chalta hai |

> **Zaroori note:** Khali set banane ke liye `set()` likhein. `{}` likhne se **dictionary** banti hai, set nahi.

### Set ke rules

```python
bad = {[1, 2]}
```

**Output:**

```
TypeError: unhashable type: 'list'
```

```python
print(s[0])
```

**Output:**

```
TypeError: 'set' object is not subscriptable
```

```python
print({1, 2} == {2, 1})
```

**Output:**

```
True
```

Set ka koi order nahi hota, is liye `{1, 2}` aur `{2, 1}` barabar hain.

> **Note:** Strings ka set print karne par order har bar badal sakta hai (hash randomization). Is liye lecture mein zyada tar **numbers** ke set use kiye gaye hain.

> **Scenario:** Ek website par 1000 visitors aaye lekin kuch ne page kai bar visit kiya. Unique visitors ginne ke liye aap kaun sa collection use karenge aur kyun?

## Step 7: Set Methods

```python
s = {1, 2, 3}
s.add(4)
print(s)
s.add(2)
print(s)
s.update([5, 6, 2])
print(s)
s.remove(6)
print(s)
s.discard(100)
print(s)
```

**Output:**

```
{1, 2, 3, 4}
{1, 2, 3, 4}
{1, 2, 3, 4, 5, 6}
{1, 2, 3, 4, 5}
{1, 2, 3, 4, 5}
```

`s.add(2)` par set mein koi tabdeeli nahi hui kyunke 2 pehle se maujood tha.

```python
s.remove(100)
```

**Output:**

```
KeyError: 100
```

```python
p = s.pop()
print(len(s))
c = s.copy()
s.clear()
print(s, len(c))
```

**Output:**

```
4
set() 4
```

| Method | Kaam | Parameters | Value na mile to |
| --- | --- | --- | --- |
| `add(x)` | Ek element add karta hai | 1 element | Duplicate ho to kuch nahi hota |
| `update(iterable)` | Kai elements add karta hai | list, tuple ya doosra set | Duplicates ignore |
| `remove(x)` | Element delete karta hai | 1 element | `KeyError` |
| `discard(x)` | Element delete karta hai | 1 element | Koi error nahi |
| `pop()` | Koi ek (random) element delete karke return karta hai | Koi nahi | Khali set par `KeyError` |
| `clear()` | Sab elements remove karta hai | Koi nahi | Khali set |
| `copy()` | Set ki copy banata hai | Koi nahi | Naya set |

> **Yaad rakhein:** `remove()` aur `discard()` mein farq sirf itna hai ke element na milne par `remove()` error deta hai aur `discard()` nahi. Set unordered hai, is liye `pop()` kaun sa element nikalega ye pehle se nahi kaha ja sakta.

> **Scenario:** Ek WhatsApp group ke members ka set hai. Ek naya member join karta hai aur ek member leave karta hai (lekin ho sakta hai wo pehle hi nikal chuka ho). Kaun se methods use karenge taake program crash na ho?

## Step 8: Set Operations

Set ka sab se bara faida **mathematical operations** hain. Hum do sets `A` aur `B` lete hain:

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
```

> **Real-life example:** `A` un students ka set hai jo **Cricket** khelte hain aur `B` un ka jo **Football** khelte hain. Kuch students dono khelte hain (3 aur 4).

| Operation | Operator | Method | Matlab | Result |
| --- | --- | --- | --- | --- |
| Union | `A \| B` | `A.union(B)` | Dono sets ke **sab** elements | `{1, 2, 3, 4, 5, 6}` |
| Intersection | `A & B` | `A.intersection(B)` | Jo **dono** mein common hain | `{3, 4}` |
| Difference | `A - B` | `A.difference(B)` | Jo sirf `A` mein hain | `{1, 2}` |
| Symmetric Difference | `A ^ B` | `A.symmetric_difference(B)` | Jo **sirf ek** set mein hain | `{1, 2, 5, 6}` |

&#91;embedded content: four set operations · Venn diagrams\]

Shaded hissa har operation ka result dikhata hai.

```python
print(A | B, A.union(B))
print(A & B, A.intersection(B))
print(A - B, A.difference(B))
print(B - A)
print(A ^ B, A.symmetric_difference(B))
```

**Output:**

```
{1, 2, 3, 4, 5, 6} {1, 2, 3, 4, 5, 6}
{3, 4} {3, 4}
{1, 2} {1, 2}
{5, 6}
{1, 2, 5, 6} {1, 2, 5, 6}
```

### Subset aur Superset

```python
print({1, 2}.issubset(A), A.issuperset({1, 2}), A.isdisjoint({9}), A.isdisjoint(B))
```

**Output:**

```
True True True False
```

| Method | Matlab |
| --- | --- |
| `issubset(x)` | Kya ye set `x` ka hissa hai? |
| `issuperset(x)` | Kya ye set `x` ko poora shamil karta hai? |
| `isdisjoint(x)` | Kya dono sets mein koi common element nahi? |

> **Scenario:** Class A ke students ka set aur Class B ke students ka set hai. Aap ko wo students nikalne hain jo **dono** classes mein enrolled hain, aur wo jo **sirf Class A** mein hain. Kaun se operations use karenge?

## Step 9: `for` loop with Set aur Comparison

### Set par loop

Set unordered hota hai, is liye loop mein elements ka order fix nahi hota. Agar sorted order chahiye to `sorted()` use karein.

```python
for x in sorted({3, 1, 2}):
    print(x)
print(sum({1, 2, 3}), max({1, 2, 3}), min({1, 2, 3}))
print(sorted({5, 1, 3}))
```

**Output:**

```
1
2
3
6 3 1
[1, 3, 5]
```

| Function | Kaam |
| --- | --- |
| `sorted(s)` | Sorted **list** return karta hai (set khud sorted nahi hota) |
| `sum(s)` | Sab numbers ka total |
| `max(s)` / `min(s)` | Sab se bara / sab se chota element |
| `len(s)` | Elements ki ginti |

### Comparison: List, Tuple, Dictionary, Set

| Feature | List | Tuple | Dictionary | Set |
| --- | --- | --- | --- | --- |
| Brackets | `[ ]` | `( )` | `{ key: value }` | `{ }` |
| Ordered | Haan | Haan | Haan (3.7+) | Nahi |
| Mutable | Haan | Nahi | Haan | Haan |
| Duplicates | Allowed | Allowed | Keys unique, values duplicate ho sakti hain | Allowed nahi |
| Access | Index se | Index se | Key se | Index nahi, `in` se check |
| Kab use karein | Badalne wala ordered data | Fixed data | Label wala data (record) | Unique values aur set operations |

> **Scenario:** Aap ko ye data store karna hai: (a) hafte ke din, (b) ek student ka record, (c) ek website ke unique visitors, (d) shopping items jo badalte rehte hain. Har ek ke liye behtareen collection choose karein.

## Step 10: Solved Problems

### Problem 1: Words ki ginti (Word Count)

**Task:** Ek sentence mein har word kitni bar aaya, ye dictionary mein count karein.

```python
text = "to be or not to be"
count = {}
for w in text.split():
    count[w] = count.get(w, 0) + 1
print(count)
```

**Output:**

```
{'to': 2, 'be': 2, 'or': 1, 'not': 1}
```

**Dry Run:**

| Iteration | `w` | `count.get(w, 0)` | `count` ki halat |
| --- | --- | --- | --- |
| 1 | to | 0 | `{to: 1}` |
| 2 | be | 0 | `{to: 1, be: 1}` |
| 3 | or | 0 | `{to: 1, be: 1, or: 1}` |
| 4 | not | 0 | `{to: 1, be: 1, or: 1, not: 1}` |
| 5 | to | 1 | `{to: 2, ...}` |
| 6 | be | 1 | `{to: 2, be: 2, ...}` |

### Problem 2: List se unique marks

```python
marks = [80, 90, 80, 70, 90, 100]
print(sorted(set(marks)), len(set(marks)))
```

**Output:**

```
[70, 80, 90, 100] 4
```

### Problem 3: Phone Book

```python
book = {"Ali": "0300-1111111", "Sara": "0321-2222222"}
book["Bilal"] = "0333-3333333"
print(book.get("Sara", "Nahi mila"))
print(book.get("Zain", "Nahi mila"))
for n, p in book.items():
    print(n, p)
```

**Output:**

```
0321-2222222
Nahi mila
Ali 0300-1111111
Sara 0321-2222222
Bilal 0333-3333333
```

### Problem 4: Students ka average aur Result

```python
students = {"Ayesha": [80, 90, 100], "Bilal": [50, 60, 70]}
for name, sc in students.items():
    avg = sum(sc) / len(sc)
    print(name, avg, "Pass" if avg >= 60 else "Fail")
```

**Output:**

```
Ayesha 90.0 Pass
Bilal 60.0 Pass
```

### Problem 5: Do classes ke common students

```python
c = {"Ali", "Sara", "Bilal"}
j = {"Sara", "Hina", "Bilal"}
print(sorted(c & j))
print(sorted(c - j))
print(sorted(c | j))
```

**Output:**

```
['Bilal', 'Sara']
['Ali']
['Ali', 'Bilal', 'Hina', 'Sara']
```

### Problem 6: Duplicate check

```python
def has_dup(l):
    return len(l) != len(set(l))
print(has_dup([1, 2, 3]), has_dup([1, 2, 2]))
```

**Output:**

```
False True
```

## Step 11: Common Mistakes aur Final Revision

### Common Mistakes

| Ghalat | Sahi | Wajah |
| --- | --- | --- |
| `s = {}` (khali set ke liye) | `s = set()` | `{}` dictionary banata hai |
| `d["phone"]` jab key na ho | `d.get("phone")` | `[ ]` se `KeyError` aata hai |
| `{[1, 2]: "x"}` | `{(1, 2): "x"}` | Key immutable honi chahiye, list nahi |
| `s[0]` (set par) | `for x in s` ya `list(s)[0]` | Set unordered hai, index nahi hota |
| `"Ayesha" in student` (value check) | `"Ayesha" in student.values()` | `in` sirf keys check karta hai |
| `s.add(1, 2)` | `s.update([1, 2])` | `add()` sirf ek element leta hai |
| `s.remove(x)` jab x na ho | `s.discard(x)` | `remove()` `KeyError` deta hai |
| `for k, v in d:` | `for k, v in d.items():` | Sirf `d` par loop keys deta hai |

### Final Revision

| Topic | Yaad rakhne wali baat |
| --- | --- |
| Dictionary | `{key: value}`, keys unique aur immutable |
| Access | `d[key]` (error de sakta hai) ya `d.get(key, default)` |
| Add / Update | `d[key] = value` |
| Delete | `del d[key]`, `d.pop(key)` |
| Loop | `d.items()` se key aur value dono |
| Nested | `d["s1"]["scores"][0]` ek ke baad ek key |
| Set | Unique values, unordered, khali set `set()` |
| Set methods | `add`, `update`, `remove`, `discard`, `pop`, `clear` |
| Set operations | `\|` union, `&` intersection, `-` difference, `^` symmetric difference |
| Kab kya | Label wala data: dictionary. Unique values: set |

## Step 12: Practice Questions

### Question 1: Shopping Cart

**Scenario:** Cart mein `{"apple": 2, "milk": 1}` hai. Customer 3 apple aur add karta hai, 1 bread add karta hai aur milk hata deta hai.

**Given:** `cart = {"apple": 2, "milk": 1}`

**Task:** Cart update karke print karein.

**Expected Output:**

```
{'apple': 5, 'bread': 1}
```

### Question 2: Safe Stock Check

**Scenario:** Store ke inventory mein ek item maujood nahi hai aur program crash nahi hona chahiye.

**Given:** `inv = {"pen": 10, "book": 5}`

**Task:** `"bag"` ki quantity nikalein, agar na ho to 0 print karein.

**Expected Output:**

```
0
```

### Question 3: Total

**Given:** `d = {"a": 1, "b": 2, "c": 3}`

**Task:** Dictionary ki sab values ka total print karein.

**Expected Output:**

```
6
```

### Question 4: Unique Numbers

**Scenario:** Survey mein kuch numbers repeat ho gaye hain.

**Given:** `[5, 3, 5, 1, 3]`

**Task:** Duplicates hata kar sorted list print karein.

**Expected Output:**

```
[1, 3, 5]
```

### Question 5: Set Operations

**Given:** `A = {1, 2, 3}`, `B = {2, 3, 4}`

**Task:** Intersection, union, difference (`A - B`) aur symmetric difference sorted lists ki shakal mein print karein.

**Expected Output:**

```
[2, 3] [1, 2, 3, 4] [1] [1, 4]
```

### Question 6: Unique Fruits

**Given:** `fruits = ["apple", "banana", "apple", "mango", "banana"]`

**Task:** Kitne unique fruits hain?

**Expected Output:**

```
3
```

### Question 7: Expensive Items

**Scenario:** Ek cafe ke menu mein 60 se mehnge items dikhane hain.

**Given:** `price = {"tea": 50, "cake": 120, "juice": 80}`

**Task:** `for` loop se un items ke naam print karein jin ki price 60 se zyada ho.

**Expected Output:**

```
cake
juice
```

### Question 8: Common Subjects

**Given:** `l1 = ["a", "b", "c"]`, `l2 = ["b", "c", "d"]`

**Task:** Dono lists ke common elements sorted list mein print karein.

**Expected Output:**

```
['b', 'c']
```
