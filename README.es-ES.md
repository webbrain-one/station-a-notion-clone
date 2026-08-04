

## 🚀 Demo en vivo:

Solo para fines de prueba.
[station-proto.netlify.app](https://station-proto.netlify.app)

## 📦 Stack Tecnológico

#### Frontend

- [NextJS](https://supabase.com)
- [TailwindCSS](https://tailwindcss.com/)
- [Shadcn/ui](https://ui.shadcn.com/)
- [Zustand](https://github.com/pmndrs/zustand)
- [Zod](https://github.com/colinhacks/zod)
- [Emoji Mart](https://github.com/missive/emoji-mart)
- etc., en el archivo package.json

#### Backend

- [Supabase](https://nextjs.org)

## 🎯 Características

- Autenticación de usuario ✅
- Diseño adaptable a móviles ✅
- Modo oscuro y claro ✅
- Búsqueda y papelera ✅
- Barra lateral expandible ✅
- Barra lateral en tiempo real ✅
- Editor de bloques ✅
- Editor en tiempo real ⏳
- Publicable ⏳

## Instalación

Para clonar y ejecutar esta aplicación de forma local, necesitarás tener Git, Docker y Node.js instalados en tu computadora.

### Ejecutar Supabase localmente

Inicia el contenedor de Supabase en tu máquina local para obtener tu clave anon y la URL para fines de desarrollo local.

```bash
pnpm dlx supabase start
# or
npx supabase start
```

Consulta la [documentación de la CLI de Supabase](https://supabase.com/docs/guides/cli) para obtener más instrucciones.

### Ejecutar el proyecto localmente

1. Clona el proyecto

```bash
git clone git@github.com:fsaythanry/station-a-notion-clone.git
cd station-a-notion-clone
```

2. Crea un archivo `.env.local` en el directorio raíz

```bash

NEXT_PUBLIC_SUPABASE_URL=<your supabase url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<your supabase anon key>

NEXT_PUBLIC_APP_URL=http://localhost:3000
```

2. Instala las dependencias de la aplicación:

```bash
pnpm install
# or
npm install
# or
yarn
# or
```

2. Ejecuta la aplicación:

```bash
pnpm dev
# or
npm run dev
# or
yarn dev
# or
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador para ver el resultado.

## Licencia

Distribuido bajo la licencia MIT. Consulta el archivo LICENSE para obtener más información.
