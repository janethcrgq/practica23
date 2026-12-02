# Práctica 23

## Ejercicio 1

**¿Qué diferencia hay entre un signal y un Observable?**

Un signal siempre tiene un valor y lo lees cuando quieras. Un Observable manda valores con el tiempo y solo funciona si te suscribes.

## Ejercicio 2

**¿Qué problema evita switchMap y qué pasaría con mergeMap?**

switchMap cancela la búsqueda anterior cuando llega una nueva. Con mergeMap todas siguen vivas y una respuesta vieja podría llegar al final y mostrar resultados equivocados.

**¿Qué pasa si se quita catchError y la API se apaga?**

El error rompe el tubo y el buscador deja de funcionar hasta recargar la página.



# Práctica 22

## Ejercicio 1

**Si el formulario ya valida, ¿por qué también valida el servidor?**

Porque la validación del formulario se puede brincar, por ejemplo desde Postman. El servidor es el que guarda en la base de datos.

**¿Por qué httpResource para leer y HttpClient para crear, editar y eliminar?**

httpResource pide los datos solo al cargar. Crear, editar y eliminar pasan cuando el usuario da clic, y con HttpClient decides cuándo mandarlos.

**¿Qué pasa si se olvida el subscribe()?**

La petición nunca se manda.

## Ejercicio 2

**¿A qué pieza de React corresponden las rutas hijas (children), el interceptor y el guardia?**

Las rutas hijas al Layout con `<Outlet />`, el interceptor al interceptor de Axios y el guardia a una ruta protegida.

**¿Cuándo se ejecuta el guardia y por qué salir() tiene que navegar al login?**

Cuando intentas entrar a una ruta. Si salir() solo borrara la sesión te quedarías en la misma página, por eso manda al login.

## Ejercicio 3

**¿Cómo decide un mismo formulario, con dos rutas, si manda POST o PATCH?**

Con el id: si la URL trae id manda PATCH, si no manda POST.

**¿Por qué el estado del formulario no se puede observar con un computed()?**

Porque computed() solo se entera de cambios en signals, y el formulario reactivo usa Observables.

**¿Qué diferencia hay entre canActivate y canDeactivate, y qué casos no cubre la guarda de salida?**

canActivate revisa antes de entrar y canDeactivate antes de salir. La guarda no cubre cerrar la pestaña, recargar o escribir otra URL.



# Práctica 21

## Ejercicio 1

**¿Qué pieza de React Router corresponde a router-outlet, a routerLink y a routerLinkActive?**

`<Outlet />`, `<Link>` y `<NavLink>`.

**¿Por qué la ruta comodín (\*\*) va al final y la ruta vacía necesita pathMatch: 'full'?**

Porque \*\* atrapa todo y taparía a las demás rutas. Y sin 'full', la ruta vacía coincidiría con cualquier URL.

## Ejercicio 2

**¿Dónde vive el valor de un campo en un formulario reactivo y en qué se diferencia del useState de React?**

En el FormControl. No hay que actualizarlo a mano como con useState.

**¿Qué regresa un validador propio cuando el valor es válido y cuando no, y cómo se relaciona con hasError?**

Regresa null si es válido y un objeto con el error si no. hasError busca ese error.



# Práctica 20

## Ejercicio 1

¿Qué diferencia hay entre un signal y un computed, y cuál se parece a useState y cuál a useMemo?

Un signal guarda un valor que nosotros cambiamos, por ejemplo la categoría. Un computed se calcula solo a partir de otros signals y no se puede cambiar a mano, por ejemplo las clases visibles. El signal se parece a useState y el computed se parece a useMemo.

## Ejercicio 2

¿Qué pasa si el filtro hace new Catalogo() en lugar de inject(Catalogo)?

Con new Catalogo() el filtro crea su propia copia del servicio, separada de la del tablero. Entonces, al elegir una categoría, solo cambia en la copia del filtro y el tablero no se filtra. Con inject(Catalogo) los dos usan el mismo servicio y comparten los datos.



# Práctica 19

## Ejercicio 1
**¿Qué archivo de Angular hace el papel de `main.tsx`, de `App.tsx` y de `vite.config.ts`?**

En Angular, el papel de `main.tsx` lo hace `src/main.ts`, porque ahí es donde arranca la aplicación. El de `App.tsx` lo hace `src/app/app.ts`, que es el componente principal y tiene su HTML en `app.html`. Y el de `vite.config.ts` lo hace `angular.json`, que es donde se configura cómo se construye y se corre el proyecto.

## Ejercicio 2

**¿Por qué `clase()` lleva paréntesis?**

Porque `clase` es un signal, y para leer el valor de un signal hay que llamarlo como función.

**¿Para qué sirve `track`?**

Sirve para que Angular identifique cada elemento de la lista (con el `id`). Así, cuando la lista cambia, solo actualiza lo que cambió y no vuelve a crear todo. Es como el `key` de React.
