Assuming I didn't completely botch this, the calculator should run fine, but with the addition of having Modulus.
I cannot confirm this myself thanks to previous Docker issues still, somehow, being present despite my best efforts
to fix them, as well as asking around for help (and getting nowhere with the help I got). The best I could do was
line it up with every instance of division throughout the code (which I did with Ctrl+F and looking up "divi" to
cover any variation, namely "divide" and "division"), and adding respective Modulus code, as they are nearly identical
with the exception that division gives the quotient whereas Modulus gives the remainder. I searched through every file
and, where applicable, added a Modulus-equivalent function. This *should* work. Sorry for not actually being able to
test the functionality of it all myself.