Welcome to the zlf wiki!
weds 11 Oct 2017
Major changes to the architecture for SPEED reasons and more
dots are just like numbers except they flag conditions in upzip and unzip
: usehex  \ only 20 or so digits required digit dot and dot dot mean replace zero 
          \ when seaching lookup for hex . digit dot dot dot means search repears
         \ and dot dot dot dot [d4] means same numer pf repeats as last time (srode in var --lastime--
         \ other falgs implimented by not flipping a certain position ie somvar  -1 ." is stiil the same" indicating some condition ie look for
          \  repeat number
          \ so dot numbers build the flag conditiom for our next upzip or unzip
           \ to save time and speed up the system  adot flaf called multiply the next digit factor for repeats speeds things up
            \  n1 is now decremented
             \ 5 dots char for  state system hex 1 car nex two car   all digit hex fist is aplhanum hex second is alphanum
              \  is not a dot char we read we read flags flags are implemented on main stack before char and save time if in checking if
              \ no flagging was requiered and are done in upzip






New videos due 10 and 11 Oct 2017   explaining final system architecture and Implementation new code due 15 Oct 2017
https://steemit.com/life/@vaerospace/zero-length-files-explained-for-dummies-clear-and-simple-for-everyone