2. 🎯 Produktoversikt og mål

Krisefikser.no er en webapplikasjon for å styrke egenberedskap blant Norges befolkning. Plattformen gir:

Oversikt over beredskapslager

Informasjon tilpasset faser: "Før, under, etter" krise

Kartvisning av ressurser (tilfluktsrom, møteplasser, osv.)

Mulighet for samarbeid i husstander og grupper

Gamification for læring


3. 🧱 Overordnet systemarkitektur

  +-------------+          HTTPS           +------------------+
  |   Bruker    | <----------------------> | Vue SPA (Frontend)|
  +-------------+                         +--------+---------+
                                                  |
                                                  | REST API
                                                  v
                                     +-------------------------+
                                     | Spring Boot (Backend)   |
                                     +-----------+-------------+
                                                 |
                                      JDBC       | JPA
                                                 v
                                     +-------------------------+
                                     | MySQL Database (NTNU)   |
                                     +-------------------------+

4. 🏗️ Teknisk løsningsarkitektur

