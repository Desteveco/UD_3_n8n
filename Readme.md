# Proyecto FutMatch: Gestión de Partidos con IA y n8n

##  1. Supuesto

El proyecto consiste en la creación de un ecosistema automatizado para la gestión de partidos de fútbol amateur. Se utiliza un bot de Discord como interfaz de usuario, donde un Agente de IA (Gemini) actúa como gestor de inscripciones.  

El sistema debe ser capaz de:

- Identificar usuarios  
- Listar partidos disponibles en tiempo real  
- Permitir la inscripción/baja de jugadores  
- Garantizar la integridad de los datos en una base de datos MongoDB Atlas  

---

##  2. Diagrama CFM vs. Diagrama Documental de MongoDB

###  Diagrama de Flujo (CFM / Procesos)

```mermaid
erDiagram
        FIELD {
            String _id PK
            String name
            String location
            int capacity
        }

        USER {
            String _id PK
            String username
            String email
        }

        MATCH {
            String _id PK
            Date date
            int capacity
            String field_id FK
        }

        MATCH_USER {
            String match_id PK, FK
            String user_id PK, FK
        }

        FIELD ||--o{ MATCH : "alberga"
        MATCH ||--o{ MATCH_USER : "tiene inscritos"
        USER ||--o{ MATCH_USER : "juega en"
```

###  Diagrama Documental (MongoDB)

```mermaid
erDiagram
    USER {
        ObjectId _id PK
        String username
        String email
    }

    MATCH {
        ObjectId _id PK
        ISODate date
        int capacity
        Document field "Objeto embebido: { _id, name, location, capacity }"
        Array players FK "Array de ObjectIds referenciando a USER._id"
    }

    %% Relación: Un partido tiene muchos jugadores, un jugador puede estar en muchos partidos
    MATCH }o--o{ USER : "players (referencias)"
```
A diferencia de un modelo SQL, los datos están embebidos y referenciados:

- **Documento de Partido (Match):**  
  Contiene la información del estadio, la fecha y un array de `ObjectId` llamado `players`.

- **Referencias:**  
  En lugar de guardar el nombre del usuario, se almacena su `_id` de MongoDB para mantener la consistencia si el usuario cambia su nombre o email.

---

##  3. Descripción del Flujo de Automatización con n8n

La automatización se orquesta mediante un workflow de n8n con los siguientes nodos clave:

- **Discord Trigger:**  
  Escucha comandos específicos (ej: `!futmatch`).

- **Redis Chat Memory:**  
  Almacena el historial de la conversación y los IDs recuperados para que la IA mantenga el contexto de con quien esta hablando a traves de discord.

- **AI Agent (Gemini):**  
  Actúa como el "cerebro" que interpreta la intención del usuario y decide qué herramienta ejecutar.

- **MongoDB Nodes:**  
  Funcionan como herramientas (Tools) para realizar operaciones CRUD directamente en el cluster.

---

##  4. MongoDB: Operaciones y Consultas

Puedes ver el detalle del CRUD y el Aggregation Framework en el archivo de [Consultas MongoDB](consultas.md).



---

##  5. Propuestas de Mejora

- Añadir una lógica que compare el número de inscritos en el array con la capacidad máxima antes de ejecutar el $addToSet
- Implementar funcionalidad real en una aplicacion multiplataforma
- Uso de discord como una fuente de conexion con servidor privado para usuarios
- Implementacion de funcionalidades de red social(tener amigos en la app, notificaciones, etc)

###  Panel de Estadísticas

Emplear `aggregate` para generar:

- Ranking de jugadores con más partidos disputados.  
- Ranking de jugadores con más goles acumulados en la temporada.  