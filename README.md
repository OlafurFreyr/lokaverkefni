# lokaverkefni
Ólafur Freyr Ingason

## Leiðbeiningar fyrir Áslaugu

Hér útskýri ég hvernig Áslaug getur búið til notendur, sett þá í hópa og virkjað aðgang Erlu og Erlendar. Allar skipanirnar eru keyrðar með `sudo`.

### Búa til notanda og setja í hópa

    sudo useradd -m -s /bin/bash -c "Fullt Nafn" -G allir,forritun notandanafn
    sudo passwd notandanafn
    sudo chage -d 0 notandanafn

Fyrsta skipunin býr til notandann með heimasvæði, bash-skel og fullu nafni og setur hann í hópana. Allir eiga að vera í `allir` og svo `forritun` eða `markadsmal` eftir starfi. Önnur skipunin setur lykilorð og sú þriðja lætur notandann breyta því þegar hann skráir sig inn í fyrsta skipti.

Til að bæta notanda sem er þegar til í hóp:

    sudo usermod -aG markadsmal notandanafn

Það þarf að muna eftir `-a`, annars dettur notandinn úr hinum hópunum.

### Virkja aðgang Erlu og Erlendar

    sudo usermod -U erla
    sudo usermod -U erlendur

`-U` aflæsir aðganginum svo þau geti skráð sig inn.

Skjáskot (e. screenshot) af DATA möpputrénu (keyrið sudo ls -alR skipunina í DATA möppunni).

<img width="892" height="450" alt="Screenshot 2026-12-10 131515" src="https://github.com/user-attachments/assets/f2733994-504a-4b24-b1c2-b47eb3002d49" />

<br>

Skjáskot af passwd skránni (keyrið tail /etc/passwd skipunina).

<img width="572" height="210" alt="image" src="https://github.com/user-attachments/assets/8fd00d6c-2e15-408b-b556-752b4ea710a7" />

<br>

Skjáskot af shadow skránni (keyrið sudo tail /etc/shadow skipunina).

<img width="897" height="226" alt="image" src="https://github.com/user-attachments/assets/2d719259-3aa3-4ae7-af9a-17716fa07fee" />

<br>

Skjáskot af group skránni (keyrið tail -15 /etc/group skipunina).

<img width="680" height="305" alt="image" src="https://github.com/user-attachments/assets/810ebb4e-6156-48ee-a2b9-a03b27733a9b" />

<br>

Skjáskot af skel möppunni (keyrið ls -al /etc/skel skipunina).

<img width="610" height="235" alt="image" src="https://github.com/user-attachments/assets/de11b618-4ee2-41dd-b8eb-0be5dfc3bef0" />

<br>

Skjáskot af heimasvæði Áslaugar (verið logguð inn sem Áslaug og keyrið ls -a skipunina, passið að kvaðningin (e. prompt) hennar sjáist á myndinni).

<img width="848" height="147" alt="image" src="https://github.com/user-attachments/assets/aa985053-fe57-40a9-9485-f9b78f4e90a7" />

<br>

Skjáskot af public ssh lyklinum ykkar.

<img width="873" height="52" alt="image" src="https://github.com/user-attachments/assets/8c72dfdb-2607-4a78-bb8e-9ce28f469c61" />
