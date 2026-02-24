# 1. CRUD para la Entidad Principal (`matches`)

A continuación, se detallan las operaciones básicas de creación, lectura, actualización y borrado para la colección principal de partidos.

## A. Create

Crear un nuevo partido inicializando el array de jugadores vacío.

```javascript
db.matches.insertOne({
    "date": ISODate("2026-04-15T18:30:00.000Z"),
    "capacity": 22,
    "field": {
      "_id": ObjectId("698b2ef1106a87382230b975"),
      "name": "Estadio Municipal de Balaídos",
      "location": "Av. de Balaídos, Vigo",
      "capacity": 29000
    },
    "players": [],
    "_class": "edu.teis.futmatch.model.Match"
});
```

## B. Read

Obtener un documento específico utilizando su ID único.

```javascript
db.matches.findOne({ 
  "_id": ObjectId("699da547a69d0b05a6164566") 
});
```

## C. Update

Añadir un jugador a la lista de inscritos. Se utiliza `$addToSet` para prevenir registros duplicados.

```javascript
db.matches.updateOne(
  { "_id": ObjectId("699da547a69d0b05a6164566") },
  { "$addToSet": { "players": ObjectId("699b6f85a8e8beb8bfaf5604") } }
);
```

## D. Delete

Eliminar un partido específico de la base de datos.

```javascript
db.matches.deleteOne({ 
  "_id": ObjectId("699da547a69d0b05a6164566") 
});
```

---

# 2. Consultas Simples 

## Consulta 1: Buscar a un usuario por su nombre

Filtra por nombre de usuario y utiliza una proyección para mostrar únicamente el nombre y el correo electrónico.

```javascript
db.users.find(
  { "username": "pichi_vigo" },
  { "username": 1, "email": 1 } 
);
```

## Consulta 2: Buscar partidos por estadio

Localiza todos los partidos programados en un recinto específico.

```javascript
db.matches.find({ 
  "field.name": "Estadio Municipal de Balaídos" 
});
```

## Consulta 3: Buscar próximos partidos ordenados por fecha

Busca los partidos cuya fecha sea igual o posterior a la actual y los ordena de forma ascendente.

```javascript
db.matches.find({ 
  "date": { "$gte": new Date() } 
}).sort({ "date": 1 });
```

---

# 3. Consultas Complejas (`Aggregation Framework`)

## Consulta 1: Calcular plazas libres en próximos partidos 

Calcula matemáticamente los huecos disponibles y filtra los partidos que aún no están llenos.

```javascript
db.matches.aggregate([
  { $match: { "date": { $gte: new Date() } } },
  
  { $project: {
      "stadium": "$field.name",
      "date": 1,
      "total_capacity": "$capacity",
      "registered_players": { $size: "$players" },
      "free_spots": { 
        $subtract: [ "$capacity", { $size: "$players" } ] 
      }
  }},
  
  { $match: { "free_spots": { $gt: 0 } } },
  
  { $sort: { "free_spots": -1 } }
]);
```

## Consulta 2: Ranking de estadios con más usados

Agrupa los partidos por ubicación y devuelve el Top 3 de los recintos más utilizados.

```javascript
db.matches.aggregate([
  { $match: { "field": { $exists: true } } },
  
  { $group: {
      "_id": "$field.name",
      "total_matches": { $sum: 1 },
  }},
  
  { $sort: { "total_matches": -1 } },
  
  { $limit: 3 }
]);
```

## Consulta 3: Top jugadores más activos 

Cuenta los partidos jugados por cada usuario y cruza los datos con la colección `users` para mostrar los nombres reales.

```javascript
db.matches.aggregate([
  { $unwind: "$players" },
  
  { $group: {
      "_id": "$players",
      "matches_played": { $sum: 1 }
  }},
  
  { $lookup: {
      from: "users",
      localField: "_id",
      foreignField: "_id",
      as: "user_info"
  }},
  
  { $unwind: "$user_info" },
  
  { $project: {
      "_id": 0,
      "username": "$user_info.username",
      "matches_played": 1
  }},
  
  { $sort: { "matches_played": -1 } }
]);
```
