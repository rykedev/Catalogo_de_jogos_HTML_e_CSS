# GameDex

O **GameDex** é uma aplicação web front-end desenvolvida para o gerenciamento e catalogação de jogos e desenvolvedoras. Com uma interface temática retrô inspirada em uma TV clássica, o projeto oferece uma experiência visual vibrante e responsiva.

---

## Funcionalidades

* **Tela de Login (`index.html`):** Autenticação simulada com redirecionamento direto para o menu principal.
* **Menu Principal (`menu.html`):** Navegação centralizada entre os módulos de cadastro e visualização.
* **Cadastro de Desenvolvedoras (`registrar-desenvolvedoras.html`):** Formulário para registro de estúdios (nome, país, porte e logo) e listagem em tabela com opções de visualização de jogos, edição e exclusão.
* **Cadastro de Jogos (`registrar-jogos.html`):** Formulário completo para adição de títulos (nome, gênero, desenvolvedora, capa, plataforma, link de trailer no YouTube e sinopse) acompanhado de tabela de registros.
* **Catálogo e Filtros (`seus-registros.html`):** Visualização geral dos jogos cadastrados com barra de busca textual e filtros por desenvolvedora e gênero.

---

## Identidade Visual

O design do **GameDex** destaca-se pelo uso de uma moldura fixa em formato de televisão (`.tv-border`) sobreposta às telas, mantendo o conteúdo rolável em seu interior.

* **Tipografia:** [Fredoka](https://fonts.google.com/specimen/Fredoka) (pesos 500, 600 e 700) via Google Fonts.
* **Paleta de Cores Principal:**
  * **Vinho:** `#a30f5b` (painéis, bordas e sombras)
  * **Rosa Vivo:** `#ff1f8f` / `#ff2f8e` (botões de ação e destaques)
  * **Verde Lima:** `#c9f03a` / `#c6ea2f` (títulos, inputs e cartões secundários)
  * **Texto Escuro:** `#3d0a24` (contraste em fundos claros)

---

## Estrutura de Arquivos

```text
GameDex/
├── index.html                        # Tela inicial de Login
├── style.css                         # Estilos da tela de Login
├── menu.html                         # Tela de Menu Principal
├── menu.css                          # Estilos do Menu Principal
├── registrar-desenvolvedoras.html    # Tela de cadastro e listagem de desenvolvedoras
├── registrar-desenvolvedoras.css     # Estilos da tela de desenvolvedoras
├── registrar-jogos.html            # Tela de cadastro e listagem de jogos
├── registrar-jogos.css             # Estilos da tela de jogos
├── seus-registros.html               # Tela de consulta e filtragem do catálogo
├── seus-registros.css                # Estilos da tela de registros
└── assets/                           # Imagens de fundo, logos, capas e borda da TV
```

---

## Como Executar o Projeto

Por ser um projeto estático construído exclusivamente com **HTML5** e **CSS3**, não há necessidade de instalação de dependências ou servidores complexos:

1. Faça o download ou clone este repositório.
2. Certifique-se de que a pasta `assets/` esteja no mesmo diretório dos arquivos `.html` e `.css`.
3. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).
4. Na tela de login, preencha qualquer usuário e senha e pressione **Enter** para acessar o menu principal.

---

## Tecnologias Utilizadas

* **HTML5 Semântico:** Estruturação das páginas, formulários e tabelas.
* **CSS3 Moderno:** Uso de Variáveis CSS (`:root`), Flexbox, CSS Grid, unidades responsivas (`clamp`), seletores customizados e suporte a `prefers-reduced-motion`.
* **Google Fonts:** Integração da fonte *Fredoka*.

---

## Observações

* Atualmente, o projeto contempla a camada de **interface (Front-end)** com dados estáticos de exemplo (como *Rockstar Games*, *Nintendo*, *GTA 6* e *TLoZ: Ocarina of Time*).
* Os formulários e botões de ação (`Editar`, `Excluir`, `Filtrar`, `Cadastrar`) estão estruturados para futura integração com JavaScript ou um Back-end/Banco de Dados.
