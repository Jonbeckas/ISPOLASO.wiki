Lege eine mysql datenbank an.
Lege eine Tabelle mithilfe des folgenden mysql Befehls an :
Erseze TABLE durch den Namen der zu erstellenden Tabelle
```mysql
CREATE TABLE 'TABLE' (
  'Name' text NOT NULL,
  'Vorname' text NOT NULL,
  'Klasse' text NOT NULL,
  'Nummer' int(11) NOT NULL,
  'Anwesenheit' int(11) NOT NULL,
  'Ankunftszeit' int(11) NOT NULL,
  'Uhrzeit' int(11) NOT NULL,
  'Runde' int(11) NOT NULL,
  'Station' text NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
 ```

Nun lässt du dir eine php Passwort Hash erzeugen, dies geht z.B mit http://www.passwordtool.hu/php5-password-hash-generator
(keine Haftung für richtigkeit)

Nun den Mysql Command
```mysql
INSERT INTO TABLE (`Name`, `Vorname`, `Klasse`, `Nummer`, `Anwesenheit`, `Ankunftszeit`, `Uhrzeit`, `Runde`, `Station`) VALUES ('MAN_ADMINNAME', 'PASSWORD', '-1', '0', '0', '0', '0', '0', '0')```

ADMINNAME durch den Name des Benutzers ersetzen
PASSWORD durch den eben erzeugten php passwort hash
TABLE durch den Namen deiner Tabelle
```


Weiter gehts auf: https://github.com/Jonbeckas/ISPOLASO/wiki/setting.php-Settings

Dannach einfach die ensprechende website aufrufen