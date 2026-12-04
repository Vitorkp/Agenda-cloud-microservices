# Roteiro do vídeo da demo (5–7 min)

## Antes de gravar
- [ ] `docker compose ps`: tudo "Up"
- [ ] Abas abertas: aplicação (localhost:8080), Grafana (dashboard, logado), RabbitMQ (Queues → notifications, logado)
- [ ] PowerShell aberto na pasta do projeto
- [ ] `.env` FECHADO. Digitar as senhas fora da gravação
- [ ] Conta de cliente de demo criada (ex.: "Maria Demo")
- [ ] Gravar: **Win + Alt + R** (ou OBS para trocar de janela)

---

## Cena 1: Containers (30 s)
`docker compose ps`

> "Aplicação rodando em Docker: 4 micro serviços com 2 réplicas cada, gateway, frontend, PostgreSQL, RabbitMQ e o monitoramento com Prometheus, Loki e Grafana."

---

## Cena 2: Cliente agenda (1 min 30)
1. Entrar como cliente
2. **Coloração** + **Ana Souza** + data em **março/2027**
3. Clicar **10:00** → confirmar
4. Mostrar que 10:00, 10:30 e 11:00 sumiram

> "A coloração dura 90 minutos, então o sistema bloqueou os horários seguintes dessa profissional."

5. Aba **Meus agendamentos**

---

## Cena 3: Admin (1 min)
1. Sair → entrar como admin
2. **Agenda do dia**: data do agendamento
3. **Notificações**: confirmação no topo

> "O serviço de agendamento publicou um evento no RabbitMQ e o serviço de notificação consumiu e enviou a confirmação."

---

## Cena 4: Monitoramento (1 min 30)
`node scripts/gerar-trafego.mjs --minutos 3 --concorrencia 10`

Grafana (esperar 30 s):

> "10 clientes simultâneos: 8 instâncias no ar, ~20 requisições por segundo, zero erros."

- Rolar até **Negócio**: agendamentos e notificações subindo juntos
- Rolar até **Logs**: todos os serviços num lugar só
- RabbitMQ: Publish e Deliver iguais

---

## Cena 5: Alta disponibilidade (2 min). A mais importante!

### a) Réplica caída
`docker stop agenda-booking-service-1`

- Grafana: **7** laranja
- Aplicação: agendar → funciona

> "O monitoramento detectou a falha, mas o usuário nem percebeu: a outra réplica assumiu."

`docker start agenda-booking-service-1`

### b) Notificação fora do ar
`docker compose stop notification-service`

- Fazer 2–3 agendamentos → funcionam
- RabbitMQ: **Ready** acumulando, **Consumers = 0**

> "O serviço de e-mail está fora, mas nenhum agendamento falhou. As mensagens estão guardadas na fila."

`docker compose start notification-service`

- Fila esvazia → aba Notificações

> "Quando o serviço volta, processa tudo que estava pendente. Nenhuma mensagem perdida."

---

## Encerramento (15 s)
> "Essa é a Agenda Fácil: micro serviços independentes, comunicação por fila, alta disponibilidade com réplicas e observabilidade completa com métricas, logs e alertas."

---

### Dicas
- Gravar por cenas e juntar no **Clipchamp**
- Pausar 2–3 s nos momentos-chave: **7 laranja**, fila acumulando, fila esvaziando
- Se faltar tempo, **não cortar a cena 5**
