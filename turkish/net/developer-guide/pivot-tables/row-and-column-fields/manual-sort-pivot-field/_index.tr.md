---
title: Pivot Alanını Manuel Sıralama
linktitle: Pivot Alanını Manuel Sıralama
description: Aspose.Cells for .NET kullanarak PivotTable alanı öğelerini göreceli hareketler, mutlak konumlar, öğe takasları ve üst düğüm hareketleri ile manuel olarak sıralayın.
keywords: Aspose.Cells, .NET, Pivot Tablosu, Pivot Alanı, manuel sıralama, Pivot Öğeler, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /tr/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Microsoft Excel, kullanıcıların bir PivotTable alanının öğelerini istediği konuma sürüklemelerine izin verir. Görüntülenen özel sıralama, hem kaynak veri sırasından hem de alfabetik sıradan farklı olabilir.
Aspose.Cells for .NET 26.11, manuel öğe sırası oluşturmak için birkaç güncel API sağlar:
- `PivotItem.Move(int offset)` bir öğeyi göreceli bir konum sayısı kadar yukarı ya da aşağı hareket ettirir.
- `PivotItem.Position` bir öğenin alanı içindeki sıfır-bazlı konumunu alır ya da ayarlar.
- `PivotItemCollection.SwapItem(int index1, int index2)` iki öğeyi mevcut konumlarında değiştirir.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` birden fazla alan satır veya sütun bölgesinde iç içe olduğunda bir öğeyi üst düğüm içinde taşır.
Alan öğelerine, alanın `PivotItems` koleksiyonu üzerinden erişilir. Örneğin, `productField.PivotItems["cherry"]` `product` alanının `cherry` öğesini döndürür.
Alan otomatik olarak sıralanmadığı sürece manuel sıra uygulanır. Öğe sırasını değiştirmek, PivotTable'ın öğe koleksiyonunu günceller. `PivotTable.CalculateData()` çağrıldıktan sonra görüntülenen PivotTable satırları yeni sıralamayı gösterir.

{{% alert color="primary" %}}
Aşağıdaki üyeler artık kullanılmıyor ve yeni kodlarda kullanılmamalıdır:
- `PivotItem.PositionInSameParentNode` artık kullanılmıyor. Bir öğeyi üst düğüm içinde taşımak için `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` kullanın.
- `PivotItem.Move(int offset, bool isSameParent)` artık kullanılmıyor. Diğer tüm hareketler için mevcut tek-parametreli `PivotItem.Move(int)` ve üst düğüm içinde hareketler için `PivotTable.MoveItem(...)` kullanın.
- `PivotItem.Index` artık kullanılmıyor. `PivotItem.Position` kullanın.
- `PivotItemCollection.ChangeitemsOrder` artık kullanılmıyor. `PivotItemCollection.SwapItem` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bir durum veya öncelik alanı, **Yüksek, Orta, Düşük** gibi iş sırasına göre okunmalıdır; bu sıra ne alfabetik ne de kaynak veri sırası ile aynıdır.
- Bir rapor, satış bölgeleri veya mali yıl sırasındaki aylar gibi sabit bir şirket sırasını takip etmelidir.
- Sadece tek bir öğe hatalı konumda ise, örneğin başta ya da sonda bulunması gereken yeni bir öğe, bu öğeyi taşımak tüm alanı sıralamaktan daha verimlidir.
- Satır alanında iki alan iç içe olduğu zaman, iç alanın öğelerinin dış gruplardan birinin içinde farklı bir sıraya ihtiyaçı vardır.

## **Bir Öğeyi Göreceli Ofset ile Taşıma**
`PivotItem.Move(int offset)` bir öğenin konumunu mevcut konumuna göre değiştirir:
- Negatif bir ofset öğeyi yukarı taşır.
- Pozitif bir ofset öğeyi aşağı taşır.
- `0` ofset öğeyi mevcut konumunda bırakır.
- Eğer bir ofset öğeyi ilk ya da son konumun ötesine taşımaya çalışırsa, öğe bir istisna fırlatmak yerine bu sınırda durur.
Tüm örnekler aşağıdaki kaynak verileri kullanır. Her örnek, `System`, `Aspose.Cells` ve `Aspose.Cells.Pivot` ad alanlarını kullanan, kaynak verileri yeniden oluşturan, kendi çalışma kitabını ve PivotTable'ı oluşturan ve başka bir örneğe bağımlı olmayan bağımsız bir tam programdır.
| Satır | Sütun A | Sütun B | Sütun C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Aşağıdaki adımları izleyerek öğeleri göreceli ofset ile taşıyabilirsiniz:
1. Bir çalışma kitabı oluşturun ve `A1:C6` hücrelerini ortak örnek verilerle doldurun.
2. `worksheet.PivotTables.Add("=A1:C6", 1, 4)` sonucunu bir `PivotTable` değişkenine atayarak doğrudan bir PivotTable oluşturun.
3. `AddFieldToArea` metodunu kullanarak `product` alanını satır bölgesine ve `amount` alanını veri bölgesine ekleyin, ardından `PivotTable.CalculateData()` metodunu çağırın.
4. `pivotTable.RowFields[0]` üzerinden `product` alanını alın.
5. `productField.PivotItems["cherry"].Move(-4)` ile `cherry` öğesini en üstte konuma taşıyın.
6. `productField.PivotItems["banana"].Move(2)` ile `banana` öğesini iki konum aşağı taşıyın.
7. `PivotTable.CalculateData()` metodunu tekrar çağırın ve PivotTable aralığından görüntülenen satır etiketlerini okuyun.
8. Görüntülenen etiketleri ve `productField.PivotItems["banana"].Position` değerini yazdırın.
9. Çalışma kitabını `outputManualSortByMove.xlsx` olarak kaydedin.
Görüntülenen öğe sırası `cherry apple carrot potato banana` şeklindedir. `banana` öğesinin sıfır-bazlı konumu `4`'tür.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **Bir Öğenin Mutlak Konumunu Ayarlama**
`PivotItem.Position`, bir alan içindeki tüm öğeler arasında bir öğenin konumunu temsil eden sıfır-bazlı, al-ve-ayar (get/set) tam sayı özelliğidir. Bir konum atandığında öğe o konuma taşınır ve eski ve yeni konumları arasındaki öğeler bir birim kayar.
`0`'ın altındaki bir değer ilk konum olarak, geçerli son konumun ötesindeki bir değer ise son konum olarak değerlendirilir.
`PivotField.Items`, öğe başlıklarını mevcut sırada listeler. `PivotField.OriginalItems` kaynak veri sırasını korur, böylece mevcut ve orijinal diziler karşılaştırılabilir.
Aşağıdaki adımları izleyerek mutlak öğe konumlarını ayarlayabilirsiniz:
1. Çalışma kitabını oluşturun, ortak örnek verileri doldurun ve PivotTable'ı yaratın.
2. `AddFieldToArea` metodunu kullanarak `product` alanını satır bölgesine ve `amount` alanını veri bölgesine ekleyin, ardından PivotTable'ı hesaplayın.
3. `product` alanını ve onun `cherry` öğesini alın.
4. `cherry` öğesinin başlangıç konumunu okuyun ve yazdırın, bu konum `4`'tür.
5. `cherry.Position = 0` atayın.
6. `productField.PivotItems["apple"].Position = 4` atayın.
7. `PivotTable.CalculateData()` metodunu çağırın.
8. Mevcut öğe sırasını ve orijinal kaynak sırasını yazdırın.
9. `cherry` öğesinin son konumunu yazdırın.
10. Çalışma kitabını `outputManualSortByPosition.xlsx` olarak kaydedin.
Mevcut öğe sırası `cherry banana carrot potato apple` şeklindedir. Orijinal kaynak sırası `apple banana carrot potato cherry` olarak kalır ve `cherry` öğesinin son konumu `0`'dır.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **İki Öğeyi Takas Etme**
`PivotItemCollection.SwapItem(int index1, int index2)` bir çağrıda iki öğeyi değiştirir. `SwapItem`'ın tek aşırı yüklemesi budur.
Her iki argüman da alanın mevcut sırasındaki sıfır-bazlı konumlardır. Orijinal kaynak verideki indekslere referans vermezler. Koleksiyon dışındaki bir indeks `ArgumentOutOfRangeException` hatasına yol açar. Aynı indeks iki kez verilirse sıralama değişmez.
Aşağıdaki adımları izleyerek PivotTable öğelerini takas edebilirsiniz:
1. Çalışma kitabını oluşturun, ortak örnek verileri doldurun ve satır bölgesinde `product`, veri bölgesinde `amount` olan bir PivotTable yaratın.
2. PivotTable'ı hesaplayın ve `productField.PivotItems` öğesini bir `PivotItemCollection` olarak alın.
3. `0` ve `4` konumlarını takas edin.
4. `1` ve `3` konumlarını takas edin.
5. `PivotTable.CalculateData()` metodunu çağırın ve görüntülenen satır etiketlerini okuyun.
6. Görüntülenen etiketleri yazdırın.
7. Çalışma kitabını `outputManualSortBySwap.xlsx` olarak kaydedin.
Son görüntülenen sıra `cherry potato carrot banana apple` şeklindedir.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **Bir Öğeyi Üst Düğüm İçinde Taşıma**
Satır veya sütun bölgesinde birden fazla alan iç içe olduğunda, iç alanın her öğesi kendisinden üstte gösterilen üst öğeye aittir. `PivotItem.Move` ve `PivotItem.Position`, üst düğümden bağımsız olarak alanın tüm öğeleri arasında konumları sayar. Sonuç olarak, `1` göreceli ofset, başka bir düğüme ait öğeleri atlayabilir.
`PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` düğüm içindeki öğeleri sıralamak için kullanılır:
- `region`, alan bölgesini tanımlar ve `PivotFieldType.Row` ya da `PivotFieldType.Column` olur.
- `nodes`, dış öğeden taşınan öğeye kadar olan öğe başlıkları yoludur.
- `fruit`, `cherry` gibi bir yol, `fruit` düğümündeki `cherry` öğesini tanımlar.
- Tek bir başlık içeren bir yol, dış alanın bir öğesini adresler.
- `absolute` `true` olduğunda, `offset` düğüm içindeki hedef konumu belirtir: `0` ilk konum, negatif bir değer son konum, ve son kardeşin ötesindeki bir değer son konumda durur.
- `absolute` `false` olduğunda, `offset` göreceli bir konum sayısıdır. Negatif bir değer öğeyi yukarı taşır.
- Öğe asla üst düğümünden ayrılmaz.
- İlk veya son kardeşin ötesindeki bir ofset ya da hedef konum, bu sınırda durur.
- Yol belirtilen alanın bir öğesini tanımlamazsa sıra değişmez.
`PivotTable.MoveItem`, bu metodun tek aşırı yüklemesidir.
Aşağıdaki adımları izleyerek iç içe satır-alanı düğümlerinde öğeleri yeniden sıralayabilirsiniz:
1. Çalışma kitabını oluşturun ve `A1:C6`'da ortak örnek verileri doldurun.
2. `worksheet.PivotTables.Add("=A1:C6", 1, 4)` kullanarak PivotTable oluşturun.
3. `AddFieldToArea` metodunu kullanarak önce `category`, ardından `product` alanını satır bölgesine ekleyin ve `amount` alanını veri bölgesine ekleyin.
4. `PivotTable.CalculateData()` metodunu çağırın.
5. `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)` kullanarak `cherry` öğesini `fruit` düğümünün içindeki ilk konuma taşıyın.
6. `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)` ile `potato` öğesini `vegetable` düğümünde bir konum yukarı taşıyın.
7. `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)` kullanarak `vegetable` dış düğümünü en üste taşıyın.
8. `PivotTable.CalculateData()` metodunu tekrar çağırın ve görüntülenen satır etiketlerini okuyun.
9. Görüntülenen etiketleri yazdırın.
10. Çalışma kitabını `outputManualSortInNode.xlsx` olarak kaydedin.
11. Bu çalışma kitabını `new Workbook("outputManualSortInNode.xlsx")` ile yeniden yükleyin.
12. Yeniden yüklenmiş PivotTable'ı elde edin, `CalculateData()` metodunu çağırın, etiketleri tekrar okuyun ve manuel sıralamanın kaydetme ve yeniden yükleme sonrasında da korunduğunu göstermek için yazdırın.
Yeniden yüklemeden önce ve sonra görüntülenen etiket dizisi `vegetable potato carrot fruit cherry apple banana` şeklindedir.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Alan otomatik olarak sıralanmadığı sürece manuel sıralama geçerlidir. `PivotField.SortBy(SortOrder.Ascending)` veya `PivotField.SortBy(SortOrder.Descending)` çağrısı manuel sıralamayı geçersiz kılar. `PivotField.SortBy(SortOrder.Natural)` çağrısı manuel sıralamaya geri dönmeyi sağlar.
Sütun alanları da satır alanları gibi aynı `PivotTable.MoveItem` çağrılarını kullanır. Örneğin, `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` `Q2` öğesini kendisinden önceki öğenin önüne taşır.
{{% /alert %}}

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/net/auto-sort-pivot-field/)
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/net/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırılması](/cells/tr/net/discrete-group-pivot-fields/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}