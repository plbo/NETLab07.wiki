### Opis zadania
Klasa FileService:
* Zapis do pliku korzystając ze StreamWriter
* Odczyt z pliku korzystając ze StreamReader
Klasa XmlExamSerializer:
* Serializacja i Deserializacja klasy StudentGrade korzystając z XmlSerializer
* Serializacja i Deserializacja hierarchii klas wywiedzionych z Question i zawartych w kolekcji Question dla obiektu typu StudentGrade korzystając z XmlSerializer
Klasa JsonExamSerializer:
* Serializacja i Deserializacja klasy StudentGrade korzystając z JavaScriptSerializer
* Serializacja i Deserializacja klasy Exam korzystając z JavaScriptSerializer
 * Wymaga napisania dodatkowego konwertera QuestionConverter

### Operacje na strumieniu i słowo kluczowe „using”
* Klasa FileService
* Metoda WriteAllText:
 * Za pomocą instrukcji „using” należy:
  * Utworzyć obiekt klasy StreamWriter z parametrem „filename”
  * W ramach instrukcji „using” wywołać na utworzonym obiekcie metodę „Write” z parametrem o nazwie „ content”
* Metoda ReadAllText:
 * Utworzyć zmienną typu „string” do trzymania tymczasowej zawartości
 * Za pomocą instrukcji „using” należy:
  * Utworzyć obiekt klasy StreamReader z parametrem „filename”
  * W ramach instrukcji „using” wywołać na utworzonym obiekcie metodę „ReadToEnd”, a rezultat wykonania przypisać do w/w zmiennej
* Zwrócić zawartość w/w zmiennej

### Serializacja XML – prosty przykład serializacji
* Klasa: XmlExamSerializer
* Utworzyć pole typu XmlSerializer dla ocen egzaminacyjnch
* Pole XmlSerializer powinno być zainicjalizowane typem StudentGrade
* Metoda SerializeGrade:
 * Tworzy obiekt tymczasowy klasy StringBuilder i przypisuje go do zmiennej tymczasowej
 * Za pomocą instrukcji „using” należy:
    * Utworzyć obiekt klasy StringWriter z parametrem w/w obiektu
    * W ramach instrukcji „using” wywołać na utworzonym obiekcie metodę „Serialize” z parametrami:
      * Obiektu klasy StringWriter
      * Obiektem serializowanym „exam”
 * Zwrócić tekst zwarty w w/w obiekcie typu StringBuilder (metoda „ToString”)
* Metoda DeserializeGrade:
  * Tworzy obiekt tymczasowy klasy StudentGrade i przypisuje do niego null
  * Za pomocą instrukcji „using” należy:
     * Utworzyć obiekt klasy StringReader z argumentem tekstu wejściowego
     * W ramach instrukcji „using” wywołać na utworzonym obiekcie metodę „ Deserialize” z parametrem obiektu klasy StringReader 
       * Rzutować typ zwracany do StudentGrade i przypisać do zmiennej tymczasowej	
       * Zwrócić zawartość zmiennej tymczasowej

### (De)serializacja XML – bardziej skomplikowany przykład serializacji
* Klasa: XmlExamSerializer
* Utworzyć pole typu XmlSerializer dla struktury 
* Pole XmlSerializer powinno być zainicjalizowane:
  * Typem Exam
  * Oraz tablicą typów wywiedzionych z Question (włącznie z typem Question, w sumie 5)
* Metody SerializeExam i DeserializeExam:
  * Mają strukturę analogiczną do tych dla ocen
  * Różnica to rzutowanie na inne typy

### JSON – Serializacja i deserializacja prostych typów danych
* Klasa: JsonExamSerializer
* Pole tylko do odczytu typu JavaScriptSerializer
* Pole jest zainicjalizowane w konstruktorze klasy
* Metoda SerializeGrade:
  * Wywołuje metodę Serialize na obiekcie typu JavaScriptSerializer z przekazanym argumentem jako parametrem
  * Zwraca rezultat wykonania
* Metoda DeserializeGrade
  * Wywołuje metodę Deserializena obiekcie typu JavaScriptSerializer z parametrem generycznym typu StudentGrade i z przekazanym argumentem tekstowym jako parametrem
  * Zwraca rezultat wykonania

### Konwerter własnych typów danych - definicja
* Klasa: QuestionConverter
* Metody „ Serialize” i „Deserialize” odpowiadają za przetwarzanie wszystkich obiektów z hierarchii typów wywiedzionych z typu Question do i z formatu JSON
* Ze względu na konieczność rozróżnienia danego typu należy wprowadzić dodatkową składową w formacie JSON o nazwie QuestionType
* W przypadku serializacji należy:
  * Sprawdzić jaki typ został przekazany jako argument
  * W wynikowym słowniku utrwalić:
    * Właściwy typ pytania (QuestionType)
    * Wszystkie składowe danego pytania
    * Zwrócić wynikowy słownik jako wynik metody
* W przypadku deserializacji należy:
  * Sprawdzić do jakiego typu należą przekazane dane (klucz QuestionType) z przekazanego słownika
  * Powołać obiekt właściwego typu
  * Odczytać wszystkie dane dla utworzonego typu z przekazanego słownika
  * Zwrócić utworzony obiekt
* Składowe pomocnicze:
  * Stałe dla nazw składowych (proszę nie używać literałów w kodzie)
  * Metoda GetListFromObject konwertuje przekazany obiekt listy we wskazanym typie generycznym

### Konwerter własnych typów danych - użycie
* Klasa: JsonExamSerializer
* Pole tylko do odczytu typu JavaScriptSerializer
* Pole jest zainicjalizowane w konstruktorze klasy
* Na obiekcie utrwalonym w/w polu wywoływana jest metoda: RegisterConverters z jedno-elementową tablicą, gdzie przekazany jest obiekt typu QuestionConverter
* Metoda SerializeExam :
  * Ma zawartość analogiczną do metody SerializeGrade
* Metoda DeserializeExam
  * Ma zawartość analogiczną do metody DeserializeGrade





