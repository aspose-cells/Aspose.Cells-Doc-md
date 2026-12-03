---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Bir pivot alanını Excel özet tablosunda etiketlere, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak sıralamayı ve Aspose.Cells for .NET kullanarak otomatik sıralama ayarlarını okumayı öğrenin.
keywords: Aspose.Cells, .NET, özet tablo, otomatik sıralama, PivotField, SortBy, SortOrder, SortSetting, genel toplam, C#, Excel özet tablosu
type: docs
weight: 110
url: /tr/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir pivot alanı öğelerini kaynak sırasında tutar. Aspose.Cells, bir pivot alanının öğelerini Excel özet tablosundaki **AutoSort** seçeneklerine karşılık gelen `PivotField.SortBy` metotlarıyla otomatik olarak sıralayabilir:
- `PivotField.SortBy(SortOrder)` öğeleri etiketlerine göre sıralar; bu, etiket sıralamasıdır.
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` öğeleri bir veri alanının değerlerine göre sıralar. `cellName` parametresi olarak `null` geçirildiğinde öğeler genel toplamlara göre sıralanır. Alternatif olarak, değer sütunu veya değer satırı içindeki bir hücrenin adı geçirilerek öğeler yalnızca seçilen sütun ya da satıra göre sıralanır.
- `PivotField.SortSetting`, uygulanan otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak geri okur.
`fieldSortedBy` parametresi, öğeleri sıralayan veri alanının sıfırdan başlayan dizinidir; dolayısıyla `0` veri alanındaki ilk alana, `1` ise ikinci alana karşılık gelir. `SortOrder`, `Ascending`, `Descending` ve `Natural` seçeneklerini sunar; `Natural`, öğeleri kaynak sırasında tutar.
Bir sıralama uygulandıktan sonra, görüntülenen özet tablo bölgesinin yeni öğe sırasını yansıtması için `PivotTable.CalculateData()` çağırın. Alanın kendi `PivotItems` koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örnekler, özet tablo bölgesinde görüntülenen hücreleri okur.

{{% alert color="primary" %}}
`PivotField.IsAutoSort`, `PivotField.IsAscendSort`, `PivotField.AutoSortField` ve `PivotField.NonAutoSortDefault` kullanımdan kaldırılmıştır. İki parametreli `SortBy(SortOrder, int)` aşırı yüklemesi ve dört parametreli `SortBy(SortOrder, int, PivotLineType, string)` aşırı yüklemesi de kullanımdan kaldırılmıştır. Bunun yerine, bir ve üç parametreli `SortBy` metotlarını `PivotField.SortSetting` ile birlikte kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bölgeleri kaynak sırasında listeleyen bir özet tabloyu taramak zordur. Satır alanını etiketine göre alfabetik olarak sıralamak, kararlı ve öngörülebilir bir düzen sağlar.
- En iyi performansı gösterenlerin başta yer aldığı satış raporları daha kolay okunur. Bir satır alanını bir veri alanının genel toplamlarına göre azalan düzende sıralamak, en yüksek toplamı en üste taşır.
- Bir özet tabloda alan, sütun alanına yerleştirildiğinde, sıralama genellikle tek bir satıra özgü değerlere dayanır; örneğin tek bir çeyreğin veya bölgenin değerlerine. Seçili bir satır veya sütuna göre sıralama, öğeleri genel toplamlar yerine belirli bir satır veya sütunun değerlerine göre sıralar.
- Kaydedilen çalışma kitaplarını yeniden açan bir iş akışı, herhangi bir sıralamayı yeniden uygulamadan `PivotField.SortSetting` aracılığıyla mevcut otomatik sıralama yapılandırmasını doğrulayabilir.

## **Etikete Göre Sıralama**
`PivotField.SortBy(SortOrder)`, bir pivot alanının öğelerini etiketlerine göre sıralar. Bir satır alanına uygulandığında, `PivotTable.CalculateData()` çağrıldıktan sonra satır etiketleri artan alfabetik sırada görünür.
Örnek veri, alfabetik olmayan bir kaynak sırasında bulunan üç bölge içerir: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Bir satır alanını etikete göre sıralamak için aşağıdaki sırayı kullanın:
1. Örnek özet tabloyu `worksheet.PivotTables.Add("=A1:C7", 1, 4)` ile oluşturun ve dönen `PivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır alanına ve `sales` alanını veri alanına ekleyin.
3. Pivot gövdesinin oluşmasını sağlamak için `pivotTable.CalculateData()` metodunu bir kez çağırın.
4. Satır alanı üzerinde `regionField.SortBy(SortOrder.Ascending)` çağırın.
5. `pivotTable.CalculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satır etiketleri, kaynak sırasındaki `West`, `East`, `North` sırasından aşağıdaki alfabetik sıraya geçer.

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
Alan üzerinde zaten değere dayalı bir otomatik sıralama yapılandırması uygulanmışsa, tek parametreli `SortBy(SortOrder)` çağrısı yalnızca bu yapılandırmanın yönünü değiştirir; alanı etiket sıralamasına geri döndürmez. Etkin modu doğrulamak için `PivotField.SortSetting.IsSortByLabels` üyesini kontrol edin.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)`, bir pivot alanının öğelerini etiketleri yerine bir veri alanının değerlerine göre sıralar. `cellName` `null` olduğunda, öğeler `fieldSortedBy` ile belirtilen veri alanının genel toplamlarına göre sıralanır.
Örnek veride bölge toplamları `West` için `60`, `East` için `70` ve `North` için `80` şeklindedir. Bu nedenle genel toplamlara göre azalan sıralama, `North` öğesini en üste taşır.
Bir satır alanını genel toplamlara göre sıralamak için aşağıdaki sırayı kullanın:
1. Aynı örnek özet tabloyu, `region` alanı satır alanında ve `sales` tek veri alanı olacak şekilde oluşturun.
2. Pivot gövdesinin oluşmasını sağlamak için `pivotTable.CalculateData()` metodunu bir kez çağırın.
3. `regionField.SortBy(SortOrder.Descending, 0, null)` çağırarak bölgeleri, `0` dizinindeki veri alanının genel toplamlarına göre sıralayın.
4. `pivotTable.CalculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satır etiketleri, kaynak sırasındaki `West`, `East`, `North` sırasından genel toplamlara göre aşağıdaki sıralamaya geçer.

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

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Aynı üç parametreli aşırı yükleme, `cellName` seçilen sütun veya satır içindeki bir hücreyi belirttiğinde öğeleri bu sütun veya satırın değerlerine göre sıralar. Bir satır alanı için, değer sütununun gövde hücresi, genel toplam hücresi veya sütun başlığı hücresi olması fark etmez; Aspose.Cells hücreyi ait olduğu sütuna çözdüğü için değer sütunundaki herhangi bir hücre kullanılabilir. Aynı durum, bir sütun alanı için değer satırında da geçerlidir. Örnekler genel toplam hücresini kullanır. Değer sütunlarının dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablo bölgesinin dışındaki bir hücre, `ArgumentOutOfRangeException` istisnası oluşturur.
Örnekte `quarter` artık sütun alanına yerleştirilir. Görüntülenen pivot `E2` hücresinden başladığı için çeyrek başlıkları `3` numaralı satırda, bölge satırları `4` ile `6` arasında ve genel toplam satırı `7` numaralı satırda yer alır. `G` sütunu `Q2` değerlerini içerdiğinden `G7`, `Q2` sütununun genel toplam hücresidir.
Bir satır alanını seçili bir sütuna göre sıralamak için aşağıdaki sırayı kullanın:
1. `region` satır alanında, `quarter` sütun alanında ve `sales` veri alanında olacak şekilde örnek özet tabloyu oluşturun.
2. Pivot gövdesinin oluşmasını sağlamak için `pivotTable.CalculateData()` metodunu bir kez çağırın.
3. `regionField.SortBy(SortOrder.Descending, 0, "G7")` çağırarak bölgeleri `Q2` sütununun değerlerine göre sıralayın.
4. `pivotTable.CalculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri `East` için `60`, `North` için `50` ve `West` için `20` olduğundan, azalan sıralama aşağıdaki sırayı oluşturur.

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

Bir sütun alanı da aynı şekilde sıralanır; ancak burada seçilen hücre bir satırı belirtir. Genel toplam sütunu `H`, `West` satırı ise `4` numaralı satır olduğundan `H4`, `West` satırının genel toplam hücresidir. `West` satırında `Q1` için `40` ve `Q2` için `20` bulunduğundan, bu satıra göre azalan sıralama `Q1` değerini `Q2` değerinden önce yerleştirir.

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

## **Otomatik Sıralama Ayarlarını Alma**
`PivotField.SortSetting`, alana şu anda uygulanmış otomatik sıralama yapılandırmasını `PivotFieldSortSetting` nesnesi olarak döndürür. Üyeleri, alanın nasıl sıralandığını bildirir:
- `SortType`, sıralama yönünü `Ascending` veya `Descending` gibi bir `SortOrder` değeri olarak döndürür. Yeni bir alan `Natural` bildirir; bu, öğeleri kaynak sırasında tutar.
- `IsSortByLabels`, öğeler etiketlerine göre sıralandığında `true` döndürür.
- `SortBy`, öğeleri sıralayan veri alanının sıfırdan başlayan dizinini döndürür; alan etiketlere göre sıralıyorsa `-1` değerini döndürür.
- `Cell`, seçili değer sütununu veya satırını belirleyen hücrenin adını döndürür; etiket ve genel toplam sıralamalarında `null` döndürür.
- `LineTypeSortedBy`, genel toplamlara göre sıralama yapıldığında `GrandTotal`, seçili bir satır veya sütuna göre sıralandığında `Regular` döndürür. Etiket sıralaması da `GrandTotal` bildirdiğinden, modları ayırt etmek için `IsSortByLabels` üyesi kullanılır.
- `IsSimpleSort`, yeni bir alan için `true` döndürür ve `SortBy` metotları uygulandıktan sonra da `true` kalır.
Yapılandırma özet tabloyla birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.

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

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/net/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/net/discrete-group-pivot-fields/)
- [Özet Tabloda İlk 10'u Gösterme veya Filtreleme](/cells/tr/net/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}