---
title: Gestire i campi valore di una tabella pivot in Aspose.Cells for Node.js via Java
description: Scopri come aggiungere campi base all'area dati di una tabella pivot, modificare la funzione di riepilogo con PivotField.Function e posizionare il campo valore sull'asse delle righe o delle colonne in Aspose.Cells for Node.js via Java.
linktitle: Campi valore
keywords: Aspose.Cells, Node.js via Java, tabella pivot, campo valore, PivotField, PivotField.Function, campo dati, PivotTable.ValuesField, Somma, Media
type: docs
weight: 230
url: /it/nodejs-java/manage-value-fields/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Aggiunta di un campo all'area dati
L'aggiunta di un campo base all'area dati (valore) è il primo passo per definire come la tabella pivot aggrega i dati di origine. Aspose.Cells espone il metodo `PivotTable.addFieldToArea(PivotFieldType, string)`; tra le sue varianti sovraccaricate vi è quella che accetta la costante `PivotFieldType.DATA` e il nome della colonna di origine. Una volta aggiunto un campo all'area dati, l'API lo espone tramite la raccolta `PivotTable.getDataFields()`, nell'ordine di aggiunta dei campi. Per impostazione predefinita, una colonna di origine numerica viene aggregata mediante `ConsolidationFunction.SUM`, mentre una colonna non numerica utilizza `COUNT`.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.calculateData();
workbook.save("output_drag.xlsx");
```

## Modifica della funzione di riepilogo
Una volta che un campo si trova nell'area dati, Aspose.Cells lo espone tramite l'oggetto `PivotField` della raccolta `PivotTable.getDataFields()`. Ogni `PivotField` dispone di un'impostazione `Function` di tipo `ConsolidationFunction` — letta con `getFunction()`, impostata con `setFunction(...)` — che controlla la funzione di aggregazione applicata ai valori sottostanti del campo. `ConsolidationFunction` è un'enumerazione con membri `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` e `VARP` — i primi sei coprono la stragrande maggioranza dei casi d'uso reali, mentre gli ultimi quattro sono aggregati statistici utili per l'analisi della varianza.

{{% alert color="primary" %}}
La modifica di `Function` influisce solo sulla funzione di aggregazione; la colonna di origine e la struttura degli assi di riga e colonna della tabella pivot non vengono modificate. Per cambiare la funzione di aggregazione di un campo dati esistente, utilizzare `pivotTable.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)`, quindi eseguire `pivotTable.calculateData()` per rigenerare la tabella pivot.
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.COUNT);
pivotTable.calculateData();
workbook.save("output_function.xlsx");
```

## Posizionamento dei campi valore sull'asse delle righe o delle colonne
Quando una tabella pivot contiene due o più campi dati, Aspose.Cells espone un ulteriore campo virtuale denominato `PivotTable.getValuesField()`. Questo campo rappresenta l'aggregato di tutti i campi dati presenti nell'area dati. È possibile trascinarlo nell'area delle righe o delle colonne come campo base della tabella pivot, per disporre più misure una accanto all'altra.

{{% alert color="primary" %}}
`PivotTable.getValuesField()` non funziona se non è presente alcun campo valore o se ne è presente uno solo.
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.COUNT);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, pivotTable.getValuesField());
pivotTable.calculateData();
workbook.save("output_plot.xlsx");
```

{{< app/cells/assistant language="nodejs-java" >}}