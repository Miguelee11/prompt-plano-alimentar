# Plano Alimentar com IA

Prompt que mantém uma página de acompanhamento de emagrecimento. Você envia informações por texto, áudio, foto ou vídeo, e a IA registra os dados, calcula a meta calórica, monta o cardápio com o que há em casa e avisa quando algo está acabando.

> **Importante:** é uma ferramenta de organização para adultos e não substitui nutricionista ou médico. Procure um profissional antes de usar em caso de doença, gestação, amamentação, uso de medicação ou histórico de transtorno alimentar. Não use para menores de 18 anos.

## O que o prompt faz

- **Metas:** calcula o gasto pela fórmula de Mifflin-St Jeor, com piso de calorias e ritmo de perda limitado
- **Cardápio:** usa primeiro os alimentos da despensa e completa com valores da Tabela TACO
- **Alertas de estoque:** crítico, atenção e meta em risco
- **Lista de compras:** arquivo `.docx` agrupado por seção do mercado
- **Medidas e exercícios:** histórico, gráfico e estimativa de gasto
- **Suplementação:** sugestões com o motivo, sempre para confirmar com um profissional

## Arquivos

```
prompt.md              # Prompt completo
ficha-inicial.md       # Ficha de perfil para preencher na primeira conversa
plano-alimentar.html   # Modelo da página de acompanhamento (em branco)
README.md              # Este arquivo
```

## Como usar

1. **Crie um projeto** no Claude e cole o conteúdo de `prompt.md` nas instruções.
2. **Adicione** `ficha-inicial.md` e `plano-alimentar.html` aos arquivos do projeto.
3. **Preencha a ficha** e envie na primeira conversa.
4. **Peça para publicar a página** e guarde o link.
5. **Envie as informações do dia a dia.** A página é atualizada a cada registro.

### Exemplos de mensagens

- `Pesei 84,2 kg hoje`
- `Comprei 12 ovos, 1 kg de arroz e 500 g de aveia`
- `Fiz 40 minutos de caminhada rápida`
- `Monte meu cardápio de amanhã`
- `Gere a lista de compras da semana`

## Limitações e cuidados

- **Feito para o Claude:** a página salva os dados pelo banco de dados dos artifacts. Aberta direto no navegador, ela aparece vazia e não grava.
- **Estimativas:** calorias por foto e gasto de exercício são aproximados.
- **Privacidade:** peso, medidas e hábitos são dados de saúde. Não publique a ficha preenchida nem compartilhe o link da página sem querer.
