# calendar

Komponenta, která slouží k vykreslení kalendáře.

<h2>Jak to funguje</h2>

Před samotným vykreslením formuláře je potřeba vygenerovat kalendářová data. Tato data
jsou pouhé buňky (objekty implementující rozhraní 
<a href="https://github.com/blitzik/calendar/tree/master/entities">blitzik\Calendar\ICell</a>), které budou 
poté vykreslovány do tabulky v šabloně.
Aby generátor (objekt implementující 
<a href="https://github.com/blitzik/calendar/tree/master/calendar%20generator">blitzik\Calendar\ICalendarGenerator</a>) fungoval 
a měl podle čeho generovat tyto buňky, je potřeba mu předat
továrnu (objekt implementující 
rozhraní <a href="https://github.com/blitzik/calendar/tree/master/calendar%20generator/cell%20factories">blitzik\Calendar\ICellFactory</a>)
na tvoření těchto buněk.
Tyto buňky zároveň slouží jako továrny 
na dny (objekt implementující rozhraní <a href="https://github.com/blitzik/calendar/tree/master/entities">blitzik\Calendar\IDay</a>).

Komponenta v základu již obsahuje implementaci generátoru, dvě továrny na buňky (pro vertikální a horizontální kalendář), buňky a 
nakonec i den.

S tímto základem lze vytvořit kalendář, který:

- zobrazí týdny horizontálně nebo vertikálně (stačí vyměnit továrnu v generátoru)
- u továrny lze nastavit, jakým dnem v týdnu má kalendář začínat
(defaultní je neděle, protože v základu je kalendář anglický, ale lze nastavit jakýkoliv den)
- pokud Vám nevyhovuje anglická verze kalendáře a víte, že budete používat pouze jeden jazyk, 
lze nastavit pomocí dvou metod do kalendáře dny v týdnu a měsíce (tohle je rozebráno více dále v textu)
- pokud má být kalendář vícejazyčný, stačí mu nastavit translátor (např. <a href="https://github.com/Kdyby/Translation">Kdyby\Translation</a>).
Kalendář obsahuje <a href="https://github.com/blitzik/calendar/tree/master/locales">základní překlady</a> v NEONu pro CZ a SK. Ve stejné stylu lze vytvořit další.


<h2>Práce s kalendářem</h2>

Vytvoření základní fungující komponenty je velice jednoduché.
Tento kód vytvoří horizontální kalendář zobrazující aktuální měsíc a rok s šipkami pro posun měsíců.

```php
protected function createComponentCalendar()
{
  $cal = new Calendar();
  
  // zkrátí názvy dnů v týdnu na 2 znaky
  $cal->truncateDaysLabelsTo(2);
}
```
Po troše stylování může vypadat například následovně <br>
<img src="http://alestichava.cz/calendar/calendar1.png" width="150">
<img src="http://alestichava.cz/calendar/calendar2.png" width="150">

Kalendář lze vykreslit i vertikálně.

```php
protected function createComponentCalendar()
{
  $cal = new Calendar();
  $cal->setCalendarGenerator(
    new CalendarGenerator(new VerticalCalendarCellFactory())
  );
  
  $cal->truncateDaysLabelsTo(2);
}
```

Opět po troše stylování může vypadat následovně <br>
<img src="http://alestichava.cz/calendar/calendar2-h.png" width="150">

Lze nastavit, aby kalendář začínal jakýmkoliv dnem v týdnu

```php
protected function createComponentCalendar()
{
  $cal = new Calendar();
  $cal->setCalendarGenerator(
    new CalendarGenerator(new HorizontalCalendarCellFactory(Calendar::WEDNESDAY))
  );
  
  $cal->truncateDaysLabelsTo(2);
}
```

<img src="http://alestichava.cz/calendar/calendar-anyday.png" width="150">
