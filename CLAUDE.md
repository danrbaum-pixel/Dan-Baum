# Instruções do projeto — Contábil Varejo

## Documentação viva

[DOCUMENTACAO.md](DOCUMENTACAO.md) descreve toda a aplicação (`Controle_Organograma.html`) e é a fonte de referência do projeto. Leia antes de mexer no código.

**Toda alteração em `Controle_Organograma.html` deve ser registrada em `DOCUMENTACAO.md`, no mesmo passo da alteração — não ao final de várias mudanças, não em outra sessão.** Isso significa duas coisas, sempre as duas:

1. **Atualizar as seções afetadas** (1 a 9) para que descrevam o sistema como ele passou a ser. Se um campo do modelo de dados mudou, a seção 4 muda junto. Se uma aba ganhou funcionalidade, a seção 6 muda junto. A documentação nunca deve descrever um sistema que não existe mais.
2. **Acrescentar uma entrada em "10. Histórico de alterações"**, no topo da lista (mais recente primeiro), no formato:

```markdown
### AAAA-MM-DD — Título curto do que mudou
- O que mudou, onde (arquivo/função/linha) e por quê.
```

Use a data absoluta do dia, nunca "hoje" ou "ontem".

### O que registrar

Mudanças de comportamento, de modelo de dados, de estrutura ou de dependências. Correções de bug: registre o que estava errado e o que passou a acontecer.

### O que não registrar

Ajustes puramente cosméticos que não mudam o que o sistema faz (indentação, renomear uma variável local). Na dúvida, registre — o histórico é barato e a memória não.

## Contexto do projeto

- Arquivo único, sem build e sem servidor: HTML + CSS + JS no mesmo `.html`. Não introduza etapa de build nem dependência instalada sem combinar antes.
- Interface toda em português (pt-BR). Mantenha rótulos, mensagens e comentários no mesmo idioma do código existente.
- Não é um repositório git — não há histórico de commits para consultar. Por isso o histórico em `DOCUMENTACAO.md` é o único registro do que mudou e quando.
