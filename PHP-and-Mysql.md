### Database Connector



    <?php
            $host='localhost';
            $user='root';
            $pass='rootpass';
            $dbname='devdb';
    try {
            # MySQL with PDO_MYSQL
            $dbh = new PDO("mysql:host=$host;dbname=$dbname", $user, $pass);
    }
    catch(PDOException $e) {
        echo $e->getMessage();
    }
    ?>

- This will get you connected a wilsupply you with a **$dbh** object to use in your scripts
- This **$dbh** object can be used repeatedly
- In functions refer to it as **global $dbh**


