# calendar

Komponenta, která slouží k vykreslení kalendáře. <a href="http://calendardemo.alestichava.cz/">Demo kalendář</a>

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
- je ajaxový, stačí využít <a href="https://addons.nette.org/vojtech-dobes/nette-ajax-js">addonu nette.ajax.js</a>

<h2>Práce s kalendářem</h2>

<h3>Základ</h3>
Vytvoření základní fungující komponenty je velice jednoduché.
Tento kód vytvoří horizontální kalendář zobrazující aktuální měsíc a rok s šipkami pro posun měsíců.

```php
protected function createComponentCalendar()
{
  $cal = new Calendar();
  
  // zkrátí názvy dnů v týdnu na 2 znaky
  $cal->truncateDaysLabelsTo(2);

  return $cal;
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

  return $cal;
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

  return $cal;
}
```

<img src="http://alestichava.cz/calendar/calendar-anyday.png" width="150">


Lze aktivovat i výběr měsíců a let v kalendáři pro rychlejší výběr data.
(Lze <a href="http://calendardemo.alestichava.cz/">vidět v demu</a>. Klikněte si v kalendáři nahoře na měsíc nebo rok).

V základu se generují &lt;ul> seznamy měsíců a let, nicméně bloky si jde nadefinovat vlastní, takže se měsíce a roky dají generovat jakkoliv včetně změn CSS tříd.

```php
protected function createComponentCalendar()
{
  $cal = new Calendar();
  
  $cal->truncateDaysLabelsTo(2);
  $cal->enableSelections();

  return $cal;
}
```

<h3>Překlady</h3>

Pokud budeme potřebovat kalendář česky, začínající pondělím a víme, že další jazyky zatím přidávat nebudeme,
tak se obejdeme bez translátoru a překlad nastavíme takto

```php
protected function createComponentCalendar()
{
  $cal = new Calendar();
  $cal->setCalendarGenerator(
    new CalendarGenerator(new HorizontalCalendarCellFactory(Calendar::MONDAY))
  );

  // zde pozor na klíče pole, dny v týdnu musí jít v tomto pořadí
  $cal->setWeekDaysLabels([
    'Neděle', 'Pondělí', 'Úterý', 'Středa', 'Čtvrtek', 'Pátek', 'Sobota'
  ]);

  // zde pozor na klíče pole, měsíce musí jít v tomto pořadí
  $cal->setMonths([
    'Leden', 'Únor', 'Březen', 'Duben', 'Květen', 'Červen',
    'Červenec', 'Srpen', 'Září', 'Říjen', 'Listopad', 'Prosinec'
  ]);
  
  $cal->truncateDaysLabelsTo(2);

  return $cal;
}
```

<img src="http://alestichava.cz/calendar/calendar-cz.png" width="150">

Nebo využijeme translátor. Pokud použijete <a href="https://github.com/Kdyby/Translation">Kdyby\Translation</a>, tak
si ho nastavte podle dokumentace(kterou si určitě projděte), co je u rozšíření a pak pokračujte dále.

Vytvořte ve složce **app** ve Vašem projektu složku **lang**. Z komponenty ze složky **locales** nakopírujte všechny neon soubory do nově vytvořené složky **lang**.

Presenter může vypadat následovně
```php
class YourAwesomePresenter extends Nette\Application\UI\Presenter
{
  /**
   * @var Translator
   * @inject
   */
  public $translator;

  /** @persistent */
  public $locale;
  
  protected function createComponentCalendar()
  {
    $cal = new Calendar();
    $cal->setCalendarGenerator(
        new CalendarGenerator(new HorizontalCalendarCellFactory(Calendar::MONDAY))
    );

    $cal->truncateDaysLabelsTo(2);

    $cal->setTranslator($this->translator->domain('calendar'));

    return $cal;
  }
}
```

Tady se vrátím k onomu překladu pomocí metod *setWeekDaysLabels* a *setMonths*. Pokud si nastavíte překlady těmito metodami, zároveň změníte "klíče" podle kterých se překládá. Pokud používáte translátor, nepoužívejte tyto metody a naopak. (Ledaže byste chtěli změnit klíče podle kterých se překládá v NEON souborech)

V NEON souborech je vždy klíč "anglický název":"přeložený název" např. sunday:neděle; Pokud změníte hodnotu pole v Calendar komponentě (např. $weekDays[0] je sunday), tak bude i překladač hledat překlad podle tohoto nového názvu.


<h3>Práce s templaty</h3>

Komponenta má základní šablonu a do této šablony se vkládá 8 bloků:
<table>
<tr><th>název bloku</th><th>typ</th><th>popis</th></tr>
<tr><td>cal-top</td>
<td>nepovinný</td>
<td>blok, který se vykresluje nad kalendářem</td></tr>

<tr><td>cal-table-top</td>
<td>nepovinný</td>
<td>blok, který se vykresluje hned za otevírací značkou &lt;table class="calendar"></td></tr>

<tr><td>cal-month-selection</td>
<td>povinný</td>
<td>blok, do kterého se generuje seznam měsíců pro výběr</td></tr>

<tr><td>cal-year-selection</td>
<td>povinný</td>
<td>blok, do kterého se generuje seznam let pro výběr</td></tr>

<tr><td>cal-th</td>
<td>povinný</td>
<td>blok, ve kterém se nachází &lt;th> značka s buňkou reprezentující název dne v týdnu</td></tr>

<tr><td>cal-week-day</td>
<td>povinný</td>
<td>blok, který obsahuje &lt;td>&lt;/td> s vlastní logikou vykreslení</td></tr>

<tr><td>cal-table-bottom</td>
<td>nepovinný</td>
<td>blok, který se vykresluje před ukončovací značkou tabulky</td></tr>

<tr><td>cal-bottom</td>
<td>nepovinný</td>
<td>blok, který se vykresluje na samém konci pod tabulkou kalendáře</td></tr>
</table>

V základu jsou tyto bloky již nadefinovány, ale lze vytvořit latte šablonu, která je nahradí, takže
obsahem buňky může být cokoliv. (Vlastní stylování, lze například zobrazit jen dny v aktuálním měsící a dny z měsíce předchozího a následujícího nezobrazovat apod.)

```php
protected function createComponentCalendar()
{
  $cal = new Calendar();
  $cal->setCalendarGenerator(
    new CalendarGenerator(new HorizontalCalendarCellFactory(Calendar::MONDAY))
  );
  
  $cal->truncateDaysLabelsTo(2);

  // Vycházejte z calendarBlocks.latte souboru, který je v základu komponenty
  $cal->setCalendarBlocksTemplate(__DIR . '/path/to/new/template/with/blocks.latte');

  return $cal;
}
```

<h4>Základní šablona obsahuje tyto CSS třídy</h4>

<ul>
    <li><b>calendar-control</b> - div s touto třídou obaluje celou komponentu
    <ul>
        <li><b>calendar</b> - tabulka s touto třídou pro samotný kalendář
        <ul>
            <li><b>cal-controls</b> - caption tabulky který obsahuje navigační prvky
            <ul>
                <li><b>cal-prev-month</b> - odkaz (tag a)</li>
                <li><b>cal-next-month</b> - odkaz (tag a)</li>
                <li><b>cal-month-label</b> - *span* s měsícem a rokem</li>
            </ul>
            </li>

            <li><b>months-selection</b> - &lt;td> buňka obsahující měsíce
            <ul>
                <li><b>months-list</b> - &lt;ul> seznam, kde každý item obsahuje název jednoho měsíce
                <ul>
                    <li><b>current-month</b> - aktuální měsíc je označen touto třídou</li>
                </ul>
                </li>
            </ul>
            </li>

            <li><b>years-selection</b> - &lt;td> buňka obsahující měsíce
            <ul>
                <li><b>years-list</b> - &lt;ul> seznam, kde každý item obsahuje název jednoho měsíce
                <ul>
                    <li><b>current-year</b> - aktuální měsíc je označen touto třídou</li>
                </ul>
                </li>
            </ul>
            </li>

            <li><b>currentDay</b> - třída pro aktuální den</li>
            <li><b>prev-month-day</b> - třída pro dny předcházejícího měsíce</li>
            <li><b>next-month-day</b> - třída pro dny následujícího měsíce</li>
        </ul>
        </li>
    </ul>
</ul>


Tím, že můžete vyměnit šablonu s bloky, si můžete nadefinovat vlastní CSS třídy.


<h4>Proměnné šablony</h4>

Na proměnné mrkněte do render metody komponenty a na použití si projděte šablony. Těch proměnných je málo a šablony jsou velice jednnoduché, takže by s pochopením neměl být problém.

Ve zkratce:

<table>

<tr><th>proměnná</th><th>typ</th><th>popis</th></tr>

<tr><td>$month</td>
<td>int</td>
<td>číslo aktuálně zobrazovaného měsíce</td></tr>

<tr><td>$year</td>
<td>int</td>
<td>číslo aktuálně zobrazovaného roku</td></tr>

<tr><td><a href="https://github.com/blitzik/calendar/blob/master/Calendar.php#L30">$calendarControls</a></td>
<td>array</td>
<td>pole odpovídající poli v tříde komponenty, mrkněte na obsah toho pole</td></tr>

<tr><td>$monthName</td>
<td>string</td>
<td>obsahuje název měsíce, pokud jsou použity překlady, tato proměnná automaticky obsahuje překlad</td></tr>

<tr><td>$months</td>
<td>array</td>
<td>obsahuje názvy měsíců, pokud jsou použity překlady, tato proměnná automaticky obsahuje překlady těchto měsíců</td></tr>

</table>


A jedna proměnná, která se používá v blocích **cal-th** a **cal-week-day** => proměnná **$cell**

Proměnná *$cell* je objekt, který má metody:

<table>

<tr><th>metoda</th>
<th>vrací</th>
<th>popis</th>
</tr>

<tr><td>getYear()</td>
<td>int</td>
<td>číslo aktuálně zobrazovaného roku (může se lišit od roku, který má objekt blitzik\Calendar\IDay)</td>
</tr>

<tr><td>getMonth()</td>
<td>int</td>
<td>číslo aktuálně zobrazovného měsíce (může se lišit od měsíce, který má objekt blitzik\Calendar\IDay)</td>
</tr>

<tr><td>isForLabel()</td>
<td>bool</td>
<td>říká, jestli je buňka určena pro popisku</td>
</tr>

<tr><td>getLabel()</td>
<td>string|null</td>
<td>vrací popisku, pokud nějakou má, jinak NULL</td>
</tr>

<tr><td>getDay()</td>
<td>blitzik\Calendar\IDay</td>
<td>metoda vrací den (metoda vrací pokaždé stejný objekt, i když je volána vícekrát)</td>
</tr>

</table>


Metoda $cell->**getDay()** vrací objekt dne. Tento objekt obsahuje metody:

<table>

<tr><th>metoda</th><th>vrací</th><th>popis</th></tr>

<tr><td>isCurrentDay()</td>
<td>bool</td>
<td>zjistí, zda-li je aktuálním dnem</td>
</tr>

<tr><td>isFromCurrentlyDisplayedMonth()</td>
<td>bool</td>
<td>zjistí, zda-li je dnem z aktuálně zobrazovaného měsíce</td>
</tr>

<tr><td>isFromPreviousMonth()</td>
<td>bool</td>
<td>zjistí, zda-li je dnem z předchozího měsíce než je zobrazovaný měsíc</td>
</tr>

<tr><td>isFromNextMonth()</td>
<td>bool</td>
<td>zjistí, zda-li je dnem z následujícího měsíce než je zobrazovaný měsíc</td>
</tr>

<tr><td>getYear()</td>
<td>int</td>
<td>vrací číslo roku (může být z předcházejícího nebo nadcházejícího roku než je aktuálně zobrazovaný rok)</td>
</tr>

<tr><td>getMonth()</td>
<td>int</td>
<td>vrací číslo měsíce (může být z předcházejícího nebo nadcházejícího měsíce než je aktuálně zobrazovaný měsíc)</td>
</tr>

<tr><td>getDay()</td>
<td>int</td>
<td>vrací číslo dne (den může být z předcházejícího nebo nadcházejícího měsíce než je aktuálně zobrazovaný měsíc.)</td>
</tr>

<tr><td>getWeekDayNumber()</td>
<td>int (0 až 6)</td>
<td>vrací číslo reprezentující číslo dne v týdnu (0 -> neděle, 1 -> pondělí, 2 -> úterý atd.)</td>
</tr>

</table>


<h3>Příklady se šablonami</h3>

V základu jsou kromě dní aktuálně zobrazovaného měsíce zobrazeny i dny z předcházejícího a nadcházejícího měsíce.
Pokud chceme, aby kalendář zobrazoval pouze dny aktuálně zobrazovaného měsíce, dosáhneme toho následovně:

Zkopírujte si někam soubor <a href="https://github.com/blitzik/calendar/blob/master/calendarBlocks.latte">calendarBlocks.latte</a> a třeba ho i přejmenujte.

Tento soubor připojíme do komponenty
```php
protected function createComponentCalendar()
{
  $cal = new Calendar();

  $cal->truncateDaysLabelsTo(2);

  $comp->setCalendarBlocksTemplate(__DIR__ . '/path/to/your/blocksTemplate.latte');

  return $cal;
}
```

a v této šabloně se zaměříme na blok **cal-week-day**

```latte
{define cal-week-day}
    {var $day = $cell->getDay()}
    <td n:class="($day->isCurrent()) ? currentDay, ($day->getMonth() < $month) ? prev-month-day, ($day->getMonth() > $month) ? next-month-day">
        
        {* lze tu dělat víceméně cokoliv. Objekt Dne lze rozšířit o vlastní logiku a tu poté zde používat *}
        {if $day->isFromCurrentlyDisplayedMonth()}
            {$day}
        {else}
            &nbsp;
        {/if}
    </td>
{/define}
```

<img src="http://alestichava.cz/calendar/calendar-only-curr-days.png" width="150">

<h2>Pokročilejší práce</h2>

Komponenta je rozdělena na 2 části:
- generátor dat
- samotná komponenta, která slouží pouze jako vykreslovač

Generátor dat lze rozšířit o práci s databází, takže můžete dodatečně načítat například události, které poté přiřadíte ke konkrétnímu vygenerovanému dni (**blitzik\Calendar\Day**). Základní implementace objektu Dne je velice jednoduchá. Když si tento objekt podědíte, můžete mu přidat další funkčnost. Dále je nutné zajistit, aby tento vytvořený objekt byl generován objektem **blitzik\Calendar\Cell**. Opět podědíte a přetížíte metodu **createDay()**, která se stará o vytváření dne. 

Aby nám generátor generoval naši nově vytvořenou buňku, podědíme ještě jednu z továren na buňky. Pokud chcete vytvářet horizontální kalendář, podědíte si **blitzik\Calendar\HorizontalCalendarCellFactory**, pokud chcete vertikální kalendář, tak si podědíte **blitzik\Calendar\VerticalCalendarCellFactory**. V této nové továrně přetížíte metodu **createCell($row, $col)** a vpodstatě do ní napíšete to samé, co už tam je, jen změníte třídu generované buňky.

Poslední částí je úprava generátoru. Opět budeme dědit. Do generátoru si můžete vložit nějakou službu, která bude podle roku a měsíce načítat například události. Po vygenerování dat (nebo během, když si přetížíte metodu **generateCalendar($year, $month)** ) můžete ke každému dni přiřadit data vybraná z databáze.

Tímto je vpodstatě hotová první část. Princip je jednoduchý. Máme prostě generátor, který vužívá továrnu na generování buněk a každá buňka generuje konkrétní den v měsíci.

Nyní to v presenteru v továrně na komponentu stačí dát dohromady. Komponentě nastavíme ještě metodou **setCalendarBlocksTemplate()** vlastní šablonu s bloky (vycházíme ze základní šablony s bloky), kde bude vygenerovaný Den právě oním dnem, který jsme si definovali a bude tak obsahovat i veškerou další logiku, kterou jsme mu nadefinovali.

Pokud zamýšlíte složitější věci s kalendářem, lze podědit i samotnou komponentu.