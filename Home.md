Expression de $U_{k+1}$ en fonction de $U_{k}$ :

On sait que : 
$$U_{k}=U_{k+1}-\frac{\delta t}{1+U_{k+1}}$$

donc : 
$$U_{k}(1+U_{k+1})=U_{k+1}(1+U_{k+1})-\delta t$$
$$U_{k}+U_{k}U_{k+1}=U_{k+1}^{2}+U_{k+1}-\delta t$$
$$0=-U_{k}-U_{k}U_{k+1}+U_{k+1}^{2}1+U_{k+1}-\delta t$$
$$0=U_{k+1}^{2}+U_{k+1}(1-U_{k})-U_{k}-\delta t$$

Soit le polynôme du second degrés : $P = a \ U_{k+1}^{2} \ + \ b \ U_{k+1} \ - \ c$      
avec :
$$\begin{cases}
a=1\\
b=1-U_{k}\\
c=-U_{k}-\delta
\end{cases}$$

On utilise la formule quadratique :
$$\Delta_{P} = b^{2}-4(ac)=(1-U_{k})^{2}-4(-U_{k}-\delta t)$$
$$\Delta_{P} = (U_{k}^{2}-2U_{k}+1)+4U_{k}+4\delta t$$
$$\Delta_{P} = U_{k}^{2}+2U_{k}+1+4\delta t$$
$$\Delta_{P} = (U_{k}+1)^{2}+4\delta t$$

pour obtenir les valeurs de départ à fournir à l'algorithme :
$$U_{k+1}=\frac{-b \pm\sqrt{\Delta_{P}}}{2a}=\frac{U_{k}-1 \pm\sqrt{(U_{k}+1)^{2}+4\delta t}}{2}$$