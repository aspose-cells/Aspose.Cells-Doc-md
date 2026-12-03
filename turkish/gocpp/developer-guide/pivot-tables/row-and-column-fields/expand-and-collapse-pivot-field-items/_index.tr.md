---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for Go via C++ ile Excel pivot tablosundaki pivot alanı öğelerini nasıl genişleteceğinizi veya daraltacağınızı, bir pivot alanının tüm ayrıntılarını nasıl yöneteceğinizi ve genişletme/daraltma düğmelerinin görünürlüğünü nasıl kontrol edeceğinizi öğrenin.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, özet tablosu, genişletme, daraltma, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, Excel özet tablosu
type: docs
weight: 100
url: /tr/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan bulunan bir `PivotTable` hiyerarşik bir görünüm gösterir. Dış `category` alanını ve iç `product` alanını içeren bir hiyerarşide, her kategori öğesinin altında kendisine karşılık gelen ürün öğeleri bulunur.
Aspose.Cells bu hiyerarşiyi yönetmek için üç ayrı kontrol sağlar:
- `PivotItem.IsDetailHidden`, tek bir özet tablosu öğesinin genişletilmiş veya daraltılmış durumunu kontrol eder.
- `PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()`, bir alandaki her öğenin ayrıntılarını kontrol eder.
- `PivotTable.ShowDrill`, genişletme/daraltma `+` ve `-` düğmelerinin satır etiketi alanında görünüp görünmediğini kontrol eder.
Öğe durumu ile düğme görünürlüğü birbirinden bağımsızdır. `ShowDrill` değerini `false` olarak ayarlamak, genişletme/daraltma düğmelerini gizler; ancak hiçbir özet tablosu öğesini genişletmez veya daraltmaz.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()` parametresiz metotlardır ve hedeflenen `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan içeren bir `PivotTable`, her dış kategori öğesini altındaki iç ürün öğeleriyle birlikte gösterir.
- Geniş hiyerarşilerde öğeleri tarayıp incelemek zorlaşabilir. Seçili öğeleri daraltmak, kullanıcıların gerektiğinde ilgili öğeleri genişletmesine olanak tanırken öncelikli özet gösteren bir rapor oluşturur.
- Aspose.Cells, `PivotItem.IsDetailHidden` aracılığıyla öğe düzeyinde kontrolü, `PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()` aracılığıyla alan düzeyinde kontrolü ve `PivotTable.ShowDrill` aracılığıyla genişletme/daraltma düğmelerinin görünürlüğü kontrolünü destekler.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.IsDetailHidden`, değeri ayarlanabilen bir `bool` özelliğidir. Bir öğeyi daraltmak ve iç satır alanından gelen satırları gizlemek için bu değeri `true` olarak ayarlayın. Öğeyi genişletmek ve söz konusu satırları yeniden göstermek için değeri `false` olarak ayarlayın.
Örnek hiyerarşide dış satır alanı olarak `category`, iç satır alanı olarak `product` kullanılır. `fruit` öğesini `PivotItemCollection` üzerinden alın; örneğin `field.PivotItems["fruit"]`.
Tek bir öğeyi kontrol etmek için aşağıdaki sırayı kullanın:
1. `sheet.PivotTables.Add("=A1:C6", 1, 4)` kullanarak örnek `PivotTable` oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. Önce `category` alanını, ardından `product` alanını satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. `PivotTable` nesnesinin satır alanları koleksiyonundan `category` alanına ait `PivotField` nesnesini edinin.
4. Yalnızca `fruit` öğesini daraltmak için `field.PivotItems["fruit"].IsDetailHidden` değerini `true` olarak ayarlayın.
5. Görüntülenen `PivotTable` düzenini yenilemek üzere `pivotTable.CalculateData()` çağırın.
6. `field.PivotItems["fruit"].IsDetailHidden` değerini yeniden okuyun ve değerinin `true` olduğunu doğrulayın.
7. Çalışma kitabını `outputExpandCollapsePivotItem.xlsx` olarak kaydedin.
Aynı öğeyi daha sonra genişletmek için `IsDetailHidden` özelliğini `false` olarak ayarlayın ve `pivotTable.CalculateData()` çağrısını tekrarlayın.
`fruit` daraltılmadan önce beklenen düzen şöyledir:
- `fruit` öğesinin ara toplamı `105`'tir; öğe, `apple` için `50`, `banana` için `30` ve `cherry` için `25` değerlerini gösterir.
- `vegetable` öğesinin ara toplamı `60`'tır; öğe, `carrot` için `20` ve `potato` için `40` değerlerini gösterir.
- `Grand Total` değeri `165`'tir.
Yalnızca `fruit` daraltıldıktan sonra:
- `fruit` öğesinin alt satırları gizlenir ve `fruit` satırı `105` değerini gösterir.
- `vegetable` genişletilmiş olarak kalır ve `60` değerini gösterir; `carrot` satırında `20`, `potato` satırında `40` değeri bulunur.
- `Grand Total` değeri `165` olarak kalır.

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

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.HideAllDetails()`, seçili alandaki tüm öğeleri daraltır; `PivotField.ShowAllDetails()` ise bu alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da parametre almaz.
İşlemi dış `category` alanına uygulayın; böylece her kategorinin altındaki iç `product` ayrıntıları da etkilenir. Görüntülenen düzeni yenilemek için her işlemden sonra `pivotTable.CalculateData()` çağırın.
Tüm alanı kontrol etmek için aşağıdaki sırayı kullanın:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyerek aynı örnek `PivotTable` oluşturun.
2. Satır alanları koleksiyonundan `category` alanına ait `PivotField` nesnesini edinin.
3. `categoryField.HideAllDetails()` metotunu parametresiz olarak çağırın.
4. `pivotTable.CalculateData()` çağırın.
5. Yalnızca `fruit` için `105`, `vegetable` için `60` ve `Grand Total` için `165` değerlerinin kaldığını doğrulayın.
6. `categoryField.ShowAllDetails()` metotunu parametresiz olarak çağırın.
7. `pivotTable.CalculateData()` çağrısını tekrarlayın.
8. Tam hiyerarşinin yeniden oluştuğunu doğrulayın.
9. Çalışma kitabını `outputExpandCollapsePivotField.xlsx` olarak kaydedin.
Yeniden oluşturulan hiyerarşide `fruit` için `105`, `apple` için `50`, `banana` için `30`, `cherry` için `25`, `vegetable` için `60`, `carrot` için `20`, `potato` için `40` ve `Grand Total` için `165` değerleri bulunur.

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

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable.ShowDrill`, varsayılan değeri `true` olan doğrudan ayarlanabilen bir `bool` özelliğidir. Excel'in **Özet Tablosu Seçenekleri** bölümünde yer alan **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
Satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizlemek için `ShowDrill` değerini `false` olarak ayarlayın. Bu özellik, `PivotTable` tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
`ShowDrill` yalnızca düğmelerin görünürlüğünü kontrol eder. Hangi özet tablosu öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. Hiyerarşik genişletme denetimlerinin görüntülenmesiyle ilgili `ShowDrill` özelliğini, kaynak satırlarına çift tıklayarak ayrıntıya gitme işlevini kontrol eden `EnableDrilldown` özelliğiyle karıştırmayın.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için aşağıdaki sırayı kullanın:
1. `category` ve `product` alanlarını bu sırayla satır alanına, `amount` alanını ise veri alanına ekleyerek aynı örnek `PivotTable` oluşturun.
2. Yeni `PivotTable` nesnesinin `ShowDrill` değerinin `true` olduğunu doğrulayın.
3. `EnableDrilldown` değerini değiştirmeden `pivotTable.ShowDrill` değerini `false` olarak ayarlayın.
4. Görüntülenen `PivotTable` düzenini yenilemek üzere `pivotTable.CalculateData()` çağırın.
5. Çalışma kitabını `outputShowDrillButtons.xlsx` olarak kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın, ilk çalışma sayfasındaki ilk `PivotTable` nesnesini inceleyin ve `ShowDrill` değerinin `false` olarak kaldığını doğrulayın.
`+` ve `-` düğmeleri artık satır etiketlerinin yanında görünmez. Özet tablosu öğelerinin genişletilmiş veya daraltılmış durumları değişmez. Örnekte hiçbir öğe açıkça daraltılmadığı için hiyerarşi varsayılan genişletilmiş durumunu korur.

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

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Özet Tablosunda İlk 10'u Göster veya Filtrele](/cells/tr/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}