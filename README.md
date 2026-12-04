# FPS Governor (Fabric 1.20.1)

Client-side mod. v1.1: C ile zoom, hafif ayar ekrani (Secenekler > Video Ayarlari), governor. Sadece vanilla ayarlarini (render/simulasyon mesafesi, entity mesafesi,
parcacik, bulut) FPS'e gore otomatik kisip geri acar. Render pipeline'ina dokunmaz:
Sodium, Iris ve tum shader paketleriyle uyumludur.

## Derleme
1. JDK 17 kur.
2. fabricmc.net/develop adresinden 1.20.1 icin "Gradle wrapper" dosyalarini (gradlew, gradlew.bat, gradle/) bu klasore kopyala
   (ya da Gradle 8.5+ kurup `gradle build` yaz).
3. `./gradlew build`  ->  `build/libs/fpsgov-1.0.0.jar`
4. Jar'i `mods/` klasorune at. Fabric Loader 0.15+ ve Fabric API gerekli.

## Ayarlar: `config/fpsgov.json`
targetFps (varsayilan 45), minViewDistance (2), minSimulationDistance (5),
minEntityDistance (0.5), unfocusedFpsLimit (15), cooldownTicks, graceTicks, raiseThreshold.

## Onerilen yan modlar (1.20.1 Fabric)
Sodium, Iris, Lithium, FerriteCore, ModernFix, Entity Culling, ImmediatelyFast, Krypton, C2ME.
Forge icin: Embeddium + Oculus + FerriteCore + ModernFix + Entity Culling.

## JVM (zayif PC)
Java 17, `-Xmx1G -Xms512M -XX:+UseG1GC -XX:MaxGCPauseMillis=50 -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20`
