# bcc remarks

## <dos.h>

Dohvatanje i postavljanje prekidnih rutina u IVT,  
prekidna rutina ima potpis:
``` cpp
void interrupt (*)(...);
```

* `getvect`

* `setvect`

## Pristup registrima

Procesorskim registrima se moze pristupati kao C globalnim  
promenljivama, a ne samo iz asemblera na sledeci nacin:
`_REGISTAR`  
npr: `_SP`, `_SS`, `_BP`

## Thread-ovi

* Moguce je da niti ne rade, a da je fix za bug  
da se po zavrsetku niti doda `cout << flush;` ili `fflush(stdout);`

* `endl` ispisuje karakter za novi red i radi `flush` nad objektom  
nad kojim se poziva

* `printf("/* ... */\n")` ponekad (*verovatno* uvek) uradi flush

* `printf`, `cout`, `new`, `delete` i jos neke usluge nisu thread safe  
tj. potrebno je zabraniti promenu konteksta dok se data usluga  
ne izvrsi, tj. dok se ne vrati iz te funkcije

## bcc (kompajler)

* Ime fajla ne sme da bude duze od 8 karaktera,  
ne racunajuci ekstenziju fajla, ime klase moze biti  
proizvoljne duzine

* bcc *verovatno* kompajlira fajlove u leksikografskom poretku,  
pa ako postoje globalne inicijalizacije, one ce *verovatno* ici  
leksikografski po fajlovima, i normalno odozgo na dole unutar fajla

## bcc (C/C++)

### Globalne stvari

* `for (int i = 0; ...)` - `int i` je definisano u okruzujucem bloku

* `auto i = ...;` postoji (kompajlira se), ali ne radi kao u C++11 i novijim standardima, tj. meni nije prepoznavalo klasne tipove,  
vec je uglavnom pretpostavljalo `int`

* ne postoji koncept bacanja exception-a

* ne postoji `bool` tip

* ne postoji `nullptr`

* nisam siguran, ali verovatno ne postoji `override` kljucna rec

* nisam probao, ali verovatno ne postoje lambda funkcije

### class

* ne postoji koncept uniformne inicijalizacije:
``` cpp
class C {
    int x_;
public:
    C(int x) { this->x_ = x; }
};  
C instance1{5}; // not OK, compile time error
C instance2(5); // OK
```

* ne postoje inicijalizatori unutar klase, a van konstruktora, npr:
``` cpp
class C {
    int x = 5;  // not OK, compile time error
    int y;
public:
    C() : y(5) {}   // OK
};
```

* ne postoji mehanizam za vracanje ugnjezdenog tipa iz funkcije koja je  
definisana globalno, npr:  
``` cpp
class Outer {
    class Nested {
        // ...
    };
    Nested f1() { return Nested(); } // OK
    Nested f2(); // definition below
};  
Outer::Nested Outer::f2() // not OK, compile time error
{ return Outer::Nested(); }
```

### template

* ne moze se pisati `typename`, mora `class`
``` cpp
template<typename T> // not OK, compile time error
// ...
```
``` cpp
template<class T> // OK
// ...
```

* ne postoji koncept specijalizacije template-a
``` cpp
template<class T>
struct primary_template {};
template<>
struct explicit_specialization<void> {}; // not OK, compile time error
```

* ne postoji mogucnost postavljanja  
default vrednosti za template argumente
``` cpp
template<class T = int> // not OK, compile time error
// ...
```

* nemoguce je instancirati template tako da i argument template-a  
bude jos jedno instanciranje template-a, npr:
``` cpp
// not OK, compile time error
TemplateClass1<TemplateClass2<int>> variable;
```
