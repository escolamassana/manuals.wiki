# IMPRESSORES 3d

Al taller FED tenim dos tipus de cinemàtiques (els eixos del robot i com es rel.lacionen aquests :O) diferents:
* **cartesianes**: prusa, replicator 2, bcn3dtech
* **braços paral.lels**: anycubic delta plus


Fluxe de treball:

![alt text](https://i.all3dp.com/wp-content/uploads/2017/05/27012025/3d-printer-workflow.png "workflow")
Mitjançant una aplicació de modelat, escan, etc o baixant un model 3d d'internet... haurem de produir un solid "watertight" en format **stl**. 

Als pc's del taller podeu fer servir el software d'**slicing** Cura, però hi ha altres programes també lliures molt intressants (slic3r, kisslicer, ...).

A l'hora de dissenyar-lo i "col.locar-lo" a l'àrea virtual s'han de tenir en compte les limitacions de la tecnologia FDM. És molt útil., per aquestes tasques, el plugin de blender "3d printing tools", lliure i fàcil d'instal.lar.

El resultat serà un arxiu en format **gcode** (instruccions en format text) que desat en una tarjeta sd, l'impressora podrà anar llegint i executant (moure's, escalfar, etc).


## DELTA
La caracterítica principal d'aquestes màquines és que l'origen de coordenades, o **punt zero, es troba sobre el llit i en el seu centre**.

Al preparar el **gcode amb Cura**,  podem fer servir la configuració **kossel mini** sense haver de fer canvis en aquesta.


## REFERENCIES
[open source tools for 3d printing](https://all3dp.com/1/best-free-3d-printing-software-3d-printer-program/)