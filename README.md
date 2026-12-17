# DGS Takip Sistemi

DGS’ye hazırlanırken bir konudan kaç soru çözdüğümü ve bunun deneme netlerime nasıl yansıdığını aynı yerde görmek istedim. Bu yüzden günlük çalışma kayıtlarıyla deneme sonuçlarını tek bir Windows uygulamasında topladım.

## İlk deneme

1. Günlük çalışma ekranından bir ders ve konu seçip çözdüğünüz soru sayısını kaydedin.
2. Deneme ekranında doğru ve yanlış sayılarını girin.
3. İstatistik ekranında çalışma ve deneme grafiklerini inceleyin. Hedef ekranından sınava kalan süreyi takip edebilirsiniz.

ÖBP ve netlerle hesaplanan puanlar yaklaşık değerlerdir. Resmî sınav sonuçlarıyla farklılık gösterebilir.

## Windows'ta çalıştırma

Uygulama C# ve Windows Forms ile yazıldı. Windows'ta .NET 10 SDK kuruluysa proje klasöründe PowerShell açıp şu komutu çalıştırın.

```powershell
dotnet run --project "DgsTakipSistemi(DGSTS).csproj"
```

İlk çalıştırmada grafikler için kullanılan `WinForms.DataVisualization` paketi NuGet üzerinden indirilir. Visual Studio kullanıyorsanız .NET 10 ve Windows masaüstü geliştirme desteğiyle proje dosyasını açabilirsiniz.

## Kayıtlar

[FileHelper.cs](Helpers/FileHelper.cs) çalışma, deneme ve hedef kayıtlarını uygulamanın çalıştığı klasördeki `Data` dizininde tutuyor. Başka bir bilgisayara geçerken bu dizini de kopyalayın. Derleme klasörünü temizlemeden önce kayıtlarınızı yedekleyin.

[Proje sunumu](Sunum/) · [Deneme ekranı](FormDeneme.cs) · [Grafikler](FormIstatistik.cs)
