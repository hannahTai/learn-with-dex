# Python 常考概念與題目

> 每個主題先講觀念，再附幾題常考題。先自己想答案，再點「看答案」展開。
> 所有程式都已實際執行驗證過。

## 目錄

1. [變數與物件](#一變數與物件)
2. [數字運算](#二數字運算)
3. [字串](#三字串)
4. [list](#四list)
5. [tuple 與拆包](#五tuple-與拆包)
6. [dict](#六dict)
7. [set](#七set)
8. [真假值與 and、or](#八真假值與-andor)
9. [迴圈](#九迴圈)
10. [函式](#十函式)
11. [推導式與產生器](#十一推導式與產生器)
12. [例外處理](#十二例外處理)
13. [複製：淺複製與深複製](#十三複製淺複製與深複製)
14. [類別基礎](#十四類別基礎)
15. [常見錯誤速查](#十五常見錯誤速查)
16. [面試常問的觀念題](#十六面試常問的觀念題)

---

## 一、變數與物件

### 觀念

**變數是貼在資料上的名字標籤，不是裝資料的盒子。**

```python
a = [1, 2]
b = a          # 不是「複製一份」，而是把 b 這張標籤也貼到同一個 list 上
```

這時 a 和 b 是**同一個東西的兩個名字**。透過 b 修改，從 a 看也會變。

資料分成兩種：

| 種類 | 例子 | 可以在原地修改嗎 |
| --- | --- | --- |
| 不可變 | int、float、str、tuple | 不行。看起來在改，其實是做出新的資料，再把標籤換貼過去 |
| 可變 | list、dict、set | 可以。直接改原本那份資料 |

**`==` 和 `is` 不一樣**：

| 寫法 | 問的是 | 比喻 |
| --- | --- | --- |
| `a == b` | 內容一樣嗎？ | 兩本書的內容一不一樣 |
| `a is b` | 是同一個東西嗎？ | 是不是同一本書 |

判斷是不是 None 時，習慣寫 `x is None`。

### 題目

**題 1-1**

```python
a = [1, 2]
b = a
b.append(3)
print(a)
```

<details><summary>看答案</summary>

**[1, 2, 3]**。b 和 a 是同一個 list 的兩個名字，透過 b 加進去的 3，從 a 也看得到。

想要真的複製一份，要寫 `b = a.copy()` 或 `b = a[:]`。

</details>

**題 1-2**

```python
x = 10
y = x
y += 1
print(x, y)
```

<details><summary>看答案</summary>

**10 11**。整數是不可變的。`y += 1` 不是把 10 改成 11，而是做出一個新的 11，再把 y 這張標籤換貼過去，x 還是貼在 10 上。

對照題 1-1：list 可以原地修改，所以會互相影響；整數不行，所以不會。

</details>

**題 1-3**

```python
a = [1, 2]
b = [1, 2]
print(a == b, a is b)
```

<details><summary>看答案</summary>

**True False**。內容一樣，所以 `==` 是 True；但它們是兩個分別建立的 list，不是同一個東西，所以 `is` 是 False。

</details>

---

## 二、數字運算

### 觀念

| 運算 | 意思 | 例子 | 結果 |
| --- | --- | --- | --- |
| `/` | 除法，**一定得到小數** | `6 / 2` | `3.0` |
| `//` | 除完**往下取整數** | `7 // 2` | `3` |
| `%` | 取餘數 | `7 % 3` | `1` |
| `**` | 次方 | `2 ** 3` | `8` |

**`//` 是「往下」取整數，不是「去掉小數」**：正數看不出差別，負數就不一樣了。`-7 // 2` 是 -4，因為 -3.5 往下（往更小的方向）是 -4。

**小數有誤差**：電腦用二進位存小數，0.1 沒辦法存得剛剛好，所以 `0.1 + 0.2` 會是 `0.30000000000000004`。比較小數時，不要用 `==`，要用 `math.isclose`。

### 題目

**題 2-1**：`print(7 / 2, 7 // 2, 7 % 2)` 印出什麼？

<details><summary>看答案</summary>

**3.5 3 1**。`/` 是一般除法，`//` 取整數部分，`%` 是餘數。

</details>

**題 2-2**：`print(6 / 2)` 印出 3 還是 3.0？

<details><summary>看答案</summary>

**3.0**。`/` 的結果一律是小數，就算剛好整除也一樣。要整數就用 `//`。

</details>

**題 2-3**：`print(-7 // 2)` 印出什麼？

<details><summary>看答案</summary>

**-4**。-7 ÷ 2 = -3.5，`//` 是往下取整數，往更小的方向是 -4，不是 -3。

</details>

**題 2-4**

```python
print(0.1 + 0.2 == 0.3)
```

<details><summary>看答案</summary>

**False**。0.1 + 0.2 實際上是 0.30000000000000004。要比較小數，改用：

```python
import math
print(math.isclose(0.1 + 0.2, 0.3))   # True
```

處理金額時，常改用整數（以「分」為單位）或 `decimal` 模組，避免誤差。

</details>

---

## 三、字串

### 觀念

**字串是不可變的**：不能改其中一個字，只能做出新的字串。

**切片 `s[開始:結束:間隔]`**：包頭不包尾，位置從 0 開始，負數代表從後面數。

```
 字串：  p   y   t   h   o   n
 位置：  0   1   2   3   4   5
 負數： -6  -5  -4  -3  -2  -1
```

| 寫法 | 結果 | 意思 |
| --- | --- | --- |
| `s[0]` | `'p'` | 第一個字 |
| `s[-1]` | `'n'` | 最後一個字 |
| `s[1:4]` | `'yth'` | 第 1 到第 3 個（不含 4） |
| `s[:2]` | `'py'` | 從頭到第 1 個 |
| `s[::-1]` | `'nohtyp'` | 倒過來 |

**常用方法**：

| 方法 | 作用 | 例子 | 結果 |
| --- | --- | --- | --- |
| `split(",")` | 用逗號切開 | `"a,b".split(",")` | `['a', 'b']` |
| `",".join(list)` | 用逗號接起來 | `",".join(["a", "b"])` | `'a,b'` |
| `strip()` | 去掉頭尾空白 | `" a ".strip()` | `'a'` |
| `replace(a, b)` | 把 a 換成 b | `"a-b".replace("-", "")` | `'ab'` |
| `upper()` / `lower()` | 轉大寫 / 小寫 | `"Ab".lower()` | `'ab'` |
| `startswith(x)` | 是不是 x 開頭 | `"2330.TW".startswith("23")` | `True` |

### 題目

**題 3-1**

```python
s = "python"
print(s[1:4], s[-1], s[::-1])
```

<details><summary>看答案</summary>

**yth n nohtyp**。`s[1:4]` 取第 1、2、3 個字；`s[-1]` 是最後一個字；`s[::-1]` 間隔是 -1，等於倒過來。

</details>

**題 3-2**

```python
s = "python"
s[0] = "P"
```

<details><summary>看答案</summary>

**TypeError**。字串不能修改。要改的話，做一個新的字串：

```python
s = "P" + s[1:]           # 'Python'
s = s.capitalize()        # 也可以：第一個字母大寫
```

</details>

**題 3-3**

```python
print("a,b,,c".split(","))
```

<details><summary>看答案</summary>

**['a', 'b', '', 'c']**。兩個逗號中間什麼都沒有，會切出一個空字串，不會被略過。讀 CSV 時，空欄位就是這樣出現的。

</details>

**題 3-4**

```python
parts = ["2026", "01", "05"]
print("-".join(parts))
```

<details><summary>看答案</summary>

**2026-01-05**。`join` 是「用前面那個字串，把 list 裡的東西接起來」。注意寫法是 `"-".join(parts)`，不是 `parts.join("-")`。

list 裡要全部都是字串，如果有數字會報 TypeError，要先轉：`"-".join(str(x) for x in nums)`。

</details>

---

## 四、list

### 觀念

**append 和 extend 不一樣**：

| 寫法 | 作用 | `a = [1, 2]` 執行後 |
| --- | --- | --- |
| `a.append([3, 4])` | 把整個東西當成**一個**元素放進去 | `[1, 2, [3, 4]]` |
| `a.extend([3, 4])` | 把裡面的東西**一個一個**放進去 | `[1, 2, 3, 4]` |

**sort 和 sorted 不一樣**：

| 寫法 | 作用 | 回傳什麼 |
| --- | --- | --- |
| `a.sort()` | 直接改 a | **None** |
| `sorted(a)` | a 不動，給你一個排好的新 list | 新的 list |

**用 key 自訂排序方式**：`sorted(words, key=len)` 依長度排；`reverse=True` 由大到小。

### 題目

**題 4-1**

```python
a = [1, 2]
a.append([3, 4])
print(a, len(a))
```

<details><summary>看答案</summary>

**[1, 2, [3, 4]] 3**。append 把 `[3, 4]` 整個當成一個元素放進去，所以長度是 3。用 `extend` 才會變成 `[1, 2, 3, 4]`。

</details>

**題 4-2**

```python
a = [3, 1, 2]
b = a.sort()
print(a, b)
```

<details><summary>看答案</summary>

**[1, 2, 3] None**。`sort()` 直接把 a 排好，但回傳的是 None，所以 b 是 None。

想要拿到排好的結果，就寫 `b = sorted(a)`。

</details>

**題 4-3**

```python
words = ["banana", "kiwi", "apple"]
print(sorted(words, key=len))
```

<details><summary>看答案</summary>

**['kiwi', 'apple', 'banana']**。`key=len` 代表用長度來排：kiwi 4 個字、apple 5 個字、banana 6 個字。

</details>

**題 4-4（經典陷阱）**

```python
grid = [[0] * 3] * 2
grid[0][0] = 1
print(grid)
```

<details><summary>看答案</summary>

**[[1, 0, 0], [1, 0, 0]]**。`[[0] * 3] * 2` 並不是做出兩個不同的 list，而是**同一個** list 被放了兩次（兩張標籤貼在同一個東西上）。改了一列，另一列也跟著變。

正確的寫法，用推導式每一列各做一個新的：

```python
grid = [[0] * 3 for _ in range(2)]
grid[0][0] = 1
print(grid)       # [[1, 0, 0], [0, 0, 0]]
```

</details>

---

## 五、tuple 與拆包

### 觀念

**tuple 建好之後不能修改**，適合放「不該被改動」的資料，例如座標 (x, y)。

**只有一個元素的 tuple 要加逗號**：`(1)` 只是被括號包起來的數字 1，`(1,)` 才是 tuple。決定是不是 tuple 的其實是**逗號**，不是括號。

**拆包**：把一組資料一次分給好幾個變數。

```python
x, y = (3, 4)            # x = 3，y = 4
a, b = b, a              # 交換兩個變數
first, *rest = [1, 2, 3] # first = 1，rest = [2, 3]
```

### 題目

**題 5-1**

```python
print(type((1)).__name__, type((1,)).__name__)
```

<details><summary>看答案</summary>

**int tuple**。`(1)` 的括號只是一般的括號，等於 1；`(1,)` 有逗號才是 tuple。

</details>

**題 5-2**

```python
first, *rest = [10, 20, 30, 40]
print(first, rest)
```

<details><summary>看答案</summary>

**10 [20, 30, 40]**。first 拿第一個，`*rest` 把剩下的全部收集成一個 list。

</details>

**題 5-3**

```python
a, b = 1, 2
a, b = b, a
print(a, b)
```

<details><summary>看答案</summary>

**2 1**。右邊先算好 (2, 1)，再一次分給 a、b，所以兩個變數交換了。不需要另外準備暫存的變數。

</details>

---

## 六、dict

### 觀念

dict 是「鍵 → 值」的對照表，用鍵查值很快。

| 寫法 | 找不到鍵時 |
| --- | --- |
| `d[key]` | 報錯 KeyError |
| `d.get(key)` | 給 None |
| `d.get(key, 預設值)` | 給預設值 |

**`in` 檢查的是鍵**，不是值：`"a" in {"a": 1}` 是 True，`1 in {"a": 1}` 是 False。

**三種拿法**：

| 寫法 | 拿到 |
| --- | --- |
| `for k in d` 或 `d.keys()` | 鍵 |
| `d.values()` | 值 |
| `d.items()` | （鍵, 值）配對 |

**鍵必須是不可變的**：可以用 str、int、tuple 當鍵，不能用 list。

### 題目

**題 6-1**

```python
d = {"a": 1, "b": 2}
print("a" in d, 1 in d)
```

<details><summary>看答案</summary>

**True False**。`in` 檢查的是鍵。1 是值，不是鍵。要檢查值，寫 `1 in d.values()`。

</details>

**題 6-2**：數一數每個字出現幾次。

```python
words = ["a", "b", "a", "c", "a"]
count = {}
for w in words:
    count[w] = count.get(w, 0) + 1
print(count)
```

<details><summary>看答案</summary>

**{'a': 3, 'b': 1, 'c': 1}**。第一次遇到某個字時，`get(w, 0)` 給 0，加 1 變 1；之後每遇到一次就再加 1。

同樣的事，用 `Counter` 一行就好：

```python
from collections import Counter
print(Counter(words))      # Counter({'a': 3, 'b': 1, 'c': 1})
```

</details>

**題 6-3**

```python
d = {"a": 1, "b": 2}
for k in d:
    if k == "a":
        del d[k]
```

<details><summary>看答案</summary>

**RuntimeError: dictionary changed size during iteration**。跑迴圈的時候，不能新增或刪除 dict 的鍵。

做法是先複製一份鍵來跑：

```python
for k in list(d):          # list(d) 先拍一張照片
    if k == "a":
        del d[k]
```

或直接做一個新的 dict：`d = {k: v for k, v in d.items() if k != "a"}`。

</details>

**題 6-4**

```python
d = {[1, 2]: "x"}
```

<details><summary>看答案</summary>

**TypeError: unhashable type: 'list'**。dict 的鍵必須是不可變的，list 可以修改，所以不能當鍵。改用 tuple 就可以：`{(1, 2): "x"}`。

</details>

---

## 七、set

### 觀念

set 是**不重複、沒有順序**的一堆東西，最常用來**去除重複**和**快速檢查在不在裡面**。

| 運算 | 寫法 | 意思 |
| --- | --- | --- |
| 交集 | `a & b` | 兩邊都有的 |
| 聯集 | `a \| b` | 任一邊有的 |
| 差集 | `a - b` | a 有、b 沒有的 |

**`{}` 是空的 dict，不是空的 set**。空的 set 要寫 `set()`。

### 題目

**題 7-1**

```python
s = {1, 2, 2, 3, 3, 3}
print(len(s))
```

<details><summary>看答案</summary>

**3**。重複的會自動被去掉，只剩 1、2、3。

</details>

**題 7-2**

```python
x = {}
print(type(x).__name__)
```

<details><summary>看答案</summary>

**dict**。空的大括號是 dict。空的 set 要寫 `set()`。

</details>

**題 7-3**

```python
a = {1, 2, 3}
b = {2, 3, 4}
print(a & b, a - b)
```

<details><summary>看答案</summary>

**{2, 3} {1}**。`&` 是兩邊都有的；`a - b` 是 a 有、b 沒有的。

</details>

**題 7-4**：用 set 去除重複後，原本的順序還在嗎？

<details><summary>看答案</summary>

**不保證**。set 沒有順序。想去除重複又保留原本的順序，用 dict：

```python
data = [3, 1, 3, 2, 1]
print(list(dict.fromkeys(data)))     # [3, 1, 2]
```

dict 會照放進去的順序排，而且鍵不會重複。

</details>

---

## 八、真假值與 and、or

### 觀念

**放在 if 後面時，空的、零、沒有，算 False；其他都算 True。**

| 算 False | 算 True |
| --- | --- |
| `0`、`0.0` | 其他數字，包括負數 |
| `""`（空字串） | 任何有內容的字串，包括 `"0"`、`" "` |
| `[]`、`{}`、`set()` | 有東西的容器，包括 `[0]` |
| `None`、`False` | |

**and、or 回傳的不一定是 True 或 False**，而是**決定結果的那個值**：

| 寫法 | 規則 | 例子 | 結果 |
| --- | --- | --- | --- |
| `a or b` | a 是真的就給 a，否則給 b | `0 or "預設"` | `'預設'` |
| `a and b` | a 是假的就給 a，否則給 b | `3 and 5` | `5` |

所以常看到 `name = user_input or "匿名"`，意思是「沒輸入就用預設值」。

**連續比較**：Python 可以寫 `1 < x < 5`，意思是 `1 < x and x < 5`。

### 題目

**題 8-1**

```python
print(0 or "預設", 3 and 5, None and 1)
```

<details><summary>看答案</summary>

**預設 5 None**。`0 or "預設"`：0 是假的，所以給後面的。`3 and 5`：3 是真的，所以給後面的 5。`None and 1`：None 是假的，直接給 None。

</details>

**題 8-2**

```python
status = 404
if status == 200 or 201:
    print("成功")
else:
    print("失敗")
```

<details><summary>看答案</summary>

**成功**。Python 把它看成 `(status == 200) or (201)`。左邊是 False，右邊的 201 是非零數字，算 True，所以整個條件永遠成立。

正確寫法：`if status in (200, 201):`。

</details>

**題 8-3**：`print(bool("0"), bool([0]), bool(0))` 印出什麼？

<details><summary>看答案</summary>

**True True False**。`"0"` 是有內容的字串；`[0]` 是有一個元素的 list；只有數字 0 是 False。

</details>

---

## 九、迴圈

### 觀念

| 工具 | 作用 | 例子 |
| --- | --- | --- |
| `range(a, b)` | 產生 a 到 b−1（**包頭不包尾**） | `range(1, 4)` 是 1、2、3 |
| `enumerate(x)` | 同時拿到位置和值 | `for i, v in enumerate(x):` |
| `zip(a, b)` | 兩排一對一配對，**短的用完就停** | `for x, y in zip(a, b):` |
| `break` | 整個迴圈結束 | |
| `continue` | 跳過這一圈，繼續下一圈 | |

**for 也可以接 else**：迴圈**正常跑完、沒有被 break 打斷**時，才會執行 else。常用在「找了一圈都沒找到」的情況。

### 題目

**題 9-1**

```python
for i, name in enumerate(["amy", "bob"], start=1):
    print(i, name)
```

<details><summary>看答案</summary>

```
1 amy
2 bob
```

`enumerate` 同時給位置和值，`start=1` 讓位置從 1 開始數，適合印「第幾筆」。

</details>

**題 9-2**

```python
for n in [3, 5, 7]:
    if n % 2 == 0:
        print("找到偶數", n)
        break
else:
    print("沒有偶數")
```

<details><summary>看答案</summary>

**沒有偶數**。三個數都不是偶數，迴圈沒有被 break 打斷，正常跑完，所以執行 else。如果中間有偶數，break 之後就不會執行 else。

</details>

**題 9-3**

```python
total = 0
for i in range(1, 10, 3):
    total += i
print(total)
```

<details><summary>看答案</summary>

**12**。`range(1, 10, 3)` 從 1 開始，每次加 3，不含 10：1、4、7。1 + 4 + 7 = 12。

</details>

---

## 十、函式

### 觀念

**print 和 return 不一樣**：print 是顯示在螢幕上，return 是把結果交回去。函式沒寫 return，就會交回 None。執行到 return，函式就**馬上結束**。

**預設參數只在定義時建立一次**：預設值如果是 list 或 dict，每次呼叫都會共用同一個。要用 None 當預設值，在函式裡面才建立新的。

**`*args` 和 `**kwargs`**：

| 寫法 | 收集什麼 | 收成什麼 |
| --- | --- | --- |
| `*args` | 多出來的「位置」引數 | tuple |
| `**kwargs` | 多出來的「名字=值」引數 | dict |

**變數的範圍**：函式裡面**有指定值**的變數，會被當成函式自己的變數。如果在指定之前就用到它，會出錯。

**lambda**：一行的小函式，常搭配 sorted 的 key 使用：`sorted(rows, key=lambda r: r[1])`。

### 題目

**題 10-1**

```python
def f(x, items=[]):
    items.append(x)
    return items

f(1)
print(f(2))
```

<details><summary>看答案</summary>

**[1, 2]**。預設的 list 只在定義函式時建立一次，兩次呼叫共用同一個。

正確寫法：

```python
def f(x, items=None):
    if items is None:
        items = []
    items.append(x)
    return items
```

</details>

**題 10-2**

```python
def show(a, b=2, *args, **kwargs):
    print(a, b, args, kwargs)

show(1, 5, 6, 7, x=8)
```

<details><summary>看答案</summary>

**1 5 (6, 7) {'x': 8}**。a 拿 1，b 拿 5（蓋掉預設的 2），多出來的 6、7 收進 args（tuple），`x=8` 收進 kwargs（dict）。

</details>

**題 10-3**

```python
count = 0
def add():
    count += 1
add()
```

<details><summary>看答案</summary>

**UnboundLocalError**。函式裡寫了 `count += 1`（也就是 `count = count + 1`），等於在函式裡指定 count 的值，Python 就把 count 當成函式**自己的**變數。但要算 `count + 1` 時，自己的 count 還沒有值，所以出錯。

真的要改外面的變數，要加 `global count`。不過更好的寫法是把值傳進去、再 return 出來：

```python
def add(count):
    return count + 1

count = add(count)
```

</details>

**題 10-4**

```python
rows = [("amy", 30), ("bob", 20), ("cat", 25)]
print(sorted(rows, key=lambda r: r[1]))
```

<details><summary>看答案</summary>

**[('bob', 20), ('cat', 25), ('amy', 30)]**。`lambda r: r[1]` 的意思是「拿每一筆的第 1 個（年齡）來排」。

</details>

---

## 十一、推導式與產生器

### 觀念

**推導式**：一行做出 list 或 dict。

```python
[x * 2 for x in nums]                 # 每個都乘 2
[x for x in nums if x > 0]            # 篩選：只留正數
[x if x > 0 else 0 for x in nums]     # 二選一：負數換成 0，每個都留下
{k: v for k, v in pairs}              # 做出 dict
```

**if 放最後是篩選，if ... else 放前面是二選一**，兩者完全不同。

**產生器**：把中括號換成小括號，就變成產生器。它**不會馬上把全部算好**，而是要一個才算一個，而且**只能用一次**。好處是省記憶體，資料很大時特別有用。

| | list 推導式 `[...]` | 產生器 `(...)` |
| --- | --- | --- |
| 什麼時候算 | 馬上全部算好 | 要一個才算一個 |
| 可以用幾次 | 很多次 | 一次，用完就空了 |
| 可以用 len() 嗎 | 可以 | 不行 |

### 題目

**題 11-1**

```python
nums = [3, -1, 2]
print([x for x in nums if x > 0], [x if x > 0 else 0 for x in nums])
```

<details><summary>看答案</summary>

**[3, 2] [3, 0, 2]**。第一個是篩選，-1 被丟掉；第二個是二選一，-1 被換成 0，但還是留在 list 裡。

</details>

**題 11-2**

```python
g = (x * x for x in range(3))
print(list(g), list(g))
```

<details><summary>看答案</summary>

**[0, 1, 4] []**。產生器只能用一次。第一次 `list(g)` 已經把它拿完了，第二次就什麼都沒有。

</details>

**題 11-3**

```python
pairs = [("a", 1), ("b", 2)]
d = {k: v * 10 for k, v in pairs}
print(d)
```

<details><summary>看答案</summary>

**{'a': 10, 'b': 20}**。字典推導式用 `{鍵: 值 for ...}` 的寫法。

</details>

**題 11-4**

```python
print([x * y for x in [1, 2] for y in [10, 20]])
```

<details><summary>看答案</summary>

**[10, 20, 20, 40]**。兩個 for 等於兩層迴圈，前面的是外層：x = 1 時 y 走完 10、20，x = 2 時 y 再走一次。共 4 個結果。

</details>

---

## 十二、例外處理

### 觀念

```python
try:
    # 可能出錯的程式
except ValueError:
    # 出錯時做的事
else:
    # 沒出錯時才做
finally:
    # 不管有沒有出錯，最後一定做
```

**只接住你預期會發生的錯誤**，不要寫 `except:` 把所有錯誤都吞掉，不然真正的 bug 也會被藏起來。

**主動丟出錯誤**：`raise ValueError("訊息")`。訊息要寫清楚「是哪一筆、收到什麼值」，看的人才能馬上找到問題。

### 題目

**題 12-1**

```python
def test(x):
    try:
        n = int(x)
    except ValueError:
        print("A")
    else:
        print("B")
    finally:
        print("C")

test("5")
test("abc")
```

<details><summary>看答案</summary>

```
B
C
A
C
```

`test("5")`：轉換成功，沒出錯，執行 else 印 B，再執行 finally 印 C。
`test("abc")`：轉換失敗，執行 except 印 A，再執行 finally 印 C。finally 不管怎樣都會執行。

</details>

**題 12-2**：下面四行各會出現什麼錯誤？

```python
int("abc")
{"a": 1}["b"]
[1, 2][5]
"a" + 1
```

<details><summary>看答案</summary>

| 程式 | 錯誤 | 原因 |
| --- | --- | --- |
| `int("abc")` | ValueError | 型別對（是字串），但內容不能轉成整數 |
| `{"a": 1}["b"]` | KeyError | 字典裡沒有這個鍵 |
| `[1, 2][5]` | IndexError | 位置超出範圍 |
| `"a" + 1` | TypeError | 文字和數字不能相加，型別不合 |

</details>

---

## 十三、複製：淺複製與深複製

### 觀念

| 寫法 | 做了什麼 | 比喻 |
| --- | --- | --- |
| `b = a` | 沒有複製，同一個東西兩個名字 | 同一個資料夾貼兩張標籤 |
| `b = a.copy()` 或 `a[:]` | **淺複製**：外層複製一份，裡面的東西還是共用 | 買一個新的資料夾，但裡面放的是同一份文件 |
| `b = copy.deepcopy(a)` | **深複製**：裡裡外外全部複製 | 新資料夾，裡面的文件也全部重印一份 |

只有一層、裡面都是數字或字串時，淺複製就夠了。裡面還有 list 或 dict 時，要小心。

### 題目

**題 13-1**

```python
a = [[1], [2]]
b = a.copy()
b[0].append(9)
b.append([3])
print(a)
```

<details><summary>看答案</summary>

**[[1, 9], [2]]**。淺複製只複製外層：

- `b.append([3])` 是改 b 這個外層，a 不受影響。
- `b[0].append(9)` 改的是裡面的 `[1]`，而這個 `[1]` 是 a 和 b 共用的，所以 a 也看得到。

要完全分開，用深複製：

```python
import copy
b = copy.deepcopy(a)
```

</details>

---

## 十四、類別基礎

### 觀念

**類別是設計圖，物件是照著設計圖做出來的東西。**

```python
class Dog:
    def __init__(self, name):     # 建立物件時自動執行，負責設定初始值
        self.name = name          # self 指的是「這一隻狗」

    def bark(self):
        return f"{self.name}：汪！"

d = Dog("小白")                   # 照設計圖做出一隻狗
print(d.bark())                   # 小白：汪！
```

| 名詞 | 意思 |
| --- | --- |
| `class` | 定義設計圖 |
| `__init__` | 做出物件時，自動執行的初始設定 |
| `self` | 正在操作的「這一個」物件 |
| 屬性 | 物件身上的資料，例如 `self.name` |
| 方法 | 物件會做的事，例如 `bark()` |

**類別屬性是大家共用的**：寫在 `__init__` 外面的屬性，所有物件共用同一份。如果是 list，就會發生跟預設參數一樣的陷阱。

### 題目

**題 14-1**

```python
class Dog:
    tricks = []                    # 寫在 __init__ 外面：大家共用

    def __init__(self, name):
        self.name = name

    def learn(self, trick):
        self.tricks.append(trick)

a = Dog("小白")
b = Dog("小黑")
a.learn("坐下")
print(b.tricks)
```

<details><summary>看答案</summary>

**['坐下']**。tricks 寫在 `__init__` 外面，是所有狗共用的同一個 list。小白學會的把戲，小黑也「學會」了。

正確寫法，放進 `__init__`，讓每隻狗有自己的 list：

```python
class Dog:
    def __init__(self, name):
        self.name = name
        self.tricks = []           # 每隻狗各自一個
```

</details>

**題 14-2**：方法定義時寫了 `self`，為什麼呼叫時不用傳？

<details><summary>看答案</summary>

`d.bark()` 時，Python 會自動把 d 當成第一個參數傳進去，也就是 self。所以 `d.bark()` 其實等於 `Dog.bark(d)`。

</details>

---

## 十五、常見錯誤速查

| 錯誤 | 什麼時候發生 | 例子 |
| --- | --- | --- |
| `SyntaxError` | 文法寫錯，程式根本跑不起來 | 少了冒號、括號沒關好 |
| `IndentationError` | 縮排不對 | if 底下沒有縮排 |
| `NameError` | 用到一個不存在的名字 | 拼錯變數名稱 |
| `TypeError` | 型別不對 | `"a" + 1`、`len(5)` |
| `ValueError` | 型別對，但值不對 | `int("abc")` |
| `KeyError` | dict 裡沒有這個鍵 | `d["不存在"]` |
| `IndexError` | 位置超出範圍 | `[1, 2][5]` |
| `AttributeError` | 物件沒有這個屬性或方法 | `[1, 2].push(3)` |
| `ZeroDivisionError` | 除以 0 | `1 / 0` |
| `UnboundLocalError` | 函式裡的變數在指定值之前就被用到 | 題 10-3 |
| `RuntimeError` | 跑迴圈時修改了 dict 的大小 | 題 6-3 |
| `ModuleNotFoundError` | 找不到要 import 的模組 | 套件沒安裝、名稱打錯 |

**看錯誤訊息的技巧**：從**最下面一行**往上看。最後一行寫的是錯誤種類和原因，往上幾行會標出是哪個檔案、第幾行。

---

## 十六、面試常問的觀念題

**Q：list 和 tuple 有什麼差別？**

<details><summary>參考回答</summary>

list 可以修改，tuple 建好後不能修改。tuple 可以當 dict 的鍵，list 不行。資料內容不該被改動時（例如座標、一筆固定的紀錄），用 tuple 比較安全；需要增減元素時用 list。

</details>

**Q：`==` 和 `is` 有什麼差別？**

<details><summary>參考回答</summary>

`==` 比較內容是否相同，`is` 比較是不是同一個物件。兩個分別建立、內容一樣的 list，`==` 是 True，`is` 是 False。判斷 None 時慣例用 `is None`。

</details>

**Q：可變和不可變物件的差別？為什麼重要？**

<details><summary>參考回答</summary>

可變物件（list、dict、set）可以原地修改；不可變物件（int、str、tuple）不行，看起來在改其實是建立新物件。

重要是因為多個名字指向同一個可變物件時，從一個名字修改，其他名字也會看到。這會造成預設參數、類別屬性、`[[0]*3]*2` 這幾種常見的陷阱。

</details>

**Q：為什麼預設參數不要用 list？**

<details><summary>參考回答</summary>

預設值只在定義函式時建立一次，之後每次呼叫都共用同一個物件。用 list 當預設值，前一次呼叫加進去的東西，下一次還會在。慣例是用 None 當預設值，在函式裡面再建立新的 list。

</details>

**Q：淺複製和深複製的差別？**

<details><summary>參考回答</summary>

淺複製只複製最外層，裡面的物件仍然共用；深複製連裡面的物件也全部複製一份。只有一層、元素都是不可變物件時，淺複製就夠；有巢狀的 list 或 dict 時，要用 `copy.deepcopy`。

</details>

**Q：list 推導式和產生器的差別？什麼時候用產生器？**

<details><summary>參考回答</summary>

list 推導式會馬上把所有結果算好、存在記憶體裡；產生器是要一個才算一個，而且只能走過一次。資料量很大、只需要走過一次（例如逐行讀大檔案、搭配 sum 或 any）時，用產生器可以省很多記憶體。

</details>

**Q：`*args` 和 `**kwargs` 是什麼？**

<details><summary>參考回答</summary>

讓函式可以接收不固定數量的引數。`*args` 把多出來的位置引數收成 tuple，`**kwargs` 把多出來的「名字=值」引數收成 dict。呼叫時反過來用 `*` 和 `**`，則是把 list 或 dict 拆開傳進去。

</details>

**Q：dict 和 set 為什麼查詢很快？**

<details><summary>參考回答</summary>

它們用雜湊表：先用雜湊函式從鍵算出存放的位置，查詢時直接到那個位置找，平均是 O(1)。list 要從頭一個一個比，是 O(n)。這也是為什麼 dict 的鍵必須是不可變的：鍵如果能被修改，算出來的位置就會跑掉。

</details>

**Q：try / except / else / finally 各自什麼時候執行？**

<details><summary>參考回答</summary>

try 放可能出錯的程式；except 在出錯時執行；else 在 try 沒出錯時執行；finally 不管有沒有出錯都會執行，常用來關檔案、釋放資源。實務上關檔案通常直接用 `with`，它會自動處理。

</details>
