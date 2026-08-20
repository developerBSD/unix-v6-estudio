# analisis-01.md
# Vista Estratégica de Sistemas Operativos

## 1. FÍSICO
(Cómo interactúa el OS con el hardware)

| Área | FreeBSD | Linux | macOS | Windows NT | TempleOS |
|--------|--------|--------|--------|--------|--------|
| Kernel | Monolítico Modular | Monolítico Modular | Híbrido XNU | Híbrido NT | Monolítico |
| Drivers | Kernel | Kernel | IOKit | Driver Model | Integrados |
| Hardware Abstraction | Parcial | Parcial | Sí | HAL | Mínima |
| Networking | Sí | Sí | Sí | Sí | No |

Objetivo:

- Controlar el hardware.
- Proporcionar acceso a dispositivos.
- Gestionar comunicaciones.

---

## 2. VELOCIDAD
(Cómo ejecuta trabajo)

| Área | FreeBSD | Linux | macOS | Windows NT | TempleOS |
|--------|--------|--------|--------|--------|--------|
| Scheduler | Sí | Sí | Sí | Sí | Sí |
| Memoria Virtual | Sí | Sí | Sí | Sí | Limitada |
| Multiproceso | Sí | Sí | Sí | Sí | Sí |
| Multitarea | Preventiva | Preventiva | Preventiva | Preventiva | Cooperativa |
| IPC | Sí | Sí | Sí | Sí | Limitado |

Objetivo:

- Aprovechar CPU.
- Aprovechar memoria.
- Ejecutar múltiples tareas.

---

## 3. SEGURIDAD
(Cómo protege recursos)

| Área | FreeBSD | Linux | macOS | Windows NT | TempleOS |
|--------|--------|--------|--------|--------|--------|
| User Space | Sí | Sí | Sí | Sí | No |
| Seguridad | Usuarios y Permisos | Usuarios y Permisos | BSD + Apple Security | ACL y Tokens | Mínima |
| Syscalls | Sí | Sí | Sí | Sí | Sí |

Objetivo:

- Separar procesos.
- Controlar acceso.
- Evitar daños al sistema.

---

## 4. SIMPLICIDAD
(Cómo interactúa el usuario)

| Área | FreeBSD | Linux | macOS | Windows NT | TempleOS |
|--------|--------|--------|--------|--------|--------|
| Modelo General | UNIX | UNIX | UNIX + Apple UX | Desktop Empresarial | Sistema Integrado |
| Complejidad Usuario | Media | Alta | Baja | Media | Muy Baja |
| Curva de Aprendizaje | Media | Alta | Baja | Media | Baja |
| Filosofía | Sistema | Sistema | Experiencia | Compatibilidad | Simplicidad |

Objetivo:

- Reducir fricción.
- Facilitar aprendizaje.
- Permitir trabajar.


# Pilares Arquitectónicos de uniOX v0.1

| Pilar | Áreas Asociadas |
|---------|------------------|
| **Físico** | Bootstrap, Kernel, Drivers, Hardware Abstraction Layer (HAL), Networking, Hardware |
| **Velocidad** | Scheduler, Gestión de Procesos, Multiproceso, Multitarea, Gestión de Memoria, IPC |
| **Seguridad** | Identity Engine, User Space, Autorización, Auditoría, Syscalls, Protección de Recursos |
| **Simplicidad** | Workspace, Shell, UI, Experiencia de Usuario, Aplicaciones, Navegación |
| **Conocimiento** | Knowledge Objects, Proyectos, Documentos, Bases de Datos, Modelos IA, Metadatos |
| **Persistencia** | Sistema de Archivos, Almacenamiento, Backup, Versionado, Historial |
| **Intención** | Objetivos, Contexto, Automatización, Asistentes, Flujos de Trabajo |

---