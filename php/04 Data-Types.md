```php
<?php

// Integer : whole Numbers
$a = 5;
echo "Integer : ";
echo $a;
echo "<br>"

// Float : Decimal Numbers
$a = 7.8;
echo "Float :";
echo "$a";
echo "<br>";

// Strings
$a = 'Subscribe :)';
echo "String :";
echo $a;
echo <br>;

//Boolean
$a = true;
echo "Boolean :";
echo $a;
echo "<br>";
// True is represented by 1
// false is represented by 0

//Arrays - this can store values of different data-types

// Indexed Array
$a = array(1,2,3,"Bread");
echo "Array : ";
print_r($a);
echo "<br>";
echo "First Element :";
echo $a[0];
echo "<br>";

// associated Array - We have key value pairs 
// - these can be anything , even the null values , neg values
$a = array("Name" => "Aman", "Age" => 99);
echo "Associative Array : ";
print_r($a);
echo "<br>";
echo "Element : ";
echo $a['Name'];
echo "<br>";
$a  = array("Name" => "Aman" , -6 => 11, null => "IDK");
echo "Assosiative array!!"
print_r($a);
echo "<br>";
echo "Element : "
echo $a[null];
echo "<br>";

// Objects
class Video{
     public $title = "PHP in 10 minutes";
}
$my_video = new Video();
echo $my_video->title;

// Resource
$filehandling = fopen("hi.txt", "r");
if(is_resource($filehandling)){
echo "file handling is a resource";
}

//Null
$a =  Null;
if(is_null($a)){
echo "a is null"; // checks whether its null
}
is_int($a) //check Integer
is_float($a)// check Float
is_string($a) // check String
is_bool($a)// check Bool
is_array($a)// check array
is_object($a)// check object 

?>
```
