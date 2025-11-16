# Documentación Técnica

Esta sección describe la arquitectura, módulos, clases, estructuras de datos y funcionamiento general del sistema.

---

# Arquitectura del Sistema

El sistema está estructurado bajo un modelo modular que divide las funcionalidades en clases específicas:

- **Usuario**
- **Publicación**
- **Comentario**
- **GrupoEstudio**
- **Mensaje**
- **Notificación**
- **Reporte**

Cada módulo se encuentra implementado como una clase independiente en Java.

---

# Clases y Responsabilidades

---

## Clase `Usuario`
Encargada de administrar la información de un estudiante.

**Atributos principales:**
- nombre  
- email  
- carrera  
- semestre  
- materia  
- intereses  
- fotoRuta  
- rol  
- actividadReciente  
- grupos  

**Funciones principales:**
- Crear perfil  
- Editar perfil  
- Unirse a grupos  
- Agregar actividad  
- Asignación de rol  

---

## Clase `Publicación`
Representa preguntas, recursos y mensajes publicados en la plataforma.

**Atributos:**
- titulo  
- contenido  
- autor  
- categoría  
- fecha  
- comentarios  
- reportado  

**Funciones:**
- Agregar comentarios  
- Marcar como reportado  

---

## Clase `Comentario`
Permite responder publicaciones y crear hilos de discusión.

---

## Clase `GrupoEstudio`
Maneja los grupos temáticos creados por los estudiantes.

**Incluye:**
- miembros  
- chat interno en forma de **Queue** (cola FIFO)  
- mensajes  

---

## Clase `Mensaje`
Usada para el chat privado o grupal.

---

## Clase `Notificación`
Genera notificaciones automáticas por:
- nuevas respuestas  
- reportes  
- solicitudes de grupos  
- mensajes  

---

# Estructuras de Datos Usadas

| Módulo | Estructura de Datos | Justificación |
|-------|----------------------|---------------|
| Comentarios | List<List> | Manejo jerárquico de hilos |
| Chat | Queue | Orden FIFO para mensajes |
| Usuarios | ArrayList | Gestión dinámica de usuarios |
| Actividad reciente | List | Registro cronológico |
| Grupos | List | Relación muchos-a-muchos |

---

# Persistencia
La versión en consola utiliza lectura y escritura de datos en **archivos locales**, cumpliendo el requerimiento de persistencia básica.

---

# Ejecución del Sistema

**Requisitos:**
- Java 8+  
- Consola / Terminal  

**Instrucciones:**
1. Compilar con:  
- javac *.java

2. Ejecutar:  
- java Main