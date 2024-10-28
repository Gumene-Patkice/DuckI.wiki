 Migracije služe kako bi primjenili sve važne konfiguracije kao npr. brisanje stupaca, dodavanje stupaca, dodavanje tablica i sl. na bazu podataka.

 One se nalaze unutar ,,Data” class project-a.  
 Migracije se kreiraju pri svakoj manualnoj promijeni baze podataka, kao npr. mijenjanje strukture baze ili tablica, te seedanje podataka.

 Migracije se kreiraju sljedećom naredbom u terminalu projekta:  
`Add-Migration Initial -Project Data -StartupProject DuckI.Server`

 Gdje -Project predstavlja projekt u kojem se nalazi migracija, dok StartupProject predstavlja projekt u kojem se nalazi `program.cs`  u kojem je napravljena konekcija na bazu.

 Ako se žele primjeniti migracije, u terminalu se pokreće `Update-Database` .

