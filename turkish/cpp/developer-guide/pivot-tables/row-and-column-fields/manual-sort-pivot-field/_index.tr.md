---
title: Pivot Alanını Manuel Sıralama
linktitle: Pivot Alanını Manuel Sıralama
description: Aspose.Cells for C++ içinde PivotTable alanı öğelerini göreli taşıma, mutlak konumlar, öğe değiş tokuşları ve üst düğüm hareketleri kullanarak manuel olarak sıralayın.
keywords: Aspose.Cells, C++, Pivot Tablosu, Pivot Alanı, manuel sıralama, Pivot Öğeleri, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /tr/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Microsoft Excel, kullanıcıların bir PivotTable alanının öğelerini herhangi bir konuma sürüklemelerine izin verir. Oluşan özel sıralama, hem kaynak veri sırasından hem de alfabetik sıradan farklı olabilir.
Aspose.Cells for C++ 26.11, manuel öğe sırası oluşturmak için birkaç güncel API sağlar:
- `PivotItem.Move(int32_t offset)` bir öğeyi göreli bir pozisyon sayısı kadar yukarı veya aşağı taşır.
- `PivotItem.GetPosition()` ve `PivotItem.SetPosition(int32_t)` bir öğenin alanı içindeki sıfır-tabanlı konumunu okur ve yazar.
- `PivotItemCollection.SwapItem(int index1, int index2)` iki öğeyi mevcut konumlarında değiş tokuş eder.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` birden çok alan satır veya sütun bölgesinde iç içe olduğunda öğeyi üst düğüm içinde taşır.
Alan öğelerine, alanın `PivotItems` koleksiyonu üzerinden erişilir. Örneğin, `productField.GetPivotItems().Get(u"cherry")` `product` alanının `cherry` öğesini döndürür.
Manuel sıralama, alan otomatik olarak sıralanmadığı sürece geçerlidir. Öğe sırasını değiştirerek PivotTable'ın öğe koleksiyonu güncellenir. Görüntülenen PivotTable satırları, `PivotTable.CalculateData()` çağrıldıktan sonra yeni sıralamayı gösterir.

{{% alert color="primary" %}}
Aşağıdaki üyeler eski olduğundan yeni kod için kullanılmamalıdır:
- `PivotItem.GetPositionInSameParentNode()` eski olmuştur. Bir öğeyi üst düğüm içinde taşımak için `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` kullanın.
- `PivotItem.Move(int32_t offset, bool isSameParent)` eski olmuştur. Diğer tüm taşımalar için tek parametreli `PivotItem.Move(int32_t)` ve üst düğüm içinde taşımalar için `PivotTable.MoveItem(...)` kullanın.
- `PivotItem.GetIndex()` eski olmuştur. `PivotItem.GetPosition()` kullanın.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` eski olmuştur. `PivotItemCollection.SwapItem` kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bir durum veya öncelik alanı, **Yüksek, Orta, Düşük** gibi alfabetik olmayan, iş sırasına uygun bir şekilde okunur.
- Bir rapor, satış bölgeleri veya mali yıl sırasındaki aylar gibi sabit bir şirket dizilimini takip etmelidir.
- Yalnız bir öğe yanlış konumda olduğunda, örneğin başa veya sona eklenmesi gereken yeni bir öğe, bu öğeyi taşımak bütün alanı sıralamaktan daha verimlidir.
- İki alan satır bölgesinde iç içe olduğunda, iç alanın öğeleri dış grup içinde farklı bir sıralamaya ihtiyaç duyabilir.

## **Bir Öğeyi Göreceli Ofset ile Taşıma**
`PivotItem.Move(int32_t offset)` bir öğenin mevcut konumuna göre konumunu değiştirir:
- Negatif offset öğeyi yukarı taşır.
- Pozitif offset öğeyi aşağı taşır.
- `0` offset öğeyi aynı konumda bırakır.
- Offset öğeyi ilk veya son konumun dışına taşıyacaksa, öğe sınırda durur ve bir istisna atılmaz.
Tüm örnekler aşağıdaki kaynak veriyi kullanır. Her örnek, `Aspose.Cells.h` başlığı ve tek `Aspose::Cells` ad alanını içeren, kaynak veriyi yeniden oluşturan, kendi çalışma kitabını ve PivotTable'ını yaratan bağımsız tam bir programdır.
| Satır | Sütun A | Sütun B | Sütun C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Göreli offset ile öğeleri taşımak için aşağıdaki adımları uygulayın:
1. Bir çalışma kitabı oluşturun ve `A1:C6` hücrelerini ortak örnek veriyle doldurun.
2. `worksheet.PivotTables.Add("=A1:C6", 1, 4)` sonucunu bir `PivotTable` değişkenine atayarak doğrudan bir PivotTable oluşturun.
3. `AddFieldToArea` ile `product` öğesini satır bölgesine, `amount` öğesini veri bölgesine ekleyin ve ardından `PivotTable.CalculateData()` çağırın.
4. `pivotTable.GetRowFields().Get(0)` ile `product` alanını elde edin.
5. `productField.GetPivotItems().Get(u"cherry").Move(-4)` kullanarak `cherry` öğesini en üste taşıyın.
6. `productField.GetPivotItems().Get(u"banana").Move(2)` ile `banana` öğesini iki konum aşağı kaydırın.
7. Tekrar `PivotTable.CalculateData()` çağırın ve PivotTable aralığından görüntülenen satır etiketlerini okuyun.
8. Görüntülenen etiketleri ve `productField.GetPivotItems().Get(u"banana").GetPosition()` değerini yazdırın.
9. Çalışma kitabını `outputManualSortByMove.xlsx` olarak kaydedin.
Görüntülenen öğe sırası `cherry apple carrot potato banana`'dır. `banana` öğesinin sıfır-tabanlı konumu `4`'tür.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Bir Öğenin Mutlak Konumunu Ayarlama**
`PivotItem.GetPosition()` ve `PivotItem.SetPosition(int32_t)` bir öğenin alanındaki tüm öğeler arasındaki sıfır-tabanlı konumunu okur ve yazar. Bir konumu ayarlamak, öğeyi o konuma taşır; eski ve yeni konumlar arasındaki öğeler bir konum kaydırılır.
`0` değerinin altındaki bir sayı ilk konum olarak, geçerli son konumun üzerindeki bir sayı ise son konum olarak değerlendirilir.
`PivotField.Items` öğe başlıklarını mevcut sırayla listeler. `PivotField.OriginalItems` ise kaynak veri sırasını korur; böylece mevcut ve orijinal diziler karşılaştırılabilir.
Mutlak öğe konumlarını ayarlamak için aşağıdaki adımları izleyin:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve PivotTable'ı yaratın.
2. `AddFieldToArea` ile `product` öğesini satır bölgesine, `amount` öğesini veri bölgesine ekleyin ve ardından PivotTable'ı hesaplayın.
3. `product` alanını ve onun `cherry` öğesini alın.
4. `cherry` öğesinin başlangıç konumunu okuyup yazdırın; bu değer `4`'tür.
5. `cherry.SetPosition(0)` ile `cherry` öğesini ilk konuma taşıyın.
6. `productField.GetPivotItems().Get(u"apple").SetPosition(4)` ile `apple` öğesini son konuma taşıyın.
7. `PivotTable.CalculateData()` çağırın.
8. Mevcut öğe sırasını ve orijinal kaynak sırasını yazdırın.
9. `cherry` öğesinin son konumunu yazdırın.
10. Çalışma kitabını `outputManualSortByPosition.xlsx` olarak kaydedin.
Mevcut öğe sırası `cherry banana carrot potato apple`'dır. Orijinal kaynak sırası `apple banana carrot potato cherry` olarak kalır ve `cherry` öğesinin son konumu `0`'dır.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **İki Öğeyi Takas Etme**
`PivotItemCollection.SwapItem(int index1, int index2)` bir çağrıda iki öğeyi değiş tokuş eder. `SwapItem` yalnızca bu aşırı yükleme ile kullanılabilir.
Her iki argüman da alanın mevcut sırasındaki sıfır-tabanlı konumlardır; orijinal kaynak verideki indeksleri temsil etmezler. Koleksiyon dışı bir indeks Aspose istisnasına yol açar ve bu istisna `std::exception` sınıfından türetilmemiştir. Aynı indeksi iki kez vermek sıralamayı değiştirmez.
PivotTable öğelerini değiştirmek için aşağıdaki adımları izleyin:
1. Çalışma kitabını oluşturun, ortak örnek veriyi doldurun ve `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyerek PivotTable'ı yaratın.
2. PivotTable'ı hesaplayın ve `productField.GetPivotItems()` sonucunu bir `PivotItemCollection` olarak elde edin.
3. Konum `0` ile `4` arasını değiş tokuş edin.
4. Konum `1` ile `3` arasını değiş tokuş edin.
5. `PivotTable.CalculateData()` çağırın ve görüntülenen satır etiketlerini okuyun.
6. Görüntülenen etiketleri yazdırın.
7. Çalışma kitabını `outputManualSortBySwap.xlsx` olarak kaydedin.
Son görüntülenen sıra `cherry potato carrot banana apple`'dır.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Bir Öğeyi Üst Düğüm İçinde Taşıma**
Satır veya sütun bölgesinde birden çok alan iç içe olduğunda, bir iç alanın her öğesi üstte görüntülenen üst öğeye aittir. `PivotItem.Move(int32_t)` ve `PivotItem.GetPosition()` alanın tüm öğeleri arasında konumları sayar; üst düğüm fark etmeksizin. Bu nedenle `1` gibi bir göreli offset, başka bir düğüme ait öğeleri atlayabilir.
`PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` kullanarak bir üst düğüm içindeki öğeleri sıralayın:
- `region` alan bölgesini tanımlar ve `PivotFieldType::Row` ya da `PivotFieldType::Column` olabilir.
- `nodes` dış öğeden taşınan öğeye kadar olan öğe başlıklarının yolunu belirtir.
- `fruit`, `cherry` yolu, `cherry` öğesini `fruit` düğümünün içinde tanımlar.
- Tek bir başlık içeren bir yol, dış alanın bir öğesini adresler.
- `absolute` `true` olduğunda, `offset` düğüm içindeki hedef konumu gösterir: `0` ilk konum, negatif değer son konum, geçerli konumun dışındaki değer son konumda durur.
- `absolute` `false` olduğunda, `offset` göreli konum sayısıdır. Negatif değer öğeyi yukarı taşır.
- Öğe asla üst düğümünden ayrılmaz.
- İlk veya son kardeşin dışına bir offset ya da hedef konum verilirse, öğe sınırda durur.
- Belirtilen alan içinde bir öğe tanımlanamazsa, sıralama değişmez.
`PivotTable.MoveItem` bu metodun tek aşırı yüklemesidir.
Üst iç içe satır-alan düğümlerinde öğeleri yeniden sıralamak için aşağıdaki adımları izleyin:
1. `A1:C6` aralığını ortak örnek veriyle doldurarak çalışma kitabını oluşturun.
2. `worksheet.PivotTables.Add("=A1:C6", 1, 4)` ile PivotTable'ı yaratın.
3. `AddFieldToArea` ile önce `category`, ardından `product` alanını satır bölgesine, `amount` alanını veri bölgesine ekleyin.
4. `PivotTable.CalculateData()` çağırın.
5. `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` ile `cherry` öğesini `fruit` düğümünün içinde ilk konuma taşıyın.
6. `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)` ile `potato` öğesini `vegetable` düğümünde bir konum yukarı taşıyın.
7. `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)` ile dış `vegetable` düğümünü en üste taşıyın.
8. `PivotTable.CalculateData()` çağırın ve görüntülenen satır etiketlerini okuyun.
9. Görüntülenen etiketleri yazdırın.
10. Çalışma kitabını `outputManualSortInNode.xlsx` olarak kaydedin.
11. Bu çalışma kitabını `Workbook workbook("outputManualSortInNode.xlsx")` ile yeniden yükleyin.
12. Yeniden yüklenen PivotTable'ı elde edin, `CalculateData()` çağırın, etiketleri tekrar okuyun ve manuel sıralamanın kaydetme ve yeniden yükleme sonrasında da korunduğunu göstermek için yazdırın.
Yeniden yüklemeden önce ve sonra görüntülenen etiket dizisi `vegetable potato carrot fruit cherry apple banana`'dir.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Manuel bir sıralama, alan otomatik olarak sıralanmadığı sürece geçerlidir. `PivotField.SortBy(SortOrder::Ascending)` veya `PivotField.SortBy(SortOrder::Descending)` çağrısı manuel sıralamayı geçersiz kılar. `PivotField.SortBy(SortOrder::Natural)` çağrısı manuel sıralamaya geri döner.
Sütun alanları da satır alanları gibi aynı `PivotTable.MoveItem` çağrılarını kullanır. Örneğin, `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` `Q2` öğesini bir önceki öğenin önüne taşır.
{{% /alert %}}

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/cpp/auto-sort-pivot-field/)
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırılması](/cells/tr/cpp/discrete-group-pivot-fields/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}