#### When I was doing a lot of populating based on a certain value:

    <form action="target.php" method="post">
        <input type="hidden" name="title" value="<?php echo $file; ?>" />
        <input type="hidden" name="model" value="184" />
        <input type="hidden" name="descr" value="button populate" />
        <input type="hidden" name="sid" value="<?php echo $sid; ?>" />
        <input type="hidden" name="rating" value="9" />
        <input type="submit" value="Ford Mustang" />
    </form>

#### The processing part:
    
    <?php
        if( isset($_POST['model']) ){

            $date = date('Y-m-d');
            $date = date('Y-m-d', strtotime(str_replace('-', '/', $date)));
            $mod = $_POST['model'];
            $sid = $_POST['sid'];
            $rating = $_POST['rating'];


            $sql = "UPDATE Vehicle SET img_model = '$mod', img_last_view = '$date', img_rating = '$rating', img_proc_ind = 1 WHERE img_sid = '$sid'";
            try {
                $CHECKNAME = $dbh->prepare($sql);
                $CHECKNAME->execute();
                $CHECKNAME = null;
            }catch (Exception $e) {
                die("Oh noes! There's an error in the query!");
            }


        }
    ?>

#### Putting it all together:

These two parts exist on the same page: **target.php**. When the script is called without