# AI Lecture: Foundations, LLMs aur AI Tools in Practice

Dec 19, 2026 · @Shahbaz Ahmed

Yeh lecture students ko AI ki bunyad se le kar ChatGPT, Claude aur Gemini ke practical istemal tak ek seedhe raste par le jata hai. Pehle “AI kya hai” samjhaya jata hai, phir LLM, token aur context window, aur aakhir mein hands-on research activity.

## Lecture Overview

| Detail | Maloomat |
| --- | --- |
| Course | Level 1: AI Literacy & Tech-Savvy Foundations |
| Lecture | AI Foundations, LLMs aur AI Tools in Practice |
| Mudat (duration) | 2 se 2.5 ghantay (theory + hands-on) |
| Zaroorat | Internet, browser, aur kam az kam 2 AI tools ka free account |

## Learning Objectives

Is lecture ke baad students yeh kar sakenge:

1. AI kya hai, yeh apne alfaaz mein samjha sakenge, aur aaj ki AI aur future ki AI ka farq bata sakenge.
2. AI, Machine Learning, Deep Learning aur Generative AI ka aapas ka rishta samjha sakenge.
3. LLM, token, tokenization aur context window ko aam zabaan mein explain kar sakenge.
4. ChatGPT, Claude aur Gemini mein se kaam ke mutabiq sahi tool chun sakenge.
5. Acha prompt (Role, Context, Task, Format) likh sakenge.
6. AI ke jawab ko verify karna aur AI ko zimmedari se istemal karna seekh sakenge.

## Part 1: AI Kahan Se Shuru Karen?

AI ki shuruaat insaan ke ek purane sawal se hui: “Kya machine bhi sochna seekh sakti hai?” Is hissay mein hum AI kya hai, yeh kahan tak pohanchi, aaj kahan khari hai, aur aage kahan ja sakti hai, yeh sab samjhainge.

### Class ki Shuruaat: Ice-Breaker Sawal

Lecture se pehle students se yeh sawal poochein:

- Aaj subah se ab tak aap ne kahan kahan AI istemal ki, chahe aap ko pata na ho?
- Kya aap ne kabhi ChatGPT, Claude ya Gemini se kuch poocha hai? Kis kaam ke liye?

Zyada tar students YouTube recommendations, mobile ka face unlock, Google Maps aur spam filter ka zikr karenge. Yahin se baat shuru karein: AI hamari rozmarra zindagi mein pehle se mojood hai.

### AI Kya Hai?

**Artificial Intelligence (AI)** computer science ki woh shaakh hai jo machines ko aise kaam karne ke qabil banati hai jin ke liye aam tor par insani zahanat (human intelligence) darkar hoti hai, jaise samajhna, seekhna, faisla karna, zabaan samajhna aur tasveer pehchanna.

**Aasaan alfaaz mein:** AI woh software hai jo **data se seekh kar** kaam karta hai, bina is ke ke har rule insaan haath se likhe.

**Misaal:** Agar kisi bachay ko billi ki hazaron tasveerein dikhai jain, to woh khud billi pehchanna seekh jata hai. Usay “billi ke kaan nukeele hotay hain” jaise rules ratne nahi parte. AI bhi isi tarah **examples se seekhti hai**.

### Traditional Programming aur AI mein Farq

Students programming seekh rahe hain, is liye yeh farq unhein bohat aasani se samajh aata hai.

| Pehlu | Traditional Programming | AI / Machine Learning |
| --- | --- | --- |
| Input | Data + Rules (programmer likhta hai) | Data + Sahi jawab (examples) |
| Output | Jawab (answer) | Rules (jinhein model seekh leta hai) |
| Misaal | Agar marks 50 se kam hain to fail | Hazaron emails dekh kar spam pehchanna |
| Kab behtar | Rules saaf aur kam hon | Rules itne ziyada ya mushkil hon ke haath se likhna na-mumkin ho |

### AI ka Safar: Kal Se Aaj Tak

AI koi nayi cheez nahi hai. Yeh 70 saal se ziyada purana khwab hai, jis mein kai baar tezi aur kai baar sust-rawi (jise **AI Winter** kehte hain) aayi.

- **1950:** Alan Turing ne “Turing Test” ka khayal pesh kiya: agar insaan machine aur insaan mein farq na kar sake, to machine “soch” rahi hai.
- **1956:** Dartmouth conference mein pehli baar “Artificial Intelligence” ki term istemal hui.
- **1960s se 1980s:** Rule-based “Expert Systems” bane, lekin woh mehdood thay aur umeedein poori na hone par funding kam hui.
- **1997:** IBM ke Deep Blue ne chess champion Garry Kasparov ko haraya.
- **2012:** Deep Learning ne image recognition mein bara breakthrough diya (AlexNet).
- **2017:** Google ke researchers ne “Attention Is All You Need” paper mein **Transformer** architecture pesh kiya. Aaj ke zyada tar LLMs isi par bane hain.
- **2022:** ChatGPT launch hua aur AI aam logon tak pohanch gayi.
- **2023 se aage:** Multimodal AI (text, image, audio, video), reasoning models aur AI agents samne aaye.

*Diagram: Transformer (2017) ne aaj ke LLMs ki bunyad rakhi (AI ka safar · 7 ahem sang-e-meel (barabar fasle, scale ke mutabiq nahi))*

Timeline mein saalon ka fasla barabar dikhaya gaya hai, asal fasla mukhtalif hai.

### Aaj ki AI Kahan Hai?

Aaj ki AI bohat taqatwar hai, lekin yeh samajhna zaroori hai ke yeh **Narrow AI** hai, yani yeh khaas kaamon mein mahir hai, har kaam mein insaan jaisi nahi.

**Aaj AI yeh kar sakti hai:**

- Likhna, tarjuma karna, summary banana aur sawalon ke jawab dena (ChatGPT, Claude, Gemini).
- Code likhna aur bugs dhoondna.
- Tasveer, audio aur video banana ya samajhna.
- Tools istemal kar ke chhote kaam khud karna (email bhejna, data nikalna). Inhein **AI Agents** kehte hain.

**Aaj AI ki hadd (limits):**

- Kabhi kabhi confidently ghalat jawab deti hai (**hallucination**).
- Training data ka bias jawab mein aa sakta hai.
- Insaan ki tarah haqeeqi samajh, jazbaat ya zimmedari nahi rakhti.

### Future ki AI Kaisi Hogi?

Sach yeh hai ke koi bhi yaqeen se nahi bata sakta. Lekin chand rujhanat (trends) wazeh hain:

1. **AI Agents:** AI sirf jawab nahi degi, balkay email, invoice, scheduling jaise kaam khud karegi.
2. **Har cheez mein AI:** Phone, browser, office tools, school aur hospital, sab mein AI shamil hoti jayegi.
3. **Kaam ke tareeqay badlenge:** Kuch kaam khud-kaar honge, naye roles bhi bante jayenge. Jo log AI istemal karna seekhenge, woh aage rahenge.
4. **Qawaneen aur akhlaqiyat:** Privacy, copyright aur AI ke zimmedaraana istemal par qawaneen aur behas barhegi.
5. **AGI par behas:** Ek aisi AI jo har kaam mein insaan jitni qabil ho, abhi sirf ek nazariya hai. Maahireen is ke waqt par mutafiq nahi.

| AI ki Qism | Matlab | Status |
| --- | --- | --- |
| Narrow AI (ANI) | Khaas kaam mein mahir | Aaj mojood hai |
| General AI (AGI) | Har kaam mein insaan jitni qabil | Abhi nazariya, behas jari hai |
| Super AI (ASI) | Insaan se kahin ziyada zaheen | Sirf qayaas |

**Students ke liye paigham:** AI aap ki jagah nahi lay rahi. Asal muqabla us shakhs se hai jo AI ko behtar istemal karna jaanta hai. Is liye AI ko seekhna aaj ka ek bunyadi skill hai.

## Part 2: AI ke Core Concepts

AI, Machine Learning, Deep Learning aur Generative AI aksar ek hi cheez samjhe jate hain, halanke yeh ek doosre ke andar aane wale daaire (nested circles) hain. Neeche diagram mein inka rishta dikhaya gaya hai.

*Diagram: LLM, AI ke andar ka sab se chhota daira hai (AI, ML, DL, Generative AI, LLM · 5 nested levels)*

Har LLM ek Generative AI hai, aur Generative AI aam tor par Deep Learning par bani hoti hai. Yeh sab AI ka hissa hain.

### Concept 1: AI, ML, DL aur Generative AI

| Term | Matlab | Aasaan Misaal |
| --- | --- | --- |
| **AI** | Machines ko zaheen banane ka bara maqsad | Chess khelne wala program |
| **Machine Learning (ML)** | Machine data se khud seekhti hai, rules haath se nahi likhe jate | Spam email filter |
| **Deep Learning (DL)** | ML ka woh hissa jo bohat si layers wale neural networks istemal karta hai | Tasveer se chehra pehchanna |
| **Generative AI** | Aisi AI jo naya content banati hai: text, image, audio, code | ChatGPT, Claude, Gemini, image generators |
| **LLM** | Generative AI ka woh hissa jo text aur zabaan par maharat rakhta hai | ChatGPT ke peechay ka model |

### Concept 2: Machine Learning Kaise Seekhti Hai?

ML ke teen bunyadi tareeqay hain:

1. **Supervised Learning:** Data ke sath sahi jawab (labels) diye jate hain. Misaal: hazaron emails jin par “spam” ya “not spam” likha ho.
2. **Unsupervised Learning:** Sirf data diya jata hai, model khud patterns dhoondta hai. Misaal: customers ko unki khareedari ki adaat se groups mein baantna.
3. **Reinforcement Learning:** Model kaam karta hai, sahi par inaam aur ghalat par saza milti hai. Misaal: game khelna seekhne wali AI.

### Concept 3: Neural Network Kya Hai?

Neural network insani dimagh se mutassir ek tareeqa hai jis mein bohat se chhote “neurons” (math ke units) layers mein judte hain. Har layer pichli layer se maloomat le kar aage bhejti hai. Training ke dauran in neurons ke darmiyan connections ki **weights** (ahmiyat) behtar hoti jati hain, jis se model ke jawab behtar hotay jate hain.

### Concept 4: Model, Training aur Inference

| Term | Matlab | Misaal |
| --- | --- | --- |
| **Model** | Training ke baad bana hua “dimagh”, yani seekhe hue patterns | GPT, Claude, Gemini models |
| **Training** | Bohat zyada data se model ko seekhane ka amal; mehnga aur lamba hota hai | Kitabein parh kar tayyari karna |
| **Inference** | Seekhe hue model ko istemal karna, yani aap ka sawal poochna | Imtihan mein sawal hal karna |

**Yaad rakhein:** Jab aap ChatGPT ya Claude se sawal poochte hain, to model naye sire se seekh nahi raha hota. Woh apni pehle se hui training ko istemal kar ke jawab bana raha hota hai.

## Part 3: LLM Kya Hai Aur Kaise Kaam Karta Hai?

**LLM** ka matlab hai **Large Language Model**. Is naam ke teen hissay hain:

- **Large:** Is ne bohat bara text data (kitabein, websites, articles, code) se seekha hota hai aur is ke andar arbon seekhe hue numbers (parameters) hotay hain.
- **Language:** Yeh insani zabaan ko samajhne aur banane mein mahir hai.
- **Model:** Yeh ek math ka system hai jo training ke baad patterns yaad rakhta hai.

### LLM ka Asal Kaam: Agla Token Predict Karna

LLM ka bunyadi kaam sirf ek hai: **pehle se likhe hue text ko dekh kar andaza lagana ke agla lafz (token) kya hona chahiye.**

**Misaal:** “Pakistan ka darul hukumat \_\_\_ hai.” Model hazaron mumkin lafzon ke liye probability nikalta hai. “Islamabad” ki probability sab se ziyada hoti hai, is liye wohi chuna jata hai.

Yeh amal baar baar dohraya jata hai. Har naya token pichlay text mein jur jata hai, phir agla token predict hota hai. Isi tarah poora jawab ek ek token kar ke banta hai.

*Diagram: LLM jawab ko ek ek token kar ke banata hai (LLM ka amal · 4 steps aur ek loop)*

Diagram mein dikhaya gaya hai ke model har dafa sirf ek token chunta hai, phir us ko text mein jor kar agla token chunta hai.

**Aasaan taqabul:** Aap ke phone ka keyboard bhi agla lafz suggest karta hai. LLM wohi idea hai, lekin bohat zyada bara aur taqatwar.

### LLM Kaise Banta Hai?

1. **Pre-training:** Model ko bohat bare text data par train kiya jata hai, taa ke woh zabaan ke patterns, grammar aur maloomat seekh le.
2. **Fine-tuning aur Alignment:** Phir model ko hidayaat par amal karna, mufeed aur mehfooz jawab dena sikhaya jata hai. Is mein insani feedback bhi istemal hoti hai.
3. **Inference:** Jab aap sawal poochte hain, to tayyar model aap ke sawal par apna jawab banata hai.

### Transformer aur Attention

Zyada tar modern LLMs **Transformer** architecture par bane hain. Is ka sab se ahem idea **Attention** hai: model jumle ke har lafz ko dekhta hai aur faisla karta hai ke kaun sa lafz kis se zyada mutaaliq hai.

**Misaal:** “Ali ne Ahmed ko kitab di kyunke *woh* usay pasand thi.” Yahan “woh” kitab ke liye hai ya Ahmed ke liye, yeh samajhne mein attention madad karta hai.

### Model aur Product mein Farq

Students aksar model aur product ko ek hi samajhte hain. Is liye yeh farq saaf kar dein:

| Company | Product (app) | Model family |
| --- | --- | --- |
| OpenAI | ChatGPT | GPT models |
| Anthropic | Claude | Claude models |
| Google | Gemini | Gemini models |

Product woh app hai jo aap istemal karte hain, aur model us ke peechay ka “dimagh” hai. Company waqt ke sath naye models jari karti rehti hai, is liye hamesha official website par maujooda models dekh lein.

### LLM ke Bare mein 4 Ahem Haqaaiq

1. **LLM database nahi hai.** Yeh jawab dhoondta nahi, balkay patterns ki bunyad par *banata* hai. Is liye kabhi kabhi ghalat jawab bhi de deta hai, jise **hallucination** kehte hain.
2. **Training ki ek aakhri tareekh hoti hai (knowledge cutoff).** Is ke baad ki baatein model ko nahi pata, jab tak woh web search jaisa tool istemal na kare.
3. **Ek hi sawal ke jawab mein farq ho sakta hai**, kyunke predict karte waqt thori randomness hoti hai.
4. **Jitna saaf aur mukammal aap ka sawal (prompt), utna behtar jawab.** Is par hum Part 6 mein tafseel se baat karenge.

## Part 4: Token, Tokenization aur Context Window

Yeh LLM ko samajhne ke liye sab se ahem concepts hain. Inhein samajh lene ke baad students ko samajh aa jata hai ke AI kyun kabhi kabhi baat bhool jati hai, aur API ka kharcha kaise hisaab hota hai.

### Token Kya Hai?

**Token** text ka woh chhota tukra hai jise LLM ek ikai ke tor par process karta hai. Ek token poora lafz, lafz ka hissa, ya punctuation ka nishan bhi ho sakta hai.

**Ahem baat:** LLM hamari tarah lafz nahi parhta. Woh text ko tokens mein torta hai aur phir tokens par kaam karta hai.

**Andaza (rule of thumb):** Angrezi mein taqreeban 1 token barabar hota hai 4 characters ke, yani lagbhag 3/4 lafz ke. Yeh sirf ek andaza hai aur har model mein thora mukhtalif ho sakta hai. Urdu ya Roman Urdu mein aksar ek lafz ke liye ziyada tokens lagte hain.

### Tokenization Kya Hai?

**Tokenization** woh amal hai jis mein text ko tokens mein toda jata hai, aur har token ko ek **number (Token ID)** de diya jata hai. Wajah yeh hai ke computer numbers samajhta hai, lafz nahi.

**Tokenization ke marahil:**

1. **Text:** Aap ka sawal, jaise “AI is amazing”.
2. **Tokens:** Text chhote tukron mein toot jata hai.
3. **Token IDs:** Har tukre ko ek number mil jata hai.
4. **Model:** Model in numbers par kaam kar ke agla token predict karta hai.
5. **Text wapas:** Predict hue token IDs wapas lafzon mein badal kar aap ko jawab dikhaya jata hai.

Diagram mein ek misaal dikhai gayi hai. Asal split aur numbers har model ke apne tokenizer par munhasir hote hain.

*Diagram: Text pehle tokens mein, phir numbers mein badalta hai (Tokenization ki misaal · text, tokens, token IDs)*

Ek lafz (Unbelievable) kai tokens mein toot sakta hai, aur har token ka apna number hota hai.

### Token Kyun Ahem Hain?

| Wajah | Tafseel |
| --- | --- |
| **Limit** | Model ki hadd (context window) tokens mein naapi jati hai, lafzon mein nahi. |
| **Kharcha** | Zyada tar AI APIs tokens ki tadad ke hisaab se paisay leti hain, aur input aur output dono ginay jate hain. |
| **Raftaar** | Jitne zyada tokens, utna zyada waqt. |
| **Zabaan** | Roman Urdu aur Urdu aksar Angrezi se zyada tokens lete hain. |

### Context Window Kya Hai?

**Context Window** woh maximum tokens ki miqdar hai jo model ek waqt mein “samne rakh kar” dekh sakta hai. Isay model ki **working memory** samjhein.

**Aasaan misaal:** Aap ki desk par ek hi waqt mein sirf kuch kitabein aa sakti hain. Agar desk bhar jaye to naya kuch rakhne ke liye purani cheez hatani parti hai. Context window bhi aisi hi desk hai.

**Context window mein kya kya shamil hota hai?**

- System instructions (app ki taraf se chhupi hidayaat)
- Is chat ki pichli baatcheet
- Aap ke paste kiye hue text ya upload ki hui files
- Aap ka mojooda sawal
- **Model ka apna jawab bhi**

*Diagram: Sawal aur jawab dono ek hi context window ki jagah lete hain (Context window mein kya kya shamil hai · 4 hissay)*

Model ka apna jawab bhi isi window ka hissa hota hai, is liye bohat lamba jawab maangne se aap ke liye jagah kam ho jati hai.

**Is ka asar:**

- Bohat lambi chat mein shuru ki baatein model bhool sakta hai ya unka asar kam ho sakta hai.
- Nayi chat mein model ko pichli chat ki baatein nahi pata hotein, jab tak koi memory feature on na ho.
- Window ka size har model mein mukhtalif hai aur waqt ke sath badalta rehta hai. Is liye maujooda limit hamesha official documentation se dekhein.

**Context window ko behtar istemal karne ke tareeqay:**

1. Ek chat mein ek hi topic rakhein.
2. Bohat lambi chat mein ab tak ki baat ka mukhtasar summary bana kar nayi chat shuru karein.
3. Zaroori hidayaat dobara likh dein.
4. Gair-zaroori text paste na karein.

### Jaldi Se Yaad Karne ke Liye

| Term | Aasaan Matlab |
| --- | --- |
| Token | Text ka chhota tukra jo model parhta hai |
| Tokenization | Text ko tokens aur numbers mein todne ka amal |
| Context Window | Model ki working memory ki hadd, tokens mein |
| Parameters | Training mein seekhe hue numbers jo model ka “ilm” hain |

**Class activity:** Students koi online token counter (jaise OpenAI ka Tokenizer) kholein. Ek Angrezi jumla aur usi ka Roman Urdu tarjuma paste karein, aur tokens ki tadad ka muqabla karein.

## Part 5: AI Tools in Practice: ChatGPT, Claude aur Gemini

Ab tak humne dekha ke AI andar se kaise kaam karti hai. Ab hum dekhenge ke in tools ko rozmarra kaam mein kaise istemal karein aur kaam ke mutabiq sahi tool kaise chunein.

### Teen Mashhoor Tools ka Taaruf

Neeche di gayi maloomat **aam rujhan** hai. AI tools har kuch mahinon mein badal jate hain, is liye students ko sikhayein ke ek tool par yaqeen karne ke bajaye khud test karein.

| Pehlu | ChatGPT | Claude | Gemini |
| --- | --- | --- | --- |
| **Company** | OpenAI | Anthropic | Google |
| **Aam tor par mazboot pehlu** | Har qism ke kaam mein hamwar, bara ecosystem aur bohat se features | Lambi documents parhna, saaf likhna, code aur gehri tafseeli jawab | Google ki services (Search, Gmail, Docs, Drive) ke sath integration aur multimodal kaam |
| **Kin kaamon ke liye achi shuruaat** | Brainstorming, roz marra sawal, aam likhai, code | Lambi report ki summary, editing, code review | Google Workspace ka kaam, research, tasveer aur video samajhna |
| **Dhyan rakhein** | Jawab ki sehat khud check karein | Jawab ki sehat khud check karein | Jawab ki sehat khud check karein |

### Kaam ke Mutabiq Tool Kaise Chunein?

| Kaam | Kahan se shuru karein |
| --- | --- |
| Roz marra sawal aur brainstorming | Teeno mein se koi bhi, jis mein aap ko sab se aasani ho |
| Lambi file ya report parh kar summary banana | Aisa tool jis ki context window badi ho, aur jawab ko aakhir mein khud check karein |
| Gmail, Docs ya Drive ke sath kaam | Gemini, kyunke woh Google ki services se judta hai |
| Code likhna ya bug dhoondna | Do tools par aazmayein aur behtar jawab chunein |
| Taaza khabar ya latest maloomat | Woh tool jo web search aur sources dikha sake, phir sources kholein |
| Tarjuma ya Urdu likhai | Do tools se tarjuma karwa kar muqabla karein |

### Tool Chunne ke 4 Sunehray Usool

1. **Kaam pehle, tool baad mein.** Pehle sochein ke kya karna hai, phir tool chunein.
2. **Ek se zyada tool aazmayein.** Aik hi prompt do tools ko dein aur jawab mein farq dekhein.
3. **Free plan ki hadood samjhein.** Messages ki tadad aur features plan ke mutabiq badalte hain.
4. **Hassas maloomat mehfooz rakhein.** Passwords, CNIC ya bank tafseel, aur kisi ka zaati data kisi AI tool mein kabhi paste na karein.

**Zaroori nuqta:** Koi bhi tool har kaam mein sab se behtar nahi hota. Behtar tareeqa yeh hai ke aap kaam ke hisaab se tool badalna seekhein.

## Part 6: Prompt Structure: Role, Context, Task aur Format

**Prompt** woh hidayat ya sawal hai jo aap AI ko dete hain. Yaad rakhein ke LLM aap ka dimagh nahi parh sakta. Woh sirf wohi dekhta hai jo aap likhte hain. Is liye jitna saaf aur mukammal prompt hoga, utna behtar jawab milega.

### Acha Prompt: 4 Hissay

Ek mazboot prompt mein aam tor par yeh chaar cheezein hoti hain:

| Hissa | Sawal jis ka jawab dein | Misaal |
| --- | --- | --- |
| **Role** (kirdar) | AI kis ki tarah jawab de? | “Aap ek Python teacher hain jo beginners ko parhata hai.” |
| **Context** (pas-e-manzar) | Sorat-e-haal kya hai? Sunne wala kaun hai? | “Mere students CIT course ke pehle level mein hain aur unhein programming ka koi tajurba nahi.” |
| **Task** (kaam) | Aap ko exactly kya chahiye? | “For loop ko samjhayein.” |
| **Format** (shakal) | Jawab kis shakal mein chahiye? | “Roman Urdu mein, 3 aasaan misalon ke sath, aakhir mein 3 practice sawal, 300 lafz se kam.” |

*Diagram: Chaar hissay mil kar prompt ko mazboot banate hain (Prompt ke 4 hissay · Role, Context, Task, Format)*

Chaaron hissay milkar AI ko wazeh hidayat dete hain, jis se jawab aap ki zaroorat ke qareeb hota hai.

### Kamzor Prompt aur Mazboot Prompt ka Muqabla

**Kamzor prompt:**

> Python ke bare mein batao.

Yeh prompt bohat mubham (unclear) hai. AI ko nahi pata ke aap kis level ke hain, kitni tafseel chahiye, aur kis zabaan mein.

**Mazboot prompt:**

> Aap ek Python teacher hain jo beginners ko parhata hai. Mere students CIT course ke pehle level mein hain aur unhein programming ka koi tajurba nahi. Python ke for loop ko samjhayein. Jawab Roman Urdu mein dein, 3 aasaan misalon ke sath, aur aakhir mein 3 practice sawal dein. Jawab 300 lafz se kam rakhein.

### Prompt ko Behtar Banane ke Mazeed Tareeqay

1. **Misal dein.** Agar aap ko khaas style chahiye to ek chhoti si misal de dein.
2. **Pabandiyan (constraints) batayein.** Jaise lafzon ki hadd, aasaan zabaan, ya kaun si cheezein shamil na hon.
3. **Seedhe sawal ko tukron mein baantein.** Bara kaam ek prompt mein dene ke bajaye marahil war karein.
4. **AI se sawal poochne ko kahein.** Jaise: “Jawab dene se pehle agar kuch wazahat chahiye to mujh se poochein.”
5. **Dobara behtar karein (iterate).** Pehla jawab pasand na aaye to follow-up dein: “Isay aur mukhtasar karein” ya “Aur aasaan misal dein.”

### Prompt ka Aasaan Template

Students ko yeh template yaad karwa dein:

> Aap ek \[Role\] hain. \[Context\]. Aap ka kaam hai \[Task\]. Jawab \[Format\] mein dein.

**Zaroori nuqta:** Prompt ek dafa mein perfect nahi hota. Pehle jawab ko ek shuruati khaka samjhein, aur follow-up se usay behtar banayein.

## Part 7: Research, Fact-Checking aur Zimmedaraana Istemal

AI research mein bohat madadgar hai, lekin us ka har jawab durust nahi hota. Is hissay ka maqsad students ko yeh sikhana hai ke AI se kaam kaise lena hai aur uske jawab par bharosa karne se pehle usay kaise parkhna hai.

**Bunyadi usool:** AI ko **research assistant** samjhein, **final authority** nahi.

### AI Research mein Kahan Madad Karti Hai?

- Kisi topic ka aam jaiza (overview) lena.
- Search ke liye keywords aur sawal nikalna.
- Lambay text ki summary banana.
- Mukhtalif nuqta-e-nazar ka muqabla karna.
- Report ya presentation ka khaka (outline) banana.

**In kaamon mein AI par aankh band kar ke bharosa na karein:** statistics aur figures, tareekhein, iqtebasaat (quotes), kitabon ya research papers ke hawalay, aur qanooni, tibbi ya maali maloomat.

### AI ki Hadood (Limits)

| Masla | Matlab | Aasaan Misaal | Bachao |
| --- | --- | --- | --- |
| **Hallucination** | AI confidence se ghalat ya jhoot par mabni maloomat de deti hai | Aisi kitab ya research paper ka hawala jo mojood hi nahi | Har hawala khud search kar ke tasdeeq karein |
| **Knowledge cutoff** | Model ko training ke baad ki baatein nahi pata | Naye qanoon ya taaza khabar | Web search wale mode ka istemal karein aur sources kholein |
| **Bias** | Training data ke taassubat jawab mein aa sakte hain | Kisi pesha ya qaum ke bare mein ek taraf rai | Sawal ko mukhtalif tareeqon se poochein aur doosray sources dekhein |
| **Zyada aitemaad** | Sahi aur ghalat jawab ek hi andaz mein diye jate hain | Ghalat figure bhi saaf aur pur-aitemaad lehjay mein | Lehjay se nahi, saboot se faisla karein |
| **Privacy** | Aap ka diya hua data kisi service par save ho sakta hai | CNIC, password ya zaati tasaveer paste karna | Hassas data kabhi na dein |

### AI ke Jawab ki Tasdeeq: 5 Qadam

1. **Daawe alag karein.** Jawab mein se numbers, tareekhein, naam aur iqtebasaat nikaalein.
2. **Source maangein.** AI se hawala maangein, lekin yaad rakhein ke link ya hawala khud kholna zaroori hai, kyunke AI ghalat link bhi de sakti hai.
3. **Doosray zariye se muqabla karein.** Ek aur AI tool aur ek bharosay-mand source (official website, mustanad khabar, research paper) se match karein.
4. **Tareekh dekhein.** Maloomat purani to nahi?
5. **Shak wali baat hata dein.** Jis daawe ki tasdeeq na ho sake, usay apne kaam mein shamil na karein.

*Diagram: AI ka jawab tasdeeq ke baad hi kaam mein aata hai (Tasdeeq ka flow · 3 steps, 1 faisla)*

Jo daawa tasdeeq ho jaye wohi aage jata hai; baqi ko hata diya jata hai ya AI se dobara poochha jata hai.

### Zimmedaraana Istemal (Responsible Use)

- **Imaandari:** AI ka likha hua apne naam se bina batay jama na karwayein. Jahan ustaad ya idarah AI ke istemal ki ijazat deta hai, wahan batayein ke aap ne AI istemal ki.
- **Seekhna pehle:** AI ko apni jagah sochne ke liye nahi, sochne mein madad ke liye istemal karein.
- **Privacy:** Doosron ka zaati data un ki ijazat ke baghair AI mein na dalein.
- **Sachai:** Jhooti khabar, fake tasaveer ya deepfake na banayein aur na phailayein.
- **Antim zimmedari insaan ki hai.** Agar AI ka diya hua jawab ghalat nikla, to us ka nuqsan AI nahi, aap uthate hain.

## Part 8: Hands-On Activity, Practice Questions aur Khulasa

### Hands-On Activity: Do AI Tools se Research Karein, Muqabla Karein aur Tasdeeq Karein

**Maqsad:** Students ek hi topic par do AI tools se research karwayein, jawabat ka muqabla karein aur unke daawon ki khud tasdeeq karein.

**Mudat:** Taqreeban 40 se 45 minute. **Group size:** 2 se 3 students.

**Marahil:**

1. **Topic chunein.** Aisa topic jis ke bare mein students ko thori jaankari ho, jaise “Pakistan mein solar energy ka istemal” ya “Freelancing se kamai ke tareeqay”.
2. **Prompt likhein.** Role, Context, Task aur Format wala prompt banayein.
3. **Do tools par chalayein.** Wohi prompt do mukhtalif AI tools (maslan ChatGPT aur Claude, ya Gemini) ko dein.
4. **Jawabat ka muqabla karein.** Neeche di gayi table bharein.
5. **Tasdeeq karein.** Har tool ke jawab se 3 daawe chunein (number, tareekh ya naam) aur kisi bharosay-mand source se check karein. Har daawe ko “Sahi”, “Ghalat” ya “Tasdeeq na ho saki” likhein.
6. **Nateeja likhein.** 4 se 5 jumlon mein bataein ke kaun sa tool is kaam ke liye behtar raha aur kyun.

**Muqabla table (students ke liye):**

| Pehlu | Tool 1 | Tool 2 |
| --- | --- | --- |
| Tool ka naam |  |  |
| Jawab ki wazahat (1 se 5) |  |  |
| Tafseel aur gehrai (1 se 5) |  |  |
| Kya sources diye? |  |  |
| Kya koi ghalti ya shak wali baat mili? |  |  |
| Kya koi bias ya ek-tarfa rai nazar aayi? |  |  |
| Zabaan aur andaz kaisa tha? |  |  |

**Tasdeeq table (students ke liye):**

| Daawa | Kis tool ne kaha | Kahan se check kiya | Nateeja |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

**Ustaad ke liye nigrani ka nuqta:** Group ghoomte hue dekhein ke students sirf jawab copy to nahi kar rahe. Un se poochein: “Yeh daawa aap ne kahan se check kiya?”

### Mashq ke Sawal (Aasaan)

| # | Sawal | Mukhtasar Jawab |
| --- | --- | --- |
| 1 | AI ko apne alfaaz mein define karein. | Aisa software jo data se seekh kar insaan jaisay kaam karta hai. |
| 2 | AI, ML aur Deep Learning mein kya rishta hai? | AI sab se bara, ML us ke andar, aur Deep Learning ML ke andar hai. |
| 3 | LLM ka bunyadi kaam kya hai? | Agla token predict karna. |
| 4 | Token kya hota hai? | Text ka chhota tukra jise model process karta hai. |
| 5 | Tokenization se kya muraad hai? | Text ko tokens aur un ke numbers mein todna. |
| 6 | Context window kya hai? | Woh hadd jitne tokens model ek waqt mein dekh sakta hai. |
| 7 | Prompt ke 4 hissay kaun se hain? | Role, Context, Task, Format. |
| 8 | Hallucination kya hoti hai? | AI ka confidently ghalat ya banawati jawab dena. |
| 9 | AI ke jawab ki tasdeeq kyun zaroori hai? | Kyunke AI ghalti kar sakti hai aur zimmedari insaan ki hoti hai. |
| 10 | Ek se zyada AI tools kyun aazmana chahiye? | Taa ke jawabat ka muqabla ho aur behtar tool chuna ja sake. |

### Lecture ka Khulasa

- AI woh software hai jo data se seekh kar kaam karti hai. Aaj ki AI Narrow AI hai.
- AI, ML, Deep Learning aur Generative AI ek doosre ke andar aane wale daaire hain.
- LLM agla token predict kar ke poora jawab banata hai. Woh database nahi hai.
- Token text ka chhota tukra hai, aur tokenization text ko tokens mein todne ka amal hai.
- Context window model ki working memory ki hadd hai, aur is mein sawal aur jawab dono shamil hotay hain.
- Kaam ke mutabiq tool chunein aur ek se zyada tools aazmayein.
- Acha prompt Role, Context, Task aur Format par mushtamil hota hai.
- AI ke jawab ki hamesha tasdeeq karein aur zimmedari se istemal karein.

### Ghar ka Kaam (Homework)

Ek aisa topic chunein jo aap ke shobay ya shauq se mutaaliq ho. Role, Context, Task aur Format wala prompt likh kar do AI tools se jawab lein, 3 daawon ki tasdeeq karein, aur ek safha ka mukhtasar report likhein.
