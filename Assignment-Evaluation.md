02.21.15 -- 9:03am

I felt the assignment was well structured and built on the ruby method scripting concepts we worked on in week 1 as well as the TDD concepts we worked on in the early weeks as well.  We built similar methods (a number to the english word and a number to the roman numeral) in week 1 - which was a very useful starting point for this project.  

The number to spanish method was a little trickier than expected due to some anomalies in the spanish language - especially with the hundreds.

The TDD of the number to spanish was taking a little longer than I expected, so that method currently only is working for up to 699.  I had a fully working to_roman method from week one.

However, before implementing my own methods, I decided to check out what the ruby gem community had to offer.  There is a gem that will convert any number to a plethora of different languages.  There is also a gem that converts numbers to roman numerals.  I bundled both of those gems in my rails app and created the table in the views using the gems.

After successfully completing it the "easy" way, I refactored my code to utilize the methods I had written and that got it to work the "hard" way as well.