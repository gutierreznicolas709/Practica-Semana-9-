modulo_04
Día 10
Clase Gabriel Rincón

Clase Gabriel Rincón
Requisitos de finalización
Clase 45
Consolidación de la doble evidencia, Git aplicado y cierre operativo
Módulo 4 · Semana 2 · Día 5 · Semana 9 del programa

Video de la clase
Observa cuidadosamente el video de la clase. En esta sesión cerrarás la Semana 9 integrando aplicación Node.js, evidencia técnica, bitácoras, checklists, seguridad operativa y práctica aplicada de Git con ramas, stash, merges y resolución de conflictos.


Objetivo de la clase
Integrar el funcionamiento técnico de la aplicación Node.js con prácticas básicas de seguridad, documentación operativa y control de versiones en Git, consolidando la evidencia final de la Semana 9.

Idea central:
Una aplicación funcional demuestra avance.
Una bitácora demuestra comprensión.
Un checklist demuestra cuidado.
Git demuestra trazabilidad.

¿Qué aprenderás?
Verificar que la aplicación Node.js se levanta correctamente.
Confirmar que al menos una ruta responde.
Revisar variables de entorno y archivos de configuración.
Explicar la función de .env, .gitignore y .gitkeep.
Completar bitácora de despliegue.
Completar checklist operativo.
Completar checklist de seguridad.
Crear ramas de trabajo en Git.
Modificar archivos en ramas separadas.
Comprender qué es un merge.
Diferenciar merge fast-forward y merge no-fast-forward.
Usar git stash para guardar cambios temporales.
Recuperar cambios con git stash pop.
Provocar y resolver un conflicto sencillo de Git.
Hacer commits claros.
Documentar la evidencia final de la Semana 9.
Advertencia importante de seguridad
En esta clase se trabaja con Git, evidencias, documentación y archivos del proyecto. Antes de hacer commit o entregar, debes revisar cuidadosamente que no estés subiendo información sensible.

No subas el archivo .env.
No subas tokens.
No subas contraseñas.
No subas logs locales con información sensible.
No subas archivos temporales.
No subas archivos cargados en pruebas dentro de uploads/.
No publiques capturas con credenciales visibles.
No uses datos personales reales.
Git ayuda a dejar trazabilidad, pero esa trazabilidad debe cuidarse para no publicar secretos.

Evidencia final de la Clase 45
La evidencia final de esta clase será una evidencia dual ampliada.

Debes entregar:
Aplicación Node.js levantada y verificada.
Bitácora de despliegue y operación.
Checklist operativo diligenciado.
Checklist de seguridad diligenciado.
Bitácora de práctica Git.
Commits de avance técnico.
Archivos principales
BITACORA-CIERRE-SEMANA9-CLASE45.md
CHECKLIST-OPERATIVO-SEMANA9-CLASE45.md
CHECKLIST-SEGURIDAD-SEMANA9-CLASE45.md
PRACTICA-GIT-CLASE45.md
README-clase45.md
server.js
PROCEDIMIENTO-DESPLIEGUE-CLASE44.md
Rama de trabajo
clase-45-cierre-git-integrador
Paso 1: Abrir Codespaces y entrar al proyecto
Abre el repositorio trabajado en la Clase 44 desde GitHub Codespaces.

Entra a la carpeta del proyecto:

cd semana9-app-comunitaria
Paso 2: Crear rama de cierre
Crea la rama de trabajo de la Clase 45:

git checkout -b clase-45-cierre-git-integrador
Esta rama servirá para consolidar la evidencia final de la Semana 9 y realizar la práctica integradora de Git.

Paso 3: Revisar archivos principales
Revisa los archivos del proyecto:

ls -la
Verifica que existan:

server.js
package.json
.gitignore
PROCEDIMIENTO-DESPLIEGUE-CLASE44.md
uploads/.gitkeep
logs/.gitkeep
tmp/.gitkeep
Paso 4: Verificar .gitignore
Ejecuta:

cat .gitignore
Debe incluir reglas como:

.env
*.env
node_modules/

uploads/*
!uploads/.gitkeep

logs/*
!logs/.gitkeep

tmp/*
!tmp/.gitkeep
Paso 5: Levantar y verificar la aplicación
Puedes levantar la aplicación con Node:

npm start
O con PM2:

npx pm2 start server.js --name app-semana9
En otra terminal, verifica las rutas:

curl http://localhost:3000/estado
curl http://localhost:3000/diagnostico
curl http://localhost:3000/api/info
Paso 6: Crear bitácora de cierre
Crea el archivo:

touch BITACORA-CIERRE-SEMANA9-CLASE45.md
Copia esta estructura:

# Bitácora de cierre - Semana 9 - Clase 45

## Datos generales

Nombre:
Fecha:
Entorno: GitHub Codespaces
Rama de trabajo: clase-45-cierre-git-integrador

## 1. Verificación de aplicación

Comando usado para levantar la aplicación:

Respuesta de /estado:

Respuesta de /diagnostico:

Respuesta de /api/info:

## 2. Variables de entorno

¿Qué variables se usaron?

¿Por qué .env no debe subirse?

## 3. Seguridad operativa

¿Qué medidas de seguridad se aplicaron durante la semana?

## 4. Diagnóstico

¿Qué error simulado se trabajó durante la semana?

¿Cómo se corrigió?

## 5. Documentación

¿Qué documento explica el procedimiento de despliegue?

## 6. Git

¿Qué aprendí sobre ramas?

¿Qué aprendí sobre stash?

¿Qué aprendí sobre merge fast-forward?

¿Qué aprendí sobre merge no-fast-forward?

¿Qué aprendí sobre conflictos?

## 7. Reflexión final

¿Qué fue lo más importante de la Semana 9?
Paso 7: Crear checklist operativo
Crea el archivo:

touch CHECKLIST-OPERATIVO-SEMANA9-CLASE45.md
Copia esta estructura:

# Checklist operativo - Semana 9

- [ ] Abrí Codespaces.
- [ ] Entré a `semana9-app-comunitaria`.
- [ ] Verifiqué `server.js`.
- [ ] Verifiqué `package.json`.
- [ ] Verifiqué `.gitignore`.
- [ ] Confirmé que `.env` no se sube.
- [ ] Instalé dependencias si era necesario.
- [ ] Levanté la aplicación.
- [ ] Verifiqué `/estado`.
- [ ] Verifiqué `/diagnostico`.
- [ ] Verifiqué `/api/info`.
- [ ] Revisé PM2 si apliqué la operación.
- [ ] Revisé logs si apliqué diagnóstico.
- [ ] Documenté la verificación.