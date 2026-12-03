# API de productos mayorista (solo lectura, CON contraseña)

Precio **mayorista** y stock de **LA COSTA S.R.L.** y **ON BRAND&TRADE** únicamente. Productos con stock en alguna de las dos.

**URL:** `https://hyjshnfeioabpqqlvmmt.supabase.co`
**KEY:** `<la anon larga, eyJ...>` (va en los encabezados `apikey` y `Authorization: Bearer <KEY>`)
**Contraseña:** una contraseña propia de esta API (no es la del catálogo). Se entrega por canal aparte y va en el parámetro `pw`. Sin ella (o incorrecta) responde **HTTP 403** y `Contraseña incorrecta`.

Se llama con `POST` a `{URL}/rest/v1/rpc/<funcion>`, con body JSON y `Content-Type: application/json`.

> **La contraseña no debe llegar al navegador.** Llamar a la API desde una función de servidor (en Vercel: `api/` o route handler) y guardar la contraseña en una variable de entorno sin prefijo público (nada de `NEXT_PUBLIC_` ni `VITE_`). El navegador llama a esa función, no a Supabase.

## 1) `get_products_page_mayorista` — una página de productos

| Parámetro | Descripción |
|---|---|
| `pw` | **Obligatorio.** Contraseña |
| `p_page` | Número de página, desde 1 (default 1) |
| `p_size` | Productos por página (default 24, máximo 100) |
| `p_search` | Texto: busca por nombre, código, marca y subgrupo; ignora acentos y mayúsculas. Todas las palabras tienen que coincidir, pero cada una puede estar en cualquiera de esos cuatro campos. Ej.: `"sandalia klin"` encuentra la marca KLIN del subgrupo SANDALIA COMFORT aunque "sandalia" no esté en el nombre |
| `p_marca` | Filtro exacto por marca |
| `p_grupo` | Filtro exacto por grupo |
| `p_sucursales` | Opcional. Lista con una o las dos: `["LA COSTA S.R.L."]`, `["ON BRAND&TRADE"]`. Sin esto vienen las dos. Recalcula los stocks solo con esas |
| `p_excluir_subgrupos` | Lista de subgrupos a excluir. Los valores salen de `get_products_filters_mayorista` |
| `p_orden` | Orden de los resultados. `"vendidos"` (default): más vendidos primero. `"nuevos"`: `id` descendente (el `id` más alto es el ingreso más reciente). `"precio_asc"` / `"precio_desc"`: por `precioMayorista` (el precio normal, sin promo) de menor a mayor o de mayor a menor; desempate por `id` descendente; los productos con precio nulo o 0 van siempre al final. Cualquier otro valor se trata como `"vendidos"`. Se combina con todos los filtros y con la paginación |

Respuesta: `{ page, size, total, total_pages, updated_at, items: [...] }`. Orden por defecto: más vendidos primero (ver `p_orden`).

Cada item:

```
id, codFabrica, nmProduto, marca, grupo, subgrupo, colecao,
precioMayorista, precioMayoristaPromo, precioMayoristaPromoInicio,
precioMayoristaPromoValidade, totalStock,
colores: [ { color, imagen, imgId, imgV, totalStock,
             stock:  [ { sucursal, cantidad } ],
             talles: [ { talle, totalStock,
                         stock: [ { sucursal, cantidad } ] } ] } ]
```

- Todos los stocks (`totalStock` del producto, del color y del talle, y las listas `stock`) cuentan **solo** La Costa S.R.L. y On Brand & Trade.
- Los colores sin stock en esas sucursales no vienen. Los talles sí vienen todos, con `totalStock: 0` si no hay ahí.
- Las sucursales sin stock no aparecen en las listas `stock`.

## 2) `get_products_filters_mayorista` — valores para los filtros

Parámetro: `pw`. Respuesta: `{ marcas: [...], grupos: [...], subgrupos: [...], sucursales: [...] }`. Pedirla una sola vez por visita.

## Ejemplo (función de servidor en Vercel)

Archivo `api/productos.js` (o el equivalente de tu framework). Variables de entorno en Vercel: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `API_MAYORISTA_PW`.

```js
export default async function handler(req, res) {
  const { page = 1, q = "", marca = "" } = req.query;
  const r = await fetch(`${process.env.SUPABASE_URL}/rest/v1/rpc/get_products_page_mayorista`, {
    method: "POST",
    headers: {
      apikey: process.env.SUPABASE_ANON_KEY,
      Authorization: `Bearer ${process.env.SUPABASE_ANON_KEY}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({ pw: process.env.API_MAYORISTA_PW, p_page: Number(page), p_search: q, p_marca: marca })
  });
  res.setHeader("Cache-Control", "s-maxage=300, stale-while-revalidate=600");
  res.status(r.status).json(await r.json());
}
```

La página llama a `/api/productos?page=1&q=zapatilla`. Con `Cache-Control` Vercel reutiliza la respuesta unos minutos y se reducen las llamadas a Supabase.

## Ejemplo de llamada directa (solo para pruebas desde un servidor o la terminal)

```js
const URL = "https://hyjshnfeioabpqqlvmmt.supabase.co";
const KEY = "LA_CLAVE_ANON_LARGA"; // eyJ...
const PW  = "LA_CONTRASEÑA";       // nunca en código que llegue al navegador

async function rpc(fn, args = {}) {
  const r = await fetch(`${URL}/rest/v1/rpc/${fn}`, {
    method: "POST",
    headers: { apikey: KEY, Authorization: `Bearer ${KEY}`, "Content-Type": "application/json" },
    body: JSON.stringify(args)
  });
  if (r.status === 403) throw new Error("Contraseña incorrecta");
  return r.json();
}

const { items, total, total_pages } = await rpc("get_products_page_mayorista", {
  pw: PW, p_page: 1, p_size: 24, p_search: "zapatilla",
  p_sucursales: ["ON BRAND&TRADE"]
});

const { marcas, grupos, subgrupos, sucursales } = await rpc("get_products_filters_mayorista", { pw: PW });
```

## Precios y promos

- Precios en guaraníes, sin decimales. Mostrar con separador de miles (es-PY).
- La promo vale si `precioMayoristaPromo > 0` y hoy está entre `precioMayoristaPromoInicio` y `precioMayoristaPromoValidade`.
- Un inicio de `"1899-12-30"` o `null` significa "sin fecha de inicio".

## Imágenes

Están en Google Drive, no en Supabase:

```
https://lh3.googleusercontent.com/d/{imgId}=w{ancho}?v={imgV}
```

- Ancho sugerido: 400 para tarjeta, 1600 para ampliar.
- `imgId` puede venir vacío: producto sin foto.
- `imgV` es la versión de la foto; cambia cuando se reemplaza la imagen.

## Qué no incluye

- Precio minorista ni Mayorista 1.
- Stock de otras sucursales.
- EAN de cada talle ni fechas de última compra y venta.
- Productos de marcas excluidas en la configuración de la vista mayorista.

## Actualización y consumo

- Los datos se actualizan una vez por hora, con la sincronización del catálogo.
- Cada llamada es chica; pedir una página por vez, al navegar. No pedir todas las páginas de golpe.
