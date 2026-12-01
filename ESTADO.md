# ESTADO — french-fashion-ecommerce-4g006

_Actualizado: 30 nov 2026, 19:00 CDMX (UTC-6), por el Curador de Ramas (Ignacio Fuentes). Rama integradora `curaduria/integracion-30nov`._

## Qué es
Responsive HTML + Tailwind CSS e-commerce prototype for 4Geeks Academy

## Cómo arrancarlo
abrir `index.html` en el navegador (sitio estático)

## SHA de main previsto
- main antes del integrador: `a85124ed30a329c76878df2435af2e2ff98b54f2`
- punta del integrador sin este archivo: `a85124ed30a329c76878df2435af2e2ff98b54f2`
- Al fusionar el PR integrador, main queda con el contenido de esta rama (el SHA final lo da el merge de Dominick).

## Qué entra a main con este integrador
- Solo este ESTADO.md.

## PRs y ramas que siguen vivos y por qué
- Ningún PR abierto se conserva.
- rama `feature/cart`: 4Geeks: rama citada por el LMS/TRACKER
- rama `feature/catalog`: 4Geeks: rama citada por el LMS/TRACKER
- rama `feature/checkout`: 4Geeks: rama citada por el LMS/TRACKER
- rama `feature/product`: 4Geeks: rama citada por el LMS/TRACKER

## Pendiente de la decisión de Miguel (después de fusionar)
- borrar 1 ramas ya contenidas (cada una con tag `archivo/…-30nov`); lista en prs_30nov.csv / ramas_30nov.csv de la curaduría

## Qué secretos no van en el repo
- Claves de API (OpenAI, Anthropic, ElevenLabs, Google, etc.), tokens de GitHub y contraseñas: solo en variables de entorno o en el gestor de secretos.
- Archivos `.env` reales, correos personales, IDs de voz y audios de voces: fuera del repo.
- Si hace falta un ejemplo, `.env.example` con nombres de variables y sin valores.

## Dónde se retoma
- Dominick revisa y fusiona el PR integrador (sin force push).
- Después, con el sí de Miguel, se cierran/borran los elementos marcados; los que siguen vivos esperan lo indicado arriba.
