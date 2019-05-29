### Server konfiguration utförd av Patrick Dougherty, Datum 2019-05-22
#### Konfiguration av Windows Server 2016
1. Börja med att öppna Hyper-V
2. Skapa en ny virtuell dator
3. Namnge servern, Generation 1, startminne 4096 (dynamisk minne), standardväxel
4. Skapa en virtuell hårddisk 127 GB
5. Välj .iso filen
6. godkänn

7. tryck på installera operativsystem
8. Välj "Windows Server 2016 standard (skrivbordsmiljö)
9. Välj Anpassad: installera bara Windows
10. Välj vars det ska installeras
-----------------------------------------------------------
11. I serverhanteraren så lägg till roller och funktioner
12. Välj "Active Directory Domain Services, DNS-Server och fjärrskrivbordstjänser"
13. Installera
14. Skapa en domän (skog) - ViktorsVinklar.Local

