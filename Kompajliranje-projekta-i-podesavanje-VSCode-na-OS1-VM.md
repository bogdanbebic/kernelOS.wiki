# Kompajliranje projekta

## bcc

bcc se nalazi u folderu `C:\bc31\BIN` na virtuelnoj masini.

Unutar ovog foldera napraviti folder `vscode/` (ili kako god, imena su bitna unutar svih fajlova).

Folder `vscode/` treba da ima sledecu strukturu (struktura je prilagodjena kompajliranju iz komandne linije i razdvajanju fajlova po svom logickom smislu):
```
vscode/  
└──batch/  
|  |  cmp.bat  
|  |  cmpsw.txt  
|  |  dbg.bat  
|
└──h/  
└──lib/  
|  |  APPLICAT.LIB  
|  |  SCHEDULE.H  
|
└──output/  
└──src/  
```

U `h/` staviti sve header fajlove koji se include-uju unutar projekta.  
U `src/` staviti sve .cpp fajlove koji se nalaze unutar projekta  
(iskljucivo fajlove koje je potrebno kompajlirati).  
Folder `output/` ce sadrzati sve fajlove koji su rezultat kompajliranja
projekta - .obj fajlovi i .exe fajl.  

Sadrzaj fajla `cmp.bat`:
``` batch
@echo off
cd c:\bc31\bin
bcc +C:\bc31\BIN\vscode\batch\cmpsw.txt %1 APPLICAT.LIB
@echo on
```
Iz okruzenja koje pokrece `cmp.bat` treba proslediti kao prvi
argument sve .cpp fajlove koje treba kompajlirati  
(`C:\bc31\BIN\vscode\src\*` - dato u [odeljku o vscode](#visual-studio-code)).

Sadrzaj fajla `cmpsw.txt`:
```
-mh -y -v
-Ic:\bc31\include;C:\bc31\BIN\vscode\lib;C:\bc31\BIN\vscode\h
-Lc:\bc31\lib;C:\bc31\BIN\vscode\lib
-nC:\bc31\BIN\vscode\output
-evs_test.exe
```

Argumenti komadne linije iz `cmpsw.txt` koje cete mozda menjati
(objasnjenje svih ovih argumenata postoji i na [suetf objasnjenju za podesavanje notepad++](http://www.suetf.org/materijali/ir2os1/)):
* `-Iinclude_path1;include_path2` - podesava foldere
u kojima bcc trazi header fajlove   
(jedan od include_path-ova ce biti sistemski za bcc - `c:\bc31\include`)
* `-Llink_path1;link_path2` - podesava foldere u kojima
bcc trazi sve biblioteke koje koristi  
(jedan od link_path-ova ce biti sistemski za bcc - `c:\bc31\lib`)
* `-noutput_folder` - folder u koji ce bcc stavljati output kompajliranja  
(.obj fajlovi i .exe fajl)
* `-eexe_filename` - ime fajla koji se generise kao izlaz kompajliranja


Sadrzaj fajla `dbg.bat`:
``` batch
@echo off
cd c:\bc31\bin
td.exe -ctdconfig.td -sdC:\bc31\BIN\vscode\src C:\bc31\BIN\vscode\output\vs_test.exe
@echo on
```

## Visual Studio Code

Visual Studio Code moze da generise task-ove radi
lakseg pokretanja skripti i programa. Sadrzaj generisanog
tasks.json (u generisanom folderu .vscode/) treba promeniti
da ima sledeci sadrzaj:
``` json
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build",
            "type": "shell",
            "command": "C:\\bc31\\BIN\\vscode\\batch\\cmp.bat",
            "args": [
                "C:\\bc31\\BIN\\vscode\\src\\*"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": []
        },
        {
            "label": "Run",
            "type": "shell",
            "command": "C:\\bc31\\BIN\\vscode\\output\\vs_test.exe",
            "group": {
                "kind": "test",
                "isDefault": true
            }
        }
    ]
}
```

U Visual Studio Code se mogu podesiti precice na tastaturi za razne stvari,
mislim da je za build default ctrl+shift+B.

Visual Studio Code pokrece program unutar svoje embedded konzole,
meni je poonekad crash-ovao windows u blue screen of death, nisam siguran
da je to zbog vscode-a, ali bilo bi dobro da pokrecete program iz konzole.
