# Fresas Yummy · Cuentas

App para llevar las cuentas del negocio de fresas con crema: pegar la lista de pedidos de cada venta, marcar quién pagó o abonó, ver quién debe, estado financiero y exportar a Excel.

- **Web / app instalable:** se publica con GitHub Pages desde esta rama.
- **APK de Android:** lo compila GitHub Actions (`.github/workflows/apk.yml`) y queda en *Releases → apk-ultima*.
- **Datos:** Firebase (Auth con correo y contraseña + Firestore). Cada usuario solo puede leer y escribir `users/{su uid}/…`.

## Configuración
Pega la configuración web de tu proyecto Firebase en `firebase-config.js`.

Reglas de Firestore:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```
