# Wiki del Proyecto: Sistema Distribuido de Órdenes (ST0263)

## Arquitectura General

Este proyecto implementa una arquitectura de microservicios en Go, diseñada para gestionar órdenes, pagos, inventario y envíos. Está desplegada sobre AWS, con comunicación interna vía gRPC y entrada externa vía REST a través de un API Gateway.

---

##  1. Microservicios

### orders-service
- Desarrollado en Go.
- Funcionalidad:
  - Recibe y gestiona órdenes.
  - Se comunica con inventory-service, payment-service y shipping-service vía gRPC.
  - Si alguno de estos servicios falla, almacena la orden en una cola (MOM local).
  - Escribe logs detallados de cada operación en logs/orders.log.

### inventory-service
- Desarrollado en Go.
- Funcionalidad:
  - Verifica disponibilidad de productos.
  - Actualiza stock.
  - Usa base de datos
  - Escribe logs en logs/inventory.log.

### payment-service
- Desarrollado en Go.
- Funcionalidad:
  - Procesa pagos de las órdenes.
  - Devuelve estado: aprobado o rechazado.
  - Escribe logs en logs/payment.log.

### shipping-service
- Desarrollado en Go.
- Funcionalidad:
  - Calcula información de envío.
  - Devuelve fecha y estado de despacho.
  - Escribe logs en logs/shipping.log.

---

## 2. Comunicación entre servicios

- Comunicación interna entre microservicios: gRPC.
- Comunicación externa (clientes): API Gateway en FastAPI (REST).
- Protobuf (.proto) compartidos definen todos los contratos entre servicios.

---

## 3. Middleware Orientado a Mensajes (MOM)

- Si inventory, payment o shipping fallan, orders-service guarda la orden en una cola local.
- Esta cola se puede reintentar cuando los servicios vuelvan a estar disponibles.
- En producción, esta cola puede migrarse a:
  - RabbitMQ
  - NATS
  - AWS SQS

---

## 4. Logging

escribe logs detallados en archivos locales, por ejemplo:

- logs/orders.log

Estos logs registran:
- Timestamp
- Estado del pedido
- Errores gRPC
- Comunicación entre servicios

---

## 5. API Gateway

- Implementado con FastAPI (Python).
- Recibe solicitudes REST de clientes o scripts.
- Transforma estas solicitudes en llamadas gRPC hacia orders-service.
- Escucha en el puerto 8000 (por defecto con uvicorn).

---

## 6. Infraestructura y Despliegue

### AWS (Amazon Web Services)
- EC2: Instancias para alojar los microservicios.
- VPC: Red privada para comunicación segura entre servicios.

---

## 7. Cliente y pruebas

- Archivo client.py en Python.
- Envía múltiples órdenes al sistema.
- Simula usuarios reales.
- Útil para:
  - Probar resiliencia ante caídas.
  - Generar carga concurrente.
  - Verificar logs y MOM.

## Arquitectura del proyecto
![Arquitectura](https://github.com/user-attachments/assets/08120527-1a17-4051-80e2-e49bcad9d6b3)
