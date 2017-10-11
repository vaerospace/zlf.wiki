Welcome to the zlf wiki!
<p>weds 11 Oct 2017</p>
<h1>Major changes to the architecture for SPEED reasons and more</h1>
#dots are just like numbers except they flag conditions in upzip and unzip
<p>: usehex <ul>  
  <li>only 20 or so digits required digit dot and dot dot mean replace zero </li>
       
  <li>and dot dot dot dot [d4] means same number of repeats as last time 
  <li> other flags implimented by not flipping a certain position ie somvar  -1 ." is stiil the same" indicating some condition ie look for and are on main S1 stack</li>
  <li>so dot numbers build the flag conditiom for our next upzip or unzip </li>
  <li>to save time and speed up the system a dot flag called multiply the next digit factor for repeats speeds things up<li>
    <li> n1  (as is most of the code is now decremented   (shit happens  and will again) </li>
   <li>  5 dot or "Flags Digits" for hex table lookup
    <br> hex code one car (speeds up table lookup)
    <br> hex code two car
    <br>hex code all digits 
    <br>hex fist char is alphanumeric 
    <br>hex second char is alphanumeric
    <br>hex code both aplphanumeric happens from code 170 AA hex
     <br> 170	252	AA	10101010	ª	&#170;	&ordf;	Feminine ordinal indicator
    <br>
    is not a dot char we read we read flags <br>flags are implemented on main stack before char and save time<   <br> and provide major speedup  </li>
</ul>






New videos due 10 and 11 Oct 2017   explaining final system architecture and Implementation new code due 15 Oct 2017
https://steemit.com/life/@vaerospace/zero-length-files-explained-for-dummies-clear-and-simple-for-everyone