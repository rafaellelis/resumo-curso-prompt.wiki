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
Exemplo 2: O que é foco?  
Exemplo 3: O que é motivação?  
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
