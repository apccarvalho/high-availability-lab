# 🌐 High Availability Web Infrastructure Lab

![Linux](https://img.shields.io/badge/OS-Debian%20%2F%20Ubuntu-bc8143?style=flat-square&logo=debian)
![Nginx](https://img.shields.io/badge/Reverse%20Proxy-Nginx-009639?style=flat-square&logo=nginx)
![Infrastructure](https://img.shields.io/badge/Focus-High%20Availability%20%26%20Load%20Balancing-blue?style=flat-square)

Este repositório contém a documentação, scripts e arquivos de configuração para a implementação de um laboratório de **Alta Disponibilidade (HA) e Balanceamento de Carga**. O objetivo do projeto é simular um ambiente de produção resiliente a falhas, distribuindo requisições HTTP entre múltiplos servidores de backend e eliminando pontos únicos de falha (SPOF).

## 🏗️ Arquitetura do Cenário

O laboratório é estruturado utilizando técnicas de proxy reverso e balanceamento de carga de camada 7 (HTTP), dividindo a topologia em duas camadas principais:

1. **Camada de Roteamento / Proxy Reverso (Nginx):** Recebe o tráfego externo e distribui as requisições baseando-se em algoritmos de balanceamento (*Round Robin*). 
2. **Camada de Aplicação / Backend** Múltiplas instâncias independentes hospedando um sites estáticos, prontos para responder de forma idêntica ao usuário final.


             [ 🌐 Usuário / Cliente ]
                         │
                         ▼
           [ ⚖️ Nginx Load Balancer ]
           ┌─────────────┴─────────────┐
                                    
 [ 📄 Node 1 ]    [ 📄 Node 2 ]    [ 📄 Node 3 ]


 ## 🛠️ Tecnologias e Ferramentas Utilizadas

- **Proxy Reverso & Load Balancer:** Nginx (Módulos `upstream` e `proxy_pass`)
- **Servidores Web de Backend:** Nginx
- **Virtualização/Containers (Opcional para Testes):** Docker

