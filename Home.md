# Real-Time Systems

In dit repository zijn de cursushandleiding, de opdrachten en de PowerPoint presentaties opgenomen die bij de cursus RTS10 (Real-Time Systems) van de minor Embedded Systems van de Hogeschool Rotterdam gebruikt worden.

**Let op! Deze wiki is nog niet volledig voor studiejaar 2022-2023.**

De informatie in dit repository is zoals alle mensenwerk niet foutloos, verbeteringen en suggesties zijn altijd welkom! Maak als je ons feedback wilt geven een [issue](https://bitbucket.org/HR_ELEKTRO/rts10/issues) aan.

## Cursushandleiding

- [Cursushandleiding_RTS10.pdf](Cursushandleiding/Cursushandleiding_RTS10.pdf) om dubbelzijdig af te drukken.
- [Cursushandleiding_RTS10_ebook.pdf](Cursushandleiding/Cursushandleiding_RTS10_ebook.pdf) om online te bekijken.

## Weekplanning

| Week | Les | PowerPoint                                                            | Pdf                                                                 | Opdrachten                                                            | Opmerkingen en verwijzingen           |
| ---- | --- | --------------------------------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------- |
| 1    | 1   | [Week_1_les_1.pptx](Presentaties/Presentatie_RTS10_week_1_les_1.pptx) | [Week_1_les_1.pdf](Presentaties/Presentatie_RTS10_week_1_les_1.pdf) | [Opdrachten Week 1_les_1.pdf](Opdrachten/Opdrachten_Week_1_les_1.pdf) | [LEGv7 Pinky instructieset](LEGv7.md) |
|      | 2   |                                                                       |                                                                     | ...volgt nog...                                                       |                                       |
| 2    | 1   |                                                                       |                                                                     | ...volgt nog...                                                       |                                       |
|      | 2   |                                                                       |                                                                     | ...volgt nog...                                                       |                                       |
| 3    | 1   |                                                                       |                                                                     | ...volgt nog...                                                       |                                       |
|      | 2   |                                                                       |                                                                     | ...volgt nog...                                                       |                                       |
| 4    | 1   |                                                                       |                                                                     | ...volgt nog...                                                       |                                       |
|      | 2   |                                                                       |                                                                     | ...volgt nog...                                                       |                                       |
| 5    | 1   |                                                                       |                                                                     |                                                                       |                                       |
|      | 2   |                                                                       |                                                                     |                                                                       |                                       |
| 6    | 1   |                                                                       |                                                                     |                                                                       |                                       |
|      | 2   |                                                                       |                                                                     |                                                                       |                                       |
| 7    | 1   |                                                                       |                                                                     |                                                                       |                                       |
|      | 2   |                                                                       |                                                                     |                                                                       |                                       |
| 8    | 1   |                                                                       |                                                                     |                                                                       |                                       |
|      | 2   |                                                                       |                                                                     |                                                                       |                                       |

## Benodigde hardware

We maken bij RTS10 gebruik van het [STM32F411E-DISCO](https://www.st.com/resource/en/user_manual/dm00148985-discovery-kit-with-stm32f411ve-mcu-stmicroelectronics.pdf) ontwikkelbord. Dit kun je op de hogeschool aanschaffen. 

![](STM32F411-DISCO.webp)

Om de tijdsduur van digitale signalen nauwkeurig te meten raden wij je aan zelf een eenvoudige logic analyser aan te schaffen (er is een beperkt aantal logic analysers op school beschikbaar om uit te lenen).
Het is van belang dat de logic analyser te gebruiken is met de software van *Saleae*. Enkele opties zijn:

- [Usb Logic Scm 24Mhz 8 Kanaals 24M/Seconden Logic Analyzer Debugger Voor Arm Fpga Logic Analyzer Logic 24M 8CH|Oscilloscopes| - AliExpress](https://nl.aliexpress.com/item/32873970588.html?spm=a2g0o.productlist.0.0.107612f1knk3BA&algo_pvid=d24d929a-c3d1-4b84-98bd-a651cc17ed20&algo_exp_id=d24d929a-c3d1-4b84-98bd-a651cc17ed20-0);
- [AZDelivery Logische Analyser 8 CH, 24MHz USB kabel compatibel met Arduino inclusief E-Book! : Amazon.nl: Elektronica](https://www.amazon.nl/AZDelivery-Logische-Analyser-compatibel-inclusief/dp/B01MUFRHQ2/ref=sr_1_1_sspa?__mk_nl_NL=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=logic%2Banalyzer&qid=1629962976&sr=8-1-spons&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzTlA4Q0NUMDVGTE9XJmVuY3J5cHRlZElkPUEwMzE5NDU5MkM1OTg3STRKTUgyViZlbmNyeXB0ZWRBZElkPUEwMTAxODAyTUMwMTA2UFlKR1pQJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ&th=1).

## Benodigde software

We maken bij RTS10 gebruik van:

- *...volgt nog...*
- De software voor de logic analyser kun je vinden in Liquit en op [https://www.saleae.com/downloads/](https://www.saleae.com/downloads/).

## Literatuur

- Jens Gustedt. *Modern C.* 2de ed. Manning Publications, 2019. ISBN: 978-1-61729-581-2. URL: https://gforge.inria.fr/frs/download.php/latestfile/5298/ModernC.pdf. In dit gratis boek kun je gedetailleerde informatie over C vinden.
- Edward Ashford Lee en Sanjit Arunkumar Seshia. *Introduction to Embedded Systems - A Cyber-Physical Systems Approach.* Second Edition, [version 2.2](https://ptolemy.berkeley.edu/books/leeseshia/releases/LeeSeshia_DigitalV2_2.pdf). MITPress, 2017. ISBN: 978-0-262-*53381*-2. URL: [Lee and Seshia, Introduction to Embedded Systems](http://leeseshia.org/)
- Ken Tindell en Hans Hansson. *Real-time Systems and Fixed Priority Scheduling.* 1995. URL: [https://www.it.uu.se/edu/course/homepage/realtid/ht06/Realtime_Compendium.pdf](Books/Realtime_Compendium.pdf)
- ...

## Extra informatie

- Een gedetailleerde (Engelstalige) FAQ over de programmeertaal C is beschikbaar op: [comp.lang.c Frequently Asked Questions](http://c-faq.com/).
- Veel gedetailleerde informatie over C kun je ook vinden op: [C reference - cppreference.com](http://en.cppreference.com/w/c).
- [POSIX API: The Open Group Base Specifications Issue 7, 2018 edition IEEE Std 1003.1™-2017 (Revision of IEEE Std 1003.1-2008)](https://pubs.opengroup.org/onlinepubs/9699919799/)
- ...