# README — Diseño Adaptativo vs Responsivo

## Consignas

### Parte 1 — Diseño **Adaptativo**

* Al agrandar/achicar la ventana, el estilo cambia por **rangos** (móvil, tablet, desktop, desktop grande).
* Agregá el **breakpoint ≥1200px** con **fondo violeta** y **fuente 28px**.

**Código a usar (adaptativo con el nuevo breakpoint):**

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Ejemplo Adaptativo</title>
<style>
  body { margin: 0; font-family: sans-serif; }
  .caja { background: lightblue; padding: 20px; }

  @media (max-width: 480px) {
    .caja { background: lightgreen; font-size: 14px; }
  }
  @media (min-width: 481px) and (max-width: 768px) {
    .caja { background: lightcoral; font-size: 18px; }
  }

  @media (min-width: 769px) {
    .caja { background: lightblue; font-size: 22px; }
  }

  @media (min-width: 1200px) {
    .caja { background: violet; font-size: 28px; }
  }
</style>
</head>
<body>
  <div class="caja">Este es un diseño adaptativo</div>
</body>
</html>
```

---

### Parte 2 — Diseño **Responsivo**

* El tamaño del texto **fluye** con el ancho (sin “saltos”).
* Agregá **3 cajas más** (total 4).
* Con **Flexbox**: en **celular** se apilan; en **desktop** van en **fila**.

**Código a usar (responsivo con 4 cajas y flexbox):**

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Ejemplo Responsivo</title>
<style>
  body { margin: 0; font-family: sans-serif; }

  .contenedor {
    display: flex;
    flex-direction: column;
    gap: 16px;
    padding: 16px;
  }

  .caja {
    background: lightseagreen;
    padding: 5%;
    font-size: 2vw; 
    border-radius: 8px;
  }

  @media (min-width: 769px) {
    .contenedor { flex-direction: row; }
    .caja { flex: 1; }
  }
</style>
</head>
<body>
  <div class="contenedor">
    <div class="caja">Este es un diseño responsivo</div>
    <div class="caja">Caja 2: el tamaño fluye</div>
    <div class="caja">Caja 3: sin saltos</div>
    <div class="caja">Caja 4: columna en móvil, fila en desktop</div>
  </div>
</body>
</html>
```

---

## Reflexión personal

Al probar los dos enfoques, el **adaptativo** cambia por “cortes” de tamaño: cuando paso cierto ancho, el estilo salta a otra versión. Eso me da **más control** para cada rango (móvil, tablet, desktop), pero los cambios se sienten **bruscos**. En cambio, el **responsivo** hace que el texto y los bloques se ajusten **de forma continua**, lo que se ve **más natural** al navegar.

El adaptativo me sirve cuando quiero **diseños distintos** según el dispositivo (por ejemplo, un menú diferente o una grilla que cambia mucho). El responsivo lo usaría en páginas con **texto e imágenes** donde solo necesito que todo **se acomode suave** sin rearmar el layout completo. En la práctica, me gusta **mezclar**: base responsiva para la fluidez y **algunos breakpoints** adaptativos solo cuando hace falta ajustar algo puntual. Esta combinación me da una buena **experiencia** sin perder **claridad** en cada tamaño de pantalla.
