# Po co?
Ogólnie chcemy żeby cały projekt dało się w miarę dobrze czytać. A kod czyta się dobrze jeżeli cały wygląda jak napisany przez jedną osobę. Dlatego wrzucam kilka zaleceń co do pisania kodu. Ale pamiętajcie, jeżeli coś wydaje wam się bardziej czytelne niż jak zrobicie to zgodnie z zasadami to zostawcie tak jak jest.

# Ogólne

Pamiętamy o sensownych nazwach zmiennych, klas, namespaców i metod. Tak żeby od razu było wiadomo jakie jest jej przeznaczenie.
W szczególności nazwy jednolitere jak:
```[C++]
auto a = newSocket();
```
Nie mają racji bytu (chyba, że `i, j, k` w pętli).

Nazwy metod powinny być czasownikami.
Nazwy zmiennych powinny być rzeczownikami.
Co więcej długość nazwy zmiennej powinna odpowiadać jej scopowi.
Czyli okej jest użycie zmiennej o nazwie `curr` w krótkiej pętli, ale nie jako pole klasy. Lepsze byłoby np. `currently_used_socket`.
Nazwy klas powinny określać rolę klasy np. `PacketBuilder` - jeżeli to ta klasa robi, albo `TCPSocket` - jeżeli tym ta klasa jest. Nazwy takie jak `Manager` nic nie mówią, staramy się ich unikać.
 
Grupujcie klasy i funckcje w namespacy jeżeli to grupowanie ma sens. Unikamy takiej sytuacji:
```
enum PackageType { ... }
enum PackageState { ... } 
```
Zamiast tego grupujemy
```
namespace Package {
    enum Type { ... }
    enum State { ... }
}
```
A najlepiej, jeżeli sa na tym jeszcze wykonywane jakieś operacje to 
```
class Package {
    enum Type { ... }
    enum State { ... }
}
```
