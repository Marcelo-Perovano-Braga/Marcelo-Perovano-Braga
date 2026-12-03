# Marcelo Perovano Braga

I'm an independent **AI code evaluator** based in Serra, Espírito Santo, Brazil. I've spent **about 780 hours** on paid AI evaluation work, reviewing model-generated code and designing tasks for coding agents. I'm also studying Computer Engineering at Multivix and expect to graduate in 2028.

[Connect with me on LinkedIn][linkedin]

<details>
<summary>Ler em português (Brasil)</summary>

Sou **avaliador de código gerado por IA** e trabalho como freelancer em Serra, Espírito Santo. Já dediquei **cerca de 780 horas** a trabalhos remunerados de avaliação de IA, revisando código gerado por modelos e criando tarefas para agentes de programação. Curso Engenharia da Computação na Multivix, com previsão de formatura em 2028.

### Como avalio agentes de programação

- **Comparo duas soluções para o mesmo problema.** Primeiro, avalio o código de cada modelo separadamente, examino os passos que ele seguiu e registro os bugs que encontrei e os requisitos que o modelo deixou de atender. Depois, explico qual solução eu escolheria e por quê.
- **Transformo bugs em testes de regressão.** Parto de um problema em um projeto de código aberto, escrevo uma correção de referência e verifico se o teste falha na versão original e passa com a correção. Uso Docker para reproduzir o ambiente e Playwright para testar a interface em telas de computador e celular.

### Projetos

**N.E.X.U.S.** Desenvolvi uma aplicação em Python com seis agentes CrewAI para que o usuário possa consultar um banco de dados em linguagem natural. Se uma consulta SQL falha, o agente usa a mensagem de erro para corrigi-la. Após uma alteração, outro agente consulta o registro no SQLite para conferir o que foi salvo. [Repositório][nexus] · [Tarefas dos agentes][tasks]

**Classificador de padrões neuronais de Izhikevich.** Na iniciação científica, desenvolvi um classificador em PyTorch para distinguir três padrões de disparo em neurônios simulados. Criei um protocolo com 23 condições para compará-lo com dois métodos de referência, variando o ruído e testando formas de onda ausentes do treino. [Repositório][classifier] · [Protocolo de avaliação][protocol]

</details>

## How I evaluate coding agents

- **Compare two solutions to the same problem.** I review each model's code independently, trace the steps it took, and document bugs and missed requirements. Then I explain which solution I'd choose and why.
- **Turn bugs into regression tests.** I start with an issue in an open-source project, write a reference fix, and verify that the test fails on the original revision and passes with the fix. I use Docker to reproduce the environment and Playwright to test the UI at desktop and mobile widths.

## Projects

### N.E.X.U.S. — Natural language to SQL

I built a Python application with six CrewAI agents so users can query a database in plain English. When a SQL query fails, the agent uses the database error to revise it. After an edit, a separate agent reads the record back from SQLite to verify what was saved.

[Repository][nexus] · [Agent task definitions][tasks]

### Izhikevich neural pattern classifier

For my undergraduate research, I built a PyTorch classifier that distinguishes three firing patterns in simulated neurons. I designed a 23-condition evaluation to compare it with two baselines across noise levels and on waveforms it never saw during training.

[Repository][classifier] · [Evaluation protocol][protocol]

[linkedin]: https://www.linkedin.com/in/marceloperovanobraga/
[nexus]: https://github.com/Marcelo-Perovano-Braga/nexus-agentic-nl2sql
[tasks]: https://github.com/Marcelo-Perovano-Braga/nexus-agentic-nl2sql/blob/main/tasks.py
[classifier]: https://github.com/Marcelo-Perovano-Braga/Izhikevich-Classifier
[protocol]: https://github.com/Marcelo-Perovano-Braga/Izhikevich-Classifier/blob/main/RESEARCH.md
