from pathlib import Path

content = r'''<div align="center">

  <img src="logo-mdc.png" alt="Logo Mundo Conectado" width="170">

  <h1>🌎 Mundo Conectado</h1>
  <h3>A Visão Digital dos Continentes</h3>

  <p><strong>Explore o mundo, descubra países e conecte conhecimento e tecnologia.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  </p>

  <p>
    <a href="https://github.com/campanerutii/feiradeciencias2025">Repositório</a>
    ·
    <a href="#sobre-o-projeto">Sobre</a>
    ·
    <a href="#funcionalidades">Funcionalidades</a>
    ·
    <a href="#como-executar">Como executar</a>
  </p>

</div>

---

<h2 id="sobre-o-projeto">🌐 Sobre o projeto</h2>

<p>
  <strong>Mundo Conectado — A Visão Digital dos Continentes</strong> é um projeto desenvolvido para a Feira de Ciências de 2025, no Colégio Pentágono.
</p>

<p>
  A proposta é apresentar informações sobre os continentes e seus países por meio de uma experiência digital e interativa. O site reúne conteúdos visuais e recursos de navegação para que os visitantes possam explorar diferentes regiões do mundo.
</p>

<p>
  O projeto também conta com uma área de loja que apresenta uma simulação de compra, aproximando a experiência da feira de uma aplicação web.
</p>

<h2 id="funcionalidades">✨ Funcionalidades</h2>

<table>
  <tr>
    <td width="50%">
      <h3>🏠 Página inicial</h3>
      <p>Apresentação do projeto e navegação entre as seções do site.</p>
    </td>
    <td width="50%">
      <h3>🖼️ Galeria de imagens</h3>
      <p>Galeria de paisagens com recurso de visualização ampliada (Lightbox).</p>
    </td>
  </tr>
  <tr>
    <td>
      <h3>🌱 Conteúdo interativo</h3>
      <p>Seção sobre natureza e carrossel de conteúdo.</p>
    </td>
    <td>
      <h3>📱 Navegação responsiva</h3>
      <p>Menu adaptado para facilitar a navegação em diferentes tamanhos de tela.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>🛍️ Área de compras</h3>
      <p>Página complementar com uma experiência de compra simulada para a proposta da feira.</p>
    </td>
  </tr>
</table>

<h2 id="tecnologias">🛠️ Tecnologias e recursos</h2>

<table>
  <thead>
    <tr>
      <th>Tecnologia / recurso</th>
      <th>Aplicação no projeto</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><strong>HTML5</strong></td><td>Estruturação das páginas.</td></tr>
    <tr><td><strong>CSS3</strong></td><td>Estilização e organização visual das interfaces.</td></tr>
    <tr><td><strong>JavaScript</strong></td><td>Interações e funcionalidades do site.</td></tr>
    <tr><td><strong>Swiper.js</strong></td><td>Carrosséis de conteúdo.</td></tr>
    <tr><td><strong>Font Awesome</strong></td><td>Ícones da interface.</td></tr>
    <tr><td><strong>Google Fonts</strong></td><td>Tipografia.</td></tr>
  </tbody>
</table>

<h2 id="estrutura">📁 Estrutura do projeto</h2>

<pre>
feiradeciencias2025/
│
├── images/              Recursos visuais e imagens
├── site-da-loja/        Arquivos da área de compras
├── index.html           Página principal
├── estilo.css           Estilos da página principal
├── site.js              Funcionalidades JavaScript
├── logo-mdc.png         Identidade visual
└── README.md            Documentação do projeto
</pre>

<h2 id="como-executar">🚀 Como executar localmente</h2>

<ol>
  <li>
    <strong>Clone o repositório:</strong>
    <pre>git clone https://github.com/campanerutii/feiradeciencias2025.git</pre>
  </li>
  <li>
    <strong>Acesse a pasta do projeto:</strong>
    <pre>cd feiradeciencias2025</pre>
  </li>
  <li>
    <strong>Abra o arquivo <code>index.html</code></strong> no navegador. Se preferir, utilize a extensão Live Server no Visual Studio Code.
  </li>
</ol>

<p><em>Observação: alguns recursos externos podem depender de conexão com a internet.</em></p>

<h2 id="contexto">🎓 Contexto acadêmico</h2>

<p>
  O projeto foi desenvolvido em equipe como atividade da Feira de Ciências de 2025. A construção do site permitiu aplicar conhecimentos de desenvolvimento web em uma situação prática, trabalhando a estruturação de páginas, estilização, interatividade e organização de conteúdo.
</p>

<h2 id="aprendizados">💡 Aprendizados e desenvolvimento</h2>

<ul>
  <li>Estruturação de páginas com HTML.</li>
  <li>Criação e estilização de interfaces com CSS.</li>
  <li>Implementação de interações com JavaScript.</li>
  <li>Organização de arquivos e recursos de um projeto web.</li>
  <li>Uso de bibliotecas externas para adicionar recursos à interface.</li>
  <li>Colaboração no desenvolvimento de um projeto em equipe.</li>
</ul>

<h2 id="equipe">👥 Equipe</h2>

<p>
  Projeto desenvolvido em equipe por estudantes do curso Técnico em Informática do Colégio Pentágono, para a Feira de Ciências de 2025.
</p>

<h2 id="observacao">📌 Observação</h2>

<p>
  Este é um projeto acadêmico e demonstrativo. A funcionalidade de compra faz parte da experiência simulada da feira e não representa uma operação comercial real.
</p>

<hr>

<div align="center">
  <p><strong>🌎 Mundo Conectado</strong></p>
  <p>Feira de Ciências 2025 · Desenvolvido com curiosidade e tecnologia.</p>
</div>
'''

path = Path("/mnt/data/README.md")
path.write_text(content, encoding="utf-8")
print(f"Arquivo criado: {path}")
