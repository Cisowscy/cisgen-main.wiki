# 1) Przygotowania środowiska IDE

## 1.1) Instalcacja IDE programistycznego
![](./src/wiki.IDE.png)
Tu nie ma jednego zdania który pakiet jest dobry a który zły, istnieje bezliku programów, a każdy daje nieco inne możliwości. Oto moja propozycja..

### 1.1.1) (darmowe)  Microsoft Visual Studio Code Insiders & Atom Beta
![](./src/wiki.IDE.ATOM-VSCODE.png)
Oba te edytory zostały napisane w **JavaScript** przy wykorzystaniu biblioteki **Electron.Atom.io** (Electron wykorzystuje silnik kodu z **Google V8** a także **Google Chromium** i  ekosystem **node.js**) ich główną zaletą jest to że posiadają ogromną ilość pakietów rozszeżających, *Atom* posiada ich więcej, ale jest trudniejszy w obsłudze, jego GUI jest skromniejsze, natomiast **Visula Code** posiada ciekawą funkcję przy edycji plików **package.json** podpowiada obecną wersje dołaczanych w zależnościach bibliotek. Dodatkową cechą ułatwiającą pracę jest możliwość łatwego śledzenia lokalnych ścieżek do plików powiazanych. **Atom** oferuje takze ciekawe nażędzie szukania danej cześci kodu lubfrazy we wszystkich plikach znajdójących się w roboczym folderze/repozytorium. Na kożyść VS Code, przemawia także dostępność rozszeżeń umożliwiających podgląd kodu html, php, i md, oraz środowisko powiązane z githubem umożliwiające przejżyste śledzenie zmian w plikach. Oba te programy także są wyposażone w tryb narzędzi **Dev**, dobrze znany z Google Chrome. Zaletą Atoma natomiast jest większa możliwość konfiguracji projektaci w zasadzie jej w żaden sposób nie ograniczają :) 


### 1.1.2) (płatne subskrypcje)  Adobe Dreamweaver 2017 & WebStorm 2016.3 - JetBrains
![](./src/wiki.IDE.ADOBE-JETBRAINS.png)
- Dreamweaver posiada wiele dodatków pomagających pracować nad designem strony, w zasadzie z jego zalet potrafię tylko wymienić narzędzie **Extract** umożliwiające tworzyć szablon strony html z wcześniej opracowanej kompozycji w **Photoshop**-ie, i może jeszcze sposób prezentowania okienka **zasobów** projektu, gdzie wszystko zostało podzielone na *grafiki*, *kolory*, *adresy URL*, *multimedia*, *skrypty*, *szablony* i *bibliotekę*.. i wygodną współpracę z bootstrap ..ale tu się kończą zalety i zaczyna sznur wad choćby brak możliwości dodawania pluginów choćby do Angulara czy Node.js :( .. i może ostatnia zaleta - **jest po polsku**
- Zupełnie inaczej jest z WebStorm który ma ogromną ilość udogodnień pod kątęm JavaScripts choćby wsparcie dla Angular2 i Node.js i szereg innych 

### 1.1.3) (darmowe) Microsoft Visual Studio  2017 Community Release Candidate (+ Blend)
![](./src/wiki.IDE.MSVSC.png)
Główną zaletą jest to że jest po polsku i darmowe oraz posiada własne narzędzie do projektowania interfejsu użytkownika opracowane **Blend**; a także szereg udogodnień serverowych i możliwość kompilowania dla Windows. jednakże interfejs i działanie jak dla mnie nie jest do końca zrozumiałe i przejżyste - pełno róznych udziwnień .. 
* * *
## 1.2) Instalacja Konsoli
Choć niedawno Microsof w najnowszej wersji swegoż systemu powprowadzał kika nowości w sprawie konsol, to jednak w dalszym ciągu, alternatywne rozwiązania są lepsze. Obecnie gdy to pisałem używałem **Windows 10 Pro Insider Preview Build 14986** który jako domyślną konsolę używa PowerShell, a także Bash z subsystemu Ubuntu 16.04.
### Hyper / cmder / ConEmu
![](./src/wiki.CMD.png)
Wszystkie 3 pozwalają uruchomić kilka osobnych procesów w zakładkach i różnych środowisk, z tym że **Hyper** posiada w zasadzie nie ograniczone możliwości można w nim edytować i wyświetlać pliki i stron - został napisany w JavaScript przy wykorzystaniu biblioteki Electron. Natomiast **Cmder** bazuje na kodzie ConEmu, z tymże **ConEmu** ma więcej możliwości edycji, ale jest tylko emulatorem różnych konsoli, tym czasem Cmder, jest osobną konsolą zajmuje 4mb i nie wymaga instalacji.
* * *
## 1.3) Instalacja Środowiska kontroli wersji

### 1.3.1) Git SCM i GitHub
![](./src/wiki.GIT.png)
Podstawowym programem wymagaym do prawidłowego działania środowiska **Git** jest **Gitt for windows** i na jego stronie jest też pełna polskojęzyncza dokumentacja, dodatkowo pracę z humurą może ułatwić oficjalny program deskoptowy **GitHub** aczkolwiek dużo wygodniejsze są programy firm trzecich.. 
### 1.3.2) Cycligent Git Tool / SourceTree / GitKraken
![](./src/wiki.GIT2.png)
Największą inuicję kontroli treści zapewnia **Cycligent Git Tool** prezentując interaktywny-diagram życia wersji, aczkolwiek niezauważyłem w nim schematu życia całego całego projektu wraz ze wszystkim rozgałesiami w tej kwesti na 2 miejscu jest **GitKrake** który posiada takie drzewko i pozwala na dynamiczną obsługę poprzez przeciąganie elementów w odpowiednie miejsca, egzekwo wraz z nim jest statyczny **SourceTree** kturego zaletą względem GitKrakena jest większa ilość opcji i łatwość do przełączania do konsoli.
### 1.3.3) Markdown **`.md`** - Haroopad
![](./src/wiki.MD.png)
Niedzownym elementem kożystania z GitHuba jest konieczność tworzenia wszystkich domuentacji w plikach o rozszerzeniu **`.md`** wprawdzie już pokazałem że **VS Code** także sobie z tym radzi, aczkolwiek zaletą tego lekkiego programu **Haroopad** jest przyjemna ściągawka interaktywnego użytku, wszystkich elmentów.
* * *
## 1.4) NODE.JS 
To środowisko uruchomieniowe zaprojektowane do tworzenia wysoce skalowalnych **aplikacji internetowych**, szczególnie **serwerów www** napisanych w języku **JavaScript**. Umożliwia tworzenie aplikacji sterowanych zdarzeniami wykorzystujących asynchroniczny system wejścia-wyjścia. Jest aplikacją open source. Składa się z silnika **V8** (stworzonego przez **Google**), biblioteki **libUV** oraz kilku innych bibliotek. Został stworzony przez **Ryana Dahla** **na początku 2009 roku**, jego rozwój sponsorowany był przez firmę **Joyent**, w której pracował.
![](./src/wiki.NODE.png)

* * *
# 2) Przygotowanie Środowiska Bazy danych
## 2.1) ArangoDB3-3.1.6-1_win64
![](./src/wiki.ARANGDB.png)
**Choć nie najwygodniej, najlepiej jest pobrać paczkę [zip z ArangoDB3-3.1.6-1_win64](https://www.arangodb.com/download/windows/) umożliwi to utworzenie przenośnego (portable) środowiska bazy danych**
#### Struktura po rozpakowaniu archiwum
![](./src/wiki.ARANGDB-struktura.png)
Zwróciłem uwagę na 3 lokalizacje **`.\var\`**, **`.\etc\`** oraz **`.\usr\bin\`** 1 znich będzie zawierał docelową bazę , 2 zawiera konfigurację arango [tu znajduje się Domumnetacja konfiguracji](https://docs.arangodb.com/Manual/Administration/Configuration/) a także w każdym z plików konfiguracyjnych, oraz 3 aplikacje uruchumieniowe.

> Poniej przykład domyślnej konfiguracji głównej aplikacji `arangod.conf` -  można zmienić np (np. położenie plików bazy danych, porty do wiązania i tak dalej)
> ```conf
> [database] 
> directory = @ROOTDIR@/var/lib/arangodb3 
> [server] 
> endpoint = tcp://127.0.0.1:8529
> authentication = true
> statistics = true
> [scheduler]
> [javascript]
> startup-directory = @ROOTDIR@/usr/share/arangodb3/js
> app-path = @ROOTDIR@/var/lib/arangodb3-apps
> [foxx]
> [log]
> level = info
> [cluster]
> ```

Należy się także upwnić czy po rozpakowaniu istnieją tzw katalogi życia aplikacji "Runtime" `arangod` opiera sie na ich istnieiu 
aby je utworzyć przechodzimy do głównego katalogu ArangoDB i z konsoli wpisujemy
```
> mkdir var\lib\arangodb3
> mkdir var\lib\arangodb3-apps

```
Aby uruchomić  `>bin\arangod` to trochę może zająć czasu aby załadować wszystkie bazy danych, obiekty i aplikacje oraz środowsisko bootstrap JavaScript i wiele innych modułów kiedy to będzie gotowe konsola nas powiadomi `INFO ArangoDB (version ... [windows]) is ready for business. Have fun!` teraz można [otworzyć server http://127.0.0.1:8529/](http://127.0.0.1:8529/)

Istniej też możliwość zainstalować arangod jako usługi aby można go uruchamiać z CMD shell (to wymaga uprawnień administrotora)
Najpierw tzeba przyznać prawa `>icacls var /grant SYSTEM:F /t` a następnie zainstalować usługę `>bin\arangod --install-service` teraz w usługach mamy nowy wpis **ArangoDB - the multi-purpose database** można go uruchomić z usług albo z konsoli `>NET START ArangoDB`
