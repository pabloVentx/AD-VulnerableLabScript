# AD-VulnerableLabScript
 
Script en PowerShell para configurar un laboratorio de **Active Directory vulnerable** de forma modular y controlada. Permite elegir qué fallos de seguridad aplicar desde un menú interactivo, registra cada cambio realizado y ofrece una opción de limpieza para revertir todo el laboratorio a su estado original sin tener que reconstruir la máquina.
 
Pensado para practicar técnicas ofensivas sobre AD en un entorno de laboratorio propio y aislado.

 >A medida de probar un nuevo ataque, se añade al script. (Script evolutivo)

 ## Escenarios disponibles
 
| # | Escenario | Qué configura |
|---|---|---|
| 1 | Null Session / Guest Session | Permite enumeración anónima de usuarios y recursos compartidos |
| 2 | Password leak en `Description` | Un usuario con su contraseña escrita en el campo de descripción |
| 3 | Reutilización de contraseña | Dos usuarios distintos comparten la misma contraseña |
| 4 | ASREPRoast | Cuenta de servicio sin preautenticación Kerberos |
| 5 | Kerberoasting | SPN asignado a una cuenta de servicio |
| 6 | DCSync | Permisos de replicación de directorio delegados a una cuenta no privilegiada |
| 7 | SMB Relay | Firma SMB desactivada en cliente y servidor |
| 8 | Abuse DnsAdmins | Usuario añadido al grupo `DnsAdmins` |
| 9 | Malicious SCF file | Share con `.scf` envenenado + tarea programada que simula a la víctima abriéndolo cada pocos minutos |
| 10 | Todos los anteriores | Aplica los 9 escenarios de una vez |
 
Además:
 
- **D** — Desactiva Windows Defender, el Firewall de Windows, o ambos (a elegir).
- **L** — Limpia el laboratorio: deshace todos los escenarios aplicados, elimina los usuarios y la UO creados, y restaura Defender/Firewall si se habían desactivado.
 
## Requisitos
 
- Controlador de dominio Windows Server con el módulo `ActiveDirectory` de PowerShell.
- Ejecutar con una cuenta con permisos de administrador de dominio.
- Dominio de laboratorio (el script está preparado para `evilcorp.internal`, pero puede adaptarse a cualquier dominio cambiando el nombre en las variables).
 
## Uso
 
```powershell
.\AD-VulnerableLabScript.ps1
```
 
El script mostrará un menú. Puedes elegir una opción, varias separadas por comas (por ejemplo `1,4,7`), o `9` para aplicarlas todas.
 
```
=== LAB VULNERABLE - EVILCORP.INTERNAL ===
1. Null Session / Guest Session habilitadas
2. Password filtrada en campo Description
3. Reutilizacion de contrasena entre usuarios
4. ASREPRoast (cuenta sin preautenticacion)
5. Kerberoasting (SPN en cuenta de servicio)
6. DCSync (permisos de replicacion delegados)
7. SMB Relay (firma SMB desactivada)
8. Abuse DnsAdmins
9. Malicious SCF file (con victima automatizada)
10. Todos los anteriores
 
D. Desactivar Defender / Firewall
L. LIMPIAR TODO (deshacer escenarios + borrar objetos)
0. Salir
```
 
## Cómo funciona la limpieza
 
Cada vez que se aplica un escenario, el script guarda en `lab-state.json` los datos necesarios para deshacerlo (usuario creado, SPN asignado, valores originales de configuración, etc.). Al elegir la opción **L**, el script:
 
1. Lee el registro de acciones aplicadas.
2. Deshace cada una en orden (elimina usuarios, retira SPNs y permisos, restaura la firma SMB, reactiva Defender/Firewall si procede).
3. Elimina cualquier usuario huérfano de laboratorio que pudiera quedar.
4. Borra la unidad organizativa `LAB_Vulnerable` y el propio archivo de estado.
 
Todos los usuarios creados por el script llevan el prefijo `LAB_` y se ubican en su propia UO, de forma que nunca se mezclan con objetos ya existentes en el dominio.
 
## Archivos generados
 
- `lab.log` — registro cronológico de todas las acciones realizadas.
- `lab-state.json` — estado actual del laboratorio, usado por la opción de limpieza.

## ⚠️ Aviso
 
Este script introduce **deliberadamente** configuraciones inseguras en Active Directory (contraseñas débiles, SPNs expuestos, permisos excesivos, etc.).
 
- Úsalo **solo** en entornos de laboratorio aislados (red interna/host-only de VirtualBox o similar), nunca en una red de producción ni conectado a internet.
- El autor no se hace responsable del uso indebido de esta herramienta.
- Es un proyecto con fines educativos, orientado a practicar pentesting en Active Directory.
 
## Licencia
 
Distribuido bajo licencia [MIT](LICENSE).
