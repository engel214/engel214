<img src="assets/profile-banner.svg" alt="Yan Engel. Evidence before claims." width="100%">

[Português](#português)

I'm an independent creator. I build small, local-first tools for people who work with AI agents. One selects what the agent reads, one checks which files can be trusted, and one brings files back when something goes wrong.

| Project | What it does | What it never does |
| :-- | :-- | :-- |
| [**ERGON**](https://github.com/engel214/ergon-context-efficiency)<br>Context Efficiency | Selects intact, traceable records within a byte budget. | Cuts a record short. The core never calls a model or the network. |
| [**CERBERUS**](https://github.com/engel214/cerberus-evidence-gate)<br>Evidence Gate | Checks file integrity and gives an advisory trust decision. | Executes the content it inspects. |
| [**AION**](https://github.com/engel214/aion-recovery-vault)<br>Recovery Vault | Saves explicit checkpoints and verifies them before restoring. | Overwrites an existing destination. |

Latest releases: [ERGON](https://github.com/engel214/ergon-context-efficiency/releases/latest), [CERBERUS](https://github.com/engel214/cerberus-evidence-gate/releases/latest), [AION](https://github.com/engel214/aion-recovery-vault/releases/latest).

All three are early, MIT-licensed Python projects with tests you can run yourself. Each README says what was measured and what was not. None of them promises universal security, production recovery or provider quota savings.

### Working with others

- I contributed [four shared test cases](https://github.com/danielfullsite/memora-checks/pull/143) to Memora Checks, a regression tester for AI search. They were merged.
- Its maintainer, [@danielfullsite](https://github.com/danielfullsite), [reviewed ERGON's published results](https://github.com/engel214/ergon-context-efficiency/issues/7#issuecomment-8047484662) and contributed [an optional observer](https://github.com/engel214/ergon-context-efficiency/pull/16) that names the questions that lose their source.
- Reviews are welcome: [ERGON](https://github.com/engel214/ergon-context-efficiency/issues/7), [CERBERUS](https://github.com/engel214/cerberus-evidence-gate/issues/3), [AION](https://github.com/engel214/aion-recovery-vault/issues/3).

### How I work

- Verify what works and document what fails.
- Save resources without damaging important information.
- Treat security, clarity and human control as design requirements.
- Build less where simplicity is enough.

### Check the drawing

The 64 lines at the top are the 64 digits of the SHA-256 of "Evidence before claims.", from left to right. The longer the gold, the higher the digit. Change one letter and the whole drawing changes.

```sh
printf 'Evidence before claims.' | shasum -a 256
```

---

## Português

Sou criador independente. Faço ferramentas pequenas e locais para quem trabalha com agentes de IA. Uma escolhe o que o agente lê, outra confere em quais arquivos dá para confiar e a terceira traz os arquivos de volta quando algo dá errado.

| Projeto | O que faz | O que nunca faz |
| :-- | :-- | :-- |
| [**ERGON**](https://github.com/engel214/ergon-context-efficiency)<br>Eficiência de contexto | Seleciona registros íntegros e rastreáveis dentro de um limite de bytes. | Cortar um registro. O núcleo não chama modelo nem usa a rede. |
| [**CERBERUS**](https://github.com/engel214/cerberus-evidence-gate)<br>Verificação de evidências | Confere a integridade de arquivos e dá um parecer consultivo de confiança. | Executar o conteúdo que inspeciona. |
| [**AION**](https://github.com/engel214/aion-recovery-vault)<br>Recuperação verificada | Guarda checkpoints explícitos e os verifica antes de restaurar. | Sobrescrever um destino que já existe. |

Os três são projetos iniciais em Python, com licença MIT e testes que você pode repetir. Cada README diz o que foi medido e o que não foi. Nenhum promete segurança universal, recuperação em produção ou economia de cota.

### Com outras pessoas

- Contribuí com [quatro casos de teste](https://github.com/danielfullsite/memora-checks/pull/143) para o Memora Checks, que acusa quando uma busca com IA piora. Eles foram aceitos.
- Quem mantém o projeto, [@danielfullsite](https://github.com/danielfullsite), [revisou os resultados publicados do ERGON](https://github.com/engel214/ergon-context-efficiency/issues/7#issuecomment-8047484662) e contribuiu com [um observador opcional](https://github.com/engel214/ergon-context-efficiency/pull/16) que aponta quais perguntas perderam a fonte.
- Revisões são bem-vindas: [ERGON](https://github.com/engel214/ergon-context-efficiency/issues/7), [CERBERUS](https://github.com/engel214/cerberus-evidence-gate/issues/3), [AION](https://github.com/engel214/aion-recovery-vault/issues/3).

> Curioso o suficiente para entender que preciso ser melhor.
