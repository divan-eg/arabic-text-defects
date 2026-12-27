# 29 — U+FDFA ﷺ is one code point until something normalises with NFKC, and then it is eighteen

**Project** Unicode compatibility normalisation as shipped by ICU, Python's `unicodedata` and Node's `String.prototype.normalize`
**State** reproduced, not filed: the decomposition is standard, the defect is in what consumers do with it

## Symptom

A search index, editor or canonicaliser that normalises with NFKC rewrites what the user typed.
«محمدﷺ» is five code points as typed and twenty-two after NFKC, because U+FDFA expands to «صلى الله
عليه وسلم». A search for the character the reader sees does not find text stored in the expanded
form, and a field that counts characters reports one number before the write and a different one
after.

## Smallest failing case

```python
import unicodedata as u

s = "محمد\ufdfa"
len(s)                          # 5
len(u.normalize("NFC", s))      # 5    NFC leaves the code point alone
len(u.normalize("NFKC", s))     # 22   five code points become twenty-two
u.normalize("NFKC", "\ufdfa")   # 'صلى الله عليه وسلم' - 15 letters and 3 spaces, 18 code points
```

```js
const s = "محمد\uFDFA";
[...s.normalize("NFC")].length;   // 5
[...s.normalize("NFKC")].length;  // 22
```

Measured here with Python 3.10 (`unicodedata` 13.0.0) and Node 22.23.5. Both give 5 and 22.

## Root cause

`UnicodeData.txt` gives U+FDFA a compatibility decomposition of eighteen code points:

```
FDFA;ARABIC LIGATURE SALLALLAHOU ALAYHE WASALLAM;Lo;0;AL;<isolated> 0635 0644 0649 0020 0627 0644 0644 0647 0020 0639 0644 064A 0647 0020 0648 0633 0644 0645;;;;N;ARABIC LETTER SALLALLAHOU ALAYHE WASALLAM;;;;
```

NFC keeps the code point; NFKC applies the compatibility decomposition, which is what compatibility
normalisation is for. Nothing here is a bug in Unicode or in ICU. The defect appears in products
that normalise for storage, or that normalise one side of a comparison and not the other, because
then the text a person typed and the text the product holds are not the same text.

## Fix

Nothing to fix upstream; there is no repository to file it against. What a product can do:

- Keep the text as typed, and normalise only for matching, applying the same form to the query as
  to the index. Both sides the same form is the whole rule.
- Never measure length on the normalised form. If a field counts characters, count the form that is
  stored, and say which one the limit applies to.
- If ﷺ has to stay one unit for cursor movement or for a length limit, treat U+FDFA as one character
  before normalisation rather than trying to re-join it afterwards.

## Notes

Surfaced from a shipped Arabic keyboard whose headline feature is a one-tap ﷺ: the button inserts
U+FDFA, and any pipeline downstream that normalises with NFKC stores the expanded phrase instead of
the character. The check that belongs in such a product is a test that the stored text and the query
take the same normalisation form, which is one line and would have caught this before a user did.

---

## بالعربي

**العَرَض** أي فهرس بحث أو محرّر أو canonicaliser بيطبّق NFKC بيعيد كتابة اللي المستخدم كتبه: «محمدﷺ» خمسة كودبوينتس زي ما اتكتبت، و22 بعد NFKC، لأن U+FDFA بتتفتح لـ«صلى الله عليه وسلم». فالبحث عن الحرف اللي القارئ شايفه مش بيلاقي النص المخزّن بصيغة مفتوحة، وعدّاد الحروف بيدي رقم قبل الحفظ ورقم تاني بعده.

**أصغر حالة** في بايثون: `len("محمد\ufdfa")` = 5، و`len(unicodedata.normalize("NFC", s))` = 5، و`len(unicodedata.normalize("NFKC", s))` = 22. وفي Node نفس الأرقام. والسبب إن `UnicodeData.txt` بيدي U+FDFA تحليل توافق من 18 كودبوينت (15 حرف و3 مسافات).

**السبب** NFC بيسيب الكودبوينت زي ما هو، وNFKC بيطبّق تحليل التوافق لأن ده تعريفه. مفيش عيب في Unicode ولا في ICU؛ العيب في المنتج اللي بيستخدم NFKC للتخزين، أو بيطبّقه على ناحية واحدة من المقارنة بس.

**الإصلاح** مفيش حاجة تتصلح upstream. اللي يتعمل في المنتج: النص يتخزّن زي ما اتكتب، والتطبيع يكون للمطابقة بس وبنفس الصيغة على الاستعلام والفهرس؛ والطول ما يتقاسش على الصيغة المطبَّعة؛ ولو ﷺ لازم تفضل وحدة واحدة للمؤشر أو لحد الطول، تتعامل كحرف واحد قبل التطبيع مش بعده.

**الحالة** متعمول لها إعادة إنتاج، مش مبلَّغ عنها upstream لأنه مفيش مستودع يتقدّم له بلاغ.
