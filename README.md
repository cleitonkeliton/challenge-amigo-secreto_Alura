# 🎁 Amigo Secreto

Aplicação web simples para organizar e sortear nomes de amigos em um jogo de **Amigo Secreto**.  
Ideal para encontros, festas ou grupos que querem distribuir amigos de forma justa e divertida.

---

## 🚀 Funcionalidades

- **Adicionar nomes** facilmente pelo campo de texto e botão "Adicionar".  
- **Validação automática** para evitar entradas vazias ou inválidas.  
- **Lista dinâmica** que atualiza conforme novos nomes são adicionados.  
- **Sorteio aleatório** com resultado exibido na tela de forma clara e destacada.  
- Interface amigável, responsiva e visualmente agradável.

---

## 🛠 Tecnologias Utilizadas

- **HTML5** para estrutura semântica e acessível.  
- **CSS3** com variáveis e flexbox para design moderno e responsivo.  
- **JavaScript (ES6+)** para manipulação do DOM e lógica de sorteio.

---

## 📋 Como Usar a Aplicação

1. No campo de texto, digite o nome de um amigo e clique em **Adicionar**.  
2. O nome será exibido na lista logo abaixo.  
3. Repita para quantos nomes desejar adicionar.  
4. Quando a lista estiver completa, clique em **Sortear amigo**.  
5. O resultado aparecerá destacado na tela.  
6. Para reiniciar, atualize a página.

---

## 🎬 Demonstração (GIF)

Veja abaixo um GIF mostrando o funcionamento do aplicativo:

![Demonstração do Amigo Secreto](assets/amigo-secreto-demo.gif)

---

## ♿ Acessibilidade

- Todos os botões têm labels acessíveis.  
- Uso de cores com contraste adequado para facilitar a leitura.  
- O resultado do sorteio é inserido dentro de um elemento com `aria-live="polite"`, para que leitores de tela anunciem a mudança.

---

## 🔧 Possíveis Melhorias Futuras

- Permitir remoção de nomes da lista.  
- Adicionar confirmação visual antes do sorteio.  
- Salvar a lista no armazenamento local (localStorage) para persistência.  
- Permitir sortear pares de amigos secretos (ex: quem tirou quem).  
- Melhorar a interface com animações e feedback visual.  
- Adicionar testes automatizados.

---

## ❓ FAQ

**P: Posso adicionar nomes duplicados?**  
R: Sim, o sistema permite. Uma melhoria futura seria alertar sobre duplicatas.

**P: O sorteio é realmente aleatório?**  
R: Sim, usamos `Math.random()` do JavaScript para garantir aleatoriedade.

**P: Posso usar esse projeto para eventos maiores?**  
R: Sim, mas para muitas pessoas pode ser interessante otimizar a interface.

---

## 📧 Contato do Desenvolvedor

**Cleiton Keliton da Silva Valdevino**  
📍 Recife – PE, Brasil  
✉️ cleitonkeliton.s@gmail.com  

---

*Este projeto foi criado para demonstrar habilidades em JavaScript, manipulação de DOM, validação de formulários e design responsivo.*
