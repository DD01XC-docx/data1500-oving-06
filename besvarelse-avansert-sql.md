# Besvarelse: Avansert SQL

## Oppgave 1: Window Functions

### Del 1: Forklar SQL-spørringene

1.  **Spørring:**
    ```sql
        SELECT
        Fornavn,
        Etternavn,
        Årslønn,
        RANK() OVER (ORDER BY Årslønn DESC) AS Lønnsrangering
        
    ```
    **Forklaring:**
    *   Dette god eksempel for vindu-funksjonen, som viser nummerer avhenger av hvor mye lønn tjener alle ansatter. Det vises person men største lønn men lønnsrangering 1, også 2, 3 osv.

2.  **Spørring:**
    ```sql
        SELECT
        V.Betegnelse,
        K.Navn AS Kategori,
        V.Pris,
        AVG(V.Pris) OVER (PARTITION BY K.Navn) AS GjennomsnittsprisForKategori
        FROM Vare V
        JOIN Kategori K ON V.KatNr = K.KatNr;
    ```
    **Forklaring:**
    *   Vises Vare-betegnelse, Kategori,Vare-pris, og gjennompris for enhver av kategoriene, og ligger det til GjennomsnittsprisForKategori column. Det gjøres for å sammenligne gjennompris av alle varene i kategorien med en konkrete pris av konkrete varen. I tillegg, joiner vi for å vise alle kategoriene som matches med varer, hvis ikke så de varene vises ikke.

### Del 2: Lag SQL-spørringer

1.  **Rangering av varer per kategori:**
    ```sql
        SELECT v.betegnelse, k.navn, 
        RANK() OVER (PARTITION BY k.navn ORDER BY v.pris DESC) AS rankPerKategori
        FROM Vare v
        JOIN Kategori k ON v.KatNr = k.KatNr;
    ```

2.  **Løpende sum av ordrebeløp:**
    ```sql
        SELECT Dato, Beløp, 
        SUM(Beløp) OVER (ORDER BY Dato) AS LøpendeSun
        FROM Ordre;
    ```

3.  **Prosentandel av kategoriprisen:**
    ```sql
        SELECT k.navn as Kategori
        v.Betegnelse, v.pris, (v.pris / SUM(v.pris) OVER (PARTITION BY k.navn)) * 100.0 as ProsentPris
        FROM Vare v
        JOIN Kategori k ON v.KatNr = k.KatNr;
    ```

---

## Oppgave 2: Common Table Expressions (CTEs)

### Del 1: Forklar SQL-spørringen

1.  **Spørring:**
    ```sql
        WITH KunderPerPoststed AS (
            SELECT PostNr, COUNT(*) AS AntallKunder
            FROM Kunde
            GROUP BY PostNr
        )
        SELECT P.Poststed, KPP.AntallKunder
        FROM Poststed P
        JOIN KunderPerPoststed KPP ON P.PostNr = KPP.PostNr
        WHERE KPP.AntallKunder > 5
        ORDER BY KPP.AntallKunder DESC;
    ```
    **Forklaring:**
    *   I dette eksemplet oprettes midlertidig-tabellen med WITH, der vises informasjon om hvor mye kunder bor i et bosted. Vi ser at videre, i utvalgspørring ser vi etter kunder som bor i et bosted hvor verdien er mer enn 5. Det er litt vanskelig spørring, også kunne vi løse denne poppgaven med HAVING, men logikk er riktig uansett. 

### Del 2: Lag SQL-spørringer

1.  **Ansatte med over gjennomsnittslønn:**
    ```sql
        SELECT Fornavn, Etternavn, Årslønn
        FROM Ansatte
        WHERE Årslønn > (SELECT AVG(Årslønn) FROM Ansatte)
        ORDER BY Årslønn DESC, Fornavn, Etternavn;
    ```

    ```sql
        SELECT Fornavn, Etternavn, Årslønn, 
        AVG(Årslønn) OVER() AS Snittlønn
        FROM Ansatte
        WHERE Årslønn > (SELECT AVG(Årslønn) FROM Ansatte)
        ORDER BY Årslønn DESC;
    ```
2.  **Kategorier med flest varer:**
    ```sql
        SELECT k.navn as Kategori, COUNT(*) as TotalVarer
        FROM Vare v
        JOIN Kategori k ON v.KatNr = k.KatNr
        GROUP BY k.navn
        ORDER BY COUNT(v.betegnelse) DESC;
    ```

3.  **Rekursiv CTE - Hierarki av ansatte:**
    ```sql
        WITH RECURSIVE MyRecursiveCTE AS (
            SELECT Id, Fornavn, Etternavn, ParentId, 1 AS Level
            FROM Ansatte
            WHERE ParentId IS NULL

            UNION ALL

            SELECT a.Id, a.Fornavn, a.Etternavn, a.ParentId, cte.Level + 1
            FROM Ansatte a
            JOIN MyRecursiveCTE cte ON a.ParentId = cte.Id
        )
        SELECT * FROM MyRecursiveCTE;
    ```

---

## Oppgave 3: Avanserte Subqueries

### Del 1: Forklar SQL-spørringene

1.  **Spørring (Correlated Subquery):**
    ```sql
    SELECT V.Betegnelse, V.Pris
    FROM Vare V
    WHERE V.Pris > (
        SELECT AVG(Pris)
        FROM Vare
        WHERE KatNr = V.KatNr
    );
    ```
    **Forklaring:**
    *   Spørringen viser alle varene som har større pris enn gjennomsnittsprisen av alle varene.

2.  **Spørring (Subquery i `FROM`):**
    ```sql
    SELECT Kategori, Gjennomsnittspris
    FROM (
        SELECT K.Navn AS Kategori, AVG(V.Pris) AS Gjennomsnittspris
        FROM Vare V
        JOIN Kategori K ON V.KatNr = K.KatNr
        GROUP BY K.Navn
    ) AS KategoriPriser
    WHERE Gjennomsnittspris > 100;
    ```
    **Forklaring:**
    *   Spørringen viser gjenomsnittprisen av alle varene i enhver kategorier, og extern spørringen bare viser alle kategorier med priser > 100

### Del 2: Lag SQL-spørringer

1.  **Kunder som har bestilt en spesifikk vare:**
    ```sql
        SELECT DISTINCT k.Fornavn, k.Etternavn, k.Epost
        FROM Kunde k
        JOIN Bestilling b ON k.KundeNr = b.KundeNr
        JOIN Ordrelinje ol ON b.OrdreNr = ol.OrdreNr
        JOIN Vare v ON ol.VareNr = v.VareNr
        WHERE v.Betegnelse = 'Melk';
    ```

2.  **`EXISTS` - Kategorier med dyre varer:**
    ```sql
        SELECT k.Navn as Kategori
        FROM Kategori k
        WHERE EXISTS (
            SELECT 1
            FROM Vare v
            WHERE v.KarNr = k.KatNr
            AND v.Pris > 1000
        );
    ```

3.  **Varer dyrere enn gjennomsnittet:**
    ```sql
        SELECT v.Betegnelse, v.Pris, k.Navn as Kategori,
        AVG(v.Pris) OVER () AS Gjennomsnitt
        FROM Vare v
        JOIN Kategori k  ON v.KatNr = k.KatNr
        WHERE v.pris > (SELECT AVG(Pris) FROM Vare)
        ORDER BY v.Pris DESC;
    ```
