# Decisões do projeto

## Arquitetura

O sistema será inicialmente um monólito organizado em camadas.

## Projetos

- MinhaAgenda.Api
- MinhaAgenda.Application
- MinhaAgenda.Domain
- MinhaAgenda.Infrastructure
- MinhaAgenda.Tests

## Tecnologias

- Back-end: .NET 10 e ASP.NET Core
- Banco de dados: PostgreSQL
- ORM: Entity Framework Core
- Front-end: Angular com TypeScript
- Testes: xUnit
- Containers: Docker
- CI/CD: GitHub Actions
- Hospedagem planejada: Azure

## Escopo

- Cada conta administrativa gerencia inicialmente um único estabelecimento.
- O cliente não terá conta no MVP.
- O nicho usado como referência será o de barbearias e pequenos salões.
- O sistema usará termos genéricos como profissional, serviço e estabelecimento.
- Não serão utilizados microserviços no MVP.
- Novos pacotes serão adicionados apenas quando houver uma necessidade concreta.

## Datas e horários

- O fuso horário inicial será America/Sao_Paulo.
- Os horários disponíveis serão organizados inicialmente em intervalos de 15 minutos.
- Os serviços deverão possuir duração em múltiplos de 15 minutos.