# Advent of code Day one 
>Asusual the advent of code of code had two parts

***in part one we need to find the three most repeating largest numbers and in part 2 we need to find the three most repeating smallest numbers and multiply the three numbers and return the result***

### some info
> the input is given as numbers divided in lines, they are very large numbers to make them list manually 
>so I have used splitlines(), it converts a string into a list and so I use int so the number is converted into a list (splitlines, split, strip and more works only on strings)
>and comming to count, we need not to call count(value) when we are taking it inside max ot min type of functions, as they will iterate over the list and pass each value to the count 
>strip() removes the empty spaces
