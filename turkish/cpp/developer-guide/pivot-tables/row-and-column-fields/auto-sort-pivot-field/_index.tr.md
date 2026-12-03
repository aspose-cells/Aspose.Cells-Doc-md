---
title: Pivot Alanını Otomatik Sıralama
linktitle: Pivot Alanını Otomatik Sıralama
description: Excel özet tablosundaki bir pivot alanını etiketlere, bir veri alanının genel toplamlarına veya seçili bir satır ya da sütunun değerlerine göre otomatik olarak nasıl sıralayacağını ve Aspose.Cells for C++ kullanarak otomatik sıralama ayarlarını nasıl okuyacağını öğrenin.
keywords: Aspose.Cells for C++, özet tablosu, otomatik sıralama, PivotField, SortBy, SortOrder, SortSetting, genel toplam, C++, Excel özet tablosu
type: docs
weight: 110
url: /tr/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Varsayılan olarak, bir pivot alanı öğelerini kaynak sırasında korur. Aspose.Cells, Excel özet tablosunun **AutoSort** seçeneklerine karşılık gelen `PivotField.SortBy` metotları aracılığıyla bir pivot alanının öğelerini otomatik olarak sıralayabilir:
- `PivotField.SortBy(SortOrder::Ascending)`, öğeleri görünen metinlerine göre sıralar; bu, etikete göre sıralamadır.
- `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)`, öğeleri bir veri alanının değerlerine göre sıralar. Öğeleri genel toplamlara göre sıralamak için `cellName` argümanına `nullptr` geçirin veya yalnızca seçili sütun ya da satıra göre sıralamak için değer sütunu veya değer satırı içindeki bir hücrenin adını geçirin.
- `PivotField.GetSortSetting()`, uygulanan otomatik sıralama yapılandırmasını bir `PivotFieldSortSetting` nesnesi olarak geri okur.
`fieldSortedBy` argümanı, öğeleri sıralayan veri alanının sıfırdan başlayan dizinidir; dolayısıyla `0` veri alanındaki ilk alanı, `1` ise ikinci alanı belirtir. `SortOrder`, `SortOrder::Ascending`, `SortOrder::Descending` ve `SortOrder::Natural` değerlerini sunar; `Natural` öğeleri kaynak sırasında korur.
Bir sıralama uygulandıktan sonra, görüntülenen özet tablosu alanının yeni öğe sırasını yansıtması için `PivotTable.CalculateData()` çağrısını yapın. Alanın kendisine ait `PivotField.GetPivotItems()` koleksiyonu kaynak sırasını korur; yalnızca görüntülenen satırlar ve sütunlar yeniden sıralanır. Bu nedenle aşağıdaki örneklerde özet tablosu alanının görüntülenen hücreleri okunur.

{{% alert color="primary" %}}
`PivotField.IsAutoSort()`, `PivotField.IsAscendSort()`, `PivotField.GetAutoSortField()` ve `PivotField.GetNonAutoSortDefault()` kullanımdan kaldırılmıştır. İki argümanlı `SortBy(SortOrder, int)` aşırı yüklemesi ve dört argümanlı `SortBy(SortOrder, int, PivotLineType, String)` aşırı yüklemesi de kullanımdan kaldırılmıştır. Bunun yerine bir argümanlı ve üç argümanlı `SortBy` metotlarını `PivotField.GetSortSetting()` ile birlikte kullanın.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Bölgeleri kaynak sırasında listeleyen bir özet tablosunu gözden geçirmek zordur. Satır alanını etiketine göre alfabetik olarak sıralamak, kararlı ve öngörülebilir bir sıra sağlar.
- Satış raporu, en güçlü performans gösteren kayıtların başta gelmesiyle daha iyi okunur. Bir satır alanını bir veri alanının genel toplamlarına göre azalan düzende sıralamak, en yüksek toplamı listenin başına taşır.
- Bir özet tablosu bir alanı sütun alanına yerleştirdiğinde, değerlendirmek istediğiniz sıralama genellikle yalnızca tek bir satırla ilgilidir; örneğin tek bir çeyreğin veya tek bir bölgenin değerleri böyledir. Seçili bir satıra veya sütuna göre sıralama, öğeleri genel toplamlar yerine belirli bir satır veya sütunun değerlerine göre sıralar.
- Kaydedilmiş çalışma kitaplarını yeniden açan bir iş akışı, herhangi bir sıralamayı yeniden uygulamadan `PivotField.GetSortSetting()` aracılığıyla mevcut otomatik sıralama yapılandırmasını doğrulayabilir.

## **Etikete Göre Sıralama**
`PivotField.SortBy(SortOrder::Ascending)`, bir pivot alanının öğelerini görünen metinlerine göre sıralar. Bu metot bir satır alanına uygulandığında, `PivotTable.CalculateData()` çağrıldıktan sonra satır etiketleri artan alfabetik düzende görünür.
Örnek veride, kaynak sırası alfabetik olmayan üç bölge bulunur: `West`, `East` ve `North`. `sales` sütunu tek veri alanıdır.
Etikete göre bir satır alanını sıralamak için aşağıdaki işlem sırasını kullanın:
1. Örnek özet tablosunu `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. `region` alanını satır alanına ve `sales` alanını veri alanına ekleyin.
3. Özet tablosu gövdesinin oluşması için `pivotTable.CalculateData()` metodunu bir kez çağırın.
4. Satır alanı üzerinde `regionField.SortBy(SortOrder::Ascending)` çağrısını yapın.
5. `pivotTable.CalculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
6. Çalışma kitabını `outputAutoSortByLabel.xlsx` olarak kaydedin.
Görüntülenen satırlar, kaynak sırası olan `West`, `East`, `North` düzeninden aşağıda gösterilen alfabetik düzene değişir.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
static U16String MakeCellName(int32_t row, int32_t column)
{
    std::u16string name;
    int32_t currentColumn = column;
    do
    {
        name.insert(name.begin(), static_cast<char16_t>(u'A' + currentColumn % 26));
        currentColumn = currentColumn / 26 - 1;
    } while (currentColumn >= 0);
    int32_t currentRow = row + 1;
    std::u16string rowText;
    do
    {
        rowText.insert(rowText.begin(), static_cast<char16_t>(u'0' + currentRow % 10));
        currentRow /= 10;
    } while (currentRow > 0);
    name += rowText;
    return U16String(name.c_str());
}
template <typename CellT>
auto GetCellText(CellT& cell, int) -> decltype(cell.StringValue.ToUtf8())
{
    return cell.StringValue.ToUtf8();
}
template <typename CellT>
auto GetCellText(CellT& cell, long) -> decltype(cell.GetStringValue().ToUtf8())
{
    return cell.GetStringValue().ToUtf8();
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Ascending);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int32_t row = tableArea.StartRow + 1;
         row < tableArea.EndRow; ++row)
    {
        U16String cellName = MakeCellName(row, tableArea.StartColumn);
        Cell cell = cells.Get(cellName);
        labels += GetCellText(cell, 0);
        labels += " ";
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: East North West
    workbook.Save(u"outputAutoSortByLabel.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Alan zaten değere dayalı bir otomatik sıralama yapılandırması içeriyorsa, bir argümanlı `SortBy(SortOrder)` çağrısı yalnızca bu yapılandırmanın yönünü değiştirir; alanı etikete göre sıralamaya geri döndürmez. Etkin modu doğrulamak için `PivotField.GetSortSetting().GetIsSortByLabels()` yöntemini denetleyin.
{{% /alert %}}

## **Bir Veri Alanının Genel Toplamlarına Göre Sıralama**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)`, bir pivot alanının öğelerini görünen metinleri yerine bir veri alanının değerlerine göre sıralar. `cellName` `nullptr` olduğunda, öğeler `fieldSortedBy` ile belirtilen veri alanının genel toplamlarına göre sıralanır.
Örnek veri şu bölge toplamlarını üretir: `West` için `60`, `East` için `70` ve `North` için `80`. Bu nedenle genel toplamlara göre azalan sıralama `North` bölgesini en üste taşır.
Genel toplamlara göre bir satır alanını sıralamak için aşağıdaki işlem sırasını kullanın:
1. `region` alanını satır alanında ve `sales` alanını tek veri alanı olarak içeren aynı örnek özet tablosunu oluşturun.
2. Özet tablosu gövdesinin oluşması için `pivotTable.CalculateData()` metodunu bir kez çağırın.
3. Bölgeleri, `0` dizinindeki veri alanının genel toplamlarına göre sıralamak için `regionField.SortBy(SortOrder::Descending, 0, nullptr)` çağrısını yapın.
4. `pivotTable.CalculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortByGrandTotal.xlsx` olarak kaydedin.
Görüntülenen satırlar, `West`, `East`, `North` düzeninden aşağıdaki sıralamaya değişir.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
namespace
{
struct PivotRangeBounds
{
    int startRow;
    int endRowExclusive;
    int startColumn;
};
PivotRangeBounds GetPivotRangeBounds(Aspose::Cells::Range& range)
{
    int firstRow = range.GetFirstRow();
    return {firstRow, firstRow + range.GetRowCount(), range.GetFirstColumn()};
}
PivotRangeBounds GetPivotRangeBounds(const Aspose::Cells::CellArea& area)
{
    return {area.StartRow, area.EndRow, area.StartColumn};
}
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    auto tableRange = pivotTable.GetTableRange1();
    PivotRangeBounds bounds = GetPivotRangeBounds(tableRange);
    std::string labels;
    for (int row = bounds.startRow + 1; row < bounds.endRowExclusive; ++row)
    {
        U16String label = worksheet.GetCells().Get(row, bounds.startColumn).GetStringValue();
        labels += label.ToUtf8();
        labels.push_back(' ');
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: North East West
    workbook.Save(u"outputAutoSortByGrandTotal.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Seçili Bir Satır veya Sütuna Göre Sıralama**
Aynı üç argümanlı aşırı yükleme, `cellName` ilgili sütun veya satır içindeki bir hücreyi belirttiğinde öğeleri yalnızca seçili sütunun veya satırın değerlerine göre sıralar. Bir satır alanı için değer sütunundaki herhangi bir hücre kullanılabilir. Bu hücre bir gövde hücresi, genel toplam hücresi ya da sütun başlığı hücresi olabilir; Aspose.Cells hücreyi ait olduğu sütuna çözümlediği için bu durum böyledir. Sütun alanı için değer satırındaki hücreler de aynı şekilde kullanılabilir. Örnekler genel toplam hücresini kullanır. Değer sütunları dışındaki bir hücre, örneğin bir satır etiketi hücresi veya özet tablosu alanı dışındaki bir hücre, `ArgumentOutOfRangeException` hatasını fırlatır.
Bu örnekte `quarter` alanı sütun alanına yerleştirilir. Görüntülenen özet tablosu `E2` hücresinde başlar; bu nedenle çeyrek başlıkları `3` satırında bulunur, bölge satırları `4` ile `6` satırları arasında yer alır ve genel toplam satırı `7` satırıdır. `G` sütunu `Q2` değerlerini içerir; dolayısıyla `G7`, `Q2` sütununun genel toplam hücresidir.
Seçili bir sütuna göre bir satır alanını sıralamak için aşağıdaki işlem sırasını kullanın:
1. `region` alanını satır alanına, `quarter` alanını sütun alanına ve `sales` alanını veri alanına yerleştirerek örnek özet tablosunu oluşturun.
2. Özet tablosu gövdesinin oluşması için `pivotTable.CalculateData()` metodunu bir kez çağırın.
3. Bölgeleri `Q2` sütununun değerlerine göre sıralamak için `regionField.SortBy(SortOrder::Descending, 0, "G7")` çağrısını yapın.
4. `pivotTable.CalculateData()` metodunu yeniden çağırın ve görüntülenen satır etiketlerini okuyun.
5. Çalışma kitabını `outputAutoSortBySelectedColumn.xlsx` olarak kaydedin.
`Q2` değerleri sırasıyla `East` için `60`, `North` için `50` ve `West` için `20` olduğundan, azalan düzende sıralama aşağıdaki sırayı oluşturur.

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
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, u"G7");
    pivotTable.CalculateData();
    CellArea tableRange = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableRange.StartRow + 2; row < tableRange.EndRow; ++row) {
        U16String label = worksheet.GetCells().Get(row, tableRange.StartColumn).GetStringValue();
        if (!labels.empty()) {
            labels += " ";
        }
        labels += label.ToUtf8();
    }
    std::cout << labels << std::endl; // This prints: East North West
    workbook.Save(u"outputAutoSortBySelectedColumn.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

Bir sütun alanı da aynı şekilde sıralanır; ancak bu durumda seçili hücre bir satırı belirler. Genel toplam sütunu `H` sütunu, `West` satırı ise `4` satırıdır; bu nedenle `H4`, `West` satırının genel toplam hücresidir. `West` satırında `Q1` için `40`, `Q2` için `20` bulunduğundan, bu satıra göre azalan düzende sıralama yapıldığında `Q1`, `Q2` değerinden önce gelir.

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
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField quarterField = pivotTable.GetColumnFields().Get(0);
    // H4 is the grand-total cell of the West row, so quarters rank by West values.
    quarterField.SortBy(SortOrder::Descending, 0, u"H4");
    pivotTable.CalculateData();
    // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
    CellArea tableRange = pivotTable.GetTableRange1();
    int headerRow = tableRange.StartRow + 1;
    std::string headers;
    for (int col = tableRange.StartColumn + 1;
         col <= tableRange.EndColumn; col++) {
        U16String header = cells.Get(headerRow, col).GetStringValue();
        if (!headers.empty()) {
            headers += " ";
        }
        headers += header.ToUtf8();
    }
    std::cout << headers << '\n'; // This prints: Q1 Q2 Grand Total
    workbook.Save(u"outputAutoSortBySelectedRow.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Otomatik Sıralama Ayarlarını Alma**
`PivotField.GetSortSetting()`, alana şu anda uygulanan otomatik sıralama yapılandırmasını bir `PivotFieldSortSetting` nesnesi olarak döndürür. Üyeleri, alanın nasıl sıralandığını bildirir:
- `GetSortType()`, `SortOrder` yönünü, örneğin `SortOrder::Ascending` veya `SortOrder::Descending` değerini döndürür. Yeni bir alan `SortOrder::Natural` bildirir; bu değer öğeleri kaynak sırasında korur.
- `GetIsSortByLabels()`, öğeler görünen metinlerine göre sıralandığında `true` döndürür.
- `GetSortBy()`, öğeleri sıralayan veri alanının sıfırdan başlayan dizinini döndürür; alan etiketlere göre sıralandığında `-1` döndürür.
- `GetCell()`, seçili değer sütununu veya satırını belirleyen hücrenin adını döndürür; etiket sıralamalarında ve genel toplam sıralamalarında `nullptr` döndürür.
- `GetLineTypeSortedBy()`, öğeler genel toplamlara göre sıralandığında `PivotLineType::GrandTotal`, seçili bir satır veya sütuna göre sıralandığında `PivotLineType::Regular` döndürür. Etikete göre sıralama da `PivotLineType::GrandTotal` bildirdiğinden, modları birbirinden ayırt eden üye `GetIsSortByLabels()` olur.
- `GetIsSimpleSort()`, yeni bir alan için `true` döndürür ve `SortBy` metotları uygulandıktan sonra da `true` kalır.
Yapılandırma özet tablosuyla birlikte saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    PivotFieldSortSetting setting = regionField.GetSortSetting();
    std::cout << static_cast<int>(setting.GetSortType()) << '\n'; // This prints: 1
    std::cout << (setting.IsSortByLabels() ? "True" : "False") << '\n'; // This prints: False
    std::cout << setting.GetSortBy() << '\n'; // This prints: 0
    std::cout << (setting.GetCell().IsNull() ? "True" : "False") << '\n'; // This prints: True
    std::cout << static_cast<int>(setting.GetLineTypeSortedBy()) << '\n'; // This prints: 2
    std::cout << (setting.IsSimpleSort() ? "True" : "False") << '\n'; // This prints: True
    workbook.Save(u"outputAutoSortSettings.xlsx");
    Workbook reloadedWorkbook(u"outputAutoSortSettings.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    PivotFieldSortSetting reloadedSetting = reloadedRegionField.GetSortSetting();
    std::cout << static_cast<int>(reloadedSetting.GetSortType()) << '\n'; // This prints: 1
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/cpp/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Sonucu Gösterme veya Filtreleme](/cells/tr/cpp/top-10-show-or-filter-in-pivot-table/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}