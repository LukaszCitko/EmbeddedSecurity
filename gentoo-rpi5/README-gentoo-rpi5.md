# Zadanie 2. Gentoo ARM64 na Raspberry Pi 5

Uruchomiłem Gentoo z karty microSD na fizycznym Raspberry Pi 5. Potwierdziłem logowanie na zwykłe konto `lukas` przez konsolę szeregową UART oraz przez SSH po Wi‑Fi z Maca. Dostęp SSH działa z kluczem publicznym przypisanym do tego konta.

## 1. Przygotowanie obrazu i rozruch

W Ubuntu ARM64 uruchomionym w UTM przygotowałem obraz dysku o rozmiarze 8 GiB. Utworzyłem tablicę partycji MBR, partycję FAT32 na pliki startowe i partycję ext4 na Gentoo. Rozpakowałem stage3 ARM64 z systemd na ext4. Jądro zbudowałem ze źródeł Raspberry Pi z gałęzi `rpi-6.12.y`, używając `bcm2712_defconfig` jako punktu wyjścia:

git clone --depth 1 --branch rpi-6.12.y https://github.com/raspberrypi/linux.git linux-rpi5
commit: fefecb86ee4660ce19924b2d36c61c8e5a9e883e

Źródła Raspberry Pi wybrane by uprościć pierwszy rozruch na płytce. Gotowa konfiguracja bcm2712_defconfig, pliki Device Tree dla Pi 5 oraz instrukcja producenta pokazująca, jak zbudować jądro i ułożyć pliki na karcie. Dzięki temu start z pozycji z gotową konfiguracją przygotowaną pod ten sprzęt. System na ext4 nadal pochodzi z Gentoo stage3.

Na FAT32 umieściłem `kernel_2712.img`, pliki Device Tree, `config.txt` i `cmdline.txt`. Moduły zainstalowałem na ext4. Do odczytania karty microSD, tablicy MBR i ext4 podczas rozruchu użyłem funkcji wbudowanych w jądro. Po odmontowaniu partycji przeniosłem obraz na Maca przez SCP i zapisałem go na karcie przy użyciu Raspberry Pi Imager.

## 2. Budowanie poza płytką i binhost

Ubuntu w UTM i Raspberry Pi 5 używają ARM64. Jądro zbudowałem więc dla tej samej architektury, z konfiguracją dla sprzętu Pi 5. W ten sposób obciążenie kompilacją przeniosłem na VM, która miała więcej dostępnych zasobów. Cross-kompilacja wystąpiłaby na przykład wtedy, gdyby kompilator uruchomiony na hoście x86-64 generował kod ARM64. Gentoo udostępnia do przygotowania takiego zestawu narzędzi program `crossdev`. [Projekt Gentoo Crossdev](https://github.com/gentoo/crossdev)

Binhost Gentoo dostarcza gotowe pakiety. Podczas przygotowania systemu w chroot uruchomiłem `emerge --ask --getbinpkg --usepkgonly net-wireless/wpa_supplicant`. W planie `[binary N g]` widziałem m.in. `wpa_supplicant` i `wireless-regdb`. Oznaczenia mówią o nowej instalacji gotowego pakietu pobranego ze zdalnego repozytorium. Przy gotowym pakiecie Portage od razu instaluje jego pliki na partycji docelowego systemu. Oszczędza to czas i zasoby Pi. Zakończenie instalacji binarnego wariantu pozostaje do potwierdzenia w `/var/log/emerge.log`. [Gentoo Binary Host Quickstart](https://wiki.gentoo.org/wiki/Binary_package_quickstart)

## 3. Dostęp i stan testów

- **Potwierdzone na Pi 5.** Rozruch Gentoo z microSD, konsola UART, lokalne logowanie oraz SSH przez Wi‑Fi na konto `lukas`.
- **Skonfigurowane do weryfikacji.** Ethernet jako preferowana trasa IPv4 i Wi‑Fi jako trasa zapasowa.
- **Do uzupełnienia w zapisie testów.** Wynik `uname -r`, `findmnt /` i `id` z działającego Pi oraz wpis z logu Portage potwierdzający instalację pakietu binarnego.


