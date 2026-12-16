---
title: Pivot Alanı Düzenini Değiştirme
linktitle: Düzeni Değiştirme
description: Aspose.Cells for Java kullanarak iç içe yerleştirilmiş PivotTable satır alanlarının ana hat, sıkıştırılmış ve tablo biçimlerini ve yapılandırılabilir özet tablo ara toplamlarının yerleşimini nasıl değiştireceğinizi öğrenin.
keywords: Aspose.Cells, Aspose.Cells for Java, özet tablo, pivot alanı, showInOutlineForm, showInCompactForm, showSubtotalAtTop, ana hat biçimi, sıkıştırılmış biçim, tablo biçimi, ara toplamlar
type: docs
weight: 130
url: /tr/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
PivotTable satır alanında iki veya daha fazla alan yerleştirildiğinde, iç alanın öğeleri dış alanın öğelerinin altında iç içe yerleştirilir. Örneğin, `region` alanı `quarter` alanının üzerine yerleştirildiğinde bu düzen oluşur. Bu sayfada gösterilen varsayılanlar ve görüntülenen sonuçlar Aspose.Cells for Java 26.11 sürümünde doğrulanmıştır.
Aspose.Cells, bu iç içe yerleşimi dış `PivotField` alanının üç okunabilir ve yazılabilir `boolean` özelliği üzerinden denetler. Java, bu özellikleri getter ve setter metotları aracılığıyla sunar. Bu özellikler, Excel'in Alan Ayarları iletişim kutusundaki **Yerleşim ve Yazdırma** sekmesinde bulunan aşağıdaki seçeneklere karşılık gelir:
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **Öğe etiketlerini ana hat biçiminde göster**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **Sonraki alanın etiketlerini aynı sütunda göster (sıkıştırılmış biçim)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **Grup ara toplamlarını üstte göster**
- **`PivotField.getShowInOutlineForm()` ve `PivotField.setShowInOutlineForm(boolean)`**
  - Bu, okunabilir ve yazılabilir bir `boolean` özelliğidir.
  - Yeni oluşturulan bir `PivotTable` nesnesinde varsayılan değeri `true` şeklindedir.
  - Değerin `false` olarak ayarlanması ana hat düzenini kapatır ve tablo düzenini oluşturur.
  - Tablo düzeninde ilk iç içe öğe dış etiketiyle aynı satırı paylaşır; dış etiket sonraki ayrıntı satırlarında tekrarlanmaz ve her grup `West Total` gibi ayrı bir ara toplam satırıyla sona erer.
- **`PivotField.getShowInCompactForm()` ve `PivotField.setShowInCompactForm(boolean)`**
  - Bu, okunabilir ve yazılabilir bir `boolean` özelliğidir.
  - Yeni oluşturulan bir `PivotTable` nesnesinde varsayılan değeri `true` şeklindedir.
  - Özellik `true` olduğu sürece, iç içe alanın etiketleri dış alanın etiketleriyle aynı sütunda görünür.
  - Değerin `false` olarak ayarlanması, iç içe alana kendi sütununu sağlar ve sıkıştırılmamış ana hat biçimini oluşturur.
  - Sıkıştırılmış biçim, ana hat düzeninin bir alt modudur. Bu nedenle `getShowInOutlineForm()` `true` döndürdüğü sürece `getShowInCompactForm()` yalnızca oluşturulan çıktıyı etkiler.
- **`PivotField.getShowSubtotalAtTop()` ve `PivotField.setShowSubtotalAtTop(boolean)`**
  - Bu, okunabilir ve yazılabilir bir `boolean` özelliğidir.
  - Yeni oluşturulan bir `PivotTable` nesnesinde varsayılan değeri `true` şeklindedir.
  - Değer `true` olduğunda, dış öğenin ara toplamı grubun üst kısmında, öğenin kendi satırında görünür.
  - Değerin `false` olarak ayarlanması, ara toplamı grubun ayrıntı satırlarından sonra ayrı bir satıra yerleştirir. Bu satırın etiketi, öğe adından sonra `Total` sözcüğünü içerir; örneğin `West Total` olur.

{{% alert color="primary" %}}
Bu üç özellik birbiriyle etkileşir. `getShowInCompactForm()` yalnızca `getShowInOutlineForm()` `true` döndürdüğü sürece oluşturulan çıktıyı etkiler. `setShowInOutlineForm(false)` ile oluşturulan tablo düzeninde ise ara toplam satırları, `getShowSubtotalAtTop()` metodunun döndürdüğü değerden bağımsız olarak grupların altında gösterilir.
{{% /alert %}}

Bu özellikleri, öğeleri altında iç içe alanın bulunduğu dış satır alanına uygulayın. Bir özelliği değiştirdikten sonra, görüntülenen PivotTable aralığının yeni düzeni yansıtması için `PivotTable.calculateData()` çağırın. Özellik değerleri PivotTable tanımında saklanır ve çalışma kitabının kaydedilip yeniden yüklenmesinden sonra korunur.
Aspose.Cells ayrıca tüm tabloya yönelik aşağıdaki parametresiz kısayolları da sağlar:
- `PivotTable.showInCompactForm()`, her satır alanı için ana hat biçimini ve sıkıştırılmış biçimi etkinleştirir.
- `PivotTable.showInOutlineForm()`, her satır alanı için ana hat biçimini etkinleştirir ve sıkıştırılmış biçimi devre dışı bırakır.
- `PivotTable.showInTabularForm()`, her satır alanı için her iki biçimi de devre dışı bırakır.
`showInTabularForm()` bir `PivotTable` metodudur. Tek bir alan için tablo düzenine, ilgili alanda `setShowInOutlineForm(false)` çağrısı yapılarak geçilir.

## **Olası Kullanım Senaryoları**
- **Yatay genişliği azaltma:** Her alan bir sütun kapladığı için, birkaç iç içe satır alanı içeren rapor ana hat biçiminde geniş olur. Sıkıştırılmış biçim satır etiketlerini tek sütunda tutar ve yatay alandan tasarruf sağlar.
- **Tablo biçiminde liste oluşturma:** Bazı okuyucular, her grubun dış etiketi ve ilk iç öğesiyle yan yana başladığı, kalan ayrıntı satırlarıyla devam eden ve ayrı bir ara toplam satırıyla sona eren listeyi tercih eder. Ana hat düzenini kapatmak bu sonucu oluşturur.
- **Muhasebe tarzı raporlar oluşturma:** Bir muhasebe raporunda her ara toplamın kendi grubunun ayrıntı satırlarından sonra gelmesi gerekebilir. `setShowSubtotalAtTop(false)` çağrısı her ara toplamı grubun altına taşır.

## **İç İçe Etiketleri Ayrı Sütunda Gösterme**
`PivotField.getShowInCompactForm()` ve `PivotField.setShowInCompactForm(boolean)`, iç içe alanın etiketlerinin dış alanın sütununda yer alıp almayacağını denetler. Aspose.Cells ile oluşturulan bir PivotTable, varsayılan olarak sıkıştırılmış biçimdedir.
1. Örnek çalışma kitabını ve PivotTable nesnesini oluşturun.
2. `region` alanını, ardından `quarter` alanını satır alanına ekleyin, `sales` alanını veri alanına ekleyin ve `calculateData()` çağırın.
3. Görüntülenen hücrelerden varsayılan sıkıştırılmış düzeni okuyun.
4. `pivotTable.getRowFields().get(0)` üzerinde `setShowInCompactForm(false)` çağırın, ardından yeniden `calculateData()` çağırın.
5. Ana hat düzenini okuyun ve çalışma kitabını `outputPivotFieldOutlineForm.xlsx` olarak kaydedin.
Değişiklikten önceki düzen şöyledir:
- `E2` hücresi `Row Labels` içerir.
- `E4` hücresi `Q1` içerir.
- `F3` hücresi `60` içerir.
- Çeyrek etiketi, bölge etiketleriyle E sütununu paylaşır; değerler F sütununda bulunur.
- Görüntülenen özet tablo alanı `E2:F12` aralığını kaplar.
`setShowInCompactForm(false)` uygulandıktan sonra, ana hat düzeni etkin kalırken iç içe etiketler ayrı bir sütuna taşınır. Düzen şöyledir:
- `F2` hücresi `quarter` içerir.
- `F4` hücresi `Q1` içerir.
- `G3` hücresi `60` içerir.
- İç içe etiketler artık F sütununda, değerler ise G sütununda bulunur.
- Görüntülenen özet tablo alanı `E2:G12` aralığını kaplar.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **Ana Hat Düzenini Kapatma**
`PivotField.getShowInOutlineForm()` ve `PivotField.setShowInOutlineForm(boolean)`, alanın ana hat düzenini kullanıp kullanmadığını denetler. Değerin `false` olarak ayarlanması bu düzeni kapatır ve tablo düzeni oluşturur:
- İlk iç içe öğe dış etiketle aynı satırı paylaşır.
- Dış etiket, grubun sonraki ayrıntı satırlarında tekrarlanmaz.
- Her grup ayrı bir ara toplam satırıyla sona erer.
- `getShowInOutlineForm()` `false` döndürdüğü sürece `getShowInCompactForm()` etkisizdir; bu nedenle örnekte özellik varsayılan değerinde bırakılmıştır.
1. Aynı örnek PivotTable nesnesini sıfırdan oluşturun.
2. `pivotTable.getRowFields().get(0)` üzerinde `setShowInOutlineForm(false)` çağırın ve `calculateData()` çağırın.
3. Görüntülenen hücrelerden tablo düzenini okuyun.
4. Çalışma kitabını `outputPivotFieldTabularLayout.xlsx` olarak kaydedin.
Tablo düzeni `E2:G12` aralığını kaplar. Başlıklar şunlardır: `E2` hücresinde `Row Labels`, `F2` hücresinde `quarter` ve `G2` hücresinde `Sum of sales` bulunur.
West grubu 3–5. satırlarda bulunur:
- `E3` hücresi `West`, `F3` hücresi `Q1` ve `G3` hücresi `40` değerini içerir.
- `F4` hücresi `Q2`, `G4` hücresi `20` değerini içerir. Bölge etiketi 4. satırda bulunmaz.
- `E5` hücresi `West Total`, `G5` hücresi `60` değerini içerir.
East grubu 6–8. satırlarda bulunur:
- `E6` hücresi `East`, `F6` hücresi `Q1` ve `G6` hücresi `10` değerini içerir.
- `F7` hücresi `Q2`, `G7` hücresi `60` değerini içerir.
- `E8` hücresi `East Total`, `G8` hücresi `70` değerini içerir.
North grubu 9–11. satırlarda bulunur:
- `E9` hücresi `North`, `F9` hücresi `Q1` ve `G9` hücresi `30` değerini içerir.
- `F10` hücresi `Q2`, `G10` hücresi `50` değerini içerir.
- `E11` hücresi `North Total`, `G11` hücresi `80` değerini içerir.
`E12` hücresi `Grand Total`, `G12` hücresi `210` değerini içerir. Bu düzende, `getShowSubtotalAtTop()` metodunun döndürdüğü değerden bağımsız olarak ilgili grupların altında ayrı ara toplam satırları görünür.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **Ara Toplamları Ayrıntı Satırlarının Altında Gösterme**
`PivotField.getShowSubtotalAtTop()` ve `PivotField.setShowSubtotalAtTop(boolean)`, dış öğenin ara toplamının konumunu denetler. Varsayılan sıkıştırılmış düzende özellik `true` değerindedir ve bir bölgenin ara toplamı, grubun üst kısmındaki kendi satırında görünür. Özellik `false` olduğunda, bölge satırı etiketini korur ancak bir değer içermez. Ardından ayrıntı satırları gelir ve `West Total` gibi ayrı bir satır grubu kapatır.
1. Örnek PivotTable nesnesini sıfırdan oluşturun ve `calculateData()` çağırın.
2. `regionField.getShowSubtotalAtTop()` metodunun döndürdüğü değeri yazdırın ve varsayılan üst ara toplam düzenini göstermek için `F3` hücresini okuyun.
3. `regionField` üzerinde `setShowSubtotalAtTop(false)` çağırın ve yeniden `calculateData()` çağırın.
4. Yeni düzeni okuyun ve çalışma kitabını `outputPivotFieldSubtotalsAtBottom.xlsx` olarak kaydedin.
5. Kaydedilen çalışma kitabını yeniden yükleyin, `pivotTable.getRowFields().get(0)` çağrısıyla alanı yeniden edin ve ayarın PivotTable tanımında saklandığını göstermek için `getShowSubtotalAtTop()` çağırın.
Değişiklikten önce özet tablo alanı `E2:F12` aralığını kaplar:
- `E3` hücresi `West`, `F3` hücresi `60` değerini içerir.
- `E4` hücresi `Q1`, `F4` hücresi `40` değerini içerir.
- `E5` hücresi `Q2`, `F5` hücresi `20` değerini içerir.
- `E6` hücresi `East` değerini içerir.
Değişiklikten sonra özet tablo alanı `E2:F15` aralığını kaplar:
- `E3` hücresi `West` olarak kalır, ancak `F3` hücresi boştur.
- `E4` hücresi `Q1`, `F4` hücresi `40` değerini içerir.
- `E5` hücresi `Q2`, `F5` hücresi `20` değerini içerir.
- `E6` hücresi `West Total`, `F6` hücresi `60` değerini içerir.
- East grubu 7–10. satırlarda bulunur ve 10. satırda `East Total` ile `70` değerleriyle sona erer.
- North grubu 11–14. satırlarda bulunur ve 14. satırda `North Total` ile `80` değerleriyle sona erer.
- `E15` hücresi `Grand Total`, `F15` hücresi `210` değerini içerir.
Ayrı ara toplam satırları her grubun altında bulunur. Üç bölge grubunun her biri ayrı bir ara toplam satırı kazandığı için özet tablo alanı üç satır daha uzun olur.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sıralama](/cells/tr/java/auto-sort-pivot-field/)
- [Pivot Alanını Elle Sıralama](/cells/tr/java/manual-sort-pivot-field/)
- [Pivot Alanı Öğelerini Genişletme ve Daraltma](/cells/tr/java/expand-and-collapse-pivot-field-items/)
- [Özet Tablosunda Pivot Alanlarını Gruplandırma](/cells/tr/java/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}