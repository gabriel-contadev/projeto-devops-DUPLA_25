\# Projeto DevOps: dupla-25



Site: https://gabriel-contadev.github.io/projeto-devops-DUPLA\_25/ (status em /status.html)



Imagem: ghcr.io/gabriel-contadev/projeto-devops-dupla\_25



\## O fluxo completo

1\. Criamos uma tag de versão no commit (git tag vN) e enviamos com git push origin vN.

2\. A tag dispara o fluxo "Publicar imagem" no GitHub Actions, que instala as dependências e roda os testes com pytest.

3\. Com os testes aprovados, o fluxo constrói a imagem Docker passando o nome da tag com --build-arg, que vira a variável APP\_VERSION dentro do contêiner.

4\. O fluxo entra no ghcr.io com o token do próprio GitHub e publica a imagem com a tag (v1, v2, v3).

5\. No terminal, rodamos docker pull e docker run com a versão escolhida, e o curl em /saude responde com a versão em execução.



\## Linha do tempo

\- v1 (7395ced): primeira imagem publicada pelo fluxo, com a API escutando na porta 5025. O /saude respondeu {"status":"ok","versao":"v1"}.

\- v2 (6185b6b): mudamos a última linha do app.py para escutar na porta 5026. Os testes e todos os fluxos passaram, mas com o contêiner mapeado na 5025 o curl falhou com "Connection reset by peer", e o docker logs mostrou a API rodando na 5026.

\- v3 (f359ae3): primeiro voltamos o serviço para a imagem v1 (rollback operacional). Depois o aluno A desfez a mudança com git revert do commit 6185b6b, sem apagar o histórico, e publicou a v3. O /saude voltou a responder, agora com "versao":"v3".



\## O que os testes não pegaram

Os testes não pegaram a mudança da porta (de 5025 para 5026) na v2 porque o pytest utiliza o cliente de testes interno do Flask (test\_client()), que chama as rotas diretamente na memória sem abrir nenhuma porta de rede ou executar o bloco app.run(). Para evitar essa falha antes da publicação, adicionaríamos ao pipeline uma etapa de teste de integração (smoke test) que sobe o contêiner mapeado na porta 5025 e faz uma requisição HTTP real com curl para validar se a API responde fora do código.



\## Quem fez o quê

Aluno A (Gabriel Oliveira / gabriel-contadev): Fui o proprietário do repositório (projeto-devops-DUPLA\_25) e responsável pela estrutura inicial da aplicação e pelas automações de validação e publicação (com a variação NOME\_DUPLA = "dupla-25" e MENSAGEM = "Olá, nuvem!"). Criei a API Flask (app.py, requirements.txt e testes iniciais), o fluxo de Integração Contínua (.github/workflows/ci.yml), a página de status automatizada no GitHub Pages (.github/workflows/pages.yml gerando o status.html) e o teste de rota inexistente (app/test\_oliveira.py). Neste encontro, também configurei a visibilidade pública e as permissões do pacote no ghcr.io, realizei o rollback no repositório via git revert para desfazer a falha da porta (5026 para 5025) e publiquei a versão corrigida v3.



Aluno B (Gabriel Antunes de Lavor / lavorgg): Fui responsável por configurar a conteinerização e a entrega contínua de imagens versionadas da dupla (utilizando a variação de porta 5025). Nos encontros anteriores e neste, escrevi o Dockerfile (adicionando os parâmetros ARG e ENV para injetar a versão da aplicação), o .dockerignore e o fluxo de publicação automática .github/workflows/publicar-imagem.yml para o registro ghcr.io. Também criei e publiquei as tags v1 e v2, simulei a falha de alteração de porta (5025 para 5026) na v2 para validar o diagnóstico pelos logs e executei o rollback operacional para a v1 (realizando os testes com Docker em ambiente alternativo devido ao esgotamento da cota mensal gratuita do meu GitHub Codespaces).

