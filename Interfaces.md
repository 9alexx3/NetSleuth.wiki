# Mostrar Interfaces


Después de llevar a cabo las comprobaciones iniciales o escoger el cuarto menú *Re-elegir la interfaz de red.*, se generará una lista que incluirá todas las interfaces de red presentes en el sistema, excluyendo la interfaz de loopback.
Aparece con el siguiente formato:

Nombre de la interfaz: \[nombre\] {// Banda de Wi-Fi} // Chipset: \[Chipset\]


[[https://github.com/9alexx3/NetSleuth/blob/main/images/Choose-Interface.png|alt=Choose-Interface]]

A continuación, se tendrá que poner el nombre exacto de la interfaz seleccionada en el prompt. La interfaz de loopback (lo), se descarta y no será válida.

[[https://github.com/9alexx3/NetSleuth/blob/main/images/Choose-Interface-LO-ERROR.png|alt=Choose-Interface-LO-ERROR]]

> [!IMPORTANT]
> La selección de interfaz es un paso **obligatorio** para la continuidad del script y este no parará hasta que se inserte una interfaz válida (o se finalice el proceso).


También en caso de introducir una interfaz que no exista, saldrá un mensaje de error.
[[https://github.com/9alexx3/NetSleuth/blob/main/images/Choose-Interface-noexists.png|alt=Choose-Interface-noexists]]


> [!NOTE]
> Las funciones son las siguientes:
>
> Detectar las interfaces del sistema → display_interfaces
>
> Escoger una interfaz → select_interface