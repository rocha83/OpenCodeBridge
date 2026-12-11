# Bateria WAR (tools) - opencode -> llama (tunel)

- **protocolo/provedor**: chat
- **modelo**: Gemma4-E4B-GK-Q4-nothink
- **gerado em**: 2026-11-25 14:59:21
- **eventos**: /media/mint/FT/logs/collector/metrics/events.jsonl

## Resumo

| metrica | valor |
| --- | --- |
| requisicoes | 5 |
| mensagens | 24 |
| tokens de prompt | 22712 |
| tokens de saida | 4092 |
| velocidade media | 27.05 t/s |
| velocidade maxima | 27.66 t/s |
| maior sequencia do MESMO enunciado | 2 |
| maior similaridade de cauda | 0 |
| maior repeticao de linha | 1 |
| marcas de prosa de plano (total) | 0 |
| maior laco de TOOL (mesma tool+args) | 1 |
| requests com laco de tool (>=3) | 0 |

## Requests

| hora | endpoint | msgs | tools | system chars | prompt tok | saida tok | t/s | resp chars | streak | tool laco | tail sim | tail reps | dup line | meta | tools chamadas | enunciado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 13:59:34 | /v1/chat/completions | 2 | 0 | 7306 | 2189 | 729 | 27.26 | 30 | 1 | 0 | 0 | 0 | 1 | 0 | - | Use `dotnet new console` para criar o projeto nesta pasta (nao escreva |
| 13:59:48 | /v1/chat/completions | 2 | 10 | 9170 | 4885 | 231 | 27.11 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | shell | Use `dotnet new console` para criar o projeto nesta pasta (nao escreva |
| 13:59:52 | /v1/chat/completions | 4 | 10 | 9170 | 5227 | 39 | 27.66 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | read | The template "Console App" was created successfully.  Processing post- |
| 14:00:35 | /v1/chat/completions | 7 | 10 | 9170 | 5161 | 1007 | 26.72 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | edit | Read file Program.cs, lines 1-1 1: Console.WriteLine("Hello, World!"); |
| 14:01:56 | /v1/chat/completions | 9 | 10 | 9170 | 5250 | 2086 | 26.49 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | - | Edited Program.cs (1 replacement) |

## Resultado da bateria

```
===================================================================
RESULTADO [tools-full-create]: FAIL
RESULTADO [tools-full-adjust]: FAIL
RESULTADO [tools-full-run]: FAIL
```
