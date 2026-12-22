# Hippie & Chic: catálogo online con pedidos por WhatsApp

Catálogo web para una boutique de ropa de Córdoba, Argentina. Las clientas eligen productos, arman el carrito y confirman; el pedido queda guardado en la base y se abre WhatsApp con el mensaje ya escrito.

**Demo:** https://by-hippiechic.vercel.app
**Estado:** proyecto personal, todavía sin uso comercial.

## Qué hace

**Tienda**
- Catálogo por categorías, con filtro por talle, orden y buscador
- Variantes de talle y color con control de stock
- Carrito que se mantiene al recargar la página
- Pedido guardado en Postgres y enviado por WhatsApp

**Panel de administración**
- Alta y edición de productos, categorías e imágenes de portada
- Gestión de pedidos
- Métricas con datos reales

## Stack

Next.js 16 (App Router, JavaScript) · React 19 · Tailwind CSS 4 · Supabase (Postgres, Auth y Storage) · Zustand · Embla Carousel · Vercel

## Decisiones técnicas

- **Row Level Security:** el catálogo es de lectura pública y todo lo que no tiene una política queda bloqueado.
- **Sesión validada en cada Server Action:** son endpoints propios, así que no alcanza con proteger la página que las llama.
- **Precio histórico:** cada ítem guarda el precio del momento de la compra, no el actual.
- **Sin pago online:** la dueña confirma cada pedido por WhatsApp.

El detalle de cada etapa está en [PROGRESS.md](PROGRESS.md).

## Correrlo en local

```bash
npm install
cp .env.local.example .env.local   # completar con los datos de Supabase
npm run dev
```

Las migraciones de la base están en `supabase/migrations`.

---

Desarrollado por [Ramiro Pogulanik](https://github.com/ramiropogulanik2), con Claude Code como herramienta de desarrollo.
