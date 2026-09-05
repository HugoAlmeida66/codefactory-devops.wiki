# CodeFactory Solutions — Onboarding

## Preparar o ambiente

1. Instale Git e Python 3.12, ou utilize Docker.
2. Clone `https://github.com/HugoAlmeida66/codefactory-devops.git`.
3. Execute `python -m unittest discover -s tests -v`.
4. Inicie a API com `python app.py` e abra `http://localhost:8000/health`.

## Fluxo de contribuição

Crie uma branch de funcionalidade a partir de desenvolvimento. Faça commits pequenos e descritivos; abra Pull Request com objetivo, issue relacionada e testes. Aguarde a integração contínua antes do merge. A branch main representa a versão consolidada.

Neste trabalho individual há autorrevisão. A demonstração de conflito entre branches é descrita em [docs/conflito.md](https://github.com/HugoAlmeida66/codefactory-devops/blob/desenvolvimento/docs/conflito.md).

## Docker e integração contínua

O Dockerfile padroniza Python e o comando de execução. O GitHub Actions executa testes HTTP, constrói a imagem, inicia o container e verifica o endpoint de saúde. Os logs mostram a execução real no runner Linux; não há deploy.

## Organização

As Issues descrevem as entregas e seus critérios de aceite. Labels classificam documentação, infraestrutura, testes e versionamento. O milestone Entrega v0.1.0 agrupa o escopo. Projects acompanha o andamento e Insights permite consultar a atividade registrada.

## Solução de problemas

- Porta 8000 ocupada: encerre a instância anterior ou mapeie outra porta do host no Docker.
- Docker indisponível: inicie o serviço Docker ou consulte a execução no Actions.
- Testes falhando: revise a saída do unittest antes de integrar a alteração.
- Conflito no Git: compare as duas versões, preserve os requisitos válidos e registre a resolução em commit.
