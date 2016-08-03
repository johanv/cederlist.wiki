# Hoe deployen

* Clone of download de code, en pak ze uit op een plaats waar je webserver ze kan serven. Het ding is getest met PHP 5.6. De server moet de rewrite-truken uit `.htaccess` kunnen toepassen, dus als je webserver apache is, dan moet mod_rewrite geënabled zijn.
* Maak een database aan, en run daarin het script `sql/database.sql`.
* Pas de file `configuration.example.php` aan, en hernoem ze als `configuration.php`. De comments in de file zijn hopelijk duidelijk genoeg, zodat je weet wat je moet doen. Pas zeker `$AUTHORIZATION_KEY` aan!
* Klaar :-)
