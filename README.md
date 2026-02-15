# 🏡 InmoCloud - Gestión Inmobiliaria

Aplicación web para gestionar clientes inmobiliarios, agendar visitas y recibir recordatorios, con respaldo en Google Drive.

## 🌐 Demo en Vivo

**URL de la app:** `https://TU-USUARIO.github.io/inmocloud/`
*(Reemplaza TU-USUARIO con tu nombre de usuario de GitHub)*

## ✨ Características

- 📋 **Gestión de Clientes**: Registra nombre, teléfono, email, necesidades y ubicación
- 📅 **Agendamiento de Visitas**: Programa visitas con fecha, hora y detalles de la propiedad
- 🔔 **Recordatorios**: Notificaciones del navegador 1 hora antes de cada visita
- ☁️ **Respaldo en Google Drive**: Exporta e importa tus datos para sincronizar entre dispositivos
- 📱 **Optimizada para iPhone**: Diseño responsive, notificaciones nativas y compartir
- 💾 **Sin servidor**: Tus datos se guardan localmente en tu dispositivo
- 🔐 **Privacidad**: Solo tú tienes acceso a tu información

## 🚀 Cómo Usar

### Opción 1: Acceso Directo (Recomendado)

1. Ve a: `https://TU-USUARIO.github.io/inmocloud/`
2. Agrega a la pantalla de inicio de tu iPhone para usarla como app nativa
3. Empieza a registrar clientes y visitas

### Opción 2: Instalación Local

1. Descarga este repositorio
2. Abre `index.html` en tu navegador
3. ¡Listo para usar!

## 📱 Sincronización con Google Drive

### Desde tu iPhone:

1. **Exportar datos:**
   - Haz clic en "📤 Exportar a Drive"
   - Se descarga un archivo JSON
   - Ve a drive.google.com en Safari
   - Sube el archivo a una carpeta "InmoCloud"

2. **Importar datos:**
   - Descarga el archivo desde Google Drive
   - En la app, haz clic en "📥 Importar desde Drive"
   - Selecciona el archivo descargado

### Entre dispositivos:

```
iPhone → Exportar → Google Drive → Importar → Computadora
Computadora → Exportar → Google Drive → Importar → iPhone
```

## 🛠️ Instalación en GitHub Pages

### Paso 1: Crear el Repositorio

1. Ve a [github.com](https://github.com)
2. Haz clic en "New repository"
3. Nombre: `inmocloud` (o el que prefieras)
4. Descripción: "App de gestión inmobiliaria"
5. Selecciona "Public"
6. Haz clic en "Create repository"

### Paso 2: Subir los Archivos

**Opción A: Desde la web**

1. En tu repositorio, haz clic en "Add file" → "Upload files"
2. Arrastra `index.html` a la página
3. Haz clic en "Commit changes"

**Opción B: Desde la terminal**

```bash
# Clonar tu repositorio
git clone https://github.com/TU-USUARIO/inmocloud.git
cd inmocloud

# Copiar el archivo index.html al repositorio
# (pon el archivo index.html en esta carpeta)

# Subir los cambios
git add index.html
git commit -m "Agregar InmoCloud app"
git push origin main
```

### Paso 3: Activar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en "Settings"
3. En el menú lateral, haz clic en "Pages"
4. En "Source", selecciona "main" branch
5. Haz clic en "Save"
6. Espera 1-2 minutos
7. Tu app estará disponible en: `https://TU-USUARIO.github.io/inmocloud/`

## 📲 Agregar a Pantalla de Inicio (iPhone)

1. Abre la app en Safari
2. Toca el botón de compartir
3. Selecciona "Agregar a pantalla de inicio"
4. Nombra la app "InmoCloud"
5. Toca "Agregar"

¡Ahora tienes InmoCloud como una app nativa en tu iPhone!

## 💡 Consejos de Uso

### Mejores Prácticas:

- 📤 **Exporta regularmente**: Crea respaldos cada semana
- 📅 **Programa visitas con tiempo**: Las notificaciones se envían 1 hora antes
- 🔔 **Activa notificaciones**: Da permisos cuando la app lo solicite
- ☁️ **Organiza en Drive**: Crea una carpeta "InmoCloud Respaldos"

### Organización en Google Drive:

```
Mi Drive/
└── InmoCloud/
    ├── Respaldos/
    │   ├── 2026-02/
    │   │   ├── InmoCloud_Backup_2026-02-15.json
    │   │   └── InmoCloud_Backup_2026-02-22.json
    │   └── 2026-01/
    └── Documentos/
```

## 🔐 Seguridad y Privacidad

- ✅ **Datos locales**: Se guardan en tu dispositivo
- ✅ **Sin servidor**: No enviamos datos a ningún servidor
- ✅ **Tu Google Drive**: Los respaldos están en TU cuenta personal
- ✅ **Sin rastreo**: No recopilamos información de usuarios
- ✅ **Código abierto**: Puedes revisar todo el código

## 🆘 Resolución de Problemas

### No recibo notificaciones

- Ve a Configuración → Safari → Notificaciones
- Asegúrate de que estén activadas
- Prueba cerrando y abriendo Safari

### Los datos no se guardan

- Verifica que no estés en modo privado
- No borres los datos de navegación sin antes exportar
- Los datos se guardan automáticamente

### No puedo importar respaldo

- Asegúrate de que el archivo sea .json
- Verifica que no esté corrupto
- Descárgalo de nuevo desde Google Drive

### La app no carga

- Verifica tu conexión a internet (solo primera carga)
- Limpia la caché del navegador
- Prueba en modo incógnito

## 🔄 Actualizar la App

Si subes una nueva versión:

1. Reemplaza `index.html` en tu repositorio
2. Los cambios aparecerán en 1-2 minutos
3. Los usuarios pueden necesitar refrescar con Ctrl+F5 (Cmd+R en iPhone)
4. **Importante**: Exporta tus datos antes de actualizar

## 📋 Estructura de Datos

### Formato de Respaldo (.json):

```json
{
  "version": "1.0",
  "exportDate": "2026-02-15T10:30:00.000Z",
  "clients": [
    {
      "id": "1708000000000",
      "name": "María García",
      "phone": "+34 600 123 456",
      "email": "maria@email.com",
      "needs": "Piso 3 habitaciones",
      "location": "Barcelona - Gracia",
      "budget": "250.000€",
      "createdAt": "2026-02-15T10:00:00.000Z"
    }
  ],
  "visits": [
    {
      "id": "1708000100000",
      "clientId": "1708000000000",
      "dateTime": "2026-02-20T16:00",
      "address": "Calle Mayor 123",
      "propertyType": "piso",
      "notes": "Tercera planta",
      "createdAt": "2026-02-15T10:00:00.000Z",
      "notified": false
    }
  ],
  "stats": {
    "totalClients": 1,
    "totalVisits": 1,
    "upcomingVisits": 1
  }
}
```

## 🛡️ Licencia

MIT License - Uso libre para proyectos personales y comerciales

## 👨‍💻 Desarrollo

### Tecnologías:

- HTML5, CSS3, JavaScript (Vanilla)
- Google Fonts: Crimson Pro, Work Sans
- LocalStorage API
- Notifications API
- Web Share API

### Compatibilidad:

- ✅ iPhone Safari (iOS 14+)
- ✅ Chrome (Desktop y móvil)
- ✅ Firefox
- ✅ Edge

## 📞 Soporte

Si tienes problemas:

1. Revisa la sección de "Resolución de Problemas"
2. Exporta un respaldo de emergencia
3. Abre un issue en este repositorio
4. Verifica la [documentación de GitHub Pages](https://docs.github.com/en/pages)

## 🔮 Roadmap

Mejoras futuras planeadas:

- [ ] Sincronización automática con Google Drive API
- [ ] Integración nativa con Google Calendar
- [ ] Exportación a PDF de reportes
- [ ] Modo oscuro
- [ ] Búsqueda avanzada de clientes
- [ ] Estadísticas y gráficos
- [ ] Recordatorios personalizables
- [ ] Multi-idioma

## ⭐ Contribuir

¡Las contribuciones son bienvenidas!

1. Fork este repositorio
2. Crea una rama: `git checkout -b feature/nueva-funcionalidad`
3. Commit: `git commit -m 'Agregar nueva funcionalidad'`
4. Push: `git push origin feature/nueva-funcionalidad`
5. Abre un Pull Request

---

**Versión:** 1.0  
**Última actualización:** Febrero 2026  
**Desarrollado con ❤️ para agentes inmobiliarios**

🏡 **InmoCloud** - Tu gestión inmobiliaria, simplificada
