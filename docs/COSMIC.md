# cosmic-workspaces-epoch en COSMIC

Categoría: Núcleo del escritorio

## Rol en COSMIC
Vista general de espacios de trabajo; el binario se llama `cosmic-workspaces`.

## Relación con otros componentes
Se coordina con cosmic-comp mediante protocolos/eventos de workspace y usa libcosmic. El repo se llama `cosmic-workspaces-epoch` por legado.

## Build, check y pruebas
```bash
make all
# o directamente:
cargo build --release --bin cosmic-workspaces
```

Puntos de entrada útiles: `src/backend/` (comunicación con el compositor), `src/widgets/` y `Makefile`.

Dificultad orientativa: ★★★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-workspaces-epoch` · Upstream: `pop-os/cosmic-workspaces-epoch`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`
