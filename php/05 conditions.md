### If-else
```php
<?php
$gemini ="AI";
if ($gemini == "AI"){
     echo "Gemini is an AI";
}
else{
    echo "Gemini is not an AI";
}
?>
```

### Switch
```php
$number = 1;
switch($number){
    case 1:
          echo "One";
          break;
    case 2:
          echo "TWo";
          break;
    case 3:
          echo "Three";
          break;      
    default:
          echo "Default";
            
}
```

### While loop

```php
$number =1;
while($number <=10){
echo "$number ";
$number++;
}
```

### Do-While

```php
$number = 1;
do{
echo "$number";
$number ++
}while($number <= 10)
```

### For-Loop

```php
for($i=0 ; $i<=4 ; $i++){
echo "Hello";
}
```

### For-Each loop
```php
$a =  array("hi","drop","a","like",":)");
foreach($a as $value){
echo $value;
}
```