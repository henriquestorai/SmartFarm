# SmartFarm: contexto para o Claude

Sistema IoT de irrigação de precisão, alinhado à **ODS 6 (meta 6.4, eficiência do uso da água)**.
A v1 foi desenvolvida em grupo na disciplina Objetos Inteligentes Conectados (Mackenzie); a v2 é uma evolução individual.
A v1.0 (tag `v1.0`) é a entrega acadêmica aprovada; a v2 é projeto de portfólio no GitHub pessoal (`henriquestorai/SmartFarm`).
Não citar nomes de integrantes da v1 em README, docs ou CLAUDE.md. O LICENSE da v1 fica como está.

## Regras de trabalho

- O usuário é dev pleno em automação. Explique **só tecnologias e siglas novas**, de forma direta: o que é, por que usar e uma dica. Nada de explicar o básico.
- Commits no nome **henriquestorai** (e-mail noreply do GitHub, já configurado no repo), **mensagens em português**, **sem** linha `Co-Authored-By` e sem qualquer menção ao Claude. Isso também vale para PRs, tags e releases.
- **Nunca** commitar tokens, chaves, chat IDs, telefones ou e-mails. Segredos ficam no `.env` (no `.gitignore`), e o `.env.example` lista as variáveis sem valores.
- Antes de qualquer comando que **reescreva histórico ou faça force push**, mostrar o plano e esperar a aprovação.
- No fim de cada etapa do roadmap, parar e mostrar o resultado antes de seguir.

## Modo de trabalho: mentor

A v2 é um projeto de aprendizado: **o usuário implementa, o Claude guia.**

- **Não escrever código de produção** (firmware, regras, testes, flows, compose, CI) sem um pedido explícito do tipo "pode implementar" ou "escreve isso".
- Para cada tarefa, entregar um **guia**: objetivo, passos em ordem, arquivos envolvidos, decisões a tomar (com uma recomendação e o porquê) e como validar o resultado.
- Dar **dicas progressivas**: primeiro a direção e o conceito, depois a API ou o trecho de documentação relevante e, por último, um esboço curto (assinatura de função, pseudocódigo), só se o usuário travar ou pedir.
- **Revisar** o que o usuário escrever: apontar bugs, riscos e melhorias por prioridade, explicando o motivo. Sugerir a correção em vez de reescrever o arquivo.
- Pode fazer sem pedir: ler o código, rodar comandos de verificação (testes, build, lint), investigar erros e preparar comandos para o usuário executar.
- Fazer perguntas que levem o usuário à solução quando o erro for de raciocínio, e não de detalhe.
- No fim de cada etapa, resumir o que foi aprendido e o que vale aprofundar.

## Stack da v1

| Bloco | Detalhe |
|---|---|
| Disp. A (ESP32, Wokwi) | DHT22 no GPIO 15 · potenciômetro (umidade do solo, 0–3,3 V → 0–100%) no GPIO 34 · HC-SR04 com TRIG no GPIO 5 e ECHO no GPIO 18 (reservatório de 100 cm). Publica a cada 5 s |
| Disp. B (ESP32, Wokwi) | relé (bomba) no GPIO 26 · LED no GPIO 27. Publica o status como mensagem **retida** |
| Firmware | C++/Arduino, PubSubClient + DHTesp, código em `dispositivos/*/sketch.ino` |
| MQTT | broker público `broker.hivemq.com:1883`, sem TLS |
| Regras | Node-RED em Docker, `node-red/flows.json` (abas: dispositivos e regras, OpenWeather, Telegram, InfluxDB). Parâmetros via env `SMARTFARM_PARAMETROS` (JSON) |
| APIs | OpenWeather (previsão de 5 dias, consulta a cada 5 min) · Telegram Bot API (alertas + bot de consulta com polling de 3 s, lista de chats autorizados, sem acionar a bomba) |
| Banco | InfluxDB Cloud Serverless, bucket `smartfarm`, consultas em SQL |
| Dashboards | Grafana Cloud, `grafana/dashboard-monitoramento.json` e `grafana/dashboard-historico-alertas.json` |

**Tópicos** (`mack10308763/smartfarm/...`):
- `dispA/telemetria`: `{"umidade_solo":17,"temperatura":23.0,"umidade_ar":60.0,"nivel":67}`
- `dispB/comando`: `{"acao":"ligar"|"desligar"}`
- `dispB/status`: `{"bomba":1|0}`

**Measurements do InfluxDB:** `telemetria`, `bomba` (estado), `irrigacao` (`duracao_s`, `litros`), `bloqueio` (código e motivo), `clima` (temperatura, `prob_chuva`), `alertas` (tipo, mensagem, enviado), `comandos` (comando do bot, chat anonimizado).

## Regras de negócio (R1 a R7)

| Regra | Condição → ação |
|---|---|
| R1 Irrigação por demanda | solo < 30% → liga; ≥ 60% → desliga (histerese) |
| R2 Adiamento por chuva | chuva prevista nas próximas 3 h ≥ 60% → suspende a R1 e avisa |
| R3 Reservatório | nível < 20% → desliga e bloqueia; libera acima de 25% |
| R4 Tempo máximo | 15 min ligada sem chegar a 60% → desliga, pausa de 60 min e alerta |
| R5 Comunicação | Disp. A sem publicar há > 60 s → desliga e alerta; avisa de novo quando volta |
| R6 Validação do sensor | DHT22 difere > 5 °C do OpenWeather por 30 min → alerta |
| R7 Consumo | mudança em `dispB/status` → grava a duração e os litros (2 L/min) |

Avaliadas a cada telemetria, a cada 10 s e a cada previsão. Prioridade: comunicação > reservatório > tempo máximo > pausa > chuva > R1. O comando só sai quando o estado desejado difere do confirmado e é repetido a cada 15 s até o ACK. Alertas têm intervalo mínimo de 30 min por tipo. Detalhes em `docs/regras-de-negocio.md`.

**Resultado da v1** (testes de 25 e 26/11/2026): 7 regras validadas; **57 L contra 120 L** de uma rotina fixa (2 × 15 min/dia = 60 L/dia), **53% de economia** frente à meta de 30%.

## Lições da v1 (usar na v2)

- O Wokwi chegou a rodar entre 10% e 60% da velocidade real e perdeu a rede, o que gerou falsos positivos na R5. Nos testes foi usado `{"semTelemetriaS": 180}`.
- Os dispositivos no Wokwi não alcançam um broker na LAN, por isso foi usado o broker público. Na v2 local isso exige um túnel ou um broker exposto.
- O histórico do bot ficava só na memória do Node-RED; a correção foi persistir o contexto em disco.
- O volume é estimado pela vazão nominal; para medir de verdade é preciso um medidor de vazão (protótipo físico).
- Trabalhos futuros apontados no artigo: sensor capacitivo e medidor de vazão, broker próprio com auth e TLS, múltiplas zonas e evapotranspiração.

## Roadmap v2 (dez/2026 a mai/2027)

1. **Repo e README**: ~~release v1.0~~ (feito); reorganizar em `firmware/` (PlatformIO), `node-red/`, `infra/`, `grafana/`, `docs/`, `tests/`, `.github/`; licença MIT; README de portfólio com GIF, Mermaid, badges e quick start.
2. **Infra local**: docker compose com Mosquitto, Node-RED, InfluxDB e Grafana; provisionamento do Grafana; `.env.example`.
3. **Qualidade**: regras R1 a R7 em módulo JS testável + testes unitários; CI no GitHub Actions (build PlatformIO, validação do `flows.json`, testes).
4. **Telemetria**: saúde dos ESP32 (RSSI, uptime, heap); MQTT Last Will; QoS 1 com ACK de comando; buffer offline; OTA.
5. **Funcionalidades**: `/irrigar` manual para o gestor no Telegram; `/config` de limites; Grafana Alerting e relatório semanal; múltiplas zonas.
6. **Diferenciais**: irrigação por evapotranspiração (FAO-56); previsão de secagem do solo; protótipo físico; PWA com MQTT via WebSocket.
7. **Release v2.0** em maio/2027.

## Estrutura atual (antes da reorganização)

```
dispositivos/   firmware Wokwi (dispositivo-a-sensores, dispositivo-b-atuador)
node-red/       flows.json (sem credenciais) + README
grafana/        dashboards exportados em JSON
docs/           arquitetura, tópicos, regras, banco, dashboards, bot, img/
.env.example    variáveis necessárias, sem valores
```

## Notas

- Histórico reiniciado em 13/12/2026: o repo foi recriado com um único commit da v1.0 (sem os artigos acadêmicos). Os backups do histórico antigo ficam fora do repo, em `../SmartFarm-backup-*.bundle`, e não devem ser publicados.
- Os artigos completos ficam só fora do git (pasta da disciplina no OneDrive).
