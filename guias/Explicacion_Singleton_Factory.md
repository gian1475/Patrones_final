# Singleton y Factory: explicación paso a paso

Expone: **Gianfranco**

1. [Singleton: `RegistroPedidos`](#singleton-registropedidos)
2. [Factory: `BebidaFactory` y `ExtraFactory`](#factory-bebidafactory-y-extrafactory)

---

# Singleton: RegistroPedidos

Archivo: [`CafeUTP/src/main/java/cafeteria/creacional/RegistroPedidos.java`](../CafeUTP/src/main/java/cafeteria/creacional/RegistroPedidos.java)

Se explica de arriba hacia abajo en tres partes: los atributos, las dos piezas que lo hacen Singleton y los métodos que usa el resto del programa.

**Para abrir:**
> "RegistroPedidos es el patrón Singleton: el único registro de pedidos de toda la cafetería. El cajero, la tabla y el reporte del dueño consultan el mismo objeto. Si hubiera dos registros, las ventas no cuadrarían."

---

## Parte 1: Los atributos (líneas 15 a 17)

| Línea | Código | Qué decir |
|---|---|---|
| 15 | `private static RegistroPedidos instancia;` | "Aquí se guarda **la única instancia**. Es `static`, así que pertenece a la clase y no a un objeto. Empieza vacía (`null`)." |
| 16 | `List<Pedido> pedidos` | "La lista con todos los pedidos." |
| 17 | `PedidoDAO dao` | "El DAO es la clase que habla con la base de datos. El registro la usa para guardar y cargar pedidos." |

## Parte 2: Lo que lo hace Singleton

### Constructor privado (línea 19)

```java
private RegistroPedidos() {
    pedidos.addAll(dao.cargarTodos());
}
```

> "El constructor es **privado**, así que nadie puede hacer `new RegistroPedidos()` desde afuera. Lo único que hace es cargar los pedidos que ya están guardados en la base, para que al abrir el programa aparezcan los de antes."

### `getInstancia()` (línea 23)

```java
public static synchronized RegistroPedidos getInstancia() {
    if (instancia == null) instancia = new RegistroPedidos();
    return instancia;
}
```

> "Es la **única puerta de entrada**. La primera vez, `instancia` está vacía y crea el registro. Las siguientes veces devuelve el mismo objeto. Es `static` para poder llamarlo sin tener un objeto, y es `synchronized` para que dos hilos no creen dos registros al mismo tiempo."

**Mostrar dónde se usa:**

- `CafeteriaFacade.java`, línea 28: `RegistroPedidos.getInstancia()`
- `ReporteVentas.java`, línea 18: `RegistroPedidos.getInstancia()`

> "Los dos llaman a `getInstancia()` y reciben el mismo registro. Por eso el reporte del dueño cuadra con lo que registró el cajero."

## Parte 3: Los métodos de trabajo

### `registrar(Pedido p)` (línea 28): el más importante

```java
int id = dao.guardar(p);
p.setId(id > 0 ? id : siguienteNumero());
pedidos.add(p);
```

> "Primero le pide al DAO que guarde el pedido en la base, y la base le devuelve el número del pedido. Si no hay internet, el DAO devuelve -1, y entonces el número se calcula con `siguienteNumero()`. Al final agrega el pedido a la lista. El número se asigna **solo aquí**, cuando el pedido ya está pagado. Así, si un pago se rechaza, la numeración no salta."

### `siguienteNumero()` (línea 35): privado

> "Es el plan B sin base de datos: toma el número del último pedido y le suma 1. Si no hay pedidos, empieza en 1."

### `getPedidos()` (línea 39)

> "Devuelve la lista, pero de **solo lectura** (`unmodifiableList`). Los demás pueden ver los pedidos, pero no borrarlos ni meter pedidos por fuera. Así el único que agrega es `registrar()`."

### `buscar(int id)` (línea 41)

> "Busca un pedido por su número. Lo usa la fachada al avanzar el estado de un pedido."

### `getUltimo()` (línea 46)

> "Devuelve el último pedido. Lo usa el botón Repetir último, que lo clona con el patrón Prototype."

### `getTotalVentas()` (línea 50)

> "Suma el total de todos los pedidos. Lo usa el reporte del dueño, el que está protegido por el Proxy."

---

**Para cerrar:**
> "En resumen: constructor privado, instancia estática y `getInstancia()`. Así todo el sistema comparte un solo registro, y ese registro es el único que guarda los pedidos en la base de datos."

## Preguntas que puede hacer el profe

- **"¿Por qué `synchronized`?"**
  Si dos hilos llamaran a `getInstancia()` al mismo tiempo, los dos podrían ver `null` y crear dos registros. `synchronized` lo evita.
- **"¿Por qué el número lo da la base y no un contador?"**
  Para que no se repita aunque se cierre y se vuelva a abrir el programa. La base lleva la cuenta con `SERIAL`.
- **"¿Qué pasa sin internet?"**
  El DAO devuelve -1 y el registro sigue funcionando en memoria con `siguienteNumero()`.

---

# Factory: BebidaFactory y ExtraFactory

Archivos:

- [`CafeUTP/src/main/java/cafeteria/creacional/BebidaFactory.java`](../CafeUTP/src/main/java/cafeteria/creacional/BebidaFactory.java)
- [`CafeUTP/src/main/java/cafeteria/creacional/ExtraFactory.java`](../CafeUTP/src/main/java/cafeteria/creacional/ExtraFactory.java)

**Para abrir:**
> "Factory centraliza la creación de objetos en un solo lugar. En todo el programa nadie hace `new Cafe()` ni `new ConLeche()`: se le pide a la fábrica. Tenemos dos fábricas: una para las bebidas y otra para los extras."

---

## Parte 1: BebidaFactory (crea la bebida base)

```java
public static Bebida crear(int tipo) {
    switch (tipo) {
        case 1: return new Cafe();
        case 2: return new Te();
        case 3: return new Jugo();
        default: throw new IllegalArgumentException("Bebida no valida: " + tipo);
    }
}
```

| Línea | Qué decir |
|---|---|
| 10 `public static Bebida crear(int tipo)` | "Recibe un código y **devuelve una `Bebida`**, que es la interfaz, no la clase concreta. Quien la llama no sabe si recibió un `Cafe`, un `Te` o un `Jugo`; solo sabe que es una bebida con descripción y precio. Es `static` para usarla sin crear la fábrica." |
| 12 a 14 `case 1, 2, 3` | "Aquí, y **solo aquí**, se decide qué clase crear: 1 es café, 2 es té, 3 es jugo. Los códigos coinciden con el orden del combo del formulario y con el `id_bebida` de la base de datos." |
| 15 `default: throw ...` | "Si llega un código que no existe, lanza un error en vez de devolver algo vacío. Así un error no pasa desapercibido." |

**Las piezas del patrón:**

- **Producto:** la interfaz `Bebida` (`getDescripcion()` y `getPrecio()`).
- **Productos concretos:** `Cafe` (S/ 5.00), `Te` (S/ 4.00) y `Jugo` (S/ 7.00).
- **Fábrica:** `BebidaFactory`.

## Parte 2: ExtraFactory (pone los extras)

```java
public static Bebida agregar(Bebida bebida, int extra) {
    switch (extra) {
        case 1: return new ConLeche(bebida);
        case 2: return new ConCrema(bebida);
        case 3: return new ConCanela(bebida);
        default: throw new IllegalArgumentException("Extra no valido: " + extra);
    }
}
```

> "Funciona igual, pero para los extras. Recibe la bebida y el código del extra, y devuelve la bebida **envuelta** en el decorador que corresponde: 1 es leche, 2 crema, 3 canela. Aquí Factory trabaja junto con Decorator: la fábrica decide **qué** extra crear y el decorador se encarga de **sumar** el precio y el nombre."

> "La agregamos cuando pusimos la base de datos. Antes los extras solo se creaban en la fachada, pero ahora el DAO también tiene que rearmar las bebidas al cargarlas de la base. Para no repetir el mismo `switch` en dos lugares, lo pusimos en una sola fábrica."

## Parte 3: Dónde se usa (mostrar con Ctrl+clic)

**1. En la fachada**, cuando el cajero agrega una bebida (`CafeteriaFacade.java`, líneas 59 a 63):

```java
// Aca se usa el patron FACTORY: crea la bebida base sin hacer new Cafe()
Bebida bebida = BebidaFactory.crear(tipo);
// Aca se usa el patron DECORATOR: cada extra envuelve a la bebida anterior
for (int extra : extras) bebida = ExtraFactory.agregar(bebida, extra);
```

> "Ejemplo: café con leche y crema. `crear(1)` da un `Cafe` de S/ 5.00. `agregar(..., 1)` lo envuelve en `ConLeche`, que sube a S/ 6.00. `agregar(..., 2)` lo envuelve en `ConCrema`, que sube a S/ 7.50. Al final queda la descripción 'Cafe + leche + crema'."

**2. En el DAO**, cuando se cargan los pedidos de la base (`PedidoDAO.java`, líneas 182 y 183):

> "La base guarda solo los códigos (`id_bebida` e `id_extra`). Al abrir el programa, el DAO usa las mismas dos fábricas para volver a armar cada bebida con sus extras. Así la base de datos y la ventana crean las bebidas exactamente igual."

---

**Para cerrar:**
> "Gracias a Factory, si mañana agregamos una bebida nueva, por ejemplo chocolate, solo se crea la clase `Chocolate` y se agrega un `case 4` en `BebidaFactory`. La fachada, la ventana y el DAO no se tocan, porque ninguno sabe qué clases concretas existen."

## Preguntas que puede hacer el profe

- **"¿Por qué no hacer `new Cafe()` directamente?"**
  Porque entonces la ventana, la fachada y el DAO dependerían de cada clase concreta, y cada bebida nueva obligaría a cambiar los tres. Con la fábrica, el cambio es en un solo lugar.
- **"¿Es Factory Method o Abstract Factory?"**
  Es una **fábrica simple** (*Simple Factory*): un método estático que decide qué clase crear según un código. No usamos subclases de fábrica (eso sería Factory Method) ni familias de productos (eso sería Abstract Factory), porque con tres bebidas no hacía falta.
- **"¿Por qué devuelve `Bebida` y no `Cafe`?"**
  Para que quien la usa dependa de la interfaz y no de la clase concreta (inversión de dependencias de SOLID). Además, un `ConLeche` también es una `Bebida`, y por eso los decoradores se pueden encadenar.
- **"¿Qué pasa si llega un código inválido?"**
  Lanza `IllegalArgumentException`. En la ventana no puede pasar, porque el combo solo tiene las tres opciones.
