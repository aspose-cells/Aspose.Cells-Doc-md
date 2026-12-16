---
title: Pivot Alanı Düzenini Değiştirme
linktitle: Düzeni Değiştirme
description: Aspose.Cells for .NET kullanarak anahat biçimi, kompakt biçim, tablo biçimi ve yapılandırılabilir özet tablo alt toplamları aracılığıyla iç içe yerleştirilmiş PivotTable satır alanı düzenlerini nasıl değiştireceğinizi öğrenin.
keywords: Aspose.Cells, .NET, özet tablo, Pivot alanı, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, anahat biçimi, kompakt biçim, tablo biçimi, alt toplamlar
type: docs
weight: 130
url: /tr/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Giriş**
İki veya daha fazla alan, `region` alanının `quarter` alanının üzerine yerleştirilmesi gibi, bir PivotTable nesnesinin satır alanına yerleştirildiğinde, iç alanın öğeleri dış alanın öğelerinin altında iç içe yerleştirilir. Bu sayfada gösterilen varsayılanlar ve görüntülenen sonuçlar Aspose.Cells for .NET 26.11 sürümüyle doğrulanmıştır.
Aspose.Cells, bu iç içe yerleştirmeyi dış `PivotField` alanının üç okunabilir ve yazılabilir `bool` özelliği aracılığıyla denetler. Bu özellikler, Excel'in Alan Ayarları iletişim kutusunun **Düzen ve Yazdırma** sekmesindeki aşağıdaki seçeneklere karşılık gelir:
- `ShowInOutlineForm`: **Öğe etiketlerini anahat biçiminde göster**
- `ShowInCompactForm`: **Sonraki alanın etiketlerini aynı sütunda göster (kompakt biçim)**
- `ShowSubtotalAtTop`: **Alt toplamları grup üstünde göster**
- **`PivotField.ShowInOutlineForm`**
  - Bu, get/set türünde bir `bool` özelliğidir.
  - Yeni oluşturulan bir PivotTable için varsayılan değer `true` olur.
  - Değeri `false` olarak ayarlanırsa anahat düzeni kapatılır ve tablo düzeni oluşturulur.
  - Tablo düzeninde ilk iç öğe, satırını dış etiketle paylaşır; dış etiket sonraki ayrıntı satırlarında tekrarlanmaz ve her grup, `West Total` gibi ayrı bir alt toplam satırıyla sonlanır.
- **`PivotField.ShowInCompactForm`**
  - Bu, get/set türünde bir `bool` özelliğidir.
  - Yeni oluşturulan bir PivotTable için varsayılan değer `true` olur.
  - Özellik `true` olduğunda, iç alanın etiketleri dış alanın etiketleriyle aynı sütunda görünür.
  - Değeri `false` olarak ayarlanırsa iç alan kendi sütununa yerleştirilir ve kompakt olmayan anahat biçimi oluşturulur.
  - Kompakt biçim, anahat düzeninin bir alt modudur. Bu nedenle `ShowInCompactForm`, yalnızca `ShowInOutlineForm` `true` iken görüntülemeyi etkiler.
- **`PivotField.ShowSubtotalAtTop`**
  - Bu, get/set türünde bir `bool` özelliğidir.
  - Yeni oluşturulan bir PivotTable için varsayılan değer `true` olur.
  - Değer `true` olduğunda, dış öğenin alt toplamı grubun üstünde öğenin kendi satırında görünür.
  - Değeri `false` olarak ayarlanırsa alt toplam, grubun ayrıntı satırlarından sonra ayrı bir satıra yerleştirilir ve satır, öğe adının ardından `Total` sözcüğüyle etiketlenir; örneğin, `West Total`.

{{% alert color="primary" %}}
Bu üç özellik birbiriyle etkileşim gösterir. `ShowInCompactForm`, yalnızca `ShowInOutlineForm` `true` iken görüntülemeyi etkiler ve `ShowInOutlineForm = false` ile oluşturulan tablo düzeni, `ShowSubtotalAtTop` değerinden bağımsız olarak alt toplam satırlarını gruplarının altında gösterir.
{{% /alert %}}

Bu özellikleri, iç alanın öğelerini içeren dış satır alanına uygulayın. Bir özelliği değiştirdikten sonra, görüntülenen özet tablo aralığının yeni düzeni yansıtması için `PivotTable.CalculateData()` çağrısını yapın. Özellik değerleri PivotTable tanımında saklanır; çalışma kitabı kaydedilip yeniden yüklendiğinde korunur.
Aspose.Cells ayrıca tüm tablo için parametresiz aşağıdaki kısayolları da sağlar:
- `PivotTable.ShowInCompactForm()`, her satır alanında `ShowInOutlineForm` ve `ShowInCompactForm` değerlerini `true` yapar.
- `PivotTable.ShowInOutlineForm()`, her satır alanında `ShowInOutlineForm` değerini `true`, `ShowInCompactForm` değerini ise `false` yapar.
- `PivotTable.ShowInTabularForm()`, her satır alanında iki özelliği de `false` yapar.
`ShowInTabularForm()` bir `PivotTable` yöntemidir. Tek bir alan için tablo düzeni, ilgili alanın `ShowInOutlineForm` özelliğini `false` olarak ayarlayarak elde edilir.

## **Olası Kullanım Senaryoları**
- **Yatay genişliği azaltma:** Birkaç iç içe yerleştirilmiş satır alanı içeren rapor, her alan bir sütun kapladığı için anahat biçiminde geniş olur. Kompakt biçim, satır etiketlerini tek sütunda tutarak yatay alandan yer kazandırır.
- **Tablo biçiminde liste oluşturma:** Bazı okuyucular, her grubun dış etiketiyle ilk iç öğesinin yan yana göründüğü, ardından kalan ayrıntı satırlarının geldiği ve listenin ayrı bir alt toplam satırıyla sonlandığı listeleri tercih eder. Anahat düzenini kapatmak bu sonucu oluşturur.
- **Muhasebe tarzı raporlar oluşturma:** Muhasebe raporunda her alt toplamın, kendi grubunun ayrıntı satırlarından sonra gelmesi gerekebilir. `ShowSubtotalAtTop` özelliğini `false` olarak ayarlamak her alt toplamı grubun altına taşır.

## **İç İçe Yerleştirilmiş Etiketleri Ayrı Sütunda Gösterme**
`PivotField.ShowInCompactForm`, iç alan etiketlerinin dış alanla aynı sütunda yer alıp almayacağını denetler. Aspose.Cells ile oluşturulan bir PivotTable, kompakt biçimle başlar.
1. Örnek çalışma kitabını ve PivotTable nesnesini oluşturun.
2. Satır alanına önce `region`, ardından `quarter` ekleyin, veri alanına `sales` ekleyin ve `CalculateData()` çağrısını yapın.
3. Görüntülenen hücrelerden varsayılan kompakt düzeni okuyun.
4. `pivotTable.RowFields[0]` üzerinde `ShowInCompactForm` değerini `false` olarak ayarlayın, ardından yeniden `CalculateData()` çağrısını yapın.
5. Anahat düzenini okuyun ve çalışma kitabını `outputPivotFieldOutlineForm.xlsx` olarak kaydedin.
Değişiklikten önceki düzen aşağıdaki gibidir:
- `E2` hücresinde `Row Labels` bulunur.
- `E4` hücresinde `Q1` bulunur.
- `F3` hücresinde `60` bulunur.
- Çeyrek etiketi, bölge etiketleriyle aynı E sütununda yer alır; değerler ise F sütununda yer alır.
- Görüntülenen özet tablo alanı `E2:F12` aralığını kaplar.
`ShowInCompactForm` değeri `false` olarak ayarlandıktan sonra, iç içe yerleştirilmiş etiketler kendi sütununa taşınırken anahat düzeni etkin kalır. Düzen artık aşağıdaki gibidir:
- `F2` hücresinde `quarter` bulunur.
- `F4` hücresinde `Q1` bulunur.
- `G3` hücresinde `60` bulunur.
- İç içe yerleştirilmiş etiketler artık F sütununda, değerler ise G sütununda yer alır.
- Görüntülenen özet tablo alanı `E2:G12` aralığına büyür.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **Anahat Düzenini Kapatma**
`PivotField.ShowInOutlineForm`, alanın anahat düzenini kullanıp kullanmayacağını denetler. Değeri `false` olarak ayarlanırsa bu düzen kapatılır ve tablo düzeni oluşturulur:
- İlk iç öğe, satırını dış etiketle paylaşır.
- Dış etiket, grubun sonraki ayrıntı satırlarında tekrarlanmaz.
- Her grup, ayrı bir alt toplam satırıyla sonlanır.
- `ShowInOutlineForm` `false` iken `ShowInCompactForm` etkili olmadığı için örnekte bu özellik varsayılan değerinde bırakılır.
1. Aynı örnek PivotTable nesnesini sıfırdan oluşturun.
2. `pivotTable.RowFields[0]` üzerinde `ShowInOutlineForm` değerini `false` olarak ayarlayın ve `CalculateData()` çağrısını yapın.
3. Tablo düzenini görüntülenen hücrelerden okuyun.
4. Çalışma kitabını `outputPivotFieldTabularLayout.xlsx` olarak kaydedin.
Tablo düzeni `E2:G12` aralığını kaplar. Başlıklar, `E2` hücresindeki `Row Labels`, `F2` hücresindeki `quarter` ve `G2` hücresindeki `Sum of sales` değerleridir.
West grubu 3-5. satırları kaplar:
- `E3` hücresinde `West`, `F3` hücresinde `Q1` ve `G3` hücresinde `40` bulunur.
- `F4` hücresinde `Q2` ve `G4` hücresinde `20` bulunur. Bölge etiketi 4. satırda bulunmaz.
- `E5` hücresinde `West Total` ve `G5` hücresinde `60` bulunur.
East grubu 6-8. satırları kaplar:
- `E6` hücresinde `East`, `F6` hücresinde `Q1` ve `G6` hücresinde `10` bulunur.
- `F7` hücresinde `Q2` ve `G7` hücresinde `60` bulunur.
- `E8` hücresinde `East Total` ve `G8` hücresinde `70` bulunur.
North grubu 9-11. satırları kaplar:
- `E9` hücresinde `North`, `F9` hücresinde `Q1` ve `G9` hücresinde `30` bulunur.
- `F10` hücresinde `Q2` ve `G10` hücresinde `50` bulunur.
- `E11` hücresinde `North Total` ve `G11` hücresinde `80` bulunur.
`E12` hücresinde `Grand Total` ve `G12` hücresinde `210` bulunur. Bu düzende, `ShowSubtotalAtTop` değerinden bağımsız olarak ayrı alt toplam satırları gruplarının altında görünür.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **Alt Toplamları Ayrıntı Satırlarının Altında Gösterme**
`PivotField.ShowSubtotalAtTop`, dış öğenin alt toplamının konumunu denetler. Varsayılan kompakt düzende özellik `true` olur ve bir bölgenin alt toplamı, grubun üstünde bölgenin kendi satırında görünür. Özellik `false` olduğunda bölge satırı etiketini korur ancak değer içermez; ardından ayrıntı satırları gelir ve grubu `West Total` gibi ayrı bir satırla kapatır.
1. Örnek PivotTable'u sıfırdan oluşturun ve `CalculateData()` çağrısını yapın.
2. Varsayılan alt toplamların üstte göründüğü düzeni göstermek için `regionField.ShowSubtotalAtTop` değerini yazdırın ve `F3` hücresini okuyun.
3. `regionField.ShowSubtotalAtTop` değerini `false` olarak ayarlayın ve yeniden `CalculateData()` çağrısını yapın.
4. Yeni düzeni okuyun ve çalışma kitabını `outputPivotFieldSubtotalsAtBottom.xlsx` olarak kaydedin.
5. Kaydedilen çalışma kitabını yeniden yükleyin, `RowFields[0]` öğesini yeniden alın ve ayarın PivotTable tanımında saklandığını göstermek için `ShowSubtotalAtTop` değerini okuyun.
Değişiklikten önce özet tablo alanı `E2:F12` aralığını kaplar:
- `E3` hücresinde `West` ve `F3` hücresinde `60` bulunur.
- `E4` hücresinde `Q1` ve `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2` ve `F5` hücresinde `20` bulunur.
- `E6` hücresinde `East` bulunur.
Değişiklikten sonra özet tablo alanı `E2:F15` aralığını kaplar:
- `E3` hücresinde `West` bulunmaya devam eder, ancak `F3` hücresi boştur.
- `E4` hücresinde `Q1` ve `F4` hücresinde `40` bulunur.
- `E5` hücresinde `Q2` ve `F5` hücresinde `20` bulunur.
- `E6` hücresinde `West Total` ve `F6` hücresinde `60` bulunur.
- East grubu 7-10. satırları kaplar ve 10. satırda `East Total` etiketi ile `70` değeriyle sonlanır.
- North grubu 11-14. satırları kaplar ve 14. satırda `North Total` etiketi ile `80` değeriyle sonlanır.
- `E15` hücresinde `Grand Total` ve `F15` hücresinde `210` bulunur.
Ayrı alt toplam satırları her grubun altında yer alır. Her bölgesel gruba ayrı bir alt toplam satırı eklendiği için özet tablo alanı üç satır daha uzun hâle gelir.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **İlgili Makaleler**
- [Pivot Alanını Otomatik Sırala](/cells/tr/net/auto-sort-pivot-field/)
- [Pivot Alanını Manuel Sırala](/cells/tr/net/manual-sort-pivot-field/)
- [Pivot Alanı Öğelerini Genişlet ve Daralt](/cells/tr/net/expand-and-collapse-pivot-field-items/)
- [Özet Tabloda Pivot Alanlarını Gruplandır](/cells/tr/net/group-pivot-fields-in-the-pivot-table/)
- [Pivot Alanı Öğelerinin Ayrık Gruplandırması](/cells/tr/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}