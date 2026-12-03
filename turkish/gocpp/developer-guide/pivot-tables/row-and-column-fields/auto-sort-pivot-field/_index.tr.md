---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Excel özet tablosundaki bir pivot alanını etiketlere, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak nasıl sıralayacağınızı ve Aspose.Cells for Go via C++ ile otomatik sıralama ayarlarını nasıl geri okuyacağınızı öğrenin.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, özet tablo, otomatik sıralama, PivotField, SortBy, SortOrder, SortSetting, genel toplam, C++, Excel özet tablosu
type: docs
weight: 110
url: /tr/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir pivot alanı öğelerini kaynak sırasında tutar. Aspose.Cells, Excel özet tablosunun **AutoSort** seçeneklerine karşılık gelen `PivotField.SortBy` metotları aracılığıyla bir pivot alanının öğelerini otomatik olarak sıralayabilir:
- `PivotField.SortBy(SortOrder)`, öğeleri başlıklarına, yani etiketlerine göre sıralar.
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)`, öğeleri bir veri alanının değerlerine göre sıralar. Go bağlaması `null` bir `cellName` geçemez ve boş bir `cellName` değerini de reddeder; bu nedenle öğeleri seçili sütuna veya satıra göre sıralamak için değer sütunu veya değer satırı içindeki bir hücrenin adını belirtin. Aşağıdaki genel toplam örneği, veri sütununun genel toplam hücresi olan `F6` hücresine göre sıralama yapar ve genel toplam sırasını oluşturur.
- `PivotField.GetSortSetting()`, uygulanan otomatik sıralama yapılandırmasını bir `PivotFieldSortSetting` nesnesi olarak geri okur.
`fieldSortedBy` bağımsız değişkeni, öğeleri sıralayan veri alanının sıfırdan başlayan dizinidir: `0` ilk veri alanını, `1` ise ikinci veri alanını belirtir. `SortOrder`, `SortOrder_Ascending`, `SortOrder_Descending` ve `SortOrder_Natural` değerlerini sunar; burada `SortOrder_Natural` öğeleri kaynak sırasında tutar.
Bir sıralama uygulandıktan sonra, görüntülenen özet tablo alanının yeni öğe sırasını yansıtması için `PivotTable.CalculateData()` çağrısı yapın. Alanın `GetPivotItems()` koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örnekler, özet tablo alanındaki görüntülenen hücreleri okur.

{{% alert color="primary" %}}
Kullanımdan kaldırılmış klasik otomatik sıralama üyeleri (`IsAutoSort`, `IsAscendSort`, `AutoSortField`, `NonAutoSortDefault` ve `PivotLineType` türünü alan `SortBy` aşırı yüklemesi) Go bağlamasına dahil edilmemiştir. Bunun yerine `SortBy_SortOrder`, `SortBy_SortOrder_Int_String` ve `GetSortSetting()` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bölgeleri kaynak sırasında listeleyen bir özet tabloyu incelemek zordur. Satır alanını etiketine göre alfabetik olarak sıralamak, kararlı ve öngörülebilir bir sıra sağlar.
- Bir satış raporu, en başarılı performans gösterenler başta olduğunda daha iyi okunur. Bir satır alanını, bir veri alanının genel toplamlarına göre azalan sırada sıralamak, en yüksek toplamı üste taşır.
- Bir özet tablo bir alanı sütun alanına yerleştirdiğinde, önemli sıralama genellikle yalnızca tek bir satırla ilgilidir; örneğin tek bir çeyreğin veya bölgenin değerleri. Seçili bir satıra veya sütuna göre sıralama, genel toplamlar yerine öğeleri belirli bir satır veya sütunun değerlerine göre sıralar.
- Kaydedilmiş çalışma kitaplarını yeniden açan bir iş akışı, herhangi bir sıralamayı yeniden uygulamadan `PivotField.GetSortSetting()` aracılığıyla mevcut otomatik sıralama yapılandırmasını doğrulayabilir.

## **Etikete Göre Sıralama**
`PivotField.SortBy(SortOrder)`, bir pivot alanının öğelerini başlıklarına göre sıralar. Bir satır alanına uygulandığında, `PivotTable.CalculateData()` çağrısından sonra satır etiketleri alfabetik olarak artan sırada görünür.
Örnek veri, alfabetik olmayan kaynak sırasında üç bölge içerir: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Bir satır alanını etikete göre sıralamak için aşağıdaki sırayı kullanın:
1. `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` çağrısıyla örnek özet tablosunu oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır alanına ve `sales` alanını veri alanına ekleyin.
3. Bir kez `pivotTable.CalculateData()` çağırarak özet tablo gövdesinin oluşmasını sağlayın.
4. Satır alanı üzerinde `regionField.SortBy_SortOrder(SortOrder_Ascending)` çağrısını yapın.
5. `pivotTable.CalculateData()` çağrısını yeniden yapın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satırlar, kaynak sırası olan `West`, `East`, `North` yerine `East`, `North`, `West` sırasına değişir.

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
Alan zaten değere dayalı bir otomatik sıralama yapılandırması taşıyorsa, tek argümanlı `SortBy_SortOrder` çağrısı yalnızca bu yapılandırmanın yönünü değiştirir; alanı yeniden etiket sıralamasına geçirmez. Etkin modu doğrulamak için `PivotField.GetSortSetting().IsSortByLabels()` çağrısını kontrol edin.
{{% /alert %}}

{{% alert color="warning" %}}
**Go bağlama notu (v26.10)**: `SortBy_SortOrder` veya `SortBy_SortOrder_Int_String` aracılığıyla uygulanan her otomatik sıralamadan sonra — yukarıdaki etiket sıralaması ve aşağıdaki `F6`/`G7`/`H4` örnekleri dâhil — sıralanan alanın ilk görüntülenen öğesinin başlığı, etiketi yerine ara sıra biçim bozuk bir dize olarak okunabilir. Bu durumun çalıştırmaların yaklaşık yarısında görüldüğü ve hatalı değerin kaydedilen çalışma kitabına da taşınabileceği gözlemlenmiştir. Sıralamanın oluşturduğu öğe sırası doğrudur ve otomatik sıralama ayarları etkilenmez; yalnızca söz konusu tek görüntülenen dize bozulur. Bu nedenle bu sayfadaki örnekler, garantili bir çıktı yerine beklenen sıralamalarını metin olarak açıklar. Görüntülenen bir başlık bozuk görünüyorsa örneği yeniden çalıştırın ve kaydedilen çalışma kitabını yeniden açın.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)`, bir pivot alanının öğelerini başlıkları yerine bir veri alanının değerlerine göre sıralar. Go bağlaması `null` bir `cellName` geçemez ve boş bir `cellName` değerini `Invalid cell name` hatasıyla reddeder; bu nedenle genel toplam sıralaması, veri sütununun genel toplam hücresi olan `F6` hücresi üzerinden gerçekleştirilir. Bölgeleri tek değer sütunundaki sayılara göre sıralamak, tam olarak genel toplam sırasını oluşturur.
Örnek veride bölge toplamları `West` için `60`, `East` için `70` ve `North` için `80` değeridir. Bu nedenle genel toplamlara göre azalan sıralama, `North` bölgesini en üste taşır.
Bir satır alanını genel toplamlara göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanının satır alanında, `sales` alanının ise tek veri alanı olarak bulunduğu aynı örnek özet tablosunu oluşturun.
2. Bir kez `pivotTable.CalculateData()` çağırarak özet tablo gövdesinin oluşmasını sağlayın.
3. Bölgeleri `sales` sütununun genel toplam değerlerine göre sıralamak için `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")` çağrısını yapın.
4. `pivotTable.CalculateData()` çağrısını yeniden yapın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` sırası yerine `North`, `East`, `West` sırasına değişir.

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

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Aynı üç argümanlı aşırı yükleme, `cellName` belirli bir sütun veya satır içindeki bir hücreyi belirttiğinde öğeleri seçili sütun veya satırın değerlerine göre sıralar. Bir satır alanı için değer sütunundaki herhangi bir hücre kullanılabilir; hücre bir gövde hücresi, genel toplam hücresi veya sütun başlığı hücresi olabilir. Aspose.Cells hücreyi ait olduğu sütuna çözümlediği için bu hücrelerin tümü uygundur. Bunun aynısı, bir sütun alanı için değer satırında da geçerlidir. Örnekler genel toplam hücresini kullanır. Değer sütunlarının dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablo alanının dışındaki bir hücre durumunda Go bağlaması aralık dışı hata döndürür.
Bu örnekte `quarter` alanı sütun alanına yerleştirilir. Görüntülenen özet tablo `E2` hücresinden başlar; bu nedenle çeyrek başlıkları `3` satırında bulunur, bölge satırları `4` ile `6` arasındaki satırlarda yer alır ve genel toplam satırı `7` satırıdır. `G` sütunu `Q2` değerlerini içerir; dolayısıyla `G7`, `Q2` sütununun genel toplam hücresidir.
Bir satır alanını seçili bir sütuna göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` alanını satır alanında, `quarter` alanını sütun alanında ve `sales` alanını veri alanında içeren örnek özet tablosunu oluşturun.
2. Bir kez `pivotTable.CalculateData()` çağırarak özet tablo gövdesinin oluşmasını sağlayın.
3. Bölgeleri `Q2` sütununun değerlerine göre sıralamak için `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")` çağrısını yapın.
4. `pivotTable.CalculateData()` çağrısını yeniden yapın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri `East` için `60`, `North` için `50` ve `West` için `20` olduğundan, azalan sıralama `East`, `North`, `West` sırasını oluşturur. Görüntülenen başlıklar hakkında yukarıdaki Go bağlama notuna bakın.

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

Bir sütun alanı da aynı şekilde sıralanır; ancak bu durumda seçili hücre bir satırı belirler. Genel toplam sütunu `H` sütunudur ve `West` satırı `4` satırıdır; bu nedenle `H4`, `West` satırının genel toplam hücresidir. `West` satırında `Q1` için `40`, `Q2` için `20` bulunduğundan, bu satıra göre azalan sıralamada `Q1`, `Q2` değerinden önce gelir.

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

## **Otomatik Sıralama Ayarlarını Alma**
`PivotField.GetSortSetting()`, alana şu anda uygulanan otomatik sıralama yapılandırmasını bir `PivotFieldSortSetting` nesnesi olarak döndürür. Üyeleri, alanın nasıl sıralandığını bildirir:
- `GetSortType()` sıralama yönünü döndürür: artan sıralama için `0`, azalan sıralama için `1` ve öğeleri kaynak sırasında tutan `SortOrder_Natural` için `2`. Yeni bir alan `2` bildirir.
- `IsSortByLabels()`, öğeler başlıklarına göre sıralandığında `true` döndürür.
- `GetSortBy()`, öğeleri sıralayan veri alanının sıfırdan başlayan dizinini döndürür; alan etiketlere göre sıralandığında ise `-1` değerini döndürür.
- `GetCell()`, seçili değer sütununu veya satırını belirleyen hücrenin adını döndürür. Bu bağlama sürümünde, hücre adına göre sıralamadan sonra biçim bozuk bir dize döndürür; bu nedenle aşağıdaki örnek bu değeri yazdırmaz.
- `GetLineTypeSortedBy()`, öğeler genel toplamlara göre sıralandığında `2` (`GrandTotal`), seçili bir satıra veya sütuna göre sıralandığında ise `0` (`Regular`) döndürür. Bir etiket sıralaması da `2` bildirdiğinden, modları birbirinden ayıran üye `IsSortByLabels()` olur.
- `IsSimpleSort()`, yeni bir alan için `true` döndürür ve `SortBy` metotları uygulandıktan sonra da `true` kalır.
Bu yapılandırma `PivotTable` ile birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.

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

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Özet Tabloda İlk 10'un Gösterilmesi veya Filtrelenmesi](/cells/tr/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}