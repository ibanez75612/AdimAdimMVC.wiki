## Partital View Nedir ?

Layouta bağlı olmayan sadece düz html olan bir **View** düşünün ve o **View'ı** da istediğiniz  yerde çağırıp kullanabiliyorsunuz.

## Partital View Mantıksal Olarak Nasıl Çalışır ?

Controller Action biçimi  Normal **View** ile aynıdır tek farkı *View** oluştururken bu parçalı **vViewdır** olan seçeneği seçmeniz ve **return View()** değilde **return PartitialView()** şeklide döndürmeniz gerekmektedir. **Partital View'de** Title Layout gibi şeyler bulunmaz zaten bulunursa bir anlamı kalmış olmuyor.
