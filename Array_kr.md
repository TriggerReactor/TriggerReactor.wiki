배열은 쉽게말해서 Array is simply just series of items. Using array can give access to a lot of Bukkit world things.

## Creating an empty array

    myArray = array(10)

Above code will create an array of size 10. Which means that there are 10 consecutive places where you can store or get items inside.

## Storing data into array

    myArray[9] = "Hey";

You can basically put anything in the array, but you should be careful when you are specifying the index. The number inside the [] bracket is called 'index,' and it starts from 0 to size - 1. Because we just made an array of size 10, you can use it with index 0 to 9. Index 10 doesn't exists because that will require array of size 11 not 10.

## Read data from array

    #MESSAGE myArray[9]

Not so difficult right?