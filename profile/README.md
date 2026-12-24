# cubix.gg is a Minecraft network, built from the block up

This is our GitHub organization. We write most of what runs our network ourselves, from the plugins to the platform underneath.

## cubix.gg is currently in progress

What we are building on top of all this stays a surprise. Until then: [cubix.gg](https://cubix.gg)
What we are building on top of all this stays a surprise. Until then, visit [cubix.gg](https://cubix.gg) or join us on [Discord](https://discord.cubix.gg).

## Our stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=java,go,rust,gradle,kubernetes,postgres,linux,docker,githubactions,git,idea" alt="Java, Go, Rust, Gradle, Kubernetes, PostgreSQL, Linux, Docker, GitHub Actions, Git, IntelliJ IDEA" />
  </a>
</p>

<p align="center">
  <img alt="Minestom" src="https://img.shields.io/badge/Minestom-E0523F.svg?style=for-the-badge"/>
  <img alt="Paper" src="https://img.shields.io/badge/Paper-3B3B3B.svg?style=for-the-badge"/>
  <img alt="Velocity" src="https://img.shields.io/badge/Velocity-1BA8F0.svg?style=for-the-badge"/>
  <img alt="Micronaut" src="https://img.shields.io/badge/Micronaut-1A1A1A.svg?style=for-the-badge"/>
  <img alt="NATS" src="https://img.shields.io/badge/NATS-27AAE1.svg?style=for-the-badge&logo=natsdotio&logoColor=white"/>
</p>

### Running in our cluster

<p align="center">
  <img alt="Proxmox" src="https://img.shields.io/badge/Proxmox-E57000.svg?style=for-the-badge&logo=proxmox&logoColor=white"/>
  <img alt="Talos Linux" src="https://img.shields.io/badge/Talos_Linux-FF7300.svg?style=for-the-badge&logo=talos&logoColor=white"/>
  <img alt="OPNsense" src="https://img.shields.io/badge/OPNsense-D94F00.svg?style=for-the-badge&logo=opnsense&logoColor=white"/>
  <img alt="MetalLB" src="https://img.shields.io/badge/MetalLB-5B4FBF.svg?style=for-the-badge"/>
  <img alt="Envoy" src="https://img.shields.io/badge/Envoy-AC6199.svg?style=for-the-badge&logo=envoyproxy&logoColor=white"/>
  <img alt="Flux" src="https://img.shields.io/badge/Flux-5468FF.svg?style=for-the-badge&logo=flux&logoColor=white"/>
  <img alt="Agones" src="https://img.shields.io/badge/Agones-4285F4.svg?style=for-the-badge"/>
  <img alt="CloudNativePG" src="https://img.shields.io/badge/CloudNativePG-336791.svg?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img alt="Dragonfly" src="https://img.shields.io/badge/Dragonfly-6E3BD1.svg?style=for-the-badge"/>
  <img alt="Rook Ceph" src="https://img.shields.io/badge/Rook_Ceph-EF5C55.svg?style=for-the-badge&logo=ceph&logoColor=white"/>
  <img alt="cert-manager" src="https://img.shields.io/badge/cert--manager-326CE5.svg?style=for-the-badge"/>
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C.svg?style=for-the-badge&logo=prometheus&logoColor=white"/>
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800.svg?style=for-the-badge&logo=grafana&logoColor=white"/>
  <img alt="Loki" src="https://img.shields.io/badge/Loki-F46800.svg?style=for-the-badge"/>
  <img alt="Tempo" src="https://img.shields.io/badge/Tempo-F46800.svg?style=for-the-badge"/>
</p>

## Architecture

Everything we run lives on Kubernetes: game servers, proxies, APIs and databases. The cluster runs Talos Linux on top of our own Proxmox cluster.

```mermaid
flowchart TB
    players([Players]) --> opn
    web([Web and API clients]) --> opn
    git[Git] -- Flux --> k8s

    subgraph pve[Proxmox]
        opn[OPNsense router]
        subgraph k8s[Kubernetes on Talos Linux]
            lb[MetalLB]
            lb --> mcr[mc-router]
            lb --> envoy[Envoy Gateway]
            mcr --> velocity[Velocity proxies]
            velocity --> agones[Game servers on Agones]
            ctl[Game server controller] --> agones
            envoy --> api[Java and Go services]
            velocity --> df[(Dragonfly)]
            ctl --> df
            api --> df
            api --> pg[(PostgreSQL)]
            api --> nats{{NATS}}
        end
    end

    opn -- BGP --> lb
```

- Cloud native first. Game servers start and stop on demand, and nothing depends on one particular machine.
- Git is the source of truth. Flux brings the cluster to whatever is in our repositories, so nobody changes things by hand.
- Made for more than one location, so that players can connect close to home.
- Services talk through events on NATS and stay independent of each other.
- AI-assisted development. We write the spec first and build with AI tools. Tests and reviews decide what gets merged.

## Open source

- [cloud-minestom](https://github.com/cubixgg/cloud-minestom): Cloud v2 commands for Minestom, with native tab completion
- [adventure-i18n](https://github.com/cubixgg/adventure-i18n): translations for Paper, Velocity, Minestom and Sponge
- [turnstile](https://github.com/cubixgg/turnstile): Velocity plugin that decides which servers a player can see and join

Issues and pull requests are welcome.
