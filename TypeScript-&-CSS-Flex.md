## TypeScript

### Variablen

* Prefer-const-Regelung: Variablendeklaration nicht mit `let` oder `var`, sondern immer mit `const`, wenn die Variable sich nicht ändert. Sollte die Variable sich ändern, immer mit `let`, nicht mit `var`.

### Notationen

#### camelCase

* Funktionsnamen
* Variablennamen
* Feld-/Objektnamen
* Annotations (`@decorator`)
* Lokale Konstanten

#### PascalCase

* Klassennamen
* Interfacenamen
* Typennamen
* Globale Konstanten

```typescript
class TestClass implements TestInterface {
    @defineProp
    private _varName: VarType = varValue;

    public getVarName(): VarType {}
    public setVarName(newValue: VarType): void {}
}

interface TestInterface {
    readonly varName: VarType;
}

type VarType = string;

const varValue: VarType = 'Cai Klausen';

export const TestClassInstance = new TestClass();
```

### Typisierung

* Typisierung in **allen** Fällen
* Mixed Types vermeiden

### Geschweifte Klammern

* **Alles** in die Kopfzeile

```typescript
class TestClass implements TestInterface {
    function doSomething(variable: VarType) {
        if (variable) {
            // do something
        }
    }
}
```

### Umbrüche

#### Funktionsaufrufe

* Zur Übersichtlichkeit
* Je Funktions-/Propertyaufruf
* Punktoperator am Anfang der neuen Zeile
* Erstes Property auch in selber Zeile möglich

```typescript
getDataViaGraphQl
    .fetch(id, {
        variables: {
            id: id,
        }
    })
    .then((result) => {
        // do Something
    })
    .catch((error) => {
        // do Something
    });
```

#### Funktionsparameter

* Wenn die Parameterliste zu lang wird: Alle Parameter in je eine neue Zeile (Trailing Comma!)
* Closing Bracket, Return Type & öffnende geschweifte Klammer in **einer** Zeile unter den Parametern
* Schließende geschweifte Klammer in eigener Zeile am Ende

```typescript
public doSomething(
    di: ServiceLocator,
    state: DispoByDistrictState,
    filter: FilterValue,
): void {
}
```

#### React Components

* Verschachtelte, mehrzeilige Nodes in neue Zeile
* Wenn mehr als ein Property, dann für jedes Property eine neue Zeile
* Closing Tag immer in die Zeile des letzten Propterties
* Boolean-Prop: True kann ohne Wert übergeben werden

<table>
<tr>
<th>Beispiel 1</th>
<th>Beispiel 2</th>
</tr>
<tr>
<td>

```react
return (
    <Component
        propA={valueA}
        propB={valueB}
        children={(props) => (
        <Subcomponent {...props}/>
    )}/>
);
```
</td>
<td>

```react
return (
    <Component withLabel={false}>
        <Subcomponent
           boolValue
           propA={valueA}
           propB={valueB}/>
    <Component/>
);
```
</td>
</tr>
</table>

## CSS Flexbox <a name="flexbox"></a>

### Grundsätzliches <a name="general"></a>

* Vor Flex schwierig mit float und % Angaben
* Effizientere Methode zum:
   * Anordnen
   * Ausrichten
   * Verteilen von Platz zwischen Elementen
* Bei Containern mit unbekannter und/oder dynamischer Größer
* Dabei bestimmt nicht das Element seine Größe sondern der Container (Flexbox)
   * -> Kann Größe und Reihenfolge seiner Elemente ändern und so dynamisch den verfügbaren Platz verteilen<br>
* Jeder Flex-Container hat eine **main size** und eine **cross size**
   * Dazu gibt es eine **main axis** und eine **cross axis**
   * Die main axis geht von **links nach rechts**
   * Die cross axis geht von **oben nach unten**

### Flex-Container <a name="container"></a>

```css
.container {display: flex;/*or inline-flex*/}
```

### Flex-Container // direction <a name="direction"></a>

```css
.container {flex-direction: row | row-reverse | column | column-reverse;/*default: row*/}
```
* row: Links nach Rechts
* ~~row-reverse~~: Rechts nach Links
* column: Oben nach Unten
* ~~column-reverse~~: Unten nach Oben

### Flex-Container // wrap <a name="wrap"></a>

```css
.container {flex-wrap: nowrap | wrap | wrap-reverse;}
```
* nowrap (Standard): alle Flex-Elemente stehen in einer Zeile
* wrap: Flex-Elemente werden auf mehrere Zeilen umgebrochen, von oben nach unten
* ~~wrap-reverse~~: Flex-Elemente werden in mehreren Zeilen von unten nach oben umgebrochen

### Flex-Container // justify-content <a name="justify-content"></a>

* Elemente werden anhand der main axis angeordnet

```css
.container {justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly;}
```

* flex-start: Elemente werden links angeordnet
* flex-end: Elemente werden rechts angeordnet
* center: Elemente werden mittig angeordnet
* space-between: Platz zwischen den Elementen wird zwischen erstem und letztem Element verteilt
* space-around: Platz zwischen den Elementen wird zwischen erstem und letztem Element und um die Elemente verteilt
* space-evenly: Platz zwischen den Elementen wird gleichmäßig verteilt

### Flex-Container // align-items <a name="align-items"></a>

* Elemente werden anhand der cross axis angeordnet

```css
.container {align-items: flex-start | flex-end | center | stretch;}
```

* flex-start: Elemente werden oben angeordnet
* flex-end: Elemente werden unten angeordnet
* center: Elemente werden mittig angeordnet
* stretch (Standard): Elemente werden im Ganzen Container "gestreched"

### Flex-Container // gap <a name="gap"></a>

```css
.container {
    gap: 10px;
    gap: 10px 20px; /*row-gap column-gap*/
    row-gap: 10px;
    column-gap: 20px;
}
```

### Flex-Item // flex <a name="flex"></a>

* Regelt den verfügbaren Platz (Verändert Größe der Elemente)

```css
.item {
    flex: 1;
}
```

* Hat ein weiteres Element z.B. `flex: 2` ist dies doppelt so groß

### Flex-Item // align-self <a name="align-self"></a>

* Überschriebt den Wert von `align-items`

```css
.item {align-self: flex-start | flex-end;}
```

* flex-start: Element wird oben angeordnet
* flex-end: Element wird unten angeordnet
