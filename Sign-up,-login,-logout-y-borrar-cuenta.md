##Rutas
| path | metodo | proposito |
|:-----|:-------|:--------|
| /auth    | POST   | Crea un usuario. Requiere los siguientes parametros: **email, password, password_confirmation, nombre, telefono**. Opcionalmente acepta: **carnet**. Devolvera un JSON representando al usuario. |
| /auth | PUT | Actualiza un usuario. Requiere: **current_password**. Acepta **email, password, password_confirmation, nombre, telefono**.  |
| /auth | DELETE | Borra un usuario. |
| /auth/sign_in | POST | Login de un usuario. Requiere **email, password**. Devolvera un JSON representando al usuario y los headers **access-token, client, uid**|
| /auth/sign_out | DELETE | Logout de un usuario. |

##Hacer Sign Up
1. Hacer `POST /auth` con los parametros requeridos.
2. Confirmar al usuario:
  * En rails console: `Usuario.find(:id).confirm!`
  * El servidor de rails mostrara el correo de confirmacion con el link.

##Login
1. Hacer `POST /auth/sign_in` con los parametros requeridos.
2. Anotar los headers de la respuesta: **access-token, client, uid**.

Si no te devuelve access-token probablemente es porque el usuario no esta confirmado

##Hacer request que requieren estar logueado
Para hacer cualquier request que requiere un usuario logueado debes mandar en el request los siguientes headers **access-token, client, uid**. Se debe estar pendiente del **access-token** porque al recibir la respuesta esta tendra el nuevo **access-token** a usar.