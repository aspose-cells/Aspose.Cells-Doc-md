---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعلَّم كيفية الفرز التلقائي لحقل محوري في جدول محوري في Excel حسب التسميات، أو حسب الإجماليات الكلية لحقل بيانات، أو حسب قيم صف أو عمود محدد، وكيفية قراءة إعدادات الفرز التلقائي باستخدام Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, جدول محوري, الفرز التلقائي, PivotField, SortBy, SortOrder, SortSetting, الإجماليات الكلية, C#, جدول محوري في Excel
type: docs
weight: 110
url: /ar/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحافظ الحقل المحوري على عناصره بترتيب المصدر. يمكن لـ Aspose.Cells فرز عناصر الحقل المحوري تلقائيًا عبر طرائق `PivotField.SortBy`، التي تقابل خيارات **AutoSort** في الجدول المحوري الخاص بـ Excel:
- `PivotField.SortBy(SortOrder)` يرتّب العناصر حسب تسمياتها، أي الفرز حسب التسمية.
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` يرتّب العناصر حسب قيم حقل بيانات. مرّر `null` كقيمة للمعامل `cellName` لترتيب العناصر حسب الإجماليات الكلية، أو مرّر اسم خلية داخل عمود قيم أو صف قيم لترتيب العناصر حسب ذلك العمود أو الصف المحدد فقط.
- `PivotField.SortSetting` يقرأ إعداد الفرز التلقائي المطبق ويعيده في صورة كائن `PivotFieldSortSetting`.
يمثل `fieldSortedBy` الفهرس مرقّمًا من الصفر لحقل البيانات الذي تُرتَّب العناصر وفق قيمه، لذا يشير `0` إلى الحقل الأول في منطقة البيانات، ويشير `1` إلى الحقل الثاني. توفر `SortOrder` القيم `Ascending` و`Descending` و`Natural`، حيث تحافظ `Natural` على العناصر بترتيب المصدر.
بعد تطبيق الفرز، استدعِ `PivotTable.CalculateData()` بحيث ينعكس ترتيب العناصر الجديد على منطقة الجدول المحوري المعروضة. تحتفظ مجموعة `PivotItems` الخاصة بالحقل نفسه بترتيب المصدر؛ ويُعاد ترتيب الصفوف والأعمدة المعروضة فقط، ولهذا تقرأ الأمثلة التالية الخلايا المعروضة في منطقة الجدول المحوري.

{{% alert color="primary" %}}
`PivotField.IsAutoSort` و`PivotField.IsAscendSort` و`PivotField.AutoSortField` و`PivotField.NonAutoSortDefault` مهملة. كما أن طريقتَي `SortBy(SortOrder, int)` ذات المعاملين و`SortBy(SortOrder, int, PivotLineType, string)` ذات المعاملات الأربعة مهملتان. استخدم طرائق `SortBy` ذات المعامل الواحد والثلاثة مع `PivotField.SortSetting` بدلًا من ذلك.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يصعب فحص جدول محوري يسرد المناطق بترتيب المصدر. يؤدي الفرز الأبجدي لحقل الصف حسب التسمية إلى ترتيب ثابت ومتوقع.
- يُقرأ تقرير المبيعات على أفضل وجه عندما تتصدّر العناصر الأقوى أداءً. يؤدي الفرز التنازلي لحقل صف حسب الإجماليات الكلية لحقل بيانات إلى نقل الإجمالي الأعلى إلى المقدمة.
- عندما يضع جدول محوري حقلًا في منطقة الأعمدة، يكون الترتيب المرغوب غالبًا مقصورًا على صف واحد فقط، مثل أرقام ربع واحد أو منطقة واحدة. أما الفرز حسب صف أو عمود محدد فيرتب العناصر حسب قيم ذلك الصف أو العمود المحدد بدلًا من الإجماليات الكلية.
- يمكن لسير عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد فرز تلقائي موجود عبر `PivotField.SortSetting` دون إعادة تطبيق أي فرز.

## **الفرز حسب التسمية**
يرتّب `PivotField.SortBy(SortOrder)` عناصر حقل محوري حسب تسمياتها. وعند تطبيقه على حقل صف، تظهر تسميات الصفوف بترتيب أبجدي تصاعدي بعد استدعاء `PivotTable.CalculateData()`.
يحتوي نموذج البيانات على ثلاث مناطق مصفوفة في ترتيب مصدر غير أبجدي: `West` و`East` و`North`. العمود `sales` هو حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل صف حسب التسمية:
1. أنشئ الجدول المحوري النموذجي باستخدام `worksheet.PivotTables.Add("=A1:C7", 1, 4)`، واستخدم كائن `PivotTable` الذي تم إرجاعه مباشرةً.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى ينشأ جسم الجدول المحوري.
4. استدعِ `regionField.SortBy(SortOrder.Ascending)` على حقل الصف.
5. استدعِ `pivotTable.CalculateData()` مرة أخرى، واقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
تتغير الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى الترتيب الأبجدي الموضح أدناه.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
إذا كان الحقل يحمل بالفعل إعداد فرز تلقائي قائم على القيم، فإن استدعاء `SortBy(SortOrder)` يغيّر اتجاه ذلك الإعداد فقط؛ ولا يعيد الحقل إلى الفرز حسب التسمية. تحقق من `PivotField.SortSetting.IsSortByLabels` للتأكد من الوضع النشط.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` عناصر حقل محوري حسب قيم حقل بيانات بدلًا من تسمياتها. عندما تكون قيمة `cellName` هي `null`، تُرتَّب العناصر حسب الإجماليات الكلية لحقل البيانات الذي يحدده `fieldSortedBy`.
ينتج نموذج البيانات إجماليات المناطق الآتية: `West` بقيمة `60`، و`East` بقيمة `70`، و`North` بقيمة `80`. لذلك ينقل الفرز التنازلي حسب الإجماليات الكلية `North` إلى المقدمة.
استخدم التسلسل التالي لفرز حقل صف حسب الإجماليات الكلية:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `region` في منطقة الصفوف و`sales` كحقل البيانات الوحيد.
2. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى ينشأ جسم الجدول المحوري.
3. استدعِ `regionField.SortBy(SortOrder.Descending, 0, null)` ليُرتّب حقل البيانات الموجود في الفهرس `0` المناطق حسب إجمالياتها الكلية.
4. استدعِ `pivotTable.CalculateData()` مرة أخرى، واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
تتغير الصفوف المعروضة من `West` و`East` و`North` إلى الترتيب أدناه.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **الفرز حسب صف أو عمود محدد**
الحمل الزائد ذو المعاملات الثلاثة يرتّب العناصر حسب قيم عمود أو صف محدد عندما يشير `cellName` إلى خلية داخل ذلك العمود أو الصف. تُعد أي خلية في عمود القيم صالحة لحقل الصف، سواء كانت خلية في جسم الجدول المحوري أو خلية الإجمالي الكلي أو خلية رأس العمود، لأن Aspose.Cells يحدد العمود الذي تنتمي إليه الخلية؛ وينطبق الأمر نفسه على صف القيم عند استخدام حقل عمود. تستخدم الأمثلة خلية الإجمالي الكلي. أما الخلية الموجودة خارج أعمدة القيم، مثل خلية تسمية الصف أو خلية خارج منطقة الجدول المحوري، فتؤدي إلى طرح `ArgumentOutOfRangeException`.
يضع النموذج الآن `quarter` في منطقة الأعمدة. يبدأ الجدول المحوري المعروض عند الخلية `E2`، لذا تقع رؤوس الأرباع في الصف `3`، وتمتد صفوف المناطق من الصفوف `4` إلى `6`، ويقع صف الإجمالي الكلي في الصف `7`. يحتوي العمود `G` على قيم `Q2`، ما يجعل `G7` خلية الإجمالي الكلي لعمود `Q2`.
استخدم التسلسل التالي لفرز حقل صف حسب عمود محدد:
1. أنشئ الجدول المحوري النموذجي مع `region` في منطقة الصفوف، و`quarter` في منطقة الأعمدة، و`sales` في منطقة البيانات.
2. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى ينشأ جسم الجدول المحوري.
3. استدعِ `regionField.SortBy(SortOrder.Descending, 0, "G7")` لترتيب المناطق حسب قيم عمود `Q2`.
4. استدعِ `pivotTable.CalculateData()` مرة أخرى، واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
قيم `Q2` هي `East` بقيمة `60`، و`North` بقيمة `50`، و`West` بقيمة `20`، لذا ينتج الفرز التنازلي الترتيب أدناه.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

يُفرز حقل العمود بالطريقة نفسها، لكن الخلية المحددة تحدد صفًا في هذه الحالة. يقع عمود الإجمالي الكلي في العمود `H`، ويقع صف `West` في الصف `4`، لذا تكون `H4` خلية الإجمالي الكلي في صف `West`. يحتوي صف `West` على `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذا يضع الفرز التنازلي حسب ذلك الصف `Q1` قبل `Q2`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **الحصول على إعدادات الفرز التلقائي**
يعيد `PivotField.SortSetting` إعداد الفرز التلقائي المطبق حاليًا على الحقل في صورة كائن `PivotFieldSortSetting`. وتوضّح أعضاؤه طريقة فرز الحقل:
- يعيد `SortType` اتجاه `SortOrder`، مثل `Ascending` أو `Descending`. وتكون القيمة في الحقل الجديد هي `Natural`، وهي قيمة تحافظ على العناصر بترتيب المصدر.
- يعيد `IsSortByLabels` القيمة `true` عندما تُفرز العناصر حسب تسمياتها.
- يعيد `SortBy` الفهرس مرقّمًا من الصفر لحقل البيانات الذي ترتّب قيمه العناصر، أو `-1` عندما يُفرز الحقل حسب التسميات.
- يعيد `Cell` اسم الخلية التي تحدد صف القيم أو عمود القيم المحدد، أو `null` في حالتي الفرز حسب التسمية وحسب الإجماليات الكلية.
- يعيد `LineTypeSortedBy` القيمة `GrandTotal` عندما تُرتَّب العناصر حسب الإجماليات الكلية، والقيمة `Regular` عندما تُرتَّب حسب صف أو عمود محدد. ويُبلّغ الفرز حسب التسمية عن `GrandTotal` أيضًا، لذا يتيح `IsSortByLabels` التمييز بين الأوضاع.
- يعيد `IsSimpleSort` القيمة `true` للحقل الجديد، ويظل `true` بعد تطبيق طرائق `SortBy`.
يُخزَّن الإعداد في الجدول المحوري ويبقى قائمًا بعد حفظ المصنف وإعادة تحميله.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/net/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/net/discrete-group-pivot-fields/)
- [عرض أفضل 10 أو تصفية في الجدول المحوري](/cells/ar/net/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}