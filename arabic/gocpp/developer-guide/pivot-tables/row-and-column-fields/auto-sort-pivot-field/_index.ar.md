---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعلّم كيفية الفرز التلقائي لحقل في جدول محوري في Excel حسب التسميات، أو حسب الإجماليات الكلية لحقل بيانات، أو حسب قيم صف أو عمود محدد، وكيفية استرجاع إعدادات الفرز التلقائي باستخدام Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, جدول محوري, الفرز التلقائي, PivotField, SortBy, SortOrder, SortSetting, الإجمالي الكلي, C++, جدول محوري في Excel
type: docs
weight: 110
url: /ar/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحتفظ الحقل المحوري بعناصره بترتيب المصدر. يتيح Aspose.Cells فرز عناصر الحقل المحوري تلقائيًا عبر دوال `PivotField.SortBy`، وهي تقابل خيارات **AutoSort** الخاصة بـ PivotTable في Excel:
- `PivotField.SortBy(SortOrder)` يفرز العناصر حسب تسمياتها التوضيحية، أي وفق الفرز حسب التسمية.
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` يرتّب العناصر حسب قيم حقل بيانات. لا يمكن لربط Go تمرير قيمة `null` إلى `cellName` ويرفض تمرير قيمة فارغة، لذا مرّر اسم خلية داخل عمود قيم أو صف قيم لترتيب العناصر وفق ذلك العمود أو الصف المحدد؛ ويستخدم مثال الإجمالي الكلي أدناه `F6`، وهي خلية الإجمالي الكلي في عمود البيانات، ما ينتج ترتيب الإجماليات الكلية.
- `PivotField.GetSortSetting()` يسترجع إعداد الفرز التلقائي المطبق على الحقل في صورة كائن `PivotFieldSortSetting`.
المعامل `fieldSortedBy` هو الفهرس الذي يبدأ من الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر، لذا يشير `0` إلى الحقل الأول في منطقة البيانات و`1` إلى الحقل الثاني. يوفر `SortOrder` القيم `SortOrder_Ascending` و`SortOrder_Descending` و`SortOrder_Natural`، حيث يحافظ `SortOrder_Natural` على ترتيب المصدر للعناصر.
بعد تطبيق الفرز، استدعِ `PivotTable.CalculateData()` حتى تعكس منطقة PivotTable المعروضة ترتيب العناصر الجديد. وتبقى مجموعة `GetPivotItems()` الخاصة بالحقل نفسه بترتيب المصدر؛ إذ يُعاد ترتيب الصفوف والأعمدة المعروضة فقط، ولهذا تقرأ الأمثلة أدناه خلايا منطقة الجدول المحوري المعروضة.

{{% alert color="primary" %}}
لا يقوم ربط Go بتغليف أعضاء الفرز التلقائي الكلاسيكي المهملين (`IsAutoSort` و`IsAscendSort` و`AutoSortField` و`NonAutoSortDefault` ونسخة `SortBy` التي تقبل `PivotLineType`) إطلاقًا. استخدم `SortBy_SortOrder` و`SortBy_SortOrder_Int_String` و`GetSortSetting()` بدلًا منها.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يصعب فحص PivotTable الذي يسرد المناطق بترتيب المصدر. يؤدي الفرز الأبجدي لحقل الصف حسب التسمية إلى ترتيب مستقر ومتوقع.
- تظهر تقارير المبيعات بأفضل صورة عندما تتصدر العناصر الأعلى أداءً. يؤدي فرز حقل صف حسب الإجماليات الكلية لحقل بيانات وبترتيب تنازلي إلى نقل الإجمالي الأعلى إلى المقدمة.
- عندما يضع PivotTable حقلًا في منطقة الأعمدة، فإن الترتيب المرغوب غالبًا ما يقتصر على صف واحد فقط، مثل القيم الخاصة بربع واحد أو منطقة واحدة. يؤدي الفرز حسب صف أو عمود محدد إلى ترتيب العناصر وفق قيم ذلك الصف أو العمود المحدد بدلًا من الإجماليات الكلية.
- يمكن لسير عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد الفرز التلقائي الحالي عبر `PivotField.GetSortSetting()` دون إعادة تطبيق أي فرز.

## **الفرز حسب التسمية**
يؤدي `PivotField.SortBy(SortOrder)` إلى فرز عناصر الحقل المحوري حسب تسمياتها التوضيحية. وعند تطبيقه على حقل صف، تظهر تسميات الصفوف بترتيب أبجدي تصاعدي بعد استدعاء `PivotTable.CalculateData()`.
تتضمن بيانات العينة ثلاث مناطق بترتيب مصدر غير أبجدي: `West` و`East` و`North`. وعمود `sales` هو حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل صف حسب التسمية:
1. أنشئ الجدول المحوري النموذجي باستخدام `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` واستخدم كائن `PivotTable` المُعاد مباشرةً.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى يتوفر نطاق PivotTable.
4. استدعِ `regionField.SortBy_SortOrder(SortOrder_Ascending)` على حقل الصف.
5. استدعِ `pivotTable.CalculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
تتحول الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى `East` و`North` و`West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder(SortOrder_Ascending)
	pivotTable.CalculateData()
	// The rendered row labels follow the sorted captions.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// East North West is the expected order; see the Go binding note below.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByLabel.xlsx")
}
```

{{% alert color="primary" %}}
إذا كان الحقل يحمل مسبقًا إعداد فرز تلقائي قائم على القيم، فإن الاستدعاء `SortBy_SortOrder` الذي يتلقى معاملًا واحدًا يغيّر اتجاه هذا الإعداد فقط؛ ولا يعيد ضبط الحقل على الفرز حسب التسمية. استخدم `PivotField.GetSortSetting().IsSortByLabels()` للتحقق من الوضع النشط.
{{% /alert %}}

{{% alert color="warning" %}}
**ملاحظة بشأن ربط Go (v26.10)**: بعد تطبيق أي فرز تلقائي عبر `SortBy_SortOrder` أو `SortBy_SortOrder_Int_String` — بما في ذلك الفرز حسب التسمية أعلاه وأمثلة `F6`/`G7`/`H4` أدناه — تظهر تسمية أول عنصر معروض من الحقل المُفرز أحيانًا في صورة سلسلة مشوهة بدلًا من تسميتها الصحيحة (لوحظ ذلك في نحو نصف عمليات التنفيذ، وقد تبقى القيمة المشوهة في المصنف المحفوظ). الترتيب الذي يُنتجه الفرز صحيح، كما أن إعدادات الفرز التلقائي لا تتأثر؛ الضرر يقتصر على تلك السلسلة المعروضة. ولهذا تصف الأمثلة في هذه الصفحة ترتيبها المتوقع في النص بدلًا من ضمان مخرجات مطبوعة. أعد تنفيذ المثال وافتح المصنف المحفوظ من جديد إذا ظهرت تسمية معروضة تالفة.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` عناصر الحقل المحوري حسب قيم حقل بيانات بدلًا من تسمياتها التوضيحية. لا يمكن لربط Go تمرير قيمة `null` إلى `cellName`، ويرفض القيمة الفارغة مع إصدار الخطأ `Invalid cell name`، لذلك يتم تنفيذ الترتيب حسب الإجمالي الكلي عبر `F6`، وهي خلية الإجمالي الكلي في عمود البيانات: يؤدي ترتيب المناطق حسب أرقام عمود القيم الوحيد إلى ترتيب الإجماليات الكلية نفسه.
تنتج بيانات العينة إجماليات المناطق: `West` بقيمة `60` و`East` بقيمة `70` و`North` بقيمة `80`. لذلك، ينقل الفرز التنازلي حسب الإجماليات الكلية `North` إلى المقدمة.
استخدم التسلسل التالي لفرز حقل صف حسب الإجماليات الكلية:
1. أنشئ PivotTable النموذجي نفسه مع وضع `region` في منطقة الصفوف و`sales` كحقل البيانات الوحيد.
2. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى يتوفر نطاق PivotTable.
3. استدعِ `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")` لترتيب المناطق حسب أرقام الإجماليات الكلية في عمود `sales`.
4. استدعِ `pivotTable.CalculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
تتحول الصفوف المعروضة من `West` و`East` و`North` إلى `North` و`East` و`West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// fieldSortedBy 0 is the first data field. The Go binding cannot pass a
	// null cellName and rejects an empty one, so rank by F6 - the grand-total
	// cell of the sales value column - which produces the grand-total order.
	if err := regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6"); err != nil {
		panic(err)
	}
	pivotTable.CalculateData()
	// The region grand totals are West 60, East 70, and North 80.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// North East West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByGrandTotal.xlsx")
}
```

## **الفرز حسب صف أو عمود محدد**
الدالة نفسها ذات المعاملات الثلاثة ترتّب العناصر حسب قيم عمود أو صف محدد عندما يشير `cellName` إلى خلية داخل ذلك العمود أو الصف. يمكن استخدام أي خلية في عمود القيم مع حقل صف، سواء كانت خلية في جسم الجدول المحوري أو خلية الإجمالي الكلي أو خلية رأس العمود، لأن Aspose.Cells يحدد العمود الذي تنتمي إليه الخلية؛ وينطبق الأمر نفسه على صف قيم عند فرز حقل عمود. تستخدم الأمثلة خلية الإجمالي الكلي. أما الخلية الواقعة خارج أعمدة القيم، مثل خلية تسمية الصف أو خلية خارج منطقة الجدول المحوري، فإن الربط يُعيد خطأ خارج النطاق.
تضع العينة الآن `quarter` في منطقة الأعمدة. يبدأ الجدول المحوري المعروض عند الخلية `E2`، لذا تقع رؤوس الأرباع في الصف `3`، وتمتد صفوف المناطق من الصف `4` إلى الصف `6`، ويقع صف الإجمالي الكلي في الصف `7`. ويحتوي العمود `G` على قيم `Q2`، مما يجعل `G7` خلية الإجمالي الكلي في عمود `Q2`.
استخدم التسلسل التالي لفرز حقل صف حسب عمود محدد:
1. أنشئ PivotTable النموذجي مع وضع `region` في منطقة الصفوف و`quarter` في منطقة الأعمدة و`sales` في منطقة البيانات.
2. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى يتوفر نطاق PivotTable.
3. استدعِ `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")` لترتيب المناطق حسب قيم عمود `Q2`.
4. استدعِ `pivotTable.CalculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
قيم `Q2` هي `East` بقيمة `60` و`North` بقيمة `50` و`West` بقيمة `20`، لذا ينتج الفرز التنازلي الترتيب `East` و`North` و`West` (راجع ملاحظة ربط Go أعلاه بشأن التسميات المعروضة).

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	// Create a new workbook and get the first worksheet
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	ws, _ := wss.Get_Int(0)
	// Fill worksheet data
	cells, _ := ws.GetCells()
	c, _ := cells.Get_String("A1")
	c.PutValue_String("region")
	c, _ = cells.Get_String("B1")
	c.PutValue_String("quarter")
	c, _ = cells.Get_String("C1")
	c.PutValue_String("sales")
	c, _ = cells.Get_String("A2")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B2")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C2")
	c.PutValue_Int(40)
	c, _ = cells.Get_String("A3")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B3")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C3")
	c.PutValue_Int(10)
	c, _ = cells.Get_String("A4")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B4")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C4")
	c.PutValue_Int(20)
	c, _ = cells.Get_String("A5")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B5")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C5")
	c.PutValue_Int(60)
	c, _ = cells.Get_String("A6")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B6")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C6")
	c.PutValue_Int(30)
	c, _ = cells.Get_String("A7")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B7")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C7")
	c.PutValue_Int(50)
	// Add a pivot table
	pivotTables, _ := ws.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	// Add fields to the pivot
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	// Sort the region field by the values in cell G7 (Q2 column grand‑total)
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")
	pivotTable.CalculateData()
	// Read the sorted row labels from the pivot table
	area, _ := pivotTable.GetTableRange1()
	startRow, _ := area.Get_StartRow()
	startCol, _ := area.Get_StartColumn()
	endRow, _ := area.Get_EndRow()
	var labels string
	for r := int(startRow) + 2; r < int(endRow); r++ {
		cell, _ := cells.Get_Int_Int(int32(r), startCol)
		val, _ := cell.GetStringValue()
		labels += val + " "
	}
	// East North West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	// Save the workbook
	workbook.Save_String("outputAutoSortBySelectedColumn.xlsx")
}
```

يُفرز حقل العمود بالطريقة نفسها، باستثناء أن الخلية المحددة تحدد صفًا. عمود الإجمالي الكلي هو العمود `H`، ويقع صف `West` في الصف `4`، لذا تكون `H4` خلية الإجمالي الكلي في صف `West`. يحتوي صف `West` على `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذا يضع الفرز التنازلي حسب ذلك الصف `Q1` قبل `Q2`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	columnFields, _ := pivotTable.GetColumnFields()
	quarterField, _ := columnFields.Get_Int(0)
	// H4 is the grand-total cell of the West row, so quarters rank by West values.
	quarterField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "H4")
	pivotTable.CalculateData()
	// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	startColumn, _ := tableRange.Get_StartColumn()
	endColumn, _ := tableRange.Get_EndColumn()
	headerRow := startRow + 1
	var headers strings.Builder
	for col := startColumn + 1; col <= endColumn; col++ {
		headerCell, _ := cells.Get_Int_Int(headerRow, col)
		value, _ := headerCell.GetStringValue()
		headers.WriteString(value)
		headers.WriteString(" ")
	}
	// Q1 Q2 Grand Total is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(headers.String()))
	workbook.Save_String("outputAutoSortBySelectedRow.xlsx")
}
```

## **الحصول على إعدادات الفرز التلقائي**
يعيد `PivotField.GetSortSetting()` إعداد الفرز التلقائي المطبق حاليًا على الحقل في صورة كائن `PivotFieldSortSetting`. وتتيح أعضاؤه معرفة طريقة فرز الحقل:
- تعيد `GetSortType()` اتجاه الفرز: `0` لـ `SortOrder_Ascending` و`1` لـ `SortOrder_Descending` و`2` لـ `SortOrder_Natural`، حيث يحافظ `SortOrder_Natural` على ترتيب المصدر للعناصر. ويعيد الحقل الجديد `2`.
- تعيد `IsSortByLabels()` القيمة `true` عندما تُفرز العناصر حسب تسمياتها التوضيحية.
- تعيد `GetSortBy()` الفهرس الذي يبدأ من الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر، أو `-1` عندما يُفرز الحقل حسب التسميات.
- تعيد `GetCell()` اسم الخلية التي تحدد عمود القيم أو الصف المحدد. في إصدار الربط الحالي، تعيد سلسلة مشوهة بعد الفرز حسب اسم خلية، ولذلك لا يطبع المثال التالي هذه القيمة.
- تعيد `GetLineTypeSortedBy()` القيمة `2` (`GrandTotal`) عندما تُرتب العناصر حسب الإجماليات الكلية والقيمة `0` (`Regular`) عندما تُرتب حسب صف أو عمود محدد. ويعرض الفرز حسب التسمية القيمة `2` أيضًا، لذا تُعد `IsSortByLabels()` هي الدالة التي تميز بين الأوضاع.
- تعيد `IsSimpleSort()` القيمة `true` للحقل الجديد، وتظل `true` بعد تطبيق دوال `SortBy`.
يُخزن الإعداد مع PivotTable ويبقى محفوظًا عند حفظ المصنف وإعادة تحميله.

```go
import (
	"fmt"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	a1, _ := cells.Get_String("A1")
	a1.PutValue_String("region")
	b1, _ := cells.Get_String("B1")
	b1.PutValue_String("quarter")
	c1, _ := cells.Get_String("C1")
	c1.PutValue_String("sales")
	a2, _ := cells.Get_String("A2")
	a2.PutValue_String("West")
	b2, _ := cells.Get_String("B2")
	b2.PutValue_String("Q1")
	c2, _ := cells.Get_String("C2")
	c2.PutValue_Int(40)
	a3, _ := cells.Get_String("A3")
	a3.PutValue_String("East")
	b3, _ := cells.Get_String("B3")
	b3.PutValue_String("Q1")
	c3, _ := cells.Get_String("C3")
	c3.PutValue_Int(10)
	a4, _ := cells.Get_String("A4")
	a4.PutValue_String("West")
	b4, _ := cells.Get_String("B4")
	b4.PutValue_String("Q2")
	c4, _ := cells.Get_String("C4")
	c4.PutValue_Int(20)
	a5, _ := cells.Get_String("A5")
	a5.PutValue_String("East")
	b5, _ := cells.Get_String("B5")
	b5.PutValue_String("Q2")
	c5, _ := cells.Get_String("C5")
	c5.PutValue_Int(60)
	a6, _ := cells.Get_String("A6")
	a6.PutValue_String("North")
	b6, _ := cells.Get_String("B6")
	b6.PutValue_String("Q1")
	c6, _ := cells.Get_String("C6")
	c6.PutValue_Int(30)
	a7, _ := cells.Get_String("A7")
	a7.PutValue_String("North")
	b7, _ := cells.Get_String("B7")
	b7.PutValue_String("Q2")
	c7, _ := cells.Get_String("C7")
	c7.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// Go binding alert: a null cellName cannot be passed, so grand-total auto
	// sort is unavailable in this version. Rank by the selected value column instead.
	fmt.Println("Go binding alert: a null cellName cannot be passed, so grand-total auto sort is unavailable in this version; sorting by the selected value column instead.")
	// F6 is in the grand-total row of the sales value column.
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")
	pivotTable.CalculateData()
	setting, _ := regionField.GetSortSetting()
	sortType, _ := setting.GetSortType()
	fmt.Println(int32(sortType)) // This prints: 1
	isSortByLabels, _ := setting.IsSortByLabels()
	fmt.Println(isSortByLabels) // This prints: false
	sortBy, _ := setting.GetSortBy()
	fmt.Println(sortBy) // This prints: 0
	// GetCell is intentionally not printed because it returns a garbage string
	// after a cell-name sort in the Go binding.
	lineTypeSortedBy, _ := setting.GetLineTypeSortedBy()
	fmt.Println(int32(lineTypeSortedBy)) // This prints: 2
	isSimpleSort, _ := setting.IsSimpleSort()
	fmt.Println(isSimpleSort) // This prints: true
	workbook.Save_String("outputAutoSortSettings.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputAutoSortSettings.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	reloadedRowFields, _ := reloadedPivotTable.GetRowFields()
	reloadedRegionField, _ := reloadedRowFields.Get_Int(0)
	// The auto sort configuration survives saving and reloading the workbook.
	reloadedSetting, _ := reloadedRegionField.GetSortSetting()
	reloadedSortType, _ := reloadedSetting.GetSortType()
	fmt.Println(int32(reloadedSortType)) // This prints: 1
}
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [عرض أو تصفية أول 10 عناصر في الجدول المحوري](/cells/ar/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}