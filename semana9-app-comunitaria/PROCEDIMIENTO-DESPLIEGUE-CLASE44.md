# Procedimiento de despliegue y operación básica

## 1. Objetivo
Explicar paso a paso cómo preparar, ejecutar y verificar la aplicación Node.js de la Semana 9.

## 2. Entorno de trabajo
- GitHub Codespaces
- Node.js
- npm
- Express
- dotenv
- PM2
- Git

## 3. Pasos previos
1. Asegúrate de tener acceso al repositorio.
2. Abre el proyecto en Codespaces.
3. Ingresa a la carpeta semana9-app-comunitaria.
4. Verifica que Node.js y npm estén disponibles.

## 4. Crear variables de entorno
Crea un archivo .env en tu entorno local. Usa solo valores de prueba o de desarrollo. No subas este archivo al repositorio.

Ejemplo:

PORT=3000
APP_NAME=App Comunitaria Semana 9
APP_ENV=development
REQUIRE_TELEGRAM=true

Si la aplicación necesita un token para Telegram, configúralo solo en tu entorno local y no lo compartas.

## 5. Instalar dependencias
npm install

Si estás creando el proyecto desde cero:
npm install express dotenv
npm install pm2 --save-dev

## 6. Ejecutar la aplicación
npm start

En otra terminal, verifica el estado:
curl http://localhost:3000/estado

## 7. Ejecutar con PM2
Iniciar:
npx pm2 start server.js --name app-semana9

Listar procesos:
npx pm2 list

Reiniciar:
npx pm2 restart app-semana9

Detener:
npx pm2 stop app-semana9

Revisar logs:
npx pm2 logs app-semana9 --lines 20

Eliminar el proceso al terminar:
npx pm2 delete app-semana9

## 8. Rutas de verificación
- /
- /saludo
- /estado
- /api/info
- /diagnostico

## 9. Archivos que no deben subirse
- .env
- *.env
- node_modules/
- uploads/*
- logs/*
- tmp/*

Para conservar carpetas vacías se puede usar .gitkeep.

## 10. Verificar antes de confirmar cambios
git status
git check-ignore -v .env
git check-ignore -v uploads/documento-prueba.txt
git check-ignore -v logs/app.log
git check-ignore -v tmp/temporal.txt

## 11. Guardar cambios en Git
git add .
git commit -m "Clase 44 documenta despliegue y protege archivos locales"
git push -u origin clase-44-documentacion-ia-gitignore

## 12. Recomendaciones de seguridad
- No publiques tokens ni credenciales.
- No subas archivos .env.
- No compartas logs ni archivos cargados por usuarios.
- Revisa cada comando antes de ejecutarlo.
- Evita mostrar capturas que incluyan datos sensibles.
