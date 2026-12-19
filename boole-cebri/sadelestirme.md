# Boole Cebri ve Lojik İfadelerin Sadeleştirilmesi

## Nerede karşılaştım?
BSM 101 Bilgisayar Mühendisliğine Giriş dersinde sayısal devrelerin temelini ve lojik kapıları işlerken karşılaştım. Özellikle karmaşık mantıksal ifadelerin daha az lojik kapı kullanılarak nasıl eşdeğer ve sade hâle getirileceğini çalışırken bu konuyu pekiştirdim.

## Ne öğrendim?
Boole cebri, yalnızca `0` (yanlış) ve `1` (doğru) doğruluk değerleri üzerinde çalışan matematiksel bir mantık sistemidir ve dijital devre tasarımının temelini oluşturur. Temel işlemler VE (`.`), VEYA (`+`) ve DEĞİL (`'`) işlemleridir.

En sık kullanılan sadeleştirme kuralları şunlardır:
- **Tamamlayıcı kuralı:** `x + x' = 1` ve `x . x' = 0`
- **Özdeşlik ve VE/VEYA kuralları:** `x + x = x`, `x . x = x`, `x . 1 = x`, `x + 1 = 1`
- **Dağılma kuralı:** `x . (y + z) = x . y + x . z`
- **De Morgan kuralı:** `(x . y)' = x' + y'` ve `(x + y)' = x' . y'`
- **Yutma kuralı:** `x + x . y = x`

Lojik ifadeleri sadeleştirmek, aynı işi yapan devreyi daha az kapı ve devre elemanı ile kurmamızı sağlar. İfade karmaşıklaştığında ise her hücresi bir **minterm** (standart çarpım) temsil eden **Karnaugh diyagramları** kullanılarak komşu `1`'ler gruplanır ve sadeleştirme hatasız biçimde yapılabilir.

## Örnek
```
1) Boole cebri kuralları ile sadeleştirme:
   F(x, y, z) = x . y . z + x . y . z' + x' . y
              = x . y . (z + z') + x' . y     (Dağılma kuralı)
              = x . y . 1 + x' . y            (Tamamlayıcı kuralı: z + z' = 1)
              = x . y + x' . y                (VE kuralı: x . 1 = x)
              = y . (x + x')                  (Dağılma kuralı)
              = y . 1                         (Tamamlayıcı kuralı: x + x' = 1)
              = y

2) De Morgan ve özdeşlik kuralı ile sadeleştirme:
   F(a, b) = (a' . b)' . (a + b')
           = ((a')' + b') . (a + b')          (De Morgan kuralı)
           = (a + b') . (a + b')              (Tersin tersi kuralı)
           = a + b'                           (Özdeşlik kuralı)

3) İki değişkenli Karnaugh diyagramı örneği (F = x . y + x' . y):
      y=0  y=1
   x=0 | 0 | 1 |
   x=1 | 0 | 1 |
   (y=1 sütunundaki iki komşu 1 gruplanır -> sade sonuç: F = y)
```

## Kaynak
[Vikipedi - Boole cebri](https://tr.wikipedia.org/wiki/Boole_cebri)
