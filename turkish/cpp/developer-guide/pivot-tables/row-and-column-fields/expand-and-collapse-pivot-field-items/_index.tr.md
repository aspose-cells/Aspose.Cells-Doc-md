---
title: Pivot Alanı Öğelerini Genişletme ve Daraltma
linktitle: Genişletme ve Daraltma
description: Aspose.Cells for C++ ile Excel özet tablosundaki özet alanı öğelerini nasıl genişleteceğinizi veya daraltacağınızı, bir özet alanının tüm ayrıntılarını nasıl yöneteceğinizi ve genişletme/daraltma düğmelerini nasıl kontrol edeceğinizi öğrenin.
keywords: Aspose.Cells, C++, özet tablosu, genişlet, daralt, PivotItem, PivotField, ShowDrill, IsDetailHidden, Excel özet tablosu
type: docs
weight: 100
url: /tr/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Satır alanında birden fazla alan bulunan bir PivotTable, bir anahat görünümü gösterir. Dış `category` alanı ile iç `product` alanından oluşan anahat görünümünde her kategori öğesinin altında kendisine karşılık gelen ürün öğeleri bulunur.
Aspose.Cells, bu anahat görünümünü yönetmek için üç ayrı kontrol sağlar:
- `PivotItem.GetIsDetailHidden()` ve `PivotItem.SetIsDetailHidden(bool)`, tek bir özet öğesinin genişletilmiş veya daraltılmış durumunu kontrol eder.
- `PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()`, bir alandaki her öğenin ayrıntılarını kontrol eder.
- `PivotTable.GetShowDrill()` ve `PivotTable.SetShowDrill(bool)`, genişletme ve daraltma `+` ve `-` düğmelerinin satır etiketleri alanında görünüp görünmediğini kontrol eder.
Öğe durumu ile düğme görünürlüğü birbirinden bağımsızdır. `SetShowDrill(false)` çağrısı genişletme/daraltma düğmelerini gizler, ancak hiçbir özet öğesini genişletmez veya daraltmaz.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()` parametresiz metotlardır ve ilgili `PivotField` örneği üzerinde çağrılmalıdır.
{{% /alert %}}

## **Olası Kullanım Senaryoları**
- Satır alanında `category` ve `product` gibi iki veya daha fazla alan bulunan bir PivotTable, her dış kategori öğesini altındaki iç ürün öğeleriyle birlikte gösterir.
- Büyük anahat görünümlerini incelemek zor olabilir. Seçili öğeleri daraltmak, kullanıcıların ilgili öğeleri gerektiğinde genişletebilmesine olanak tanıyarak önce özetlerin gösterildiği bir rapor oluşturur.
- Aspose.Cells; öğe düzeyinde `PivotItem.SetIsDetailHidden(bool)`, alan düzeyinde `PivotField.ShowAllDetails()` ve `PivotField.HideAllDetails()`, düğme görünürlüğü ise `PivotTable.SetShowDrill(bool)` ile kontrol edilmesini destekler.

## **Tek Bir Pivot Öğesini Genişletme veya Daraltma**
`PivotItem.GetIsDetailHidden()` bir öğenin genişletilmiş veya daraltılmış durumunu döndürür; `PivotItem.SetIsDetailHidden(bool)` bu durumu değiştirir. Bir öğeyi daraltmak ve iç satır alanının oluşturduğu satırları gizlemek için değeri `true` olarak ayarlayın. Öğeyi genişletmek ve bu satırları yeniden göstermek için değeri `false` olarak ayarlayın.
Örnek anahat görünümünde `category` dış satır alanı, `product` ise iç satır alanı olarak kullanılır. `fruit` öğesini `PivotField.GetPivotItems()` çağrısının döndürdüğü `PivotItemCollection` üzerinden alın; örneğin `field.GetPivotItems().Get("fruit")`.
Tek bir öğeyi kontrol etmek için aşağıdaki sırayı kullanın:
1. Örnek PivotTable'ı `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` ile oluşturun ve döndürülen `PivotTable` nesnesini doğrudan kullanın.
2. `category` alanını önce, `product` alanını sonra satır alanına ekleyin. `amount` alanını veri alanına ekleyin.
3. PivotTable'ın satır alanları koleksiyonundan `pivotTable.GetRowFields().Get("category")` çağrısıyla `category` alanının `PivotField` nesnesini edinin.
4. Yalnızca `fruit` öğesini daraltmak için `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` çağrısını yapın.
5. Görüntülenen PivotTable düzenini yenilemek için `pivotTable.CalculateData()` çağrısını yapın.
6. `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` değerini yeniden okuyun ve değerinin `true` olduğunu doğrulayın.
7. Çalışma kitabını `outputExpandCollapsePivotItem.xlsx` olarak kaydedin.
Aynı öğeyi daha sonra genişletmek için `SetIsDetailHidden(false)` çağrısını yapın ve `pivotTable.CalculateData()` çağrısını tekrarlayın.
`fruit` daraltılmadan önce beklenen düzen şöyledir:
- `fruit` öğesinin alt toplamı `105` değeridir; `apple` `50`, `banana` `30` ve `cherry` `25` değerleriyle görüntülenir.
- `vegetable` öğesinin alt toplamı `60` değeridir; `carrot` `20` ve `potato` `40` değerleriyle görüntülenir.
- `Grand Total` `165` değerindedir.
Yalnızca `fruit` daraltıldıktan sonra:
- `fruit` alt satırları gizlenir ve `fruit` satırı `105` değerini gösterir.
- `vegetable` genişletilmiş kalır ve `60` değerini gösterir; `carrot` `20`, `potato` `40` değerleriyle görünür.
- `Grand Total` `165` değerinde kalır.

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Bir Pivot Alanının Tamamını Genişletme veya Daraltma**
`PivotField.HideAllDetails()` seçilen alandaki tüm öğeleri daraltır; `PivotField.ShowAllDetails()` ise bu alanda daha önce daraltılmış tüm öğeleri genişletir. Her iki metot da argüman almaz.
Bu işlemi dış `category` alanına uygulayın; böylece her kategorinin altındaki iç `product` ayrıntıları etkilenir. Görüntülenen düzeni yenilemek için her işlemden sonra `pivotTable.CalculateData()` çağrısını yapın.
Tüm bir alanı kontrol etmek için aşağıdaki sırayı kullanın:
1. Aynı örnek PivotTable'ı, satır alanında sırasıyla `category` ve `product`, veri alanında ise `amount` olacak şekilde oluşturun.
2. Satır alanları koleksiyonundan `pivotTable.GetRowFields().Get("category")` çağrısıyla `category` alanının `PivotField` nesnesini edinin.
3. `categoryField.HideAllDetails()` çağrısını argümansız olarak yapın.
4. `pivotTable.CalculateData()` çağrısını yapın.
5. Yalnızca `fruit` için `105`, `vegetable` için `60` ve `Grand Total` için `165` değerlerinin kaldığını doğrulayın.
6. `categoryField.ShowAllDetails()` çağrısını argümansız olarak yapın.
7. `pivotTable.CalculateData()` çağrısını tekrarlayın.
8. Anahat görünümünün bütünüyle geri geldiğini doğrulayın.
9. Çalışma kitabını `outputExpandCollapsePivotField.xlsx` olarak kaydedin.
Geri yüklenen anahat görünümünde `fruit` için `105`, `apple` için `50`, `banana` için `30`, `cherry` için `25`, `vegetable` için `60`, `carrot` için `20`, `potato` için `40` ve `Grand Total` için `165` değerleri bulunur.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Genişletme/Daraltma Düğmelerini Gösterme veya Gizleme**
`PivotTable.GetShowDrill()` ve `PivotTable.SetShowDrill(bool)`, varsayılan değeri `true` olan bir `bool` özelliğine erişim sağlar. Bu özellik, Excel'in Özet Tablosu Seçenekleri bölümündeki **Genişletme/daraltma düğmelerini göster** seçeneğine karşılık gelir.
Satır etiketlerinin yanındaki `+` ve `-` genişletme/daraltma düğmelerini gizlemek için `SetShowDrill(false)` çağrısını yapın. Özellik, PivotTable tanımında `showDrill` özniteliği olarak saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
`ShowDrill` yalnızca düğmelerin görünürlüğünü kontrol eder. Hangi özet öğelerinin genişletilmiş veya daraltılmış olduğunu değiştirmez. `ShowDrill` özelliğini, `PivotTable.GetEnableDrilldown()` ve `PivotTable.SetEnableDrilldown(bool)` çağrılarıyla erişilen `EnableDrilldown` özelliğiyle karıştırmayın. `EnableDrilldown`, anahat genişletme denetimlerinin görüntülenmesini değil, kaynak satırlara çift tıklama yoluyla ayrıntılandırmayı kontrol eder.
Düğmeleri gizlemek ve ayarın kalıcı olduğunu doğrulamak için aşağıdaki sırayı kullanın:
1. Aynı örnek PivotTable'ı, satır alanında sırasıyla `category` ve `product`, veri alanında ise `amount` olacak şekilde oluşturun.
2. Yeni PivotTable'ın `GetShowDrill()` değerinin `true` olduğunu doğrulayın.
3. `EnableDrilldown` ayarını değiştirmeden `pivotTable.SetShowDrill(false)` çağrısını yapın.
4. PivotTable düzenini yenilemek için `pivotTable.CalculateData()` çağrısını yapın.
5. Çalışma kitabını `outputShowDrillButtons.xlsx` olarak kaydedin.
6. Kaydedilen çalışma kitabını yeniden açın, ilk çalışma sayfasındaki ilk PivotTable'ı inceleyin ve `GetShowDrill()` değerinin `false` olarak kaldığını doğrulayın.
`+` ve `-` düğmeleri artık satır etiketlerinin yanında görünmez. Özet öğeleri mevcut genişletilmiş veya daraltılmış durumlarını korur. Örnekte hiçbir öğe açıkça daraltılmadığı için varsayılan olarak genişletilmiş anahat görünümü genişletilmiş kalır.

```cpp
#include "Aspose.Cells.h"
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **İlgili Makaleler**
- [Pivot Tablosunda Pivot Alanlarını Gruplama](/cells/tr/cpp/group-pivot-fields-in-the-pivot-table/)
- [Özet Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/cpp/discrete-group-pivot-fields/)
- [Özet Tablosunda İlk 10 Göster veya Filtrele](/cells/tr/cpp/top-10-show-or-filter-in-pivot-table/)
- [Özet Tablosunu Yenile](/cells/tr/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}