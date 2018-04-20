# Czy muszę to czytać?
W zasadzie skrócę tu na początku zasady czystego kodu i jeżeli uważasz, że dobrze je znasz to możesz je pominąć.
Potem jednak będzie o tym jak piszemy kod i to już wolałbym żeby każdy przeczytał i się stosował :) 

# Po co?
Ogólnie chcemy żeby cały projekt dało się w miarę dobrze czytać. A kod czyta się dobrze jeżeli cały wygląda jak napisany przez jedną osobę. Dlatego wrzucam kilka zaleceń co do pisania kodu. Ale pamiętajcie, jeżeli coś wydaje wam się bardziej czytelne niż jak zrobicie to zgodnie z zasadami to zostawcie tak jak jest.

# Ogólne
## Nazwy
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
Jeżeli klasa realizuje jakąś strukturę danych albo wzorzec projektowy, to nie ma co się wysilać na fancy nazwy typu `CarCreator` lepiej użyć nazwy wzorca `CarFactory`.

## Grupowanie logiczne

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

## Grupowanie wizualne
Porównajcie sobie
```
class Source {
public:
    void closeFile();

    bool eof() const;

    bool opened() const;

    char getChar();

    char getNextNonBlankChar();

    Source(std::string path);

    char getNextChar();

    ~Source();

    void ungetChar(char ch);

    std::uint32_t line() const;

    std::uint32_t inLinePosition() const;

private:
    std::fstream _file;
    bool _is_file_opened = false;
    std::uint32_t _file_line = 0;
    std::uint32_t _in_line_position = 0;
    char _last_read_ch = '\0';
};
```
```
class Source {
public:
    Source(std::string path);
    ~Source();

    void closeFile();

    char getChar();
    char getNextChar();
    char getNextNonBlankChar();

    void ungetChar(char ch);

    std::uint32_t line() const;
    std::uint32_t inLinePosition() const;

    bool eof() const;
    bool opened() const;
private:
    // File information
    std::fstream _file;
    bool _is_file_opened = false;

    // Reading information
    std::uint32_t _file_line = 0;
    std::uint32_t _in_line_position = 0;
    char _last_read_ch = '\0';
};
```
Grupujemy razem funkcje, które coś mają ze sobą wspólnego - między nimi brak odstepu. Odstęp oznacza kolejne grupowanie. Plus ustawiamy je w kolejności zależności lub złozoności. Np.
```
    char getChar();
    char getNextChar();
    char getNextNonBlankChar();
```
Jest zapisane w kolejności złożoności bo każda kolejna metoda rozszerza kolejną.

```
    std::fstream _file;
    bool _is_file_opened = false;
```
Jest zapisane w kolejności zależności, bo `_is_file_opened` jest zależny od `_file`.
Wybieramy to sortowanie, które uważamy, że ma większy sens. 