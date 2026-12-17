# Pattern Arena

**Deschide:** https://danciugaby.github.io/pattern-arena/

String matching interactiv, pe capitolul 19 („Algoritmi de String Matching”) din cursul *Programarea Algoritmilor*, ediția a doua (2026). Fiecare lecție parcurge algoritmul pas cu pas: alinierile căutării naive, tabela automatului finit, funcția prefix, căutarea KMP, ferestrele Rabin–Karp cu hash rulat, tabelul Levenshtein și stările automatului Levenshtein. Exemplele și codul C++ sunt cele din curs. Studenții pot ghici valorile înainte să apară, joacă trei jocuri de antrenament și adună XP. Interfața este în română.

*Interactive string matching lessons built on chapter 19 of the Algorithm Programming course book: naive search, DFA, prefix function, KMP, Rabin–Karp, Levenshtein distance and automaton, three practice games and XP levels. The interface is in Romanian.*

## Activități

| Activitate | Sursa | Tip |
|---|---|---|
| Căutarea naivă: T = ABABACABABA, P = ABABA | curs 19.2 | lecție |
| Automatul finit (DFA) pentru P = AABA, simulat pe AABAABAAABA | curs 19.3, exercițiile 8–9 | lecție |
| Funcția prefix π pentru ABABACA | curs 19.4–19.5 | lecție |
| Căutarea KMP: T = ABABABACABAC, P = ABABAC | curs 19.4–19.5 | lecție |
| Rabin–Karp cu hash rulat: T = GACGACGAC, P = ACG | curs 19.6 | lecție |
| Distanța Levenshtein: COART și CAR | curs 19.7 | lecție |
| Automatul Levenshtein: P = food, k = 2, se citește fod | curs 19.7 | lecție |
| Ghicește valoarea: 10 runde pe instanțe generate aleator | toate lecțiile | joc |
| Unde apare?: marchezi toate aparițiile, inclusiv cele suprapuse | naiv, KMP | joc |
| Potrivește: algoritmi ↔ idei, complexități, noțiuni ↔ definiții | tot capitolul | joc |

Fiecare lecție are și modul **Provocare**: valoarea se scrie înainte de a fi afișată.

**XP:** 20 pentru fiecare lecție terminată, recordul din fiecare joc și 1 XP pentru fiecare valoare ghicită în modul provocare (maximum 60). Progresul se păstrează în `localStorage`, în browserul fiecărui student.

## Cum funcționează

Tot site-ul este un singur fișier, `index.html`, fără dependențe în afară de fonturile Google. Listările C++ sunt incluse în pagină ca blocuri `<script type="text/plain" id="code-…">`. Codul pentru DFA și pentru automatul Levenshtein este scris separat, pe exemplele din curs; celelalte listări sunt din curs.
