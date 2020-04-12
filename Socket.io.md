# Events

## Client


## Server

### SERVER_STATUS
**Descripción:** Envía información acerca del servidor cuando un nuevo socket se conecta

**Response:**
```ts
{
    steep: Steep "Etapa que se encuentra en la autentificación" ['LOGIN'|'SELECT-ACCOUNT'|'LOGGED'],
    ?accounts: Array<Account> "Lista de las cuentas vinculadas a este correo"
}

Steep = {'LOGIN','SELECT-ACCOUNT','LOGGED'}
Account = {language:String, number:Number, id:Number, name:String}
```
**Trigger**: 'connect'
