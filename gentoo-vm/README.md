# Zadanie 1. Gentoo ARM64 w UTM

Zainstalowałem Gentoo w maszynie wirtualnej ARM64. Wybrałem stage3 i profil z systemd, żeby utrwalić obsługę systemd w kolejnych ćwiczeniach. W Portage pozostawiłem wyłączoną flagę USE `symlink` dla `gentoo-sources` i sam wskazałem wersję źródeł przez `eselect kernel`.

Skonfigurowałem i skompilowałem jądro 6.18.65. Wbudowałem w nie sterowniki potrzebne do odczytania dysku VirtIO i głównej partycji ext4 podczas rozruchu bez initramfs. Zainstalowałem GRUB dla ARM64 UEFI. Polecenie `grub-install` umieściło plik `BOOTAA64.EFI` na partycji EFI, a `grub-mkconfig` wygenerowało `grub.cfg` z wpisem dla mojego jądra. Po odłączeniu ISO zalogowałem się do Gentoo przez konsolę szeregową.

Uruchomiłem też usługę `systemd-networkd` - konfiguruje sieć podczas startu i pobiera adres IPv4 przez DHCP. Po ponownym uruchomieniu VM potwierdziłem, że karta dostała adres IPv4.

Podstawową konfigurację zapisuję w `/etc/systemd/network/10-enp0s1.network`


Sekcja `[Match]` wybiera kartę, a `DHCP=ipv4` włącza pobieranie adresu IPv4.
Plik w `/etc/systemd/network/` jest konfiguracją stałą.



## Notatka 1. Gentoo a dystrybucje binarne w embedded

W Gentoo Portage może budować pakiety ze źródeł, uwzględniając profil i flagi USE. Flagi pozwalają wybrać funkcje pakietu i mogą wpływać na jego zależności. Instalację zacząłem od uruchomienia ISO w UTM, przygotowania sieci i partycji dysku oraz rozpakowania gotowego archiwum stage3. Następnie sam skonfigurowałem i skompilowałem jądro. W typowej dystrybucji binarnej, takiej jak Ubuntu, menedżer pakietów zwykle instaluje gotowe pakiety zbudowane wcześniej przez dostawcę dystrybucji.

W embedded dobór funkcji na etapie budowania pozwala dopasować obraz do sprzętu i do zadania urządzenia. Pominięcie zbędnych funkcji i zależności może zmniejszyć obraz oraz ograniczyć ilość kodu wymagającego aktualizacji. Własną konfigurację trzeba zapisać i przetestować po zmianach. W projekcie portfolio z Yocto zastosowałem tę samą zasadę świadomego doboru funkcji, zapisując decyzje w recepturach i konfiguracji obrazu.
