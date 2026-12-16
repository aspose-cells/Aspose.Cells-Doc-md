---
title: Pivot Alanı Düzenini Değiştirme
linktitle: Düzeni Değiştirme
description: Aspose.Cells for Python via Java kullanarak ana hat biçimi, kompakt biçim, tablolu biçim ve yapılandırılabilir özet tablo alt toplamları aracılığıyla iç içe özet tablo satır alanı düzenlerini nasıl değiştireceğinizi öğrenin.
keywords: Aspose.Cells, Python via Java, özet tablo, Pivot alanı, showInOutlineForm, showInCompactForm, showSubtotalAtTop, ana hat biçimi, kompakt biçim, tablolu biçim, alt toplamlar
type: docs
weight: 130
url: /tr/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
`PivotTable` nesnesinin satır alanına iki veya daha fazla alan yerleştirildiğinde (örneğin `region` ve `quarter` alanlarının bu sırayla yerleştirilmesi gibi), iç alanın öğeleri dış alanın öğelerinin altında iç içe yerleştirilir. Bu sayfada gösterilen varsayılanlar ve görüntülenen sonuçlar, Aspose.Cells for Python via Java 26.11 sürümüyle doğrulanmıştır.
Aspose.Cells, bu iç içe yerleştirmeyi dış `PivotField` nesnesinin okunabilir ve yazılabilir üç `boolean` özelliğiyle denetler. Bu özellikler, Excel'deki Alan Ayarları iletişim kutusunun **Düzen ve Yazdırma** sekmesindeki aşağıdaki seçeneklere karşılık gelir:
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`: **Öğe etiketlerini ana hat biçiminde göster**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`: **Sonraki alanın etiketlerini aynı sütunda göster (kompakt biçim)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`: **Alt toplamları grubun üstünde göster**
- **`PivotField.getShowInOutlineForm()` ve `PivotField.setShowInOutlineForm(...)`**
  - Bunlar `boolean` türündeki erişim ve ayarlama üyeleridir.
  - `getShowInOutlineForm()` için `true`, yeni oluşturulan bir `PivotTable` nesnesindeki varsayılan değerdir.
  - `setShowInOutlineForm(false)` çağrıldığında ana hat düzeni kapatılır ve tablolu düzen oluşturulur.
  - Tablolu düzende ilk iç öğe satırını dış etiketle paylaşır; dış etiket sonraki ayrıntı satırlarında tekrarlanmaz ve her grup `West Total` gibi ayrı bir alt toplam satırıyla sonlanır.
- **`PivotField.getShowInCompactForm()` ve `PivotField.setShowInCompactForm(...)`**
  - Bunlar `boolean` türündeki erişim ve ayarlama üyeleridir.
  - `getShowInCompactForm()` için `true`, yeni oluşturulan bir `PivotTable` nesnesindeki varsayılan değerdir.
  - Özellik `true` olduğu sürece, iç içe alanın etiketleri dış alanın etiketleriyle aynı sütunda görünür.
  - `setShowInCompactForm(false)` çağrıldığında iç içe alana kendi sütunu verilir ve kompakt olmayan ana hat biçimi oluşturulur.
  - Kompakt biçim, ana hat düzeninin bir alt modudur. Dolayısıyla `getShowInCompactForm()`, yalnızca `getShowInOutlineForm()` değeri `true` kaldığı sürece görüntülemeyi etkiler.
- **`PivotField.getShowSubtotalAtTop()` ve `PivotField.setShowSubtotalAtTop(...)`**
  - Bunlar `boolean` türündeki erişim ve ayarlama üyeleridir.
  - `getShowSubtotalAtTop()` için `true`, yeni oluşturulan bir `PivotTable` nesnesindeki varsayılan değerdir.
  - Özellik `true` olduğunda, dış öğenin alt toplamı o öğeye ait satırda ve grubun üst kısmında görünür.
  - `setShowSubtotalAtTop(false)` çağrıldığında alt toplam, grubun ayrıntı satırlarından sonra ve öğe adının ardından `Total` sözcüğünün bulunduğu ayrı bir satıra yerleştirilir; örneğin `West Total`.

{{% alert color="primary" %}}
Bu üç özellik birbirleriyle etkileşir. `getShowInCompactForm()` yalnızca `getShowInOutlineForm()` değeri `true` olduğu sürece görüntülemeyi etkiler; `setShowInOutlineForm(false)` ile oluşturulan tablolu düzen ise `getShowSubtotalAtTop()` değeri ne olursa olsun alt toplam satırlarını grupların altında gösterir.
{{% /alert %}}

Bu özellikleri, öğeleri iç içe alanı barındıran dış satır alanına uygulayın. Bir özelliği değiştirdikten sonra, görüntülenen `PivotTable` aralığının yeni düzeni yansıtması için `PivotTable.calculateData()` çağırın. Özellik değerleri `PivotTable` tanımında saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Aspose.Cells ayrıca tüm tabloya uygulanan aşağıdaki parametresiz kısayolları da sağlar:
- `PivotTable.showInCompactForm()` her satır alanı için ana hat biçimini ve kompakt biçimi etkinleştirir.
- `PivotTable.showInOutlineForm()` her satır alanı için ana hat biçimini etkinleştirir ve kompakt biçimi kapatır.
- `PivotTable.showInTabularForm()` her satır alanı için her iki biçimi de kapatır.
`showInTabularForm()` bir `PivotTable` yöntemidir. Tek bir alan için tablolu düzen, ilgili alanda `setShowInOutlineForm(false)` çağrılarak elde edilir.

## **Olası Kullanım Senaryoları**
- **Yatay genişliği azaltma:** Birkaç iç içe satır alanı içeren bir rapor, her alan bir sütun kapladığından ana hat biçiminde geniş olur. Kompakt biçim, satır etiketlerini tek sütunda tutarak yatay alandan tasarruf sağlar.
- **Tablolu bir liste oluşturma:** Bazı okurlar, her grubun dış etiket ve ilk iç öğe yan yana başladığı, kalan ayrıntı satırlarıyla devam ettiği ve ayrı bir alt toplam satırıyla sonlandığı listeleri tercih eder. Ana hat düzenini kapatmak bu sonucu oluşturur.
- **Muhasebe tarzı raporlar oluşturma:** Bir muhasebe raporunda her alt toplamın kendi grubunun ayrıntı satırlarından sonra gelmesi gerekebilir. `setShowSubtotalAtTop(false)` çağrısı her alt toplamı grubun sonuna taşır.

## **İç İçe Etiketleri Ayrı Sütunda Gösterme**
`PivotField.getShowInCompactForm()`, iç içe alanın etiketlerinin dış alanın sütunuyla paylaşılıp paylaşılmayacağını denetler. Aspose.Cells ile oluşturulan bir `PivotTable` nesnesi kompakt biçimle başlar.
1. Örnek çalışma kitabını ve `PivotTable` nesnesini oluşturun.
2. Satır alanına önce `region`, ardından `quarter` alanını ekleyin; veri alanına `sales` alanını ekleyin ve `calculateData()` çağırın.
3. Varsayılan kompakt düzeni, görüntülenen hücrelerden okuyun.
4. `pivotTable.getRowFields().get(0)` üzerinde `setShowInCompactForm(false)` çağırın ve ardından `calculateData()` çağırın.
5. Ana hat düzenini okuyun ve çalışma kitabını `outputPivotFieldOutlineForm.xlsx` olarak kaydedin.
Değişiklikten önce düzen şöyledir:
- `E2` hücresi `Row Labels` içerir.
- `E4` hücresi `Q1` içerir.
- `F3` hücresi `60` içerir.
- `quarter` etiketi, `region` etiketleriyle E sütununu paylaşır; değerler F sütununda bulunur.
- Görüntülenen özet tablo alanı `E2:F12` aralığını kaplar.
`setShowInCompactForm(false)` çağrıldıktan sonra, iç içe etiketler kendi sütununa taşınır ve ana hat düzeni etkin kalır. Düzen şöyledir:
- `F2` hücresi `quarter` içerir.
- `F4` hücresi `Q1` içerir.
- `G3` hücresi `60` içerir.
- İç içe etiketler artık F sütununda, değerler ise G sütununda bulunur.
- Görüntülenen özet tablo alanının kapsamı `E2:G12` aralığına genişler.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **Ana Hat Düzenini Kapatma**
`PivotField.getShowInOutlineForm()`, alanın ana hat düzenini kullanıp kullanmadığını denetler. `setShowInOutlineForm(false)` çağrıldığında bu düzen kapatılır ve tablolu bir yerleşim oluşturulur:
- İlk iç öğe, dış etiketle aynı satırı paylaşır.
- Dış etiket, grubun sonraki ayrıntı satırlarında tekrarlanmaz.
- Her grup ayrı bir alt toplam satırıyla sonlanır.
- `getShowInCompactForm()`, `getShowInOutlineForm()` değeri `false` olduğu sürece etkisizdir; bu nedenle örnekte varsayılan değerinde bırakılmıştır.
1. Aynı örnek `PivotTable` nesnesini sıfırdan oluşturun.
2. `pivotTable.getRowFields().get(0)` üzerinde `setShowInOutlineForm(false)` çağırın ve `calculateData()` çağrısını yapın.
3. Tablolu düzeni, görüntülenen hücrelerden okuyun.
4. Çalışma kitabını `outputPivotFieldTabularLayout.xlsx` olarak kaydedin.
Tablolu düzen `E2:G12` aralığını kaplar. Başlıklar şunlardır: `E2` hücresinde `Row Labels`, `F2` hücresinde `quarter`, `G2` hücresinde `Sum of sales` bulunur.
`West` grubu 3–5. satırları kaplar:
- `E3` hücresinde `West`, `F3` hücresinde `Q1`, `G3` hücresinde `40` bulunur.
- `F4` hücresinde `Q2`, `G4` hücresinde `20` bulunur. 4. satırda bölge etiketi bulunmaz.
- `E5` hücresinde `West Total`, `G5` hücresinde `60` bulunur.
`East` grubu 6–8. satırları kaplar:
- `E6` hücresinde `East`, `F6` hücresinde `Q1`, `G6` hücresinde `10` bulunur.
- `F7` hücresinde `Q2`, `G7` hücresinde `60` bulunur.
- `E8` hücresinde `East Total`, `G8` hücresinde `70` bulunur.
`North` grubu 9–11. satırları kaplar:
- `E9` hücresinde `North`, `F9` hücresinde `Q1`, `G9` hücresinde `30` bulunur.
- `F10` hücresinde `Q2`, `G10` hücresinde `50` bulunur.
- `E11` hücresinde `North Total`, `G11` hücresinde `80` bulunur.
`E12` hücresinde `Grand Total`, `G12` hücresinde `210` bulunur. Bu düzende `getShowSubtotalAtTop()` değerinden bağımsız olarak her grubun altında ayrı alt toplam satırları görünür.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **Alt Toplamları Ayrıntı Satırlarının Altında Gösterme**
`PivotField.getShowSubtotalAtTop()`, dış öğenin alt toplamının konumunu denetler. Varsayılan kompakt düzende bu özellik `true` olur ve bir bölgenin alt toplamı, bölgenin kendi satırında ve grubun üst kısmında görünür. Özellik `false` olduğunda bölge satırı etiketini korur ancak değer içermez; ardından ayrıntı satırları gelir ve grup, `West Total` gibi ayrı bir satırla tamamlanır.
1. Örnek `PivotTable` nesnesini sıfırdan oluşturun ve `calculateData()` çağırın.
2. `regionField.getShowSubtotalAtTop()` değerini yazdırın ve varsayılan üstte alt toplam düzenini göstermek için `F3` hücresini okuyun.
3. `regionField` üzerinde `setShowSubtotalAtTop(false)` çağırın ve `calculateData()` çağrısını yeniden yapın.
4. Yeni düzeni okuyun ve çalışma kitabını `outputPivotFieldSubtotalsAtBottom.xlsx` olarak kaydedin.
5. Kaydedilen çalışma kitabını yeniden yükleyin, `getRowFields().get(0)` çağrısıyla alanı yeniden elde edin ve ayarın `PivotTable` içinde saklandığını göstermek için `getShowSubtotalAtTop()` değerini okuyun.
Değişiklikten önce özet tablo alanı `E2:F12` aralığını kaplar:
- `E3` hücresinde `West`, `F3` hücresinde `60` bulunur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `East` bulunur.
Değişiklikten sonra özet tablo alanı `E2:F15` aralığını kaplar:
- `E3` hücresinde `West` olarak kalır, ancak `F3` hücresi boştur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `West Total`, `F6` hücresinde `60` bulunur.
- `East` grubu 7–10. satırları kaplar ve 10. satırda `East Total` etiketi ile `70` değeriyle sonlanır.
- `North` grubu 11–14. satırları kaplar ve 14. satırda `North Total` etiketi ile `80` değeriyle sonlanır.
- `E15` hücresinde `Grand Total`, `F15` hücresinde `210` bulunur.
Ayrı alt toplam satırları her grubun altında bulunur. Üç bölgesel grubun her biri ayrı bir alt toplam satırı kazandığı için özet tablo alanı üç satır daha uzun olur.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sırala](/cells/tr/python-java/auto-sort-pivot-field/)
- [Pivot Alanını Elle Sırala](/cells/tr/python-java/manual-sort-pivot-field/)
- [Pivot Alanı Öğelerini Genişlet ve Daralt](/cells/tr/python-java/expand-and-collapse-pivot-field-items/)
- [Pivot Tablosunda Pivot Alanlarını Grupla](/cells/tr/python-java/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}