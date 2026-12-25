# blood-win-x86-64-v2

`Windows.yml` construye Windows mediante la etapa de IR en Linux y el enlazado en Windows.
El workflow manual `Experimental.yml` prueba una ruta solo para Windows: descarga y verifica
el compilador Windows de la ultima release estable de `anomalyco/blood` y lo usa para compilar
el checkout seleccionado.