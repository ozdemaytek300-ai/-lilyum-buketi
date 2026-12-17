# Lilyum Buketi — Windows EXE ve MP4

Orijinal Pygame animasyon kaynağı `src/main.py` içinde korunmuştur.

## Derleme ve çıktıları alma
GitHub Actions, `main` dalına commit geldiğinde Windows üzerinde otomatik olarak:
- Python gerektirmeyen Windows uygulama paketini (.exe ve gerekli destek dosyaları)
- Orijinal animasyondan MP4 videoyu

oluşturur.

1. Depoda **Actions** sekmesine gir.
2. En üstteki **Build Windows EXE and MP4** çalışmasının bitmesini bekle.
3. Çalışmanın altındaki **Artifacts** bölümünden `LilyumBuketi-Windows` ve `LilyumBuketi-MP4` dosyalarını indir.
4. Windows ZIP paketini çıkar. `LilyumBuketi/LilyumBuketi.exe` dosyasını çalıştır.

Bilgisayarına Python kurman gerekmez. EXE, ZIP içindeki destek dosyalarıyla birlikte çalışır; yalnızca EXE dosyasını tek başına ayırma.

## Tuşlar
- Space: duraklat/devam
- R: animasyonu başa al
- S: kayıpsız MP4 dışa aktar
- Shift+S: sosyal medya MP4 dışa aktar
- Esc: çıkış
