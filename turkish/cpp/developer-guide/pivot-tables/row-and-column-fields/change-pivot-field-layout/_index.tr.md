---
title: Pivot Alanı Düzenini Değiştirme
linktitle: Düzeni Değiştirme
description: Aspose.Cells for C++ kullanarak iç içe yerleştirilmiş özet tablo satır alanlarının düzenlerini ana hat biçimi, kompakt biçim veya tablo biçimiyle değiştirmeyi ve özet tablo ara toplamlarının konumunu yapılandırmayı öğrenin.
keywords: Aspose.Cells, C++, özet tablo, Pivot Alanı, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, ana hat biçimi, kompakt biçim, tablo biçimi, ara toplamlar
type: docs
weight: 130
url: /tr/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Bir özet tablonun satır alanına iki veya daha fazla alan yerleştirildiğinde (örneğin `region` alanı `quarter` alanının üzerine yerleştirildiğinde), iç alanın öğeleri dış alanın öğelerinin altında iç içe yerleştirilir. Bu sayfada gösterilen varsayılanlar ve görüntülenen sonuçlar, Aspose.Cells for C++ 26.11 ile doğrulanmıştır.
Aspose.Cells, bu iç içe yerleşimi dış `PivotField` öğesinin okunabilir ve yazılabilir üç `bool` ayarıyla denetler. Bu ayarlar, Excel'in Alan Ayarları iletişim kutusundaki **Yerleşim ve Yazdırma** sekmesindeki aşağıdaki seçeneklere karşılık gelir:
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **Öğe etiketlerini ana hat biçiminde göster**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **Sonraki alanın etiketlerini aynı sütunda göster (kompakt biçim)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **Grup üst kısmında ara toplamları göster**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - Değer alma işlevi geçerli `bool` değerini döndürür.
  - Yeni oluşturulan bir özet tabloda varsayılan değer `true` şeklindedir.
  - `SetShowInOutlineForm(false)` çağrıldığında ana hat düzeni kapatılır ve tablo düzeni oluşturulur.
  - Tablo düzeninde ilk iç öğe, dış etiketle aynı satırı paylaşır; dış etiket sonraki ayrıntı satırlarında tekrarlanmaz ve her grup `West Total` gibi ayrı bir ara toplam satırıyla sonlanır.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - Değer alma işlevi geçerli `bool` değerini döndürür.
  - Yeni oluşturulan bir özet tabloda varsayılan değer `true` şeklindedir.
  - `GetShowInCompactForm()` `true` değerini döndürdüğü sürece, iç içe alanın etiketleri dış alanın etiketleriyle aynı sütunda görünür.
  - `SetShowInCompactForm(false)` çağrıldığında iç içe alan için ayrı bir sütun kullanılır ve kompakt olmayan ana hat biçimi oluşturulur.
  - Kompakt biçim, ana hat düzeninin bir alt modudur. Bu nedenle `GetShowInCompactForm()` yalnızca `GetShowInOutlineForm()` `true` değerini döndürdüğü sürece görüntülenen düzeni etkiler.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - Değer alma işlevi geçerli `bool` değerini döndürür.
  - Yeni oluşturulan bir özet tabloda varsayılan değer `true` şeklindedir.
  - `GetShowSubtotalAtTop()` `true` değerini döndürdüğünde, dış öğenin ara toplamı grubun üst kısmında öğenin kendi satırında görünür.
  - `SetShowSubtotalAtTop(false)` çağrıldığında ara toplam, grubun ayrıntı satırlarından sonra öğe adının ardından `Total` sözcüğü gelen ayrı bir satıra yerleştirilir; örneğin `West Total`.

{{% alert color="primary" %}}
Bu üç ayar birbiriyle etkileşime girer. `GetShowInCompactForm()` yalnızca `GetShowInOutlineForm()` `true` değerini döndürdüğü sürece görüntülemeyi etkiler; `SetShowInOutlineForm(false)` ile oluşturulan tablo düzeninde ise ara toplam satırları, `GetShowSubtotalAtTop()` ne değer döndürürse döndürsün grupların altında gösterilir.
{{% /alert %}}

Bu ayarları, iç alanın yerleştirildiği dış satır alanına uygulayın. Bir ayarı değiştirdikten sonra, görüntülenen özet tablo aralığının yeni düzeni yansıtması için `PivotTable.CalculateData()` çağırın. Ayar değerleri özet tablo tanımında saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Aspose.Cells ayrıca aşağıdaki parametresiz, tüm tabloya yönelik kısayolları sağlar:
- `PivotTable.ShowInCompactForm()`, her satır alanında `SetShowInOutlineForm(true)` ve `SetShowInCompactForm(true)` çağırır.
- `PivotTable.ShowInOutlineForm()`, her satır alanında `SetShowInOutlineForm(true)` ve `SetShowInCompactForm(false)` çağırır.
- `PivotTable.ShowInTabularForm()`, her satır alanında her iki ayarı da `false` değerine ayarlar.
`ShowInTabularForm()` bir `PivotTable` yöntemidir. Tek bir alan için tablo düzenini kullanmak üzere ilgili alanda `SetShowInOutlineForm(false)` çağırın.

## **Olası Kullanım Senaryoları**
- **Yatay genişliği azaltma:** Birkaç iç içe satır alanı bulunan rapor, her alan bir sütun kapladığı için ana hat biçiminde geniş olur. Kompakt biçim, satır etiketlerini tek sütunda tutarak yatay alandan tasarruf sağlar.
- **Tablolar halinde liste oluşturma:** Bazı okurlar, her grubun dış etiketle ilk iç öğeyi yan yana göstererek başladığı, kalan ayrıntı satırlarıyla devam edip ayrı bir ara toplam satırıyla sonlandığı listeleri tercih eder. Ana hat düzenini kapatmak bu sonucu oluşturur.
- **Muhasebe tarzı raporlar oluşturma:** Bir muhasebe raporunda her ara toplamın, kendi grubunun ayrıntı satırlarından sonra gelmesi gerekebilir. `SetShowSubtotalAtTop(false)` çağrısı her ara toplamı grubun altına taşır.

## **İç İçe Etiketleri Ayrı Sütunda Gösterme**
`PivotField.GetShowInCompactForm()`, iç içe alanın etiketlerinin dış alanla aynı sütunda yer alıp almadığını denetler. Aspose.Cells ile oluşturulan bir özet tablo kompakt biçimle başlar.
1. Örnek çalışma kitabını ve özet tabloyu oluşturun.
2. Satır alanına önce `region` alanını, ardından `quarter` alanını ekleyin; veri alanına `sales` alanını ekleyin ve `CalculateData()` çağırın.
3. Görüntülenen hücrelerden varsayılan kompakt düzeni okuyun.
4. `pivotTable.GetRowFields().Get(0)` üzerinde `SetShowInCompactForm(false)` çağırın, ardından `CalculateData()` çağırın.
5. Ana hat düzenini okuyun ve çalışma kitabını `outputPivotFieldOutlineForm.xlsx` olarak kaydedin.
Değişiklikten önce düzen şöyledir:
- `E2` hücresinde `Row Labels` bulunur.
- `E4` hücresinde `Q1` bulunur.
- `F3` hücresinde `60` bulunur.
- Çeyrek etiketi, bölge etiketleriyle E sütununu paylaşır; değerler F sütununda yer alır.
- Görüntülenen özet tablo alanı, `E2:F12` aralığını kaplar.
`SetShowInCompactForm(false)` çağrıldıktan sonra iç içe etiketler kendi sütununa taşınır ve ana hat düzeni etkin kalır. Düzen şöyle olur:
- `F2` hücresinde `quarter` bulunur.
- `F4` hücresinde `Q1` bulunur.
- `G3` hücresinde `60` bulunur.
- İç içe etiketler artık F sütununda, değerler ise G sütununda yer alır.
- Görüntülenen özet tablo alanı, `E2:G12` aralığına genişler.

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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Ana Hat Düzenini Kapatma**
`PivotField.GetShowInOutlineForm()`, alanın ana hat düzenini kullanıp kullanmayacağını denetler. `SetShowInOutlineForm(false)` çağrıldığında bu düzen kapatılır ve tablo düzeni oluşturulur:
- İlk iç öğe, dış etiketle aynı satırı paylaşır.
- Dış etiket, grubun sonraki ayrıntı satırlarında tekrarlanmaz.
- Her grup ayrı bir ara toplam satırıyla sonlanır.
- `GetShowInOutlineForm()` `false` değerini döndürdüğü sürece `GetShowInCompactForm()` etkisizdir; bu nedenle örnekte bu ayar varsayılan değerinde bırakılır.
1. Aynı örnek özet tabloyu sıfırdan oluşturun.
2. `pivotTable.GetRowFields().Get(0)` üzerinde `SetShowInOutlineForm(false)` çağırın ve `CalculateData()` çağırın.
3. Görüntülenen hücrelerden tablo düzenini okuyun.
4. Çalışma kitabını `outputPivotFieldTabularLayout.xlsx` olarak kaydedin.
Tablo düzeni `E2:G12` aralığını kaplar. Başlıklar, `E2` hücresindeki `Row Labels`, `F2` hücresindeki `quarter` ve `G2` hücresindeki `Sum of sales` değerleridir.
West grubu 3–5. satırları kaplar:
- `E3` hücresinde `West`, `F3` hücresinde `Q1` ve `G3` hücresinde `40` bulunur.
- `F4` hücresinde `Q2`, `G4` hücresinde `20` bulunur. 4. satırda bölge etiketi bulunmaz.
- `E5` hücresinde `West Total`, `G5` hücresinde `60` bulunur.
East grubu 6–8. satırları kaplar:
- `E6` hücresinde `East`, `F6` hücresinde `Q1` ve `G6` hücresinde `10` bulunur.
- `F7` hücresinde `Q2`, `G7` hücresinde `60` bulunur.
- `E8` hücresinde `East Total`, `G8` hücresinde `70` bulunur.
North grubu 9–11. satırları kaplar:
- `E9` hücresinde `North`, `F9` hücresinde `Q1` ve `G9` hücresinde `30` bulunur.
- `F10` hücresinde `Q2`, `G10` hücresinde `50` bulunur.
- `E11` hücresinde `North Total`, `G11` hücresinde `80` bulunur.
`E12` hücresinde `Grand Total`, `G12` hücresinde `210` bulunur. Bu düzende, `GetShowSubtotalAtTop()` ne değer döndürürse döndürsün ayrı ara toplam satırları grupların altında görünür.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Ara Toplamları Ayrıntı Satırlarının Altında Gösterme**
`PivotField.GetShowSubtotalAtTop()`, dış öğenin ara toplamının konumunu denetler. Varsayılan kompakt düzende `GetShowSubtotalAtTop()` `true` değerini döndürür ve bir bölgenin ara toplamı, grubun üst kısmında bölgenin kendi satırında görünür. `SetShowSubtotalAtTop(false)` çağrıldığında bölge satırı etiketini korur ancak değer içermez; ardından ayrıntı satırları gelir ve `West Total` gibi ayrı bir satır grubu sonlandırır.
1. Örnek özet tabloyu sıfırdan oluşturun ve `CalculateData()` çağırın.
2. `regionField.GetShowSubtotalAtTop()` değerini yazdırın ve varsayılan üst ara toplam düzenini göstermek için `F3` hücresini okuyun.
3. `regionField.SetShowSubtotalAtTop(false)` çağırın ve ardından `CalculateData()` çağırın.
4. Yeni düzeni okuyun ve çalışma kitabını `outputPivotFieldSubtotalsAtBottom.xlsx` olarak kaydedin.
5. Kaydedilen çalışma kitabını yeniden yükleyin, `pivotTable.GetRowFields().Get(0)` öğesini yeniden alın ve ayarın özet tabloda saklandığını göstermek için `GetShowSubtotalAtTop()` çağırın.
Değişiklikten önce özet tablo alanı, `E2:F12` aralığını kaplar:
- `E3` hücresinde `West`, `F3` hücresinde `60` bulunur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `East` bulunur.
Değişiklikten sonra özet tablo alanı, `E2:F15` aralığını kaplar:
- `E3` hücresinde `West` olarak kalır, ancak `F3` hücresi boştur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `West Total`, `F6` hücresinde `60` bulunur.
- East grubu 7–10. satırlarda yer alır ve 10. satırdaki `East Total` satırında `70` bulunur.
- North grubu 11–14. satırlarda yer alır ve 14. satırdaki `North Total` satırında `80` bulunur.
- `E15` hücresinde `Grand Total`, `F15` hücresinde `210` bulunur.
Ayrı ara toplam satırları her grubun altında yer alır. Üç bölgesel grubun her birine ayrı bir ara toplam satırı eklendiği için özet tablo alanı üç satır daha uzun hâle gelir.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sırala](/cells/tr/cpp/auto-sort-pivot-field/)
- [Pivot Alanını Elle Sırala](/cells/tr/cpp/manual-sort-pivot-field/)
- [Pivot Alanı Öğelerini Genişlet ve Daralt](/cells/tr/cpp/expand-and-collapse-pivot-field-items/)
- [Özet Tabloda Pivot Alanlarını Gruplayın](/cells/tr/cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}