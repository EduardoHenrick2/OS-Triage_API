# OS Triage API

API em **.NET 10** que transforma o relato de um cliente de oficina de motos em uma ficha de serviço. O Google Gemini interpreta o texto; o código C# valida a resposta, aplica as regras de negócio e decide o que pode ser gravado no PostgreSQL.

O projeto nasceu de um problema real: a ficha de serviço preenchida à mão a partir do que o cliente conta no balcão. O planejamento e o primeiro protótipo estão em [OS-Triage](https://github.com/EduardoHenrick2/OS-Triage). Todos os dados usados são fictícios.

## Ideia central

> O modelo interpreta. O código garante as regras.

```mermaid
flowchart LR
    A[POST /api/triagem] --> B[Valida a entrada]
    B --> C[Detecta termos de risco]
    C --> D[Gemini extrai a ficha]
    D --> E{Saída válida?}
    E -- não, até 3 tentativas --> D
    E -- sim --> F{Falta modelo ou problema?}
    F -- sim --> G[422 com pergunta]
    F -- não --> H[(PostgreSQL)]
    H --> I[Gemini redige a mensagem ao cliente]
    I --> J[200 com a ficha]
```

## O que torna o uso do LLM confiável

- **Saída validada:** resposta fora do formato é recusada e tentada de novo. Depois das tentativas, nada é gravado.
- **Regra de segurança no código:** relato com "freio", "vazamento de óleo", "folga na direção" e outros termos de risco nunca fica abaixo de urgência alta, diga o modelo o que disser.
- **Contra dado inventado:** o ano só é aceito se aparecer no relato.
- **Regra também no banco:** restrições reforçam o piso de urgência.
- **Auditoria:** cada tentativa registra modelo, versão do prompt, tempo e tokens. O relato entra como hash HMAC-SHA256.
- **Idempotência:** o cabeçalho `Idempotency-Key` evita gravar o mesmo pedido duas vezes.

## Tecnologias

C# e ASP.NET Core (Minimal APIs), Entity Framework Core com migrações, PostgreSQL, Gemini API, Docker Compose e xUnit.

## Como rodar

Com o Docker instalado, defina `POSTGRES_PASSWORD`, `GEMINI_API_KEY` e `PRIVACIDADE_CHAVE_HMAC` (32 caracteres ou mais) no terminal e execute:

```bash
docker compose up --build -d
```

A API responde em `http://127.0.0.1:5197`.

```bash
curl -X POST http://127.0.0.1:5197/api/triagem \
  -H "Content-Type: application/json" \
  -d '{"relato":"Honda CB 300 2017. O freio dianteiro está mole."}'
```

| Resposta | Significado |
| --- | --- |
| `200` | Ficha gravada |
| `422` | Faltou informação; a resposta traz a pergunta a fazer |
| `400` / `415` | Entrada inválida |
| `502` | O modelo não devolveu uma ficha válida |
| `503` | IA ou banco indisponível |

O passo a passo completo está no [manual de instalação](docs/12-Manual-instalacao.md).

## Testes

```bash
dotnet test tests/OsTriageApi.Tests.Unit
```

São 72 testes de unidade, com o LLM e o banco simulados.

## Estado atual

- [x] Endpoint de triagem, validações, persistência e testes de unidade
- [ ] Testes de integração com PostgreSQL
- [ ] Avaliação do modelo nos [24 casos com gabarito](tests/casos_teste.csv): os casos estão prontos, a **precisão ainda não foi medida**
- [ ] Endpoints de consulta

## Documentação

[Contexto](docs/01-Contexto.md) · [Especificação](docs/02-Especificacao.md) · [Arquitetura](docs/06-Arquitetura-solucao.md) · [Plano de testes](docs/07-Plano-testes-software.md) · [Registro de testes](docs/08-Registro-testes-software.md)
