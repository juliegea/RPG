# ⚔️ RPG por Turnos
## Descripción

Juego RPG por turnos desarrollado en Java con interfaz gráfica Swing. El jugador controla un party de 4 personajes (Guerrero, Mago, Arquero, Curador) a través de 5 batallas contra enemigos generados progresivamente, culminando en un jefe final: el Rey sin Rostro.

<img width="48%" height="1107" alt="pantallainicio" src="https://github.com/user-attachments/assets/1583065d-af63-4829-9301-b8cca04b008f" />
<img width="48%" height="1107" alt="finalizacionbatalla" src="https://github.com/user-attachments/assets/3921598f-1179-4159-aaed-514efcc6009f" />
<img width="48%" height="1107" alt="mercado" src="https://github.com/user-attachments/assets/2ce0bff9-9227-4992-8646-dc680cc91cef" />
<img width="48%" height="1107" alt="batalla" src="https://github.com/user-attachments/assets/79569cd9-d61c-4596-9bbe-b40180217475" />
<img width="48%" height="1107" alt="equipamiento" src="https://github.com/user-attachments/assets/19765e1c-fccb-48bd-8b8a-9922f4a04d7d" />

## Características

- **Combate por turnos** con sistema de velocidad para orden de turno
- **4 clases de personaje** con mecánicas únicas (crítico, doble ataque, curación doble, bonus mágico)
- **Sistema de habilidades** con daño, curación, estados (veneno, quemadura, escudo) y limpieza de estados
- **Mercado** para comprar y vender ítems
- **Sistema de equipamiento** con 6 slots: Arma, Armadura, Casco, Botas, Accesorio, Escudo
- **Guardado y carga** de partida
- **5 batallas progresivas** con jefe final
- **Sprites pixel art** para personajes, enemigos e ítems
- **Interfaz temática** con estética fantasía (púrpura/dorado)

## Arquitectura

El proyecto sigue el patrón **MVC (Modelo-Vista-Controlador)** con **DTOs** para la comunicación entre capas.

```
src/
  app/Main.java                        → Punto de entrada
  controlador/ControladorBatalla.java   → Coordina modelo y vista
  dto/                                  → EntidadDTO, EstadoBatallaDTO
  modelo/
    entidades/                          → Personajes y enemigos
    acciones/                           → Atacar, Defender, UsarHabilidad, UsarItem
    habilidades/                        → Habilidades, efectos, estados
    items/                              → Consumibles y equipables
    combate/                            → Batalla, Party, Mercado, Generador, Guardado
  vista/                                → Pantallas Swing
  util/                                 → CargadorImagenes, IconoOro
```

## Principios GRASP aplicados

| Principio | Aplicación |
|---|---|
| Experto | Entidad calcula su propio daño recibido |
| Creador | GeneradorDeBatalla crea enemigos |
| Controlador | ControladorBatalla coordina todo el flujo |
| Bajo Acoplamiento | Vista solo conoce DTOs |
| Alta Cohesión | Cada clase tiene una responsabilidad clara |
| Polimorfismo | Efecto, Accion, EfectoDeEstado, Enemigo |
| Fabricación Pura | DTO, GestorDeGuardado, GeneradorDeBatalla |
| Variaciones Protegidas | DTOs protegen la vista de cambios en el modelo |

## Patrones de diseño

- **MVC** — separación modelo/vista/controlador
- **Command** — acciones como objetos (Atacar, Defender, etc.)
- **Strategy** — IA de enemigos con decidirAccion() polimórfico
- **DTO** — transferencia de datos entre capas

## Estado del proyecto
Jugable de punta a punta hasta el Rey Sin Rostro (batalla 5), incluyendo final de partida.
Pendiente: guardado de inventario y equipamiento, más enemigos y ajuste de balance.

## Cómo ejecutar

1. Clonar el repositorio
2. Abrir en un IDE con soporte Java (Eclipse, IntelliJ, VS Code)
3. Ejecutar `app/Main.java` **desde la raíz del proyecto** (los sprites se cargan con ruta relativa)

## Tecnologías

- Java 17+
- Swing (GUI)
- Guardado en archivo de texto plano
