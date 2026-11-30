# Simulador de AFND e AFND-ε

Trabalho da disciplina de Computabilidade (UNISC), feito por Pablo Renan Nichterwistz, João Pedro Chagas e João Vitor Kaspary.

O simulador permite especificar um Autômato Finito Não Determinístico (com ou sem transições ε), salvar e abrir o autômato em arquivo JSON e executar uma sentença passo a passo, acompanhando a árvore de execução até o resultado **ACEITA** ou **REJEITADA**.

## Como executar

1. Abra o arquivo `index.html` em um navegador atualizado (Chrome, Edge ou Firefox).
   Não precisa instalar nada nem rodar servidor.
2. A árvore de execução usa a biblioteca Cytoscape.js, que é baixada da internet.
   Sem internet, o resto do simulador funciona, mas a árvore não aparece.

## Como usar

1. Escolha um autômato:
   - no seletor **Exemplo**, ou
   - em **Abrir JSON**, com um arquivo da pasta `exemplos/`, ou
   - montando um novo no cartão **Especificação** (alfabeto, estados, **Montar tabela**, estado inicial, finais e tabela δ) e clicando em **Aplicar ao simulador**.
2. Digite a sentença e clique em **Iniciar**.
3. Use **Próximo passo** para avançar um símbolo de cada vez, ou **Executar tudo**.
4. Para salvar o autômato do editor, clique em **Salvar JSON**.

Na tabela δ, os destinos de uma célula são separados por vírgula (ex.: `q0, q1`), e a coluna `ε` guarda as transições vazias.

## Exemplos prontos (pasta `exemplos/`)

| Arquivo | O que reconhece |
|---|---|
| `numeros-reais.json` | Números reais com sinal opcional e notação científica opcional (ex.: `-3.5e+10`) |
| `palavras-chave.json` | Palavras-chave `if`, `int`, `for`, `float`, `while`, `else`, `return` |
| `termina-em-abb.json` | Palavras sobre {a, b} que terminam em `abb` (AFND) |
| `a-estrela-b-estrela.json` | Zero ou mais `a` seguidos de zero ou mais `b` (AFND-ε) |

## Testes (opcional)

Com o Node.js instalado, na pasta do projeto:

```
node testes/testar-motor.js
node testes/testar-especificacao.js
```

## Estrutura

```
index.html                 página do simulador
css/estilo.css             estilos
js/motor.js                motor de simulação (não determinismo e transições ε)
js/especificacao.js        editor, validação e arquivos JSON
js/tela.js                 tela de execução e árvore
exemplos/                  autômatos de exemplo
testes/                    testes automatizados
docs/MOTOR.md              documentação do motor
Relatorio_Simulador_AFND.pdf   relatório do trabalho
```
