
1. In die Message Template SQL, dass benötigte Feld von der Datenbank eintragen. In Ihrem Fall P.CatalogNo mit einem Koma.
Die SQL Abfrage für das Produkt lautet ID 124.
https://www.screencast.com/t/hiYb2CNbHgL

2. Nun muss noch die Deutsche Vorlage für die Anzeige modifiert werden. Diese hat die ID 27. Dort habe ich hinter den Produktnamen den Verweis auf die SQL Abfrage hinzugefügt: <xsl:value-of select="//Sqls/Product/Row/CatalogNo" />
https://www.screencast.com/t/lqt8Tlok

Es ist allerdings nur in der Deutschen Version des Jobtickets zu sehen.

3. Nach diesen Änderungen kann man die Katalognummer gleich hinter dem Produktnamen auf dem Jobticket sehen
https://www.screencast.com/t/b5xnkDWJuWn
