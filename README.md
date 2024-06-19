# xv6-junio
xv6 convocatoria junio

- añadir llamada al sistema :
    - en alguna parte se define la funcionalidad xxx.c 
    - en Makefile añadir xxx para poder hacer la llamada
    - syscall.h -> nuevo numero a la llamada #define SYS_xxx X 
    - usys.S -> añadir la llamada SYSCALL(xxx)
    - declarar llamada xxx() en el fichero correspondiente. (con esto se puede realizar la nueva llamada)
    - syscall.c -> definir sys_xxx(): extern int sys_xxx(void); y [SYS_xxx]    sys_xxx,
    - sysproc.c o equivalente -> implementacion de la llamada al sistema, implementando sys_xxx()