# Projeto DevOps: dupla-25

Site: https://gabriel-contadev.github.io/projeto-devops-DUPLA_25/ (status em /status.html)
Imagem: ghcr.io/gabriel-contadev/projeto-devops-dupla_25

## O fluxo completo
- a tag chega ao GitHub;
- o fluxo "Publicar imagem" roda os testes;
- o fluxo constrói a imagem com o nome da tag (--build-arg);
- o fluxo envia a imagem para o ghcr.io;
- vocês rodam docker pull e docker run, e o curl responde.    

## Linha do tempo
- v1 em 7395ced
- v2 em 6185b6b, com a porta 5026 e o "Connection reset"
- v3 em f359ae3, com o revert;

## O que os testes não pegaram
Os testes não pegaram a mudança da porta (de 5025 para 5026) na v2 porque o pytest utiliza o cliente de testes interno do Flask (test_client()), que chama as rotas diretamente na memória sem abrir nenhuma porta de rede ou executar o bloco app.run(). Para evitar essa falha antes da publicação, adicionaríamos ao pipeline uma etapa de teste de integração (smoke test) que sobe o contêiner mapeado na porta 5025 e faz uma requisição HTTP real com curl para validar se a API responde fora do código.

## Quem fez o quê
Aluno A (Gabriel Oliveira / gabriel-contadev): Fui o proprietário do repositório (projeto-devops-DUPLA_25) e responsável pela estrutura inicial da aplicação e pelas automações de validação e publicação (com a variação NOME_DUPLA = "dupla-25" e MENSAGEM = "Olá, nuvem!"). Criei a API Flask (app.py, requirements.txt e testes iniciais), o fluxo de Integração Contínua (.github/workflows/ci.yml), a página de status automatizada no GitHub Pages (.github/workflows/pages.yml gerando o status.html) e o teste de rota inexistente (app/test_oliveira.py). Neste encontro, também configurei a visibilidade pública e as permissões do pacote no ghcr.io, realizei o rollback no repositório via git revert para desfazer a falha da porta (5026 para 5025) e publiquei a versão corrigida v3.

Aluno B (Gabriel Antunes de Lavor / lavorgg): Fui responsável por configurar a conteinerização e a entrega contínua de imagens versionadas da dupla (utilizando a variação de porta 5025). Nos encontros anteriores e neste, escrevi o Dockerfile (adicionando os parâmetros ARG e ENV para injetar a versão da aplicação), o .dockerignore e o fluxo de publicação automática .github/workflows/publicar-imagem.yml para o registro ghcr.io. Também criei e publiquei as tags v1 e v2, simulei a falha de alteração de porta (5025 para 5026) na v2 para validar o diagnóstico pelos logs e executei o rollback operacional para a v1 (realizando os testes com Docker em ambiente alternativo devido ao esgotamento da cota mensal gratuita do meu GitHub Codespaces).