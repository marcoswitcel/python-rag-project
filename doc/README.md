# Documentação

## Metas

* Conseguir obter respostas baseadas nos conteúdos dos livros indexados.

## Milestones

- [x] Criar a estrutura basica da aplicação FastAPI e connectar no banco vetorial (Qdrant)
- [x] Recuperar blocos de texto a partir de uma pergunta
- [ ] Carregar o conteúdo de um livro e avaliar qualidade da carga
- [ ] Garantir a qualidade dos blocos de texto recuperados e a relação com a pergunta
- [ ] Carregar o conteúdo de todos os livros
- [ ] Testar com a LLM integrada e avaliar qualidade das respostas

## Tarefas

- [ ] Testar configurações de carga e carregar o conteúdo de um livro. Testar estratégia de "chuncking" dos blocos.
- [ ] Uma vez definida a forma de carregar o conteúdo aplicar o processo a todos os livros
- [ ] Testar qualidade das respostas considerando o conteúdo do livro carregado
- [ ] Fazer a integração com a LLM
- [ ] Avaliar métodos de testes para avaliar a qualidade das respostas de forma automática
