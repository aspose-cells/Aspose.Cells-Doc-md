---
title: Pivot Alanı Düzenini Değiştirme
linktitle: Düzeni Değiştirme
description: Aspose.Cells for Python via .NET kullanarak iç içe geçmiş özet tabloların satır alanı düzenlerini anahat biçimi, kompakt biçim, tablolu biçim ve yapılandırılabilir alt toplamlar aracılığıyla nasıl değiştireceğinizi öğrenin.
keywords: Aspose.Cells, Python via .NET, özet tablo, pivot alanı, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, anahat biçimi, kompakt biçim, tablolu biçim, alt toplamlar
type: docs
weight: 130
url: /tr/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
Bir özet tablonun satır alanına iki veya daha fazla alan yerleştirildiğinde, örneğin `region` alanının üstünde `quarter` alanı bulunduğunda, iç alanın öğeleri dış alanın öğelerinin altında iç içe geçmiş şekilde yer alır. Bu sayfada gösterilen varsayılanlar ve görüntülenen sonuçlar Aspose.Cells for Python via .NET 26.11 ile doğrulanmıştır.
Aspose.Cells, bu iç içe geçmeyi dış `PivotField` alanının üç okunabilir ve yazılabilir `bool` özelliği aracılığıyla denetler. Bu özellikler, Excel'in Alan Ayarları iletişim kutusunun **Yerleşim ve Yazdırma** sekmesindeki aşağıdaki seçeneklere karşılık gelir:
- `show_in_outline_form`: **Öğe etiketlerini anahat biçiminde göster**
- `show_in_compact_form`: **Sonraki alanın etiketlerini aynı sütunda göster (kompakt biçim)**
- `show_subtotal_at_top`: **Alt toplamları grubun üstünde göster**
- **`PivotField.show_in_outline_form`**
  - Bu, get/set türünde bir `bool` özelliğidir.
  - Yeni oluşturulan bir özet tablo için varsayılan değeri `true` olur.
  - `false` olarak ayarlanması, anahat düzenini kapatır ve tablolu düzeni oluşturur.
  - Tablolu düzende, iç içe geçmiş ilk öğe dış etiketle aynı satırı paylaşır; dış etiket sonraki ayrıntı satırlarında tekrarlanmaz ve her grup `West Total` gibi ayrı bir alt toplam satırıyla sona erer.
- **`PivotField.show_in_compact_form`**
  - Bu, get/set türünde bir `bool` özelliğidir.
  - Yeni oluşturulan bir özet tablo için varsayılan değeri `true` olur.
  - Özellik `true` olduğunda, iç içe geçmiş alanın etiketleri dış alanın etiketleriyle aynı sütunda görünür.
  - `false` olarak ayarlanması, iç içe geçmiş alan için ayrı bir sütun oluşturur ve kompakt olmayan anahat biçimini oluşturur.
  - Kompakt biçim, anahat düzeninin bir alt modudur. Bu nedenle `show_in_compact_form`, yalnızca `show_in_outline_form` değeri `true` olduğunda düzenin oluşturulmasını etkiler.
- **`PivotField.show_subtotal_at_top`**
  - Bu, get/set türünde bir `bool` özelliğidir.
  - Yeni oluşturulan bir özet tablo için varsayılan değeri `true` olur.
  - `true` olduğunda, dış öğenin alt toplamı grubun üst kısmında öğenin kendi satırında görünür.
  - `false` olarak ayarlanması, alt toplamı grubun ayrıntı satırlarından sonra, öğe adının ardından `Total` sözcüğünün geldiği ayrı bir satıra yerleştirir; örneğin `West Total`.

{{% alert color="primary" %}}
Bu üç özellik birlikte çalışır. `show_in_compact_form`, yalnızca `show_in_outline_form` değeri `true` olduğunda düzenin oluşturulmasını etkiler. `show_in_outline_form = false` ile oluşturulan tablolu düzende ise `show_subtotal_at_top` değeri ne olursa olsun alt toplam satırları grupların altında gösterilir.
{{% /alert %}}

Bu özellikleri, öğeleri iç içe geçmiş alanı içeren dış satır alanına uygulayın. Bir özelliği değiştirdikten sonra, görüntülenen özet tablo aralığının yeni düzeni yansıtması için `pivot_table.calculate_data()` çağırın. Özellik değerleri özet tablo tanımında saklanır ve çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Aspose.Cells ayrıca tablo genelinde aşağıdaki parametresiz kısayolları sağlar:
- `pivot_table.show_in_compact_form()`, her satır alanında `show_in_outline_form` ve `show_in_compact_form` değerlerini `true` olarak ayarlar.
- `pivot_table.show_in_outline_form()`, her satır alanında `show_in_outline_form` değerini `true`, `show_in_compact_form` değerini `false` olarak ayarlar.
- `pivot_table.show_in_tabular_form()`, her satır alanında iki özelliği de `false` olarak ayarlar.
`show_in_tabular_form()` bir `PivotTable` yöntemidir. Tek bir alan için tablolu düzen, ilgili alanın `show_in_outline_form` özelliği `false` olarak ayarlanarak elde edilir.

## **Olası Kullanım Senaryoları**
- **Yatay genişliği azaltma:** Her alan bir sütun kapladığı için birkaç iç içe geçmiş satır alanı içeren bir rapor anahat biçiminde geniş olur. Kompakt biçim, satır etiketlerini tek sütunda tutarak yatay alandan tasarruf sağlar.
- **Tablolu bir liste oluşturma:** Bazı okuyucular, her grubu dış etiketiyle ve ilk iç öğesiyle yana yana başlayan, kalan ayrıntı satırlarıyla devam eden ve ayrı bir alt toplam satırıyla sona eren listeleri tercih eder. Anahat düzenini kapatmak bu sonucu oluşturur.
- **Muhasebe tarzı raporlar oluşturma:** Bir muhasebe raporunun her alt toplamın kendi grubunun ayrıntı satırlarından sonra gelmesine ihtiyaç duyması mümkündür. `show_subtotal_at_top` özelliğini `false` olarak ayarlamak her alt toplamı grubun altına taşır.

## **İç İçe Geçmiş Etiketleri Ayrı Sütunda Göster**
`PivotField.show_in_compact_form`, iç içe geçmiş alanın etiketlerinin dış alanın bulunduğu sütunu paylaşıp paylaşmadığını denetler. Aspose.Cells ile oluşturulan bir özet tablo kompakt biçimde başlar.
1. Örnek çalışma kitabını ve özet tablo nesnesini oluşturun.
2. `region` alanını ve ardından `quarter` alanını satır alanına ekleyin; `sales` alanını veri alanına ekleyin ve `pivot_table.calculate_data()` çağırın.
3. Varsayılan kompakt düzeni görüntülenen hücrelerden okuyun.
4. `pivot_table.row_fields[0]` alanının `show_in_compact_form` özelliğini `false` olarak ayarlayın, ardından `pivot_table.calculate_data()` çağırın.
5. Anahat düzenini okuyun ve çalışma kitabını `outputPivotFieldOutlineForm.xlsx` olarak kaydedin.
Değişiklikten önce düzen şöyledir:
- `E2`, `Row Labels` değerini içerir.
- `E4`, `Q1` değerini içerir.
- `F3`, `60` değerini içerir.
- Çeyrek etiketi, bölge etiketleriyle E sütununu paylaşır; değerler ise F sütununda yer alır.
- Görüntülenen özet tablo alanı `E2:F12` aralığını kaplar.
`show_in_compact_form` özelliği `false` olarak ayarlandıktan sonra, iç içe geçmiş etiketler kendi sütununa taşınırken anahat düzeni etkin kalır. Düzen şöyledir:
- `F2`, `quarter` değerini içerir.
- `F4`, `Q1` değerini içerir.
- `G3`, `60` değerini içerir.
- İç içe geçmiş etiketler artık F sütununda, değerler ise G sütununda yer alır.
- Görüntülenen özet tablo alanı `E2:G12` aralığına genişler.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **Anahat Düzenini Kapat**
`PivotField.show_in_outline_form`, alanın anahat düzenini kullanıp kullanmadığını denetler. Bu özelliğin `false` olarak ayarlanması düzeni kapatır ve tablolu bir düzen oluşturur:
- İç içe geçmiş ilk öğe, dış etiketle aynı satırı paylaşır.
- Dış etiket, grubun sonraki ayrıntı satırlarında tekrarlanmaz.
- Her grup ayrı bir alt toplam satırıyla sona erer.
- `show_in_outline_form` değeri `false` olduğunda `show_in_compact_form` özelliğinin etkisi olmaz; bu nedenle örnekte bu özellik varsayılan değerinde bırakılır.
1. Aynı özet tabloyu sıfırdan oluşturun.
2. `pivot_table.row_fields[0]` alanının `show_in_outline_form` özelliğini `false` olarak ayarlayın ve `pivot_table.calculate_data()` çağırın.
3. Tablolu düzeni görüntülenen hücrelerden okuyun.
4. Çalışma kitabını `outputPivotFieldTabularLayout.xlsx` olarak kaydedin.
Tablolu düzen `E2:G12` aralığını kaplar. Başlıklar, `E2` hücresinde `Row Labels`, `F2` hücresinde `quarter`, `G2` hücresinde `Sum of sales` olarak yer alır.
`West` grubu 3–5. satırları arasında yer alır:
- `E3` hücresinde `West`, `F3` hücresinde `Q1` ve `G3` hücresinde `40` bulunur.
- `F4` hücresinde `Q2`, `G4` hücresinde `20` bulunur. Bölge etiketi 4. satırda bulunmaz.
- `E5` hücresinde `West Total`, `G5` hücresinde `60` bulunur.
`East` grubu 6–8. satırları arasında yer alır:
- `E6` hücresinde `East`, `F6` hücresinde `Q1` ve `G6` hücresinde `10` bulunur.
- `F7` hücresinde `Q2`, `G7` hücresinde `60` bulunur.
- `E8` hücresinde `East Total`, `G8` hücresinde `70` bulunur.
`North` grubu 9–11. satırları arasında yer alır:
- `E9` hücresinde `North`, `F9` hücresinde `Q1` ve `G9` hücresinde `30` bulunur.
- `F10` hücresinde `Q2`, `G10` hücresinde `50` bulunur.
- `E11` hücresinde `North Total`, `G11` hücresinde `80` bulunur.
`E12` hücresinde `Grand Total`, `G12` hücresinde `210` bulunur. Bu düzende, `show_subtotal_at_top` değeri ne olursa olsun grupların altında ayrı alt toplam satırları görünür.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **Alt Toplamları Ayrıntı Satırlarının Altında Göster**
`PivotField.show_subtotal_at_top`, bir dış öğenin alt toplamının konumunu denetler. Varsayılan kompakt düzende bu özellik `true` değerindedir ve bir bölgenin alt toplamı, grubun üst kısmında bölgenin kendi satırında görünür. Özellik `false` olduğunda bölge satırı etiketini korur ancak değer içermez; ayrıntı satırlarından sonra gelen `West Total` gibi ayrı bir satır grubu sonlandırır.
1. Örnek özet tabloyu sıfırdan oluşturun ve `pivot_table.calculate_data()` çağırın.
2. Varsayılan alt toplamların üstte yer aldığı düzeni göstermek için `region_field.show_subtotal_at_top` değerini yazdırın ve `F3` hücresini okuyun.
3. `region_field.show_subtotal_at_top` özelliğini `false` olarak ayarlayın ve `pivot_table.calculate_data()` çağırın.
4. Yeni düzeni okuyun ve çalışma kitabını `outputPivotFieldSubtotalsAtBottom.xlsx` olarak kaydedin.
5. Kaydedilen çalışma kitabını yeniden yükleyin, `pivot_table.row_fields[0]` öğesini yeniden alın ve ayarın özet tablo tanımında saklandığını göstermek için `show_subtotal_at_top` değerini okuyun.
Değişiklikten önce özet tablo alanı `E2:F12` aralığını kaplar:
- `E3` hücresinde `West`, `F3` hücresinde `60` bulunur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `East` bulunur.
Değişiklikten sonra özet tablo alanı `E2:F15` aralığını kaplar:
- `E3` hücresinde `West` kalır, ancak `F3` boştur.
- `E4` hücresinde `Q1`, `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2`, `F5` hücresinde `20` bulunur.
- `E6` hücresinde `West Total`, `F6` hücresinde `60` bulunur.
- `East` grubu 7–10. satırları arasında yer alır ve 10. satırda `East Total` etiketi ile `70` değeriyle sona erer.
- `North` grubu 11–14. satırları arasında yer alır ve 14. satırda `North Total` etiketi ile `80` değeriyle sona erer.
- `E15` hücresinde `Grand Total`, `F15` hücresinde `210` bulunur.
Her grubun altında ayrı bir alt toplam satırı bulunur. Üç bölgesel grubun her biri ayrı bir alt toplam satırı kazandığı için özet tablo alanı üç satır daha uzun hâle gelir.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sırala](/cells/tr/python-net/auto-sort-pivot-field/)
- [Pivot Alanını Elle Sırala](/cells/tr/python-net/manual-sort-pivot-field/)
- [Pivot Alanı Öğelerini Genişlet ve Daralt](/cells/tr/python-net/expand-and-collapse-pivot-field-items/)
- [Özet Tablosunda Pivot Alanlarını Gruplayın](/cells/tr/python-net/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplanması](/cells/tr/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}