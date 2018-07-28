'Pseudocode for calculation for Full Retirement Age based on DOB:

1. grab user's birthday from their user model
2. if user is born in 1952 or earlier they are already at full retirement age, and doesn't need to be calculated
3. calculate total months alive to reach full retirement age based on birth year:
   - Ex. (1958 FRA = 66 years and 8 months) 

        66 y * 12 m = 792 m 
        792 m + 8 m = 800 m 

   - possibly could just have a conditional for each birth year scenario after 1952 
   - people born on Jan 1st are calculated as being born in the previous year 

Calculation for How Many Month's Alive:

1. grab user's birthday from their user model
2. if user is born in 1952 or earlier they are already at full retirement age, and doesn't need to be calculated
3. convert user's birthday into total months alive from current date
   - Ex. (date:(7/25/2018) DOB:(7/3/1958)
       
       2018-1958 = 60 y
       60 y * 12 m = 720 m
       7 m - 7 m = 0 m
       720m + 0 = 720 m old

   - Notes: Need a conditional for those born on 1st day of the month

Calculation for early retirement payout:

1. convert retirement date into total months alive based on user's DOB:
    -Ex. (Retirement Goal Date: 7/15/2021 DOB: 7/3/1958)
         
       2021-1958 = 63 y
       63 y * 12 m = 756 m 
       7 m - 7 m = 0 m 
       756 m - 0 m = 756 months alive at goal retirement date

2. subtract FRA months from goal retirement date months alive:

       800 m - 756 m = 44m 

3. Breakdown how much payout is reduced by how many months early retirement was taken:

       36 * 5/9 = 20% 
       44 - 36 = 8 m 
       8  * 5/12 = 3.33%
       20% + 3.33%  = 23.33%
   
   - 36 months before FRA = 5/9 of 1%
   - rest of 24 months before FRA = 5/12 of 1%
       

       
