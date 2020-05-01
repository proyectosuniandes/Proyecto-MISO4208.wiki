# Mantisbt

Inicialmente se penso en implementar Faker pero finalmente para la generación de datos se uso Mockaroo, se generaron 1000 registros para 4 esquemas y los tipos de datos mostrados a continuación:

## Login
![Screenshot from 2020-05-01 16-59-32](https://user-images.githubusercontent.com/60331068/80845674-97d48580-8bcf-11ea-901c-f2ada06ac23b.png)

## User
![Screenshot from 2020-05-01 17-17-58](https://user-images.githubusercontent.com/60331068/80845736-c18dac80-8bcf-11ea-8247-361cbd92fbda.png)

## Project
![Screenshot from 2020-05-01 17-19-11](https://user-images.githubusercontent.com/60331068/80845778-e5e98900-8bcf-11ea-8fe9-5442f6a97447.png)

## Issue
![Screenshot from 2020-05-01 17-20-02](https://user-images.githubusercontent.com/60331068/80845810-044f8480-8bd0-11ea-8561-083a2ab3e7a5.png)

## Ejemplo datos Generados
![Screenshot from 2020-05-01 17-31-27](https://user-images.githubusercontent.com/60331068/80846378-9dcb6600-8bd1-11ea-87e8-91bc971debbc.png)

### Implementación

Se uso el JSON descargado de Mockaroo como set de datos en Cypress usando la función fixtures que tiene Cypress para el cargue de los datos. Adicionalmente se realizó una función para obtener un dato aleatorio de acuerdo al valor de entrada, si el valor se encuentra con el formato random:<tipo_dato> entonces, la función genera un valor aleatorio del tipo de dato de acuerdo al set de datos generados en Mockaroo.

```
var data_mock;
const RANDOM_COUNT = 1000
const SEP_RANDOM = ":"
const RANDOM = "random" + SEP_RANDOM

beforeEach(() => {
  cy.fixture("login.json").then((data) => {
    data_mock = data
  });
})

function getValue(value) {
  if (value.startsWith(RANDOM)) {
    let res = value.split(SEP_RANDOM);
    let indice = Math.floor(Math.random() * 1000);
    return data_mock[indice][res[1]];
  } else {
    return value;
  }
}

cy.get('.login-container').find('input[name="password"]').click().type(getValue("random:password"))
```

# Calendula

Se crea un esquema en Mockaroo y su Respectiva API para la generación de datos de registro en Calendula

## Registro






