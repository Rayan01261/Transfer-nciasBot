# TransferênciasBot

Bot para automatização de transferências de bens móveis no GRPWEB do TJSE, 
controlado via Telegram. Desenvolvido para uso interno dos funcionários do TJSE.

## Funcionalidades

- Transferência simples de bem entre locais (`/t`)
- Transferência para destino específico (`/est`)
- Transferência em massa (`/x`)
- Consulta de localização de bem (`/c`)
- Consulta em massa a partir de arquivo (`/massa`)

## Comandos do Bot

| Comando | Descrição | Formato |
|---|---|---|
| `/t` | Transferência simples | `/t,OBJETO,CHAMADO` |
| `/est` | Transferência para destino | `/est,OBJETO,DESTINO,CHAMADO` |
| `/x` | Transferência em massa | `/x,DESTINO,CHAMADO` |
| `/c` | Consulta de bem | `/c,OBJETO` |
| `/massa` | Consulta em massa | `/massa` |

## Tecnologias utilizadas

- `selenium` — automação do navegador no GRPWEB
- `requests` — comunicação com a API do Telegram
- `threading` + `queue` — fila de tarefas com múltiplos workers
- `PyPDF2` — leitura e renomeação dos PDFs gerados
- `re`, `shutil`, `os`, `time` — utilitários padrão do Python

## Requisitos

- Python 3.x
- Google Chrome + ChromeDriver
- Acesso à rede interna do TJSE
- Bot configurado no Telegram

## Observação

Este projeto funciona exclusivamente na rede interna do TJSE 
e é destinado ao uso pelos seus funcionários.

Usuário e senha usados foram omitidos do codigo fonte.

Usuário precisa fazer o login no GRPWEB antes de usar o Bot.
