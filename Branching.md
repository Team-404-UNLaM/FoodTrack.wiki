# Manejo de branchs

Vamos a tener 3 capas de ramas, la primera de todas es _main_, ahi solo subiremos codigo testeado y que sabemos que funciona correctamente, vendria a representar nuestro codigo productivo. Un escalon mas abajo tendremos la rama _develop_, la cual sera la rama por default y de ahi saldran todos los branchs de features y fixing que hagamos.
La tercer capa de ramas vendria a ser la mencionada anteriormente para features y fixing, ahi meteremos todo el codigo nuevo pudiendo hasta romperlo, mientras no llegue a master estamos bien. **SIEMPRE USAR UN BRANCH DIFERENTE A MAIN Y DEVELOP**.
Solo se podra subir codigo a develop a traves de PULL REQUEST que debe ser revisado y aprobado por al menos un miembro del equipo.

![git_develop_flow](https://user-images.githubusercontent.com/38357877/162636637-a72e43c6-d91c-4987-b29a-3190ba5ae64f.png)

# Release Manager
Cada sprint tendra asociado un milestone, el milestone tendra el formato "N.M.K", por ejemplo "1.0.0". Por cada fin de sprint se subira a master lo que se encuentre en develop y se dara por cerrado el sprint junto con el milestone. De un milestone se incrementara 'M' por cada version subida, 'K' por cada hotfix realizado a una version productiva y 'N' en caso de cambios de diseño y arquitectonicos considerables.