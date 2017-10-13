# Welcome to the zlf wiki! 
<p>
\ find SPP ---  compare digits against sp s1  ---  axa  axb xor<br>
\  zero+1 numbers    its so simple !!!!<br>
\ a stack result can only be all zeros and a one  so finding the number that created S1 or SP is trivial<br>
\ as we prove in this test<br><.p>
<p>
needs baaall2017.f<br>
needs testbaall.f<br>
needs testbaall1.f<br>
needs amantest.f<br>
needs letsfindspp.f<br>
needs letsfinishit.f<br>
needs buildvaeromanual.f </p>
\ compare axa to axb<br>
# : cnn  
\ checks for spp  . will also createnew S2 once result is zored with current SP<br><br>
         \ cursp ... result not S2   xor result with SP >>> = SPP spp xor so for new S2<br><br><br>


              cr               axa @ axb @  xor 0=  if  ." it's a zero @ 1" cr<br>
                                             else    ." its 1"   cr<br>
                                                 then
                                 bxa @ bxb @  xor 0=  if  ." it's a zero @ 2 " cr<br>
                                               else   ." its 2"   cr<br>
                                                    then
                                    cxa @ cxb @  xor 0=  if   ." it's a zero @ 3" cr<br>
                                                 else    ." its 3"   cr<br>
                                                        then
                                        dxa @ dxb @  xor 0=  if   ." it's a zero @ 4" cr<br>
                                                   else    ." its 4"  cr<br>
                                                            then
                                           exa @ exb @  xor 0=  if   ." it's a zero @ 5" cr<br>
                                                      else   ." its 5"  cr<br>
                                                                 then
                                              fxa @ fxb @  xor 0=  if  ." it's a zero @ 6" cr<br>
                                                         else   ." its 6"  cr<br>
                                                                    then
                                                 gxa @ gxb @  xor 0=  if  ." it's a zero @ 7" cr
                                                           else    ." its 7"  cr<br>
                                                                        then
                                                     hxa @ hxb @  xor 0=  if ." it's a zero @ 8" cr<br>
                                                              else    ." its a 8"  cr<br>
                                                                           then
                                                        ixa @ ixb @  xor 0=  if  ." it's a zero @ 9" cr
                                                                 else   ." its 9"   cr<br>
                                                                                then
                                                             jxa @ jxb @  xor 0=  if  ." it's a zero @ 10" cr<br>
                                                                    else  ." its 0"   cr<br><br>
                                                                                       then  ;<br><br><br><br>

\ cnn<br><br>
\ it's a zero @ 1<br>
\ it's a zero @ 2<br>
\ it's a zero @ 3<br>
\ it's a zero @ 4<br>
\ it's a zero @ 5<br>
\ it's a zero @ 6<br>
\ it's a zero @ 7<br>
\ it's a zero @ 8<br>
\ it's a zero @ 9<br>
\  its 0   <<<<<<<<<<     **** yip this is our previous number so bang it onto spp and do it again***<br>
\                      spp can only be the result of a    9 zero +1  number          ***number other results are not<br> possible !!! ***<br>
\ ok<br>
\ doxx 0 1 1 0 0 0 0 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0<br><br>
\      0 1 1 0 0 0 0 1 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0<br><br>
\      0 1 1 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0<br><br>
\      0 0 0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0<br><br>
\      0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0  ok<br><br><br>


\ if we has say all ones and two zeros and one was S2 it would be the same<br>
\ if we cannot determine using this simple search we use -1 and minus -1 xors to exclude possibilities<br><br><br>

\      0 1 1 0 0 0 0 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0  S1<br><br>
\      0 1 1 0 0 0 0 1 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0  SP<br><br><br>
\
\ : twww  bxx  csp0 cxx csp1 csp0 c22  hxx csp1 csp0 c22 jxx csp1 csp0 c22 ixx ;<br>
\ : doxx doaero cr doxsa cr doxsb cr doxs2 cr dodx ;<br>





