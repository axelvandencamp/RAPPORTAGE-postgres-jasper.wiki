# Beschrijving
Gebruikt voor de verwerking van de nieuwe leden ikv verzending welkostpakketten en lidkaarten.

Er bestaan verschillende categorieën van nieuwe leden die door aparte subqueries/functies worden opgehaald en samengevoegd.

# Werking
input parameter "membership_start"
wordt gebruikt voor berekening start lidnummer
worden beiden gebruikt in QRY en vershillende subqueries voor bepalen welke ID's bij de 'nieuwe leden' horen

de subqueries worden samengevoegd dmv "UNION ALL" (werken met temp tabel ging blijkbaar niet; kan niet aangemaakt vanop server/Jasper)


