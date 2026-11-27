# ContactApp

Agenda de contactos hecha con **Angular y TypeScript**, conectada a una **API REST en .NET**. Proyecto de la Tecnicatura Universitaria en Programación.

## Funcionalidades
- Inicio de sesión con autenticación por token contra la API
- Rutas protegidas con guards (solo usuarios logueados / solo públicas)
- Lista de contactos, detalle, alta y edición
- Diseño responsive con SCSS

## Tecnologías
- **Frontend:** Angular, TypeScript, SCSS
- **Backend:** API REST en C# / .NET

## Estructura
```
src/app/
  pages/        login, lista de contactos, detalle, alta/edición
  components/   componentes reutilizables (ítem de contacto)
  services/     auth, contactos y usuarios (llamadas a la API)
  guards/       protección de rutas
  interfaces/   tipos de contacto, usuario y autenticación
  layouts/      layout para usuarios logueados
```

## Cómo correrlo
```bash
npm install
ng serve
```
Abrí http://localhost:4200

## Autor
Joaquín Rodríguez Gala · [LinkedIn](https://www.linkedin.com/in/joaqu%C3%ADn-rodr%C3%ADguez-gala-2022a0279/)
