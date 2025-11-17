Esta sección explica las elecciones realizadas durante el desarrollo del sistema.

---

# Enfoque General
Se eligió una arquitectura modular para permitir un crecimiento progresivo del sistema sin perder orden, escalabilidad ni legibilidad.

---

#  Decisiones Clave

---

## 1. Uso de Listas (ArrayList)
Se emplearon listas para manejar:
- publicaciones  
- comentarios  
- intereses  
- grupos de estudio  

**Razón:**  
Permiten inserciones dinámicas y consulta eficiente.

---

## 2. Implementación de Queue para el Chat
El chat grupal utiliza una **Queue (LinkedList)** para garantizar orden de llegada y evitar manipulación manual del índice.

---

## 3. Diseño de Clases
Cada entidad principal fue representada como clase para cumplir con:
- Principio de responsabilidad única  
- Abstracción  
- Cohesión alta  

---

## 4. Estructura Inicial por Consola
La materia exige **interfaz en consola** para enfocarse en estructuras de datos y lógica en Java.

---

## 5. Persistencia en Archivos
Se decidió no usar bases de datos en esta fase, cumpliendo con el requerimiento de persistencia básica.

---

## 6. Roles del Usuario
Se definieron roles:
- Estudiante  
- Monitor  

Para permitir futuras ampliaciones (moderadores, docentes).

---

## 7. Manejo de Comentarios Anidados
Los comentarios pueden tener respuestas, por lo que se usa:
- Recursividad  
- Listas dentro de listas  

Esto forma hilos estilo foro académico.

