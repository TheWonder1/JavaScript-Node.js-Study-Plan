# 09 – Operators – Comparison

Status: In Progress
Priority: High
Scheduled Date: May 21, 2025
Completion Date: May 30, 2025
Estimated Hours: 1
Actual Hours: 0
Completion Percentage: 0%
Notes: Understanding comparison operators like ==, ===, !=, !==, >, <, >=, <=.

![image.png](09%20%E2%80%93%20Operators%20%E2%80%93%20Comparison/image.png)

Node.js - Operators - Comparison

The image shows comparison operators in JavaScript with the following examples:

"=" means assignment

"==" means question (equality comparison)

Example comparisons shown:

- x == 5
- x == y
- "5" == "5" (true)
- 5 == 5 (true)
- 5 == "5" (true)
- 5 == "12" (false)

Arabic text from the image:

- الإجابات المحتملة:
- بتعبير اخر true
- Boolean value false
- هل الطرفين متساويين؟
- هل ما على اليمين يساوي ما على اليسار؟
- تحويل بين أنواع البيانات بشكل تلقائي (Automatic Type Casting)

The image demonstrates the concept of equality comparison and automatic type casting in JavaScript.

![image.png](09%20%E2%80%93%20Operators%20%E2%80%93%20Comparison/image%201.png)

Operators - Comparison

Equal value and type

x === y

"5" === "5"  → true

5 === 5      → true

5 === "5"    → false

7 === 8      → false

strict comparison.

No Type casting.

هل الطرفين متساويين؟ ومن نفس نوع البيانات؟

This image explains the **strict equality operator (===)** in programming. It ensures **both value and type** are equal, without type casting. Hope this helps!

![image.png](09%20%E2%80%93%20Operators%20%E2%80%93%20Comparison/image%202.png)

Operators - Comparison

Not equal value or type

x !== y

"5" !== "5"  → false

5 !== 5      → false

5 !== "5"    → true

7 !== 8      → true

هل الطرفان غير متساويين؟ أو من أنواع بيانات مختلفة؟

strict comparison.

No Type casting.

This image explains the **strict inequality operator (`!==`)** in programming. It checks if two values are **not equal or not of the same type**, without performing type conversion.

![image.png](09%20%E2%80%93%20Operators%20%E2%80%93%20Comparison/image%203.png)

Here is the text extracted from your image, including the Arabic terms:

1. **هل الطرف الأيسر أصغر من الطرف الأيمن؟x < y Less Than**
2. **هل الطرف الأيسر أصغر من أو يساوي الطرف الأيمن؟x ≤ y Less Than or Equal**
3. **هل الطرف الأيسر أكبر من الطرف الأيمن؟x > y Greater Than**
4. **هل الطرف الأيسر أكبر من أو يساوي الطرف الأيمن؟x ≥ y Greater Than or Equal**

This should capture the content from your image perfectly! Let me know if you'd like any refinements or formatting adjustments.

**Node.js**

**Operators - Comparison**

**Less Than**

![image.png](09%20%E2%80%93%20Operators%20%E2%80%93%20Comparison/image%204.png)

**Less Than Operator Algorithm**

*x < y*

- **إذا كان الطرفين نصوصًا**، يتم مقارنتهم وفقًا لقيمة الـ Unicode الخاصة بكل نص.
- **إذا كان أحد الأطراف رقمًا والآخر نصًا**، يتم تحويل النص إلى رقم.
- **إذا كان النص لا يمثل رقمًا**، فقيمة التحويل تكون `NaN`.
- **إذا كان أحد الأطراف Boolean**، فيتم تحويله إلى `1` أو `0` حيث `1 = true` و `0 = false`.
- ...
- **إذا كان الطرفين أرقامًا**، فيتم مقارنتهم كما هما.

---

---

---

---

هنا المقارنة بطول الاسترنج وليس بالمحتوي بتاعة

---

---

![image.png](09%20%E2%80%93%20Operators%20%E2%80%93%20Comparison/image%205.png)

CX

cy

text

unicod

"2" < "12"

50

49 50

e

does 50 < 49 ?

no

does 50 > 49 ?
yes, then return false

Less Than Operator Algorithm

x < y

Two Strings

move character by character until reach the end of

the shortest text:

cx = the unicode of the current character of x
cy = the unicode of the current character of y
if cx < cy return true and stop

if cx > cy return false and stop

in case the previous loop ended without decide
which string is smaller than the other
check if the x length is less than y length
then return true

otherwise return false

![image.png](09%20%E2%80%93%20Operators%20%E2%80%93%20Comparison/image%206.png)

X< y

Two Strings

Length =2 Length =3

text "45" < "456"

unicode 52 53  52 53 54

                cx         cy

does x length < y length ?

yes, then return true

move character by character until reach the end of
the shortest text:
cx = the unicode of the current character of x

cy = the unicode of the current character of y
if cx < cy return true and stop
if cx > cy return false and stop

in case the previous loop ended without decide
which string is smaller than the other

check if the x length is less than y length
then return true

otherwise return false

    
    

![image.png](09%20%E2%80%93%20Operators%20%E2%80%93%20Comparison/image%207.png)

Less Than Operator Algorithm

x < y

Two Strings

text               "xyz"     <         "abcdefghi"
unicode 120 121 122 < 97 98 99 100 101 102 103 104 105

                 CX                   cy

does 120 < 97 ?

no

does 120 > 97 ?
yes, then return false