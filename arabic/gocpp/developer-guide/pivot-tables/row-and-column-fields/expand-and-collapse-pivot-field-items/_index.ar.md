---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلم كيفية توسيع عناصر حقول الجدول المحوري في جدول محوري في Excel أو طيها، وإدارة تفاصيل حقل الجدول المحوري بالكامل، والتحكم في أزرار التوسيع/الطي باستخدام Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, جدول محوري, توسيع, طي, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, الجدول المحوري في Excel
type: docs
weight: 100
url: /ar/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض PivotTable الذي يحتوي على حقول متعددة في منطقة الصفوف بنية هرمية. في بنية هرمية تحتوي على حقل خارجي `category` وحقل داخلي `product`، يحتوي كل عنصر من عناصر الفئة على عناصر المنتجات المقابلة أسفله.
يوفر Aspose.Cells ثلاث وسائل تحكم منفصلة لإدارة هذه البنية:
- يتحكم `PivotItem.IsDetailHidden` في حالة التوسيع أو الطي لعنصر من عناصر الجدول المحوري.
- تتحكم `PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()` في تفاصيل كل عنصر في الحقل.
- يتحكم `PivotTable.ShowDrill` في ظهور أزرار التوسيع والطي `+` و `-` في منطقة تسميات الصفوف.
حالة العنصر ووضوح الأزرار هما أمران منفصلان. يؤدي ضبط `ShowDrill` على `false` إلى إخفاء أزرار التوسيع والطي، لكنه لا يوسّع أي عناصر في الجدول المحوري ولا يطويها.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()` أسلوبين بلا معاملات، ويجب استدعاؤهما على نسخة `PivotField` المقصودة.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض PivotTable الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر فئة خارجي مع عناصر المنتج الداخلية أسفله.
- قد يصعب استعراض البنى الهرمية الكبيرة. يؤدي طي العناصر المحددة إلى إنشاء تقرير يركز على الملخصات، مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- تدعم Aspose.Cells التحكم على مستوى العنصر عبر `PivotItem.IsDetailHidden`، والتحكم على مستوى الحقل بالكامل عبر `PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()`، والتحكم في ظهور أزرار التوسيع/الطي عبر `PivotTable.ShowDrill`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
`PivotItem.IsDetailHidden` هي خاصية `bool` قابلة للتعيين. اضبطها على `true` لطي عنصر وإخفاء الصفوف التي يساهم بها حقل الصفوف الداخلي. اضبطها على `false` لتوسيع العنصر وإظهار تلك الصفوف مرة أخرى.
يستخدم نموذج البنية الهرمية `category` كحقل صفوف خارجي و`product` كحقل صفوف داخلي. استرجع عنصر `fruit` من خلال `PivotItemCollection`، على سبيل المثال `field.PivotItems["fruit"]`.
استخدم التسلسل التالي للتحكم في عنصر فردي:
1. أنشئ PivotTable للعينة باستخدام `sheet.PivotTables.Add("=A1:C6", 1, 4)`، واستخدم `PivotTable` الذي تم إرجاعه مباشرةً.
2. أضف `category` إلى منطقة الصفوف أولًا و`product` إلى منطقة الصفوف ثانيًا. أضف `amount` إلى منطقة البيانات.
3. استحصل على `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف في PivotTable.
4. اضبط `field.PivotItems["fruit"].IsDetailHidden` على `true` لطي عنصر `fruit` فقط.
5. استدع `pivotTable.CalculateData()` لتحديث تخطيط PivotTable المعروض.
6. اقرأ `field.PivotItems["fruit"].IsDetailHidden` مرة أخرى وتحقق من أن قيمته `true`.
7. احفظ المصنف باسم `outputExpandCollapsePivotItem.xlsx`.
لتوسيع العنصر نفسه لاحقًا، اضبط خاصية `IsDetailHidden` على `false` واستدع `pivotTable.CalculateData()` مرة أخرى.
يكون التخطيط المتوقع قبل طي `fruit` كما يلي:
- يحتوي `fruit` على إجمالي فرعي بقيمة `105` ويعرض `apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25`.
- يحتوي `vegetable` على إجمالي فرعي بقيمة `60` ويعرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- يساوي `Grand Total` القيمة `165`.
بعد طي `fruit` فقط:
- تُخفى صفوف `fruit` الفرعية، ويعرض صف `fruit` القيمة `105`.
- يبقى `vegetable` موسّعًا ويعرض `60`، مع عرض `carrot` للقيمة `20` و`potato` للقيمة `40`.
- يبقى `Grand Total` بقيمة `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	fruitItem.SetIsDetailHidden(true)
	pivotTable.CalculateData()
	// The fruit pivot item stays collapsed, so its IsDetailHidden reads true.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	isDetailHidden, _ := fruitItem.IsDetailHidden()
	fmt.Println(isDetailHidden) // This prints: true
	currentDirectory, err := os.Getwd()
	if err != nil {
		panic(err)
	}
	outputPath := filepath.Join(currentDirectory, "outputExpandCollapsePivotItem.xlsx")
	if err := workbook.Save_String(outputPath); err != nil {
		panic(err)
	}
	if _, err := os.Stat(outputPath); err != nil {
		if os.IsNotExist(err) {
			panic("The output workbook was not created.")
		}
		panic(err)
	}
}
```

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
يطوي `PivotField.HideAllDetails()` جميع العناصر في الحقل المحدد، بينما يوسّع `PivotField.ShowAllDetails()` جميع العناصر التي كانت مطوية سابقًا في ذلك الحقل. لا يقبل أي من الأسلوبين معاملات.
طبّق العملية على حقل `category` الخارجي بحيث تتأثر تفاصيل `product` الداخلية الموجودة أسفل كل فئة. استدع `pivotTable.CalculateData()` بعد كل عملية لتحديث التخطيط المعروض.
استخدم التسلسل التالي للتحكم في الحقل بأكمله:
1. أنشئ PivotTable النموذجي نفسه، مع وجود `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. استحصل على `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف.
3. استدع `categoryField.HideAllDetails()` من دون معاملات.
4. استدع `pivotTable.CalculateData()`.
5. تأكد من بقاء `fruit` بقيمة `105` و`vegetable` بقيمة `60` و`Grand Total` بقيمة `165` فقط.
6. استدع `categoryField.ShowAllDetails()` من دون معاملات.
7. استدع `pivotTable.CalculateData()` مرة أخرى.
8. تأكد من استعادة البنية الهرمية الكاملة.
9. احفظ المصنف باسم `outputExpandCollapsePivotField.xlsx`.
تحتوي البنية الهرمية المستعادة على `fruit` بقيمة `105`، و`apple` بقيمة `50`، و`banana` بقيمة `30`، و`cherry` بقيمة `25`، و`vegetable` بقيمة `60`، و`carrot` بقيمة `20`، و`potato` بقيمة `40`، و`Grand Total` بقيمة `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	sheet, _ := wss.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	categoryField.HideAllDetails()
	pivotTable.CalculateData()
	// Every category item is collapsed after HideAllDetails.
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	vegetableItem, _ := pivotItems.Get_String("vegetable")
	fruitHidden, _ := fruitItem.IsDetailHidden()
	vegetableHidden, _ := vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: true
	fmt.Println(vegetableHidden) // This prints: true
	categoryField.ShowAllDetails()
	pivotTable.CalculateData()
	// Every category item is expanded again after ShowAllDetails.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	vegetableItem, _ = pivotItems.Get_String("vegetable")
	fruitHidden, _ = fruitItem.IsDetailHidden()
	vegetableHidden, _ = vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: false
	fmt.Println(vegetableHidden) // This prints: false
	currentDir, _ := os.Getwd()
	outputPath := filepath.Join(currentDir, "outputExpandCollapsePivotField.xlsx")
	workbook.Save_String(outputPath)
}
```

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
`PivotTable.ShowDrill` هي خاصية `bool` عادية بقيمة افتراضية `true`. تقابل خيار **إظهار أزرار التوسيع/الطي** في Excel ضمن خيارات PivotTable.
اضبط `ShowDrill` على `false` لإخفاء أزرار التوسيع والطي `+` و `-` بجوار تسميات الصفوف. تُخزَّن الخاصية في تعريف PivotTable باسم السمة `showDrill` وتظل كما هي بعد حفظ المصنف وإعادة تحميله.
يتحكم `ShowDrill` في ظهور الأزرار فقط. ولا يغيّر العناصر التي يتم توسيعها أو طيها. لا تخلطه مع `EnableDrilldown`، الذي يتحكم في الانتقال إلى صفوف المصدر بالنقر المزدوج بدلًا من عرض أدوات توسيع البنية الهرمية.
استخدم التسلسل التالي لإخفاء الأزرار والتحقق من حفظ الإعداد:
1. أنشئ PivotTable النموذجي نفسه، مع وجود `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. تأكد من أن قيمة `ShowDrill` في PivotTable الجديد هي `true`.
3. اضبط `pivotTable.ShowDrill` على `false` من دون تغيير `EnableDrilldown`.
4. استدع `pivotTable.CalculateData()` لتحديث تخطيط PivotTable.
5. احفظ المصنف باسم `outputShowDrillButtons.xlsx`.
6. أعد فتح المصنف المحفوظ، وافحص PivotTable الأول في ورقة العمل الأولى، وتحقق من أن `ShowDrill` يظل على `false`.
لم تعد الأزرار `+` و `-` تظهر بجوار تسميات الصفوف. تحتفظ عناصر الجدول المحوري بحالة التوسيع الحالية. ونظرًا إلى أن العينة لا تطوي أي عناصر صراحةً، يظل التوسيع الافتراضي للبنية الهرمية ساريًا.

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
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("product")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("amount")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("apple")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(50)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("banana")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("potato")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	// A new PivotTable shows the expand/collapse buttons by default.
	showDrill, _ := pivotTable.GetShowDrill()
	fmt.Println(showDrill) // This prints: true
	pivotTable.SetShowDrill(false)
	pivotTable.CalculateData()
	workbook.Save_String("outputShowDrillButtons.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputShowDrillButtons.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	// ShowDrill stays disabled after the workbook is saved and reloaded.
	reloadedShowDrill, _ := reloadedPivotTable.GetShowDrill()
	fmt.Println(reloadedShowDrill) // This prints: false
}
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [عرض أفضل 10 أو الترشيح في الجدول المحوري](/cells/ar/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}