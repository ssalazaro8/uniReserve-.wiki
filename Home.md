
# Módulo: Procesamiento de Reservas

## Problema
La creación de reservas originalmente mezclaba validaciones de fechas, disponibilidad de recursos, cálculo de tarifas y pagos, todo directamente en la vista, generando código difícil de mantener y propenso a errores.

## Solución Arquitectónica

- **Service Layer**: Se creó `ReservaService` para orquestar el flujo completo de creación de reservas, validando datos, construyendo la reserva y gestionando el pago si aplica.
- **Builder**: `ReservaBuilder` permite construir la reserva paso a paso, validando la disponibilidad del recurso antes de guardarla.
- **Repository**: `DjangoRecursoRepo` y `DjangoReservaRepo` abstraen el acceso a datos, siguiendo la capa de dominio.
- **Excepciones de Dominio**: Se implementaron `ReglaNegocioError` para datos inválidos y `DisponibilidadError` cuando un recurso está ocupado.
- **Vista (Interface Layer)**: `CrearReservaView` maneja la entrada del usuario y atrapa los errores de dominio para mostrar mensajes claros, manteniendo la lógica de negocio fuera de la vista.

### Snippet Clave

```python
# services.py
def crearReserva(self, *, usuario_id, recurso_id, fecha, hora_inicio, hora_fin, metodo):
    try:
        f = datetime.strptime(fecha, "%Y-%m-%d").date()
        hi = datetime.strptime(hora_inicio, "%H:%M").time()
        hf = datetime.strptime(hora_fin, "%H:%M").time()
    except ValueError:
        raise ReglaNegocioError("Formato inválido de fecha u hora")

    if hi >= hf:
        raise ReglaNegocioError("La hora de inicio debe ser menor que la de fin")

    horario = Horario(fecha=f, horaInicio=hi, horaFin=hf)

    recurso = self.recurso_repo.get(recurso_id)

    reserva = (ReservaBuilder(recurso_repo=self.recurso_repo, reserva_repo=self.reserva_repo)
               .paraUsuario(usuario_id)
               .conRecurso(recurso_id)
               .enHorario(horario)
               .build())

    if recurso.es_premium and reserva.total > 0:
        pago = self.payment_gateway.procesarPago(reserva.total, metodo)
        if not pago.validarPago():
            reserva.rechazar()
            raise PagoError("Pago rechazado")
        reserva.pago = pago

    reserva.confirmar()
    return self.reserva_repo.save(reserva)
```

# manejo de errores en la vista
```
try:
    s.crearReserva(...)
except DisponibilidadError as e:
    return HttpResponseBadRequest(f"Recurso ya reservado: {e}")
except ReglaNegocioError as e:
    return HttpResponseBadRequest(f"Datos inválidos: {e}")
except PagoError as e:
    return HttpResponseBadRequest(f"Pago rechazado: {e}")
```
- **Cumple con SOLID**: cada clase tiene una única responsabilidad.
- **Arquitectura limpia**: la lógica de negocio está separada de la vista y del repositorio.
- **Patrones de diseño**: Builder para reservas, Repository para acceso a datos, Service Layer para orquestación.
- **Escalable**: el monolito puede evolucionar hacia capas independientes sin reescribir la lógica existente.


# Diagrama clases
![Diagrama clases taller1](https://github.com/user-attachments/assets/2e472e04-10c2-431e-8324-31227c31d38d)

