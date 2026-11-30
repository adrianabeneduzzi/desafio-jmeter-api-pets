# Testes de Performance – API de Pets

Projeto desenvolvido com Apache JMeter como parte da Pós-graduação em Automação de Testes de Software.

O plano contempla dois cenários de carga:

- **Modelo Fechado:** 2 usuários, ramp-up de 2 segundos e 2 iterações.
- **Modelo Aberto:** taxa de 1 chegada por segundo, com chegadas aleatórias durante 30 segundos e pausa de 5 segundos.

**Fluxo dos testes:** autenticação (POST `/login`), extração do token JWT, cadastro (POST `/pets`) e consulta (GET `/pets`).

Os cadastros utilizam UUID para geração de nomes dinâmicos.
