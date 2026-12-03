---
title: Автоматическая сортировка поля сводной таблицы
linktitle: Автоматическая сортировка поля сводной таблицы
description: Узнайте, как автоматически сортировать поле сводной таблицы Excel по меткам, общим итогам поля данных или значениям выбранной строки или столбца, а также как считывать настройки автоматической сортировки с помощью Aspose.Cells for Java.
keywords: Aspose.Cells, Java, сводная таблица, автоматическая сортировка, PivotField, sortBy, SortOrder, SortSetting, общий итог, сводная таблица Excel
type: docs
weight: 110
url: /ru/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
По умолчанию поле сводной таблицы сохраняет порядок своих элементов в источнике данных. Aspose.Cells может автоматически сортировать элементы поля сводной таблицы с помощью методов `PivotField.sortBy`, соответствующих параметрам **AutoSort** сводной таблицы Excel:
- `PivotField.sortBy(SortOrder)` сортирует элементы по их подписям, то есть выполняет сортировку по меткам.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` сортирует элементы по значениям поля данных. Передайте `null` в качестве аргумента `cellName`, чтобы упорядочить элементы по общим итогам, или передайте имя ячейки в пределах столбца или строки значений, чтобы упорядочить элементы только по выбранному столбцу или строке.
- `PivotField.getSortSetting()` возвращает текущую конфигурацию автоматической сортировки в виде объекта `PivotFieldSortSetting`.
Аргумент `fieldSortedBy` — это индекс поля данных, нумерация которого начинается с нуля, а значения которого используются для упорядочивания элементов. Таким образом, `0` обозначает первое поле в области данных, а `1` — второе. `SortOrder` предоставляет константы `ASCENDING`, `DESCENDING` и `NATURAL`, причем `NATURAL` сохраняет порядок элементов в источнике.
После применения сортировки вызовите `PivotTable.calculateData()`, чтобы в сформированной области сводной таблицы был отражен новый порядок элементов. Коллекция `PivotField.getPivotItems()` самого поля сохраняет исходный порядок; переставляются только отображаемые строки и столбцы, поэтому в примерах ниже считываются отображаемые ячейки области сводной таблицы.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` и `PivotField.getNonAutoSortDefault()` являются устаревшими. Перегрузка `sortBy(SortOrder, int)` с двумя аргументами и перегрузка `sortBy(SortOrder, int, PivotLineType, String)` с четырьмя аргументами также устарели. Используйте перегрузки `sortBy` с одним и тремя аргументами вместе с `PivotField.getSortSetting()`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводную таблицу, в которой регионы перечислены в исходном порядке, трудно просматривать. Сортировка поля строки по меткам в алфавитном порядке обеспечивает стабильный и предсказуемый порядок элементов.
- Отчет о продажах удобнее воспринимать, когда лучшие результаты отображаются первыми. Сортировка поля строки по общим итогам поля данных в порядке убывания выводит регион с наибольшим итогом на первое место.
- Когда сводная таблица размещает поле в области столбцов, часто требуется упорядочивание только по одной строке, например по показателям отдельного квартала или региона. Сортировка по выбранной строке или столбцу упорядочивает элементы по значениям этой конкретной строки или столбца, а не по общим итогам.
- Рабочий процесс, в котором сохраненные рабочие книги открываются повторно, может проверять существующую конфигурацию автоматической сортировки с помощью `PivotField.getSortSetting()` без повторного применения сортировки.

## **Сортировка по меткам**
`PivotField.sortBy(SortOrder)` сортирует элементы поля сводной таблицы по их подписям. При применении к полю строки после вызова `PivotTable.calculateData()` метки строк отображаются в порядке возрастания по алфавиту.
Исходные данные содержат три региона, расположенных в неалфавитном порядке: `West`, `East` и `North`. Единственным полем данных является столбец `sales`.
Используйте следующую последовательность для сортировки поля строки по меткам:
1. Создайте образец сводной таблицы с помощью `worksheet.getPivotTables().add("=A1:C7", 1, 4)` и непосредственно используйте возвращенный объект `PivotTable`.
2. Добавьте `region` в область строк, а `sales` — в область данных.
3. Один раз вызовите `pivotTable.calculateData()`, чтобы сформировать тело сводной таблицы.
4. Вызовите `regionField.sortBy(SortOrder.ASCENDING)` для поля строки.
5. Снова вызовите `pivotTable.calculateData()` и считывайте отображаемые метки строк.
6. Сохраните рабочую книгу как `outputAutoSortByLabel.xlsx`.
Порядок отображаемых строк изменяется с исходного порядка `West`, `East`, `North` на алфавитный порядок, показанный ниже.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Если для поля уже настроена автоматическая сортировка по значениям, вызов `sortBy(SortOrder)` с одним аргументом изменяет только направление этой конфигурации и не переключает поле обратно на сортировку по меткам. Чтобы подтвердить активный режим, проверьте `PivotField.getSortSetting().getIsSortByLabels()`.
{{% /alert %}}

## **Сортировка по общим итогам поля данных**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` упорядочивает элементы поля сводной таблицы по значениям поля данных, а не по их подписям. Если `cellName` равен `null`, элементы упорядочиваются по общим итогам поля данных, указанного параметром `fieldSortedBy`.
В примере данных итоги по регионам составляют: `West` — `60`, `East` — `70`, `North` — `80`. Следовательно, сортировка по общим итогам в порядке убывания выводит `North` на первое место.
Используйте следующую последовательность для сортировки поля строки по общим итогам:
1. Создайте тот же образец сводной таблицы, добавив `region` в область строк, а `sales` — в качестве единственного поля данных.
2. Один раз вызовите `pivotTable.calculateData()`, чтобы сформировать тело сводной таблицы.
3. Вызовите `regionField.sortBy(SortOrder.DESCENDING, 0, null)`, чтобы упорядочить регионы по общим итогам поля данных с индексом `0`.
4. Снова вызовите `pivotTable.calculateData()` и считывайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortByGrandTotal.xlsx`.
Порядок отображаемых строк изменяется с `West`, `East`, `North` на порядок, показанный ниже.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Сортировка по выбранной строке или столбцу**
Та же перегрузка с тремя аргументами упорядочивает элементы по значениям одного выбранного столбца или строки, если `cellName` указывает на ячейку в пределах этого столбца или строки. Для поля строки подходит любая ячейка столбца значений: ячейка тела, ячейка общего итога или ячейка заголовка столбца, поскольку Aspose.Cells определяет соответствующий столбец. Аналогично для поля столбца подходит любая ячейка строки значений. В примерах используется ячейка общего итога. Передача ячейки за пределами столбцов значений, например ячейки метки строки или ячейки за пределами области сводной таблицы, приводит к возникновению исключения `IllegalArgumentException`.
В примере поле `quarter` размещено в области столбцов. Отображаемая сводная таблица начинается с ячейки `E2`, поэтому заголовки кварталов находятся в строке `3`, строки регионов занимают строки `4`–`6`, а строка общего итога находится в строке `7`. Столбец `G` содержит значения `Q2`, поэтому `G7` является ячейкой общего итога столбца `Q2`.
Используйте следующую последовательность для сортировки поля строки по выбранному столбцу:
1. Создайте образец сводной таблицы, добавив `region` в область строк, `quarter` в область столбцов, а `sales` в область данных.
2. Один раз вызовите `pivotTable.calculateData()`, чтобы сформировать тело сводной таблицы.
3. Вызовите `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")`, чтобы упорядочить регионы по значениям столбца `Q2`.
4. Снова вызовите `pivotTable.calculateData()` и считывайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortBySelectedColumn.xlsx`.
Значения `Q2` для регионов `East`, `North` и `West` равны соответственно `60`, `50` и `20`, поэтому сортировка по убыванию дает следующий порядок.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Поле столбца сортируется аналогично, но выбранная ячейка определяет строку. Столбец общего итога — `H`, а строка `West` находится в строке `4`, поэтому `H4` является ячейкой общего итога строки `West`. В строке `West` значение `Q1` равно `40`, а `Q2` — `20`, поэтому при сортировке по этой строке в порядке убывания `Q1` располагается перед `Q2`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Получение параметров автоматической сортировки**
`PivotField.getSortSetting()` возвращает конфигурацию автоматической сортировки, примененную к полю в данный момент, в виде объекта `PivotFieldSortSetting`. Его элементы описывают, как выполняется сортировка поля:
- `getSortType()` возвращает направление сортировки `SortOrder`, например `ASCENDING` или `DESCENDING`. Для нового поля возвращается `NATURAL`, которое сохраняет порядок элементов в источнике.
- `isSortByLabels()` возвращает `true`, если элементы сортируются по их подписям.
- `getSortBy()` возвращает индекс поля данных, нумерация которого начинается с нуля, а значения которого упорядочивают элементы, или `-1`, если поле сортируется по меткам.
- `getCell()` возвращает имя ячейки, определяющей выбранный столбец или строку значений, либо `null` для сортировки по меткам и сортировки по общим итогам.
- `getLineTypeSortedBy()` возвращает `GRAND_TOTAL`, когда элементы упорядочиваются по общим итогам, и `REGULAR`, когда они упорядочиваются по выбранной строке или столбцу. Для сортировки по меткам этот метод также возвращает `GRAND_TOTAL`, поэтому режимы различаются с помощью `getIsSortByLabels()`.
- `isSimpleSort()` возвращает `true` для нового поля и остается `true` после применения методов `sortBy`.
В Java геттеры, возвращающие элементы перечислений, возвращают соответствующие целочисленные константы: `SortOrder.ASCENDING` — `0`, `DESCENDING` — `1`, `NATURAL` — `2`, а `PivotLineType.REGULAR` — `0`, `SUBTOTAL` — `1`, `GRAND_TOTAL` — `2`. Числа, выведенные в примере ниже, соответствуют этим константам.
Конфигурация хранится вместе с `PivotTable` и сохраняется при сохранении и повторной загрузке рабочей книги.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/java/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/java/top-10-show-or-filter-in-pivot-table/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}