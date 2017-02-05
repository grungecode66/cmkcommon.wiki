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

### Looping Through Results

      while($row = $CHECKNAME->fetch()) {
          $file =  $row['file_name'];
          $sid = $row['file_sid'];
          $dt = $row['file_date_added'];
          # create a image link
          <a href="carfiles/<?php echo  $file; ?>"><img src="carfiles/<?php echo $file; ?>" height="25%"  /></a>

### Multi-line query string

    <?php
        $img_sql = "SELECT a.img_sid, "
           . "b.model_name, "
           . "b.model_id, "
           . "c.file_name, "
           . "c.file_date_added, "
           . "a.img_rating "
           . "FROM Image a, Model b, File c "
           . " WHERE c.file_sid = a.img_sid "
           . " AND b.model_id = a.img_model "
           . " AND a.img_proc_ind = 1 "
           . " ORDER BY a.img_rating DESC LIMIT " . $start_index . "," . $img_per_page . ";";

### Global Count Utility Function

    # this is a utility function called by others
    function _get_table_count($query) {
        global $dbh;
        $retval = 0;
        try {
            $conn = $dbh->prepare($query);
            $conn->execute();
            $row = $conn->fetch();
            $retval = $row[0];
            $conn = null;
        }catch (Exception $e) {
            die("Oh noes! There's an error in the query!");
        }
        return $retval;
    }

    # Get count 
    function get_window_count() {
        $sql = "SELECT COUNT(*) FROM Window";
        return _get_table_count($sql);
    }

### Get GROUP BY Count and content query

   $sql = "SELECT count(*), a.trial_winner, img_file FROM Trials a, Image WHERE img_sid = a.trial_winner GROUP BY  trial_winner\n"
    . "ORDER BY count(*) DESC LIMIT 0, 30 ";

   Not sure why the newline is up there