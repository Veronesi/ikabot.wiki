# Events

## Client

* ### LOGIN_WEMAIL
**Descripción:** Envía los datos para iniciar sesión 

**Response:**
```ts
{
    email:String,
    password:String
}
```

* ### SELECT_ACCOUNT
**Descripción:** Envía que cuenta utilizar 

**Response:**
```ts
{
    id:Number
}
```

## Server

* ### SERVER_STATUS
**Descripción:** Envía información acerca del servidor cuando un nuevo socket se conecta

**Response:**

```ts
{
    steep:Steep "Etapa que se encuentra en la autentificación" ['LOGIN'|'SELECT-ACCOUNT'|'LOGGED'],
    accounts:Array<Account> "Lista de las cuentas vinculadas a este correo"
}

Steep = {'LOGIN','SELECT-ACCOUNT','LOGGED'}
Account = {language:String, number:Number, id:Number, name:String}
```

**Triggers**: `connect`

* ### LOGIN_WEMAIL 
**Descripción:** Envía las cuentas asociadas a ese correo

**Response:**
```ts
{
    login:Boolean
    accounts:Array<Account> "Lista de las cuentas vinculadas a este correo"
}
```
**Triggers**: `LOGIN_WEMAIL`