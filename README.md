# 📚 Defensoria de Cartilhas

> Loja virtual de cartilhas educativas da Defensoria Pública | desenvolvida como trabalho acadêmico no **Senac**, Desenvolvimento de Software.


---

## 📸 Preview do Projeto

<p align="center">
  <img src="docs/imagens/hero.png" alt="Hero" width="900"/>
</p>

<p align="center">
  <img src="docs/imagens/catalogo.png" alt="Catálogo de Cartilhas" width="900"/>
</p>

<p align="center">
  <img src="docs/imagens/destaque.png" alt="Detaques das Cartilhas" width="900"/>
</p>


---

## 📌 Sobre o Projeto

A **Defensoria de Cartilhas** é uma loja virtual de cartilhas educativas desenvolvida para simular uma plataforma digital da Defensoria Pública, onde cidadãos podem explorar, favoritar, avaliar e baixar materiais informativos sobre seus direitos.

O projeto foi criado inteiramente com **HTML, CSS e JavaScript puros**, sem frameworks, e faz uso extensivo de **localStorage** para persistência de dados no lado do cliente — simulando funcionalidades que, em um sistema real, seriam gerenciadas por um backend e banco de dados.

O catálogo conta com **32 cartilhas** carregadas dinamicamente via JavaScript, com sistema de filtros, busca avançada, paginação, favoritos, avaliações, modo escuro, área administrativa e muito mais.

---

## 🎯 Objetivos do Projeto

- Consolidar os conhecimentos de HTML semântico, CSS e JavaScript adquiridos durante a formação
- Desenvolver uma aplicação funcional e interativa sem uso de frameworks
- Simular funcionalidades avançadas de uma plataforma real utilizando apenas recursos do navegador
- Criar uma interface responsiva, acessível e visualmente coerente com o tema educacional
- Praticar organização de código, modularização e boas práticas de desenvolvimento front-end

---

## ⚙️ Funcionalidades Implementadas

###  Página Inicial
- Banner principal chamativo com apresentação da loja
- Menu de navegação com links para todas as seções
- Destaque para cartilhas mais recentes e mais populares

###  Catálogo de Cartilhas
- Exibição de todas as **32 cartilhas** com imagem de capa, título e descrição
- Cartilhas carregadas **dinamicamente via JavaScript** a partir de um array de objetos
- Botão "Ver mais" em cada card abrindo um **modal com detalhes completos**

###  Busca Avançada com Filtros Combinados
- Filtro por **categoria / tema**
- Filtro por **tags múltiplas** — cada cartilha pode ter mais de uma categoria
- Filtro por **data de publicação** (mais recentes ou mais antigas)
- Campo de **busca por nome ou palavras-chave**
- Resultados atualizados **em tempo real** conforme os filtros são aplicados

###  Sistema de Favoritos
- Adicione qualquer cartilha à sua lista de favoritos
- Favoritos **persistem no localStorage** mesmo após fechar o navegador
- Página exclusiva **"Minhas Cartilhas Favoritas"** com todos os itens salvos

### ⬇ Download Simulado
- Botão **"Baixar Cartilha"** em cada item do catálogo
- Modal de confirmação antes de iniciar o download
- **Contador de downloads** por cartilha armazenado em localStorage

###  Modo Claro / Escuro
- Alternância entre tema claro e escuro com botão dedicado
- Preferência do usuário **salva no localStorage** para persistir entre sessões

###  Paginação
- Cartilhas exibidas em páginas para melhor organização e performance
- Suporte a **paginação numérica** para navegar entre grupos de cartilhas

###  Área Administrativa (Modo Admin)
- Usuário consegue acesso colocando login: Admin e senha: "pode ser qualquer uma"
- Funcionalidades exclusivas do administrador:
  - ➕ Adicionar nova cartilha via formulário
  - ✏️ Editar cartilhas existentes
  - 🗑️ Remover cartilhas do catálogo

###  Sistema de Avaliação e Comentários
- Avalie qualquer cartilha com **notas de 1 a 5 estrelas**
- Envie comentários na página de detalhes de cada cartilha
- Avaliações e comentários **armazenados localmente** e exibidos abaixo da descrição

###  Resumo de Acesso
- Painel que exibe **quantas cartilhas foram visualizadas** pelo usuário
- Histórico de acesso registrado via **sessionStorage / localStorage**

###  Design e Experiência
- Layout totalmente **responsivo** (mobile, tablet e desktop)
- **Animações suaves** em elementos com CSS e AOS.js
- Tipografia legível, cores harmônicas e visual coerente com o tema educacional
- HTML semântico e CSS organizado com classes reutilizáveis

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Para quê serve |
|---|---|
| **HTML5** | Estrutura semântica de todas as páginas da aplicação |
| **CSS3** | Estilização, layout responsivo, temas claro/escuro e animações |
| **JavaScript** | Lógica da aplicação, carregamento dinâmico das cartilhas e manipulação do DOM |
| **localStorage** | Persistência de favoritos, preferências de tema, downloads e avaliações |
| **sessionStorage** | Registro de visualizações por sessão do usuário |
| **AOS.js** | Animações suaves ao rolar a página |
| **SweetAlert** | Modais e alertas estilizados para feedback ao usuário |

---

## 🧠 Diferenciais do Projeto

-  **32 cartilhas** com dados completos carregadas dinamicamente via JavaScript
-  Sistema de **busca e filtros combinados** com atualização em tempo real
-  Suporte a **múltiplas tags** por cartilha com filtragem cruzada
-  **Persistência total** de dados via localStorage sem backend
-  **Área administrativa** protegida por senha com CRUD simulado
-  **Sistema de avaliação** com estrelas e comentários por cartilha
-  **Painel de acesso** registrando o histórico de visualizações do usuário
-  **Dark mode** com memória de preferência entre sessões

---

## 📁 Estrutura do Projeto

```
defensoria-cartilhas/
├── index.html              # Página inicial
├── catalogo.html           # Catálogo de cartilhas
├── favoritos.html          # Página de favoritos
├── admin.html              # Área administrativa
├── assets/
│   ├── css/
│   │   └── style.css       # Estilo principal
│   ├── js/
│   │   ├── main.js         # Lógica principal
│   │   ├── cartilhas.js    # Array de cartilhas
│   │   ├── filtros.js      # Sistema de busca e filtros
│   │   ├── favoritos.js    # Sistema de favoritos
│   │   └── admin.js        # Área administrativa
│   └── img/
│       └── cartilhas/      # Imagens das cartilhas
└── docs/
    └── imagens/            # Imagens para o README
```

---

## 🚀 Como Rodar Localmente

Por se tratar de um projeto com HTML, CSS e JavaScript puros, não é necessário instalar dependências.

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/defensoria-cartilhas.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd defensoria-cartilhas
   ```

3. **Abra no navegador:**
   - Abra o arquivo `index.html` diretamente no navegador, **ou**
   - Use a extensão **Live Server** (VS Code) para melhor experiência:
     ```
     Clique com botão direito no index.html → "Open with Live Server"
     ```


## 👥 Equipe de Desenvolvimento

Projeto desenvolvido em grupo como trabalho acadêmico no **Senac — Desenvolvimento de Software**:

| Nome | GitHub |
|---|---|
| Jhonatan Pedro | [@Jhonatan-Pedro](https://github.com/Jhonatan-Pedro) |
| Guilherme Oliveira | [@dripzinnnnakak](https://github.com/dripzinnnnakak) |
| Pedro Paulo | [@SkinlessIowa](https://github.com/SkinlessIowa) |

---

## 📄 Licença

Distribuído sob a licença MIT. Consulte o arquivo [`LICENSE.txt`](LICENSE.txt) para mais informações.

---

© 2026 Defensoria Cartilhas. Desenvolvido por Jhonatan Pedro, Guilherme Oliveira e Pedro Paulo.