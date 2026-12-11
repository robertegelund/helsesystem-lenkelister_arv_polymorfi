# Legesystem (lenkelister, arv og polymorfi)

Skoleoppgave i Java: et enkelt system for leger, pasienter, legemidler og resepter, med en tekstmeny i terminalen. Oppgaven øver på egne lenkelister, arv, abstrakte klasser, grensesnitt og polymorfi.

## Funksjoner

Programmet leser data fra `legedata.txt` og viser denne menyen:

```
0: Skriv ut oversikt over pasienter, leger, legemidler og resepter
1: Opprett og legg til nye elementer i systemet
2: Bruk en resept fra listen til en pasient
3: Se totalt antall uskrevne resepter paa vanedannende og narkotiske legemidler
4: Se statistikk om mulig misbruk av narkotika
5: Avslutt programmet
```

## Klassehierarki

| Område | Klasser |
|---|---|
| Lister | `Liste` (grensesnitt), `Lenkeliste` (abstrakt, med iterator), `IndeksertListe`, `Prioritetskoe`, `UgyldigListeindeks` |
| Leger | `Lege`, `Spesialist` (implementerer `Godkjenningsfritak` og kan skrive ut narkotiske legemidler) |
| Legemidler | `Legemiddel` (abstrakt), `Vanlig`, `Vanedannende`, `Narkotisk` |
| Resepter | `Resept` (abstrakt), `HvitResept`, `BlaaResept`, `MilResept`, `PResept` |
| Annet | `Pasient`, `UlovligUtskrift` (unntak), `Legesystem` (hovedprogram og meny) |

## Datafil

`legedata.txt` er delt i fire seksjoner som starter med en linje med `#`: pasienter, legemidler, leger og resepter. Hver linje er kommaseparert, for eksempel:

```
# Legemidler (navn,type,pris,virkestoff,[styrke])
Paralgin Forte,vanedannende,65,400,5
```

## Kjøre programmet

Krever bare en JDK.

```bash
javac -d out *.java
java -cp out Legesystem               # leser legedata.txt
java -cp out Legesystem annenfil.txt  # eller en annen datafil
```
