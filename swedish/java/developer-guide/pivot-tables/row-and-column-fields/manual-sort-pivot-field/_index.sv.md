---
title: Manuell sortering av pivotfält
linktitle: Manuell sortering av pivotfält
description: Sortera manuellt fältobjekt i en PivotTable i Aspose.Cells for Java med relativa förflyttningar, absoluta positioner, byte av objekt och förflyttning inom föräldranod.
keywords: Aspose.Cells, Java, pivottabell, pivotfält, manuell sortering, pivotobjekt, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /sv/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Microsoft Excel låter användare dra objekten i ett PivotTable-fält till vilken position som helst. Den resulterande anpassade ordningen kan skilja sig både från källdataordningen och en alfabetisk ordning.
Aspose.Cells for Java 26.11 tillhandahåller flera aktuella API:er för att etablera en manuell objektordning:
- `PivotItem.move(int offset)` flyttar ett objekt upp eller ner med ett relativt antal positioner.
- `PivotItem.getPosition()` hämtar eller `PivotItem.setPosition(int)` sätter den nollbaserade positionen för ett objekt inom dess fält.
- `PivotItemCollection.swapItem(int index1, int index2)` byter två objekt på deras nuvarande positioner.
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` flyttar ett objekt inom dess föräldranod när flera fält är nästlade i rad- eller kolumnområdet.
Fältobjekt nås via fältets `PivotItems`-samling. Till exempel returnerar `productField.getPivotItems().get("cherry")` objektet **cherry** i fältet **product**.
En manuell ordning respekteras så länge fältet inte sorteras automatiskt. Ändring av objektordningen uppdaterar PivotTable-fältets objektsamling. De renderade PivotTable-raderna visar den nya ordningen efter att `pivotTable.calculateData()` har anropats.

{{% alert color="primary" %}}
Följande medlemmar är föråldrade och får inte användas i ny kod:
- `PivotItem.getPositionInSameParentNode()` är föråldrad. Använd `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` för att flytta ett objekt inom dess föräldranod.
- `PivotItem.move(int offset, boolean isSameParent)` är föråldrad. Använd den aktuella en-argument-versionen `PivotItem.move(int)` för alla andra flyttningar och `PivotTable.moveItem(...)` för flyttningar inom en föräldranod.
- `PivotItem.getIndex()` är föråldrad. Använd `PivotItem.getPosition()`.
- `PivotItemCollection.changeitemsOrder(int, int)` är föråldrad. Använd `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- Ett status- eller prioritetsfält läses bäst i en affärsmässig ordning, såsom **Hög, Medel, Låg**, vilket varken är alfabetiskt eller enligt källdataordningen.
- En rapport måste följa en fast företagssekvens, exempelvis försäljningsområden eller månader i räkenskapsårens ordning.
- Endast ett objekt är felplacerat, som ett nytt objekt som ska ligga högst upp eller längst ner, och att flytta det objektet är mer effektivt än att sortera hela fältet.
- Två fält är nästlade i radområdet, och objekten i det inre fältet behöver en annan ordning inom en av de yttre grupperna.

## **Flytta ett objekt med relativ förskjutning**
`PivotItem.move(int offset)` ändrar ett objekts position relativt dess nuvarande position:
- Ett negativt förskjutningsvärde flyttar objektet uppåt.
- Ett positivt förskjutningsvärde flyttar objektet nedåt.
- Ett förskjutningsvärde på `0` lämnar objektet på sin nuvarande plats.
- Om ett förskjutningsvärde skulle flytta objektet bortom den första eller sista positionen stoppas objektet vid den gränsen istället för att ett undantag kastas.
Alla exempel använder följande källdata. Varje exempel är ett fristående komplett program som importerar `com.aspose.cells.*`, återskapar källdatan, skapar en egen arbetsbok och PivotTable och är oberoende av andra exempel.
| Rad | Kolumn A | Kolumn B | Kolumn C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Använd följande steg för att flytta objekt med en relativ förskjutning:
1. Skapa en arbetsbok och fyll cellerna `A1:C6` med de gemensamma exempeldata.
2. Skapa en PivotTable direkt genom att tilldela resultatet av `worksheet.getPivotTables().add("=A1:C6", 1, 4)` till en `PivotTable`-variabel.
3. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och anropa sedan `pivotTable.calculateData()`.
4. Hämta `product`-fältet via `pivotTable.getRowFields().get(0)`.
5. Flytta `cherry` till toppen med `productField.getPivotItems().get("cherry").move(-4)`.
6. Flytta `banana` ned två positioner med `productField.getPivotItems().get("banana").move(2)`.
7. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna från PivotTable-intervallet.
8. Skriv ut de renderade etiketterna och `productField.getPivotItems().get("banana").getPosition()`.
9. Spara arbetsboken som `outputManualSortByMove.xlsx`.
Den renderade objektordningen blir `cherry apple carrot potato banana`. Den nollbaserade positionen för `banana` är `4`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **Ange den absoluta positionen för ett objekt**
`PivotItem.getPosition()` och `PivotItem.setPosition(int)` läser och skriver ett objekts nollbaserade position bland alla objekt i dess fält. Att ange en position flyttar objektet till den positionen, och objekten mellan dess gamla och nya position skiftas med ett steg.
Ett värde under `0` behandlas som den första positionen. Ett värde som överskrider den sista giltiga positionen behandlas som den sista positionen.
`PivotField.getItems()` listar objektrubriker i deras nuvarande ordning. `PivotField.getOriginalItems()` bevarar källdataordningen, vilket möjliggör jämförelse mellan nuvarande och ursprungliga sekvenser.
Använd följande steg för att ange absoluta objektpositioner:
1. Skapa arbetsboken, fyll med de gemensamma exempeldata och skapa PivotTable.
2. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och beräkna sedan PivotTable.
3. Hämta `product`-fältet och dess objekt `cherry`.
4. Läs och skriv ut den initiala positionen för `cherry`, som är `4`.
5. Flytta `cherry` till den första positionen med `cherry.setPosition(0)`.
6. Flytta `apple` till den sista positionen med `productField.getPivotItems().get("apple").setPosition(4)`.
7. Anropa `pivotTable.calculateData()`.
8. Skriv ut den nuvarande objektordningen och den ursprungliga källdataordningen.
9. Skriv ut den slutgiltiga positionen för `cherry`.
10. Spara arbetsboken som `outputManualSortByPosition.xlsx`.
Den nuvarande objektordningen är `cherry banana carrot potato apple`. Den ursprungliga källdataordningen förblir `apple banana carrot potato cherry`, och den slutgiltiga positionen för `cherry` är `0`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Byt plats på två objekt**
`PivotItemCollection.swapItem(int index1, int index2)` byter två objekt i ett anrop. Det är den enda överlagringen av `swapItem`.
Båda argumenten är nollbaserade positioner i fältets nuvarande ordning. De refererar inte till index i den ursprungliga källdatan. Ett index utanför samlingen leder till ett `java.lang.IndexOutOfBoundsException`. Att ange samma index två gånger lämnar ordningen oförändrad.
Använd följande steg för att byta plats på PivotTable-objekt:
1. Skapa arbetsboken, fyll med de gemensamma exempeldata och skapa PivotTable med `product` i radområdet och `amount` i dataområdet.
2. Beräkna PivotTable och hämta `productField.getPivotItems()` som en `PivotItemCollection`.
3. Byt plats på positionerna `0` och `4`.
4. Byt plats på positionerna `1` och `3`.
5. Anropa `pivotTable.calculateData()` och läs de renderade radetiketterna.
6. Skriv ut de renderade etiketterna.
7. Spara arbetsboken som `outputManualSortBySwap.xlsx`.
Den slutliga renderade ordningen blir `cherry potato carrot banana apple`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **Flytta ett objekt inom dess föräldranod**
När flera fält är nästlade i rad- eller kolumnområdet tillhör varje objekt i ett inre fält det föräldraobjekt som visas ovanför det. `PivotItem.move` och `PivotItem.getPosition()` räknar positioner över alla objekt i fältet, oavsett föräldranod. Följaktligen kan en relativ förskjutning på `1` hoppa över objekt som tillhör en annan nod.
Använd `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` för att ordna objekt inom en föräldranod:
- `region` identifierar fältområdet och är antingen `PivotFieldType.ROW` eller `PivotFieldType.COLUMN`.
- `nodes` är sökvägen av objektrubriker från det yttre objektet ner till det objekt som ska flyttas.
- En sökväg som `fruit`, `cherry` identifierar `cherry` inom noden `fruit`.
- En sökväg som innehåller en objektrubrik adresserar ett objekt i det yttre fältet.
- När `absolute` är `true` är `offset` målpositionen inom noden: `0` är den första positionen, ett negativt värde är den sista positionen, och ett värde bortom sista syskonet stannar vid sista positionen.
- När `absolute` är `false` är `offset` ett relativt antal positioner. Ett negativt värde flyttar objektet uppåt.
- Objektet lämnar aldrig sin föräldranod.
- En förskjutning eller målposition bortom första eller sista syskonet stoppas vid den gränsen.
- Om sökvägen inte identifierar ett objekt i det angivna fältet förblir ordningen oförändrad.
`pivotTable.moveItem` är den enda överlagringen av denna metod.
Använd följande steg för att omordna objekt inom nästlade rad-fältnoder:
1. Skapa arbetsboken och fyll med de gemensamma exempeldata i `A1:C6`.
2. Skapa PivotTable med `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Använd `addFieldToArea` för att lägga till `category` och därefter `product` i radområdet, samt `amount` i dataområdet.
4. Anropa `pivotTable.calculateData()`.
5. Flytta `cherry` till den första positionen inom noden `fruit` med `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)`.
6. Flytta `potato` upp en position inom noden `vegetable` med `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)`.
7. Flytta den yttre noden `vegetable` själv till toppen med `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)`.
8. Anropa `pivotTable.calculateData()` och läs de renderade radetiketterna.
9. Skriv ut de renderade etiketterna.
10. Spara arbetsboken som `outputManualSortInNode.xlsx`.
11. Läs in den arbetsboken igen med `new Workbook("outputManualSortInNode.xlsx")`.
12. Hämta den inlästa PivotTable, anropa `calculateData()`, läs etiketterna igen och skriv ut dem för att demonstrera att den manuella ordningen överlever sparande och omläsning.
Den renderade etikettsekvensen före och efter omläsning är `vegetable potato carrot fruit cherry apple banana`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
En manuell ordning gäller så länge fältet inte sorteras automatiskt. Att anropa `PivotField.sortBy(SortOrder.ASCENDING)` eller `PivotField.sortBy(SortOrder.DESCENDING)` åsidosätter den manuella ordningen. Att anropa `PivotField.sortBy(SortOrder.NATURAL)` återställer den manuella ordningen.
Kolumnfält använder samma `pivotTable.moveItem`-anrop som radfält. Till exempel flyttar `pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` `Q2` före objektet som föregår det.
{{% /alert %}}

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/java/auto-sort-pivot-field/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/java/discrete-group-pivot-fields/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}