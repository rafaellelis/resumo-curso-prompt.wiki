Essas técnicas definem **quantos exemplos você fornece** à IA antes de ela gerar uma resposta. Quanto mais exemplos, maior a consistência.

---

## 1. **Zero-shot**

- ✅ **Descrição:** Nenhum exemplo fornecido.
- ✅ **Uso:** Tarefas simples ou diretas.
- ✅ **Exemplo:**
```txt
Crie uma legenda para uma foto de uma cafeteria artesanal.
```

---

## 2. **One-shot**

- ✅ **Descrição:** Um exemplo fornecido.
- ✅ **Uso:** Quando deseja um **modelo específico** de resposta.
- ✅ **Exemplo:**
```txt
Legenda: Nada como começar o dia com um café especial, feito com carinho.  
Agora crie outra legenda com estilo semelhante.
```

---

## 3. **Few-shot**

- ✅ **Descrição:** Dois ou mais exemplos fornecidos.
- ✅ **Uso:** Respostas com estrutura consistente e tom definido.
- ✅ **Exemplo:**
```txt
Exemplo 1: O que é produtividade?  
Resposta 1: É a capacidade de produzir mais resultados com menos esforço, usando melhor os recursos disponíveis.  

Exemplo 2: O que é foco?  
Resposta 2: Foco é a habilidade de direcionar sua atenção para uma tarefa sem se distrair com estímulos externos.  

Exemplo 3: O que é motivação?  
Resposta 3: Motivação é a energia interna que impulsiona uma pessoa a agir em direção a um objetivo.

Agora me responda: O que é disciplina?  
```

---

## 🎯 Quando usar cada um?

| Técnica     | Quando usar                         | Nível de controle |
|-------------|--------------------------------------|-------------------|
| Zero-shot   | Pedidos simples e diretos           | Baixo             |
| One-shot    | Precisa replicar um modelo específico | Médio             |
| Few-shot    | Alta consistência e tom definido     | Alto              |

---

## ✅ Conclusão

Quanto **mais exemplos**, mais precisa e padronizada será a resposta.

> Use **few-shot prompting** quando precisar de estrutura, tom e formato bem definidos.
