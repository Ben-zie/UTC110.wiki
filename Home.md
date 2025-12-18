La méthode de dichotomie résout des équations de la forme $f(x)=0$ :

Soit pour un intervalle $[a,b]$, dont les bornes sont de signes opposés et dans lequel on cherche $x$ tel que $\mathcal{f}(x)=0$ :

`for i in range(10):`      
`    c = (a + b)/2`      
`    if f(c) * f(a) > 0:`      
`        a = c`      
`    else:`      
`        b = c`      