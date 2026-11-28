# QA jurnali — oyd

**Sana:** 2026-11-28. **Kim:** Claude (QA sessiyasi), subagentlar yordamida.

## Usul
- Har bir dars (o‘zbekcha) headless Chrome’da ochildi: konsol xatolari, barcha vidjet/test yechim bilan sinaldi (`sinov_brauzer.py`) — **0 xato**.
- 375px va 1366px kenglikda gorizontal toshish, singan rasm, profil sayt havolasi tekshirildi.
- Statik tekshiruv: reja.py bandlari ↔ h2 (hammasi mos), emoji, tashqi havolalar (`target=_blank`), rasmlar, Mustaqil ish.
- Mazmun: subagentlar har darsni faktik/test/imlo/syllabus bo‘yicha o‘qib chiqdi; har bir topilma manbada tekshirilib, keyin tuzatildi.
- Python yechimlari `tekshir.py` bilan qayta sinaldi.

## Umumiy tuzatishlar
- `tema.css`: tor ekran uchun «QA-mobil» bloki (select/pre/svg/code, vidjet jadvallari, tab qatorlari, grid min-width).
- Dvigatel CSS (pager, checklist, topbar, code) — dvigatel egasi tuzatdi.

## Manbadagi tuzatishlar (darslar/*.html)
- **m02**: «Bu batafsil xabar Java 14+ dagi «Helpful NullPointerExceptions» imkoniyati.» → «Bu batafsil xabar «Helpful NullPointerExceptions» imkoniyati: u Java 14 da paydo bo‘lgan, Java 15 dan boshlab sukut bo‘y»
- **m04**: «java Main.java — natija» → «javac Main.java && java Main — natija»
- **m04**: «terminalda java Main.java deb yozing — Java 11+ bitta faylli dasturni kompilyatsiya qilib,» → «terminalda javac Main.java, so‘ng java Main deb yozing. (java Main.java — bitta fayl rejimi fayldagi birinchi sinfni ish»
- **m04**: «Bu — OOP ning uch ustunidan biri (inkapsulyatsiya, vorislik, polimorfizm).» → «Bu — OOP ning to‘rt ustunidan biri (abstraksiya, inkapsulyatsiya, vorislik, polimorfizm).»
- **m06**: «namunasi deyiladi — 12-ma’ruzada uni batafsil ko‘rasiz.» → «namunasi deyiladi — 12-ma’ruzada uni GoF xulq namunalari qatorida uchratasiz.»
- **m07**: «Konsol (java Main.java)» → «Konsol (javac Main.java && java Main)»
- **m07**: «Java 17 da u konstruktordagi birinchi buyruq bo‘lishi shart."» → «Java 24 gacha u konstruktordagi birinchi buyruq bo‘lishi shart (Java 25 da, JEP 513, undan oldin obyektga murojaat qilma»
- **m07**: «w:"Java 17 da this(...) va super(...) konstruktorning birinchi buyrug‘i bo‘lish» → «w:"Java 24 gacha (shu jumladan Java 17 da) this(...) va super(...) konstruktorning birinchi buyrug‘i bo‘lish»
- **m08**: «chaqiruvlar steki bo‘ylab qanday «yuqoriga ko‘tariladi»,» → «chaqiruvlar steki bo‘ylab chaqiruvchilarga qanday uzatiladi,»
- **m10**: «joriy versiyasi — UML 2.5.1.» → «2026-yil holatiga ko‘ra joriy versiyasi — UML 2.5.1.»
- **m13**: ««Не отвечает / Not responding» yozadi.» → ««(Not Responding)» — «Javob bermayapti» deb yozadi.»
- **m14**: «Bog‘lanish (coupling, CBO)» → «Bog‘liqlik (coupling, CBO)»
- **m14**: «Bog‘liqlik ichki (cohesion, LCOM)» → «Bog‘lanishlilik (cohesion, LCOM)»
- **m14**: «Yuqori kogeziya — yaxshi» → «Yuqori bog‘lanishlilik — yaxshi»
- **m14**: «Standart «Sonar way» darvozasi yangi kod» → «2026-yil holatiga ko‘ra standart «Sonar way» darvozasi yangi kod»
- **m14**: «"d":"Java’ning eng mashhur test freymvorki: @Test, @BeforeEach, Assertions.» → «"d":"Java’ning eng mashhur test freymvorki: @Test, @BeforeEach, Assertions. 2026-yil holatiga ko‘ra JUnit 6 ham chiqqan »
- **m15**: «Spring Boot 3 (Jakarta EE 10 nomlar fazosi: jakarta.*) — importlar qisqartirilgan» → «Spring Boot 3.x (Jakarta EE nomlar fazosi: jakarta.*; 2026-yil holatiga ko‘ra Spring Boot 4 ham shu fazoda) — importlar »
- **m15**: «Diqqat: Spring Boot 3 Jakarta EE nomlar fazosiga o‘tgan» → «Diqqat: Spring Boot 3 va undan keyingi versiyalar Jakarta EE nomlar fazosiga o‘tgan»
- **a01**: ««Advanced» (Дополнительно)» → ««Advanced» («Qo‘shimcha»)»
- **a01**: «yangiroq LTS — 25 ham mos)» → «2026-yil holatiga ko‘ra joriy LTS — 25, u ham mos)»
- **a01**: «IntelliJ IDEA Community Edition (bepul)» → «IntelliJ IDEA (bepul rejimi; 2025.3 versiyadan boshlab Community Edition alohida chiqmaydi — bepul imkoniyatlar yagona t»
- **a01**: «dan Community Edition ni (bepul) yuklab o‘rnating.» → «dan IntelliJ IDEA ni yuklab o‘rnating (bepul rejim yetarli; 2026-yil holatiga ko‘ra Community Edition alohida tarqatilma»
- **a01**: «lekin bizga Community yetarli.» → «lekin bizga bepul rejim yetarli.»
- **a04**: «IntelliJ IDEA Community / VS Code» → «IntelliJ IDEA (bepul rejim) / VS Code»
- **a05**: «IntelliJ IDEA Community (yoki» → «IntelliJ IDEA (bepul rejim; yoki»
- **a08**: «IntelliJ IDEA Community yoki» → «IntelliJ IDEA (bepul rejim) yoki»
- **a12**: «IntelliJ IDEA Community yoki» → «IntelliJ IDEA (bepul rejim) yoki»
- **a16**: «IntelliJ IDEA Community yoki» → «IntelliJ IDEA (bepul rejim) yoki»
- **a17**: «IntelliJ IDEA Community yoki» → «IntelliJ IDEA (bepul rejim) yoki»
- **a18**: «IntelliJ IDEA Community (ixtiyoriy» → «IntelliJ IDEA (bepul rejim; ixtiyoriy»
- **a19**: «IntelliJ IDEA Community (yoki» → «IntelliJ IDEA (bepul rejim; yoki»
- **a03**: «konstruktor tanasining boshida yoziladi» → «konstruktor tanasining boshida yoziladi (Java 24 gacha; Java 25 da JEP 513 undan oldin thisga tegmaydigan buyruqlarga ru»
- **a05**: «Java’da konstruktorning birinchi operatori» → «Java’da konstruktorning birinchi operatori (Java 24 gacha; Java 25 dan undan oldin thisga tegmaydigan buyruqlar ham mumk»
- **a06**: «.NET 8 SDK» → «.NET 10 SDK (LTS; 2026-yil holatiga ko‘ra)»
- **a19**: «JUnit 5.10 (junit-jupiter)» → «JUnit 5.10 (junit-jupiter; 2026-yil holatiga ko‘ra JUnit 6 ham chiqqan — bu darsdagi API ikkalasida bir xil)»
- Barcha Java «natija» yorliqlari: `java Main.java` → `javac Main.java && java Main` (bitta fayl rejimi fayldagi birinchi sinfni ishga tushiradi, misollarda u main’siz edi). a06: `Nuqta.java` bloki `Main.java` deb nomlandi (ichida public class Main bor).
- Ochiq: a01 kod bloklari 375px da ~115px toshadi (keyingi tekshiruvda).

## Ataylab o‘zgartirilmaganlar
- Tayanch iboralardagi ruscha/inglizcha muqobillar (masalan «Rus tilida: …») — MUALLIF_QOLLANMA qoidasi bo‘yicha (atama muqobili qavsda) ataylab.
- O‘zbekcha birliklar (Gs, MGs, GGs) — o‘zbek ilmiy yozuvida to‘g‘ri.
- Kod ichidagi izoh/print matnlaridagi ASCII apostroflar — testlar buzilmasligi uchun tegilmadi.
- `data-sub="Lugʻat"` (U+02BB) — dvigatel/shablon darajasida, dvigatel egasiga yuborildi.
