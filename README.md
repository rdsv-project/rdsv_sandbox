# rdsv_sandbox

Isolamento e controle de recursos da RDSV (Rede Distribuída de Serviços Voluntários).

Responsável por executar jobs em ambientes isolados e controlar recursos da máquina do voluntário. Garante que a RDSV nunca prejudique o uso normal da máquina (requisito R4 — Impacto Mínimo).

## Módulos

| Módulo | Responsabilidade |
|--------|-----------------|
| `container` | Integração com Podman rootless: ciclo de vida de containers OCI |
| `cgroups` | Manipulação de cgroups v2: teto absoluto, peso relativo, throttling |
| `throttle` | Loop de throttling adaptativo em tempo real baseado em métricas do host |
| `network_limit` | Limitação de banda via nftables e tc (traffic control) |
| `landlock` | Sandboxing de filesystem via Landlock LSM sem root |
| `protocol` | Protocolo de comunicação com o nó Elixir via Port |

## Stack

- Rust + tokio
- Podman rootless (container runtime sem root)
- cgroups v2 via `/sys/fs/cgroup`
- Landlock LSM
- nftables + tc

## Comunicação com Elixir

Binário iniciado e supervisionado pelo `rdsv_core` via Erlang Port. Recebe comandos do Elixir ("criar container", "ajustar CPU", "destruir container X") e executa. Protocolo binário versionado.

## Plataformas

Linux x86_64, Linux ARM64. No Windows, roda dentro do WSL2 com as mesmas APIs de kernel Linux.

## Status

Esqueleto inicial. Priorizado na Fase 1 — throttling adaptativo é crítico para adoção.
