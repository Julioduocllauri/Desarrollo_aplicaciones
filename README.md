# QueLeCompro - E-Commerce App

## 📱 Descripción
Aplicación Android nativa en **Kotlin** que integra:
- ✅ Interfaz completa con Jetpack Compose
- ✅ Login y Registro de usuarios
- ✅ Catálogo de productos
- ✅ Carrito de compras
- ✅ Consumo de API externa (JSONPlaceholder)
- ✅ Tests unitarios >80% coverage
- ✅ APK firmado

---

## 👥 Integrantes
- **Nombre**: [Completa tu nombre]
- **Correo**: [Tu correo]
- **GitHub**: [Tu usuario]

---

## 🎯 Funcionalidades Principales

### 1. **Autenticación**
- Registro de nuevos usuarios
- Login con correo y contraseña
- Persistencia de sesión

### 2. **Productos**
- Listado de todos los productos
- Detalle del producto
- Filtrado por categoría
- Búsqueda

### 3. **Carrito**
- Agregar/eliminar productos
- Actualizar cantidades
- Cálculo automático de total
- Vaciar carrito

### 4. **API Externa**
- Consumo de JSONPlaceholder
- Posts mostrados como reseñas de productos
- Comentarios descargables

---

## 🔌 Endpoints Utilizados

### **Backend Local (http://10.0.2.2:8080)**

#### Productos
```
GET  /api/v1/productos          → Obtener todos
GET  /api/v1/productos/{id}     → Obtener por ID
```

#### Usuarios
```
POST /api/v1/usuarios           → Registrar usuario
GET  /api/v1/usuarios/{id}      → Obtener usuario
```

### **API Externa (JSONPlaceholder)**
```
GET http://jsonplaceholder.typicode.com/posts          → Posts (reseñas)
GET http://jsonplaceholder.typicode.com/posts/{id}     → Post específico
GET http://jsonplaceholder.typicode.com/posts/{id}/comments → Comentarios
```

---

## 🛠 Tecnologías Usadas

### **Android**
- Kotlin 1.8+
- Jetpack Compose (UI)
- ViewModel + LiveData/StateFlow
- Retrofit (HTTP)
- MockK (Tests)
- JUnit 5

### **Backend**
- Spring Boot 3.5.7
- Java 21
- PostgreSQL
- Spring Data JPA

---

## 📋 Pasos para Ejecutar

### **Requisitos**
- Android Studio Giraffe o superior
- JDK 11+
- Emulador Android o dispositivo físico

### **1. Clonar el repositorio**
```bash
git clone https://github.com/[tu-usuario]/queledoy-app.git
cd queledoy-app
```

### **2. Backend**
```bash
cd Trabajo_fullstack/backend-main
mvn clean install
mvn spring-boot:run
# Servidor estará en http://localhost:8080
```

### **3. App Android**
```bash
# En Android Studio
1. Open MyApplication/
2. Sync Gradle
3. Run en emulador/dispositivo
# Cambiar URL si no es emulador: RetrofitInstance.kt
```

### **4. Generar APK Firmado**

#### Crear keystore (una sola vez)
```bash
keytool -genkey -v -keystore release.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias queledoy_key
```

#### Firmar el APK
```bash
./gradlew assembleRelease -Pandroid.injected.signing.store.file=release.jks \
  -Pandroid.injected.signing.store.password=tu_password \
  -Pandroid.injected.signing.key.alias=queledoy_key \
  -Pandroid.injected.signing.key.password=tu_password
```

El APK se encuentra en: `app/build/outputs/apk/release/app-release.apk`

---

## 🧪 Tests Unitarios

### Cobertura >80%

```bash
# Ejecutar tests
./gradlew test

# Con reporte de cobertura
./gradlew test jacocoTestReport
```

### Tests Implementados
- ✅ **ProductoViewModelTest**: CRUD productos
- ✅ **UsuarioViewModelTest**: Registro/Login
- ✅ **CarritoViewModelTest**: Operaciones carrito
- ✅ **Repository Tests**: Mockk + JUnit5

---

## 📁 Estructura del Proyecto

```
MyApplication/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/myapplication/
│   │   │   │   ├── data/
│   │   │   │   │   ├── model/          (Usuario, Producto, Carrito...)
│   │   │   │   │   └── remote/         (RetrofitInstance, ApiBackend...)
│   │   │   │   ├── repository/         (ProductoRepository, UsuarioRepository...)
│   │   │   │   ├── viewmodel/          (ProductoViewModel, CarritoViewModel...)
│   │   │   │   ├── ui/
│   │   │   │   │   ├── screens/        (ProductosScreen, CarritoScreen...)
│   │   │   │   │   └── theme/
│   │   │   │   └── MainActivity.kt
│   │   │   └── res/
│   │   └── test/
│   │       └── java/
│   │           └── ProductoViewModelTest.kt
│   └── build.gradle.kts
└── settings.gradle.kts
```

---

## 🔐 Configuración de Seguridad

### Keystore
- **Archivo**: `release.jks`
- **Alias**: `queledoy_key`
- **Algoritmo**: RSA 2048
- **Validez**: 10 años

### Variables de Entorno (Desarrollo)
```properties
BACKEND_URL=http://10.0.2.2:8080/
EXTERNAL_API=http://jsonplaceholder.typicode.com/
```

---

## 📸 Capturas del APK Firmado

[Insertar capturas aquí]

---

## 🚀 Próximas Mejoras

- [ ] Paginación en productos
- [ ] Filtros avanzados
- [ ] Notificaciones Push
- [ ] Soporte Offline (Room DB completo)
- [ ] Payment Gateway (Stripe/Mercado Pago)

---

## 📞 Contacto

- **GitHub**: [tu-usuario]
- **Email**: [tu-email@example.com]
- **Trello**: [enlace a tu board]

---

## 📄 Licencia
Proyecto educativo - 2024

