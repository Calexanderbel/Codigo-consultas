# Codigo-consultas
# Operaciones básicas
# Inserción
db.ColegiosBogota.insertOne({$all.insertOne({
  'año': "2016",
  secretaria: "BOGOTA",
  nombreestablecimiento: "Colegio Nueva Bosa",
  zona: "URBANA",
  direccion: "KR 90 A 91 96",
  telefono: "4366460 /2521545",
  nombre_Rector: "Martha Rodriguez",
  tipo_Establecimiento: "CENTRO EDUCATIVO",
  niveles: "PREESCOLAR,MEDIA,BÁSICA SECUNDARIA,BÁSICA PRIMARIA",
  jornadas: "MAÑANA,TARDE,FIN DE SEMANA",
  grados: "-2,-1,0,1,2,3,4,5,6,7,11,23,24",
  modelos_Educativos: "PROGRAMA PARA JÓVENES EN EXTRAEDAD Y ADULTOS,EDUCACIÓN TRADICIONAL",
  idiomas: "INGLÉS",
  numero_de_Sedes: 1,
  prestador_de_Servicio: "PERSONA NATURAL",
  propiedad_Planta_Fisica: "PERSONA NATURAL",
  resguardo: "NO APLICA",
  matricula_Contratada: "NO",
  calendario: "A",
  correo_Electronico: ["Nuevabosa@hotmail.com"]
})

# codigo para Selección 
db.ColegiosBogota.find({ nombreestablecimiento: "Colegio Nueva Bosa" });

# codigo para Actualización
db.ColegiosBogota.updateOne(
  { nombreestablecimiento: "Colegio Nueva Bosa" },
  { $set: { telefono: "1234567" } }
);

# codigo para Eliminación
db.ColegiosBogota.deleteOne({ nombreestablecimiento: "Colegio Nueva Bosa" });

# codigo para Consultas con filtros y operadores
# codigo para consulta por las jornadas que sean NOCTURNA
db.ColegiosBogota.find({ jornadas: "NOCTURNA" })

# codigo para la consulta por los Colegios con más de 4 sedes
db.ColegiosBogota.find({ numero_de_Sedes: { $gt: 4 } })

# codigo para la consulta por Colegios con rector cuyo nombre contiene "LUZ"
db.ColegiosBogota.find({ nombre_Rector: { $regex: "LUZ", $options: "i" } });

# codigo para la consulta por los colegios que tienen un numero de sedes igual a 6
db.ColegiosBogota.find({ numero_de_Sedes: { $eq: 6 } })

# codigo para la consulta por los colegios que tienen jornada "MAÑANA"
db.ColegiosBogota.find({ jornadas: { $in: ["MAÑANA"] } });

# codigo para Consultas de agregación para calcular estadísticas
# codigo para contar colegios por zona
db.ColegiosBogota.aggregate({ $group: { _id: "$zona", total: { $sum: 1 } } }
]);

# codigo para sumar el número de sedes
db.ColegiosBogota.aggregate({ $group: { _id: null, total_sedes: { $sum: "$numero_de_Sedes" } } }
]);

# codigo para promediar las sedes por colegio
db.ColegiosBogota.aggregate({ $group: { _id: null, avg_sedes: { $avg: "$numero_de_Sedes" } } }
]);

# codigo para contar el numero de colegios por tipo de establecimiento
db.ColegiosBogota.aggregate({ $group: { _id: "$tipo_Establecimiento", total: { $sum: 1 } } }
]);

# codigo para contar los colegios que ofrecen modelo educativo tradicional 
db.ColegiosBogota.aggregate({ $match: { modelos_Educativos: /EDUCACIÓN TRADICIONAL/ } },
  { $count: "total_tradicional" }
]);



