# Projeto e repositório

## Quando usar Git

Use quando o projeto possuir arquivos que precisam de histórico, colaboração, recuperação ou publicação controlada. Não inicialize repositório apenas para responder uma pergunta.

## Procedimento

1. Verifique se a pasta já pertence a um repositório válido.
2. Inspecione mudanças e preserve trabalho não relacionado.
3. Crie `README.md` com objetivo, estrutura, agente responsável e estado.
4. Crie `.gitignore` proporcional ao projeto.
5. Faça busca por credenciais e arquivos sensíveis antes de repositório público.
6. Confirme plataforma, conta, nome e visibilidade.
7. Confirme identidade local de commit; não altere configuração global sem pedido.
8. Inicialize branch principal conforme convenção.
9. Revise staged diff e estatísticas.
10. Faça commit descritivo.
11. Crie remoto e push apenas após autorização.
12. Verifique branch, remoto, visibilidade, commit e working tree.

## Repositório público

Antes de publicar, verifique:

- tokens, chaves, senhas e `.env`;
- dados pessoais e materiais confidenciais;
- licenças de fontes e imagens;
- referências locais absolutas que prejudiquem portabilidade;
- arquivos grandes;
- material cancelado que não deveria ser público.

## Commits

Agrupe mudança coerente. Mensagem deve explicar resultado, por exemplo:

```text
feat: initialize brand operating system
docs: record approved brand architecture
feat: add project manager agent
design: add branding board iteration
```

Não use push anterior como autorização permanente para novos pushes.

