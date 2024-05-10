# Arvuti kohandamine koduserveriks

## Sissejuhatus
Juhendis antakse ülevaade sammudest, mida peab tegema arvuti kohandamiseks koduserveriks.

## Ettevalmistus

0. Töötav Arvuti
1. Mälupulk vähemalt 8gb
- Mälupulgal olevad failid kustutatakse, ehk tähtsad failid tuleb sealt enne mujale tõsta.
2. Installida Rufus programm (open source tasuta)
- https://rufus.ie/en/
- valida **Standard ** **Windows x64** windowsi arvutil tehes
3. Ubuntu ISO faili alla laadmine 
- https://ubuntu.com/download/desktop
- Kasutatud lõputöös Ubuntu 22.04
4. Sisestada Mälupulk arvutisse

## Rufus 4.3.2090 kasutamine

1. Avada rufus programm
2. Veenduda, et Device pealkirja all on valitud õige mälupulk vajadusel vahetada
3. Boot selection pealkirja juurest vajutada SELECT nupule ja valida sealt ubuntu ISO fail
4. Muid valikuid muutma ei pea
5. Lõpetuseks peaks Rufus välja nägema midagi sellist
6. ![Rufus](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/rufus.png)
7. Vajutada nuppu "Start"
8. ISOHyprid sildi juures valid “write ISO image mode (Recommended)”
9. ![ISOHybrid](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/Kuvato%CC%83mmis%202024-01-30%20163026.png)
10. Tuleb ette hoiatav teade, et kõik mälupulgal asjad jäädavalt kustutatakse, valida OK
11. ![Hoiatus](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/Kuvato%CC%83mmis%202024-01-30%20163115.png)
12. Programmi töö lõppedes, tekib “Status” pealkirja alla “Ready” rohelisel taustal, nüüd võib programmi sulgeda, vajutada “close”
13. ![Ready](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/Kuvato%CC%83mmis%202024-01-30%20163733.png)
14. Nüüd oleks hea mälupulk turvaliselt väljundada minnes **failihalduris** **See arvuti** peale valida sealt Ubuntu mälupulk teha parem klikk selle peal ja vajutada **Väljuta**
15. ![valja](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/valja.png)
16. Eemaldada mälupulk arvutist

## Ubuntu installimine arvutisse

1. Sisestada mälupulk serveri arvutisse
2. Arvuti tööle (enne käivitamist lugege järgmist punkti)
3. Peale arvuti käivitamise nuppu vajutust peab klaviatuuril vajutama järjestiku mitmeid kordi “Boot menu nuppu” nii kaua kuni avaneb boot menu ekraan, nupud on arvutitel kahjuks erinevad, mõned näited
- F12
- F10
- F9
- F2
- ESC
- DEL
4. Sealt valida USB või Bootable USB või external device/storage, jällegi erineb arvutitel, minul oli "USB -> UEFI ja mälupulga-nimi"
5. Avaneb uus ekraan, siit valida “try or install ubuntu”
6. ![Try_or_install](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine_30_01_2024_15_36_57.png)
7. Järgmisena vajutada "install ubuntu"
8. ![install_ubuntu](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine_30_01_2024_15_43_06.png)
9. Keyboard valikul soovitan valida “estonian”, kuid võib valida ka vastavalt enda soovidele, seejärel “continue”
10. ![keyboard](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine_30_01_2024_15_43_38.png)
11. Järgneval ekraanil valida “Minimal installation”, “Download updates while installing Ubuntu” ja “Install third party” seejärel “continue”
12. ![minimal_updates_thridparty](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_15_47_47.png)
13. Järgneval ekraanil valida “Erase disk and install ubuntu”, seejärel “Install now”
14. ![erase](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_15_49_36.png)
15. Järgneva sildi juures vajutada ”Continue”
16. ![continue](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_15_49_47.png)
17. Asukohaks valida Tallinn, seejärel Continue
18. ![tallinn](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_15_50_10.png)
19. Who are you?” ekraani juures valida hästi meelde jäävad nimed ja turvaline parool, kindlasti valida “log in automatically”, seejärel “continue”
20. ![](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_15_50_51.png)
21. Installimise ootamine
22. ![](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_15_57_46.png)
23. Tuleb ette kiri, mis ütleb, et installimine on lõpetatud, siit valida “Restart now”
24. ![restart](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_16_00_16.png)
25. Uus kiri ütleb, et eemaldage usb ja vajutage “enter”, tehke seda
26. ![usb_remove](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_16_00_33.png)
27. Arvuti teeb restardi ja ubuntu käivitub
28. Järgnevad rakendused jätame vahele
- ![online](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_16_01_28.png)
- ![pro](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_16_01_37.png)
- ![help](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_16_01_44.png)
- ![privacy](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_16_02_00.png)
- ![ready_go](https://github.com/RaitP/TY_Loputoo/blob/main/Ubuntu%20Installimine/VirtualBox_Ubuntu%20installimine%202_30_01_2024_16_02_08.png)

## Samba installeerimine
- **NB!** Kõik käsud, mis algavad “sudo” käsusõnaga võivad küsida kasutaja parooli, kui käsk on antud õpetusest, siis võib julgelt parooli panna. Kuna sudo käsk on väga tugev, siis saab sellega palju asju katki teha, kasutage seda ainult vajadusel ja veenduge, et see midagi katki ei teeks. Parooli kirjutades ei ole näha! Peab õige parooli sisestama ja **ENTER **vajutama

1. Avada terminal (ctrl+alt+t) või alt vasakust nurgast 9 täppi ja sealt Terminal rakendus
2. Kirjutada sinna ``` sudo apt update ``` ja vajutada klaviatuuril ENTER käsu kinnitamiseks
3. ![update](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_33_40.png)
4. Järgmiseks kirjutada ``` sudo apt install samba ``` ja vajuta enter, tuleb kiri “Do you want to continue” kirjutame ``` y ``` ja vajutame ENTER
5. ![samba](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_34_20.png)
6. Valisin enda serveri “username”iks **server** ehk järgnev käsk nägi välja minul nii ``` mkdir /home/server/sambashare/ ```
7. ![dir](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_36_05.png)
8. Järgmiseks sisestame käsu ``` sudo nano /etc/samba/smb.conf ```
9. ![conf](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_36_26.png)
10. Kerime dokumendis alla ja tekitame sinna uued read teksti (punase kasti sees). "server" asemel teie kasutajanimi 
11. ![tekst](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/Screenshot%202024-03-22%20at%2019.39.26.png)
12. Seejärel klaviatuuril vajutada ```ctrl``` ```x```
13. Kirja “Save modified buffer?” juures vajutame ```y```
14. ![save](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_37_50.png) 
15. Kirja “file Name to Write: ……” juures vajutame ENTER-it
16. ![y](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_37_55.png)
18. Järgmiseks sisestame käsu ```sudo service smbd restart```
19. ![smbd](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_38_14.png)
20. Seejärel käsu ``` sudo ufw allow samba ```
21. ![ufw](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_38_46.png)
22. Kuna valisin enda serveri “username”’iks **server** ehk järgnev käsk nägi välja minul nii ``` sudo smbpasswd -a server ```, järgnevalt sisestage uus turvaline parool vajutage klaviatuuril ENTER, selle parooliga saab hiljem teistest arvutitest serverile ligi.
23. ![kasutaja](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_40_12.png)
24. Valmis

## Plex media serveri installlerimine
1. Minna lingile https://www.plex.tv/media-server-downloads/, sealt valida “Plex media server” valiku alt valida Linux, “Choose Distribution” alt valida Ubuntu (16.04+) / Debian (8+) - Intel/AMD 64-bit
2. ![plex](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/Kuvat%C3%B5mmis%202024-05-01%20235919.png)
3. Minna “download kausta” ja teha parem klikk failil mille äsja alla laadisime ning sealt valida “Open With Other Application”
4. ![appli](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_44_15.png)
5. Järgmiseks valida Software install ja seejärel Select
6. ![select](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_44_28.png)
7. Järgmiseks vajutame “Install”
8. ![install](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_44_55.png)
9. Sisestame kasutaja parooli ja vajutame “Authenticate”
10. ![auth](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_45_15.png)
11. Nüüd on vaja sisetada mõned käsklused terminali jällegi minu "kasutaja" nimi on **server**
```
mkdir /home/server/sambashare/Plex
mkdir /home/server/sambashare/Plex/Movies
mkdir /home/server/sambashare/Plex/Shows
sudo usermod -a -G server plex
sudo chmod -R 750 /home/server
sudo service plexmediaserver restart
```
12. Järgmiseks vajutame 9 täpi peale all vasakul nurgas ning otsime sealt “Plex media Serveri üles”
13. ![plex](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_47_22.png)
14. Nüüd tuleb luua Plex konto ja sisse logida
15. ![konto](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_01_02_2024_11_48_26.png)
16. Kui konto tehtud ja sisse logitud tuleb ette selline aken, siit peab valima “Got it”
17. ![got_it](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_22_03_2024_20_52_48.png)
18. Järgmises aknas sisestame seadme nime ja võtame ära linnukese “Allow me to accsess my medaia outside my home” ja vajutame next
19. ![nimi](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_22_03_2024_20_55_32.png)
20. Järgmises aknas lisame meedia kogud vajutades “Add library”
21. ![liblary](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_22_03_2024_20_56_08.png)
22. Esimesena lisame filmi katakloogi ja vajutame next
23. ![movies](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_22_03_2024_20_56_26.png)
24. Otsime üles Movies kausta /home/server/sambashare/Plex/Movies vajutades nupule “browse for movies folder” ning pärast kausta leidmist “Save changes”
25. ![otsimine](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_22_03_2024_21_10_19.png)
26. Teeme sama seriaalidega ehk TV showsiga 
27. Kui seriaalid on tehtud vajutame next (pildil pole seriaale)
28. ![kaustad](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_22_03_2024_21_10_33.png)
29. Nüüd peab ainult vajutama veel done
30. ![done](https://github.com/RaitP/TY_Loputoo/blob/main/Samba%20ja%20Plex/VirtualBox_Ubuntu%20installimine%202_22_03_2024_21_10_43.png)
31. Valmis võib hakata lisama filme ja seriaale vastavasse kausta

## Serverile ligipääs teisest arvutist

1. Serveri paremast nurgast avame väike seaded
2. ![home](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/VirtualBox_Ubuntu%20installimine%202_24_04_2024_18_46_50.png)
3. Sealt valmine interneti võrgu **"Wired Connected"**
4. ![wired](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/VirtualBox_Ubuntu%20installimine%202_24_04_2024_18_49_31.png)
5. Sealt omakorda sätted **"Wired Settings"**
6. ![set](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/VirtualBox_Ubuntu%20installimine%202_24_04_2024_18_49_49.png)
7. Sealt vajutame hammasratta peale, mis asub **Wired** sektsiooni juures
8. ![wheel](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/VirtualBox_Ubuntu%20installimine%202_24_04_2024_18_50_08.png)
9. Siit ongi näha "IPv4 Address"
10. ![ip](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/VirtualBox_Ubuntu%20installimine%202_24_04_2024_18_50_28.png)
11. Nüüd peab minema arvutisse mida soovime serveriga ühendada
12. Avame failihalduri
13. ![haldur](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/failex.png)
14. Teeme **"See Arvuti"** peal vasak klõpsu ja vajutame **3 punkti** peale **"Vaate"** kõrval
15. ![arvuti](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/seearv.png)
16. Valime seal **"Ühenda võrgudraiv"**
17. ![drive](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/yhenda.png)
18. Kausta valiku juures peab kirjutama ``` \\serveri-ip-aadress\avalik-samba-kaust ``` samuti jätame alles ühenda sisselogimisel uuesti, seejärel vajutame **valmis**
19. ![ipa](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/kaust.png)
20. Nüüd peab siestama mandaadi, mandaadiks on kasutaja nimi minu puhul **server** ja parooliks on **sambas** tehtud parool, jätame enda mandaadi meelde ja seejärel vajutame **OK**
21. ![mand](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/mandaat.png)
22. Avaneb serveri avalik kaust kuhu saab faile laadida ja faile võtta, samuti saab siit Plexi filme ja seriaale lisada
23. ![avkaust](https://github.com/RaitP/TY_Loputoo/blob/main/server_yhendamine/avalikkaust.png)
 
