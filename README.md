# nexopay-fraud-analysis. 
Data analysis project focused on fraud detection, transaction patterns, and risk assessment in digital payments.
 
**Rol:** Data Analyst Junior en WorkinTech. Le reporto a Juan.
**Datos:** sintéticos, creados para un caso de estudio.
 
## 1. El problema
- **Situación:**  NexoPay crece y protege los pagos con 6 reglas automáticas.
- **Complicación:**  suben las alertas y las quejas por rechazos; investigación no da abasto.
- **Pregunta:**  ¿qué reglas y segmentos ajustar o probar para bajar la pérdida por fraude sin rechazar a los clientes buenos?
 
## 2. Hipótesis
| # | Hipótesis | Consulta que la prueba |
|---|---|---|
|H1 | Pocas reglas generan casi todas las falsas alarmas | percentage_false_alarm_per_rule.sql|

 
## 3. Los datos
| Tabla| Filas |
|---|---|
|customers.csv | un cliente |
|merchants.csv | un comercio |
|rules.csv | una regla |
|transactions.csv | un intento de pago |
|alerts.csv | una regla activada sobre un intento |
|fraud_labels.csv| un intento ya resuelto |
|chargebacks.csv| un contracargo recibido |

| Tablas H1| Filas |
|---|---|
|rules.csv | una regla |
|alerts.csv | una regla activada sobre un intento |

 
## 4. Hallazgos
### [Dos reglas generan +70% de las falsas alarmas]
### [Título-conclusión del resultado 2]
### [Título-conclusión del resultado 3]
 
## 5. Recomendación
Recomiendo ___ porque ___, y lo mediría con ___.
 
## 6. Límites
Qué dato falta y qué no puedo afirmar con estos datos.
