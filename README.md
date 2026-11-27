/* ================= VARIÁVEIS DE CORES E ESTILO RETRÔ ================= */
:root {
  /* Paleta principal: roxo, branco e cinza escuro */
  --roxo-principal: #7C3AED;
  --roxo-escuro: #5B21B6;
  --roxo-suave: #EDE9FE;
  --branco: #FFFFFF;
  --fundo-claro: #F8F7FC;
  --cinza-escuro: #1F2937;
  --cinza-medio: #374151;

  /* Bordas espessas e sombras sólidas características do estilo retrô */
  --borda-retro: 3px solid var(--cinza-escuro);
  --sombra-retro: 6px 6px 0px var(--cinza-escuro);
  --sombra-retro-hover: 2px 2px 0px var(--cinza-escuro);
  --transicao: all 0.2s ease-in-out;
}

/* ================= RESET E CONFIGURAÇÕES GERAIS ================= */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth; /* Rolagem suave entre as seções */
}

body {
  font-family: 'Space Grotesk', sans-serif;
  background-color: var(--fundo-claro);
  color: var(--cinza-escuro);
  line-height: 1.6;
}

/* Tipografia marcante para títulos e marca */
h1, h2, h3, .logo {
  font-family: 'Archivo Black', sans-serif;
  line-height: 1.2;
}

/* Container centralizado para alinhar todas as seções */
.container {
  width: 90%;
  max-width: 1140px;
  margin: 0 auto;
}

/* ================= BOTÕES E INTERAÇÕES ================= */
.btn {
  display: inline-block;
  padding: 14px 24px;
  font-weight: 700;
  text-decoration: none;
  text-transform: uppercase;
  font-size: 0.9rem;
  letter-spacing: 0.5px;
  border: var(--borda-retro);
  box-shadow: var(--sombra-retro);
  transition: var(--transicao);
  cursor: pointer;
}

/* Simula o pressionamento físico de um botão retrô */
.btn:hover {
  transform: translate(4px, 4px);
  box-shadow: var(--sombra-retro-hover);
}

.btn-primario {
  background-color: var(--roxo-principal);
  color: var(--branco);
}

.btn-primario:hover {
  background-color: var(--roxo-escuro);
}

.btn-secundario {
  background-color: var(--branco);
  color: var(--cinza-escuro);
}

.btn-secundario:hover {
  background-color: var(--roxo-suave);
}

.btn-largura-total {
  width: 100%;
  text-align: center;
}

/* ================= CABEÇALHO E MENU ================= */
.cabecalho {
  background-color: var(--branco);
  border-bottom: var(--borda-retro);
  position: sticky;
  top: 0;
  z-index: 100;
  padding: 16px 0;
}

.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
}

.logo {
  font-size: 1.4rem;
  color: var(--cinza-escuro);
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 8px;
}

.logo-badge {
  background-color: var(--roxo-principal);
  color: var(--branco);
  padding: 4px 8px;
  border: 2px solid var(--cinza-escuro);
  font-size: 0.9rem;
}

.destaque-roxo {
  color: var(--roxo-principal);
}

.menu-lista {
  list-style: none;
  display: flex;
  align-items: center;
  gap: 22px;
}

.menu-lista a {
  text-decoration: none;
  color: var(--cinza-escuro);
  font-weight: 700;
  font-size: 0.98rem;
  transition: var(--transicao);
}

.menu-lista a:hover {
  color: var(--roxo-principal);
}

.menu-lista .btn-nav {
  background-color: var(--cinza-escuro);
  color: var(--branco);
  padding: 8px 16px;
  border: 2px solid var(--cinza-escuro);
}

.menu-lista .btn-nav:hover {
  background-color: var(--roxo-principal);
  color: var(--branco);
}

/* ================= SEÇÃO INICIAL (HERO) ================= */
.hero {
  padding: 70px 0;
  background-image: radial-gradient(var(--cinza-escuro) 1px, transparent 1px);
  background-size: 24px 24px;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 40px;
  align-items: center;
}

.etiqueta-retro {
  display: inline-block;
  background-color: var(--cinza-escuro);
  color: var(--branco);
  padding: 6px 12px;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 1px;
  margin-bottom: 16px;
}

.hero-texto h1 {
  font-size: 2.5rem;
  margin-bottom: 20px;
}

.marca-texto {
  background-color: var(--roxo-principal);
  color: var(--branco);
  padding: 0 10px;
  display: inline-block;
  transform: rotate(-1deg);
  border: 2px solid var(--cinza-escuro);
}

.hero-texto p {
  font-size: 1.08rem;
  background-color: var(--branco);
  padding: 16px;
  border: var(--borda-retro);
  margin-bottom: 28px;
}

.hero-botoes {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

/* Cartão retrô lateral do hobby */
.card-janela {
  background-color: var(--branco);
  border: var(--borda-retro);
  box-shadow: 10px 10px 0px var(--roxo-principal);
}

.janela-topo {
  background-color: var(--cinza-escuro);
  color: var(--branco);
  padding: 10px 14px;
  display: flex;
  align-items: center;
  gap: 8px;
  border-bottom: var(--borda-retro);
}

.bolinha {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: var(--branco);
  display: inline-block;
}

.bolinha:first-child {
  background-color: var(--roxo-principal);
}

.janela-titulo {
  margin-left: auto;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 1px;
}

.janela-corpo {
  padding: 24px;
}

.status-tag {
  color: var(--roxo-principal);
  font-weight: 700;
  font-size: 0.85rem;
  margin-bottom: 8px;
}

.janela-corpo h3 {
  font-size: 1.3rem;
  margin-bottom: 16px;
}

.lista-vantagens {
  list-style: none;
  margin-bottom: 20px;
}

.lista-vantagens li {
  padding: 6px 0;
  border-bottom: 1px dashed var(--cinza-medio);
  font-weight: 600;
}

.info-box {
  background-color: var(--roxo-suave);
  border: 2px solid var(--cinza-escuro);
  padding: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.info-label {
  font-size: 0.8rem;
  font-weight: 700;
}

.info-valor {
  font-family: 'Archivo Black', sans-serif;
  color: var(--roxo-principal);
  font-size: 0.95rem;
}

/* ================= FAIXA DIVISÓRIA ================= */
.faixa-divisoria {
  background-color: var(--cinza-escuro);
  color: var(--branco);
  padding: 14px 0;
  text-align: center;
  font-weight: 700;
  letter-spacing: 2px;
  border-top: var(--borda-retro);
  border-bottom: var(--borda-retro);
}

/* ================= SEÇÃO SOBRE MIM ================= */
.sobre {
  padding: 80px 0;
  background-color: var(--branco);
  border-bottom: var(--borda-retro);
}

.sobre-grid {
  display: grid;
  grid-template-columns: 0.8fr 1.2fr;
  gap: 50px;
  align-items: center;
}

.cracha-perfil {
  background-color: var(--roxo-suave);
  border: var(--borda-retro);
  box-shadow: var(--sombra-retro);
  padding: 24px;
  text-align: center;
}

.cracha-furo {
  width: 50px;
  height: 10px;
  background-color: var(--branco);
  border: 2px solid var(--cinza-escuro);
  border-radius: 10px;
  margin: 0 auto 14px auto;
}

.cracha-header {
  background-color: var(--cinza-escuro);
  color: var(--branco);
  font-size: 0.75rem;
  font-weight: 700;
  padding: 4px;
  letter-spacing: 1px;
  margin-bottom: 16px;
}

.cracha-avatar {
  width: 80px;
  height: 80px;
  background-color: var(--roxo-principal);
  color: var(--branco);
  font-family: 'Archivo Black', sans-serif;
  font-size: 1.8rem;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 12px auto;
  border: var(--borda-retro);
}

.cracha-subtitulo {
  color: var(--roxo-escuro);
  font-weight: 700;
  margin-bottom: 16px;
}

.cracha-dados {
  list-style: none;
  text-align: left;
  background-color: var(--branco);
  border: 2px solid var(--cinza-escuro);
  padding: 12px;
}

.cracha-dados li {
  padding: 6px 0;
  border-bottom: 1px solid #E5E7EB;
  font-size: 0.95rem;
}

.cracha-dados li:last-child {
  border-bottom: none;
}

.etiqueta-roxa {
  display: inline-block;
  background-color: var(--roxo-suave);
  color: var(--roxo-escuro);
  border: 2px solid var(--cinza-escuro);
  padding: 4px 12px;
  font-weight: 700;
  font-size: 0.8rem;
  margin-bottom: 12px;
}

.sobre-texto h2 {
  font-size: 2.1rem;
  margin-bottom: 18px;
}

.sobre-texto p {
  font-size: 1.05rem;
  margin-bottom: 16px;
  color: var(--cinza-medio);
}

/* ================= SEÇÃO CONTEÚDOS (CARDS) ================= */
.conteudos {
  padding: 80px 0;
}

.secao-cabecalho {
  text-align: center;
  max-width: 680px;
  margin: 0 auto 48px auto;
}

.secao-cabecalho h2 {
  font-size: 2.1rem;
  margin-bottom: 12px;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 28px;
}

.card-tema {
  border: var(--borda-retro);
  box-shadow: var(--sombra-retro);
  padding: 26px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: var(--transicao);
}

.card-tema:hover {
  transform: translate(-3px, -5px);
  box-shadow: 10px 10px 0px var(--roxo-principal);
}

.card-roxo-claro {
  background-color: var(--roxo-suave);
}

.card-branco {
  background-color: var(--branco);
}

.card-topo {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
}

.card-numero {
  font-family: 'Archivo Black', sans-serif;
  font-size: 1.5rem;
  color: var(--roxo-principal);
}

.card-selo {
  background-color: var(--cinza-escuro);
  color: var(--branco);
  font-size: 0.7rem;
  font-weight: 700;
  padding: 4px 8px;
  letter-spacing: 1px;
}

.card-tema h3 {
  font-size: 1.35rem;
  margin-bottom: 12px;
}

.card-tema p {
  font-size: 0.98rem;
  margin-bottom: 24px;
  color: var(--cinza-medio);
}

.btn-card {
  background-color: var(--branco);
  color: var(--cinza-escuro);
  text-align: center;
  padding: 10px 16px;
  font-size: 0.85rem;
}

.btn-card:hover {
  background-color: var(--roxo-principal);
  color: var(--branco);
}

/* ================= SEÇÃO PANORAMA (TABELA E ROTEIRO) ================= */
.panorama {
  padding: 80px 0;
  background-color: var(--branco);
  border-top: var(--borda-retro);
}

/* Permite rolagem horizontal em telas estreitas sem quebrar o layout */
.tabela-container {
  overflow-x: auto;
  margin-bottom: 36px;
}

.tabela-politica {
  width: 100%;
  border-collapse: collapse;
  background-color: var(--fundo-claro);
  border: var(--borda-retro);
  box-shadow: var(--sombra-retro);
}

.tabela-politica th {
  background-color: var(--cinza-escuro);
  color: var(--branco);
  text-align: left;
  padding: 14px 18px;
  font-size: 0.95rem;
  border-bottom: var(--borda-retro);
}

.tabela-politica td {
  padding: 14px 18px;
  border-bottom: 2px solid var(--cinza-escuro);
  font-size: 0.96rem;
}

/* Alterna a cor de fundo das linhas da tabela */
.tabela-politica tbody tr:nth-child(even) {
  background-color: var(--roxo-suave);
}

/* Destaca a linha ao passar o mouse */
.tabela-politica tbody tr:hover {
  background-color: var(--branco);
}

.roteiro-box {
  background-color: var(--roxo-suave);
  border: var(--borda-retro);
  box-shadow: var(--sombra-retro);
  padding: 28px;
}

.roteiro-box h3 {
  font-size: 1.3rem;
  margin-bottom: 16px;
}

.lista-roteiro {
  padding-left: 22px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  font-size: 1rem;
}

/* ================= SEÇÃO CONTATO ================= */
.contato {
  padding: 80px 0;
  background-color: var(--roxo-principal);
  border-top: var(--borda-retro);
}

.contato-box {
  background-color: var(--branco);
  border: var(--borda-retro);
  box-shadow: 12px 12px 0px var(--cinza-escuro);
  padding: 40px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  align-items: center;
}

.etiqueta-branca {
  display: inline-block;
  background-color: var(--roxo-suave);
  color: var(--roxo-escuro);
  border: 2px solid var(--cinza-escuro);
  padding: 4px 10px;
  font-weight: 700;
  font-size: 0.8rem;
  margin-bottom: 12px;
}

.contato-info h2 {
  font-size: 2rem;
  margin-bottom: 16px;
}

.campo-grupo {
  margin-bottom: 16px;
}

.campo-grupo label {
  display: block;
  font-weight: 700;
  margin-bottom: 6px;
  font-size: 0.9rem;
}

.campo-grupo input,
.campo-grupo select,
.campo-grupo textarea {
  width: 100%;
  padding: 12px;
  border: var(--borda-retro);
  font-family: 'Space Grotesk', sans-serif;
  font-size: 1rem;
  background-color: var(--fundo-claro);
}

.campo-grupo input:focus,
.campo-grupo select:focus,
.campo-grupo textarea:focus {
  outline: none;
  background-color: var(--roxo-suave);
}

/* ================= RODAPÉ ================= */
.rodape {
  background-color: var(--cinza-escuro);
  color: var(--branco);
  padding: 36px 0;
  border-top: var(--borda-retro);
}

.rodape-conteudo {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.rodape-marca strong {
  font-family: 'Archivo Black', sans-serif;
  font-size: 1.2rem;
  color: var(--roxo-suave);
}

.rodape-academico {
  text-align: right;
  font-size: 0.9rem;
}

/* ================= RESPONSIVIDADE PARA CELULARES E TABLETS ================= */
@media (max-width: 850px) {
  .hero-grid,
  .sobre-grid,
  .contato-box {
    grid-template-columns: 1fr;
  }

  .hero-texto h1 {
    font-size: 2rem;
  }

  .nav-container {
    flex-direction: column;
  }

  .menu-lista {
    gap: 12px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .rodape-conteudo {
    flex-direction: column;
    text-align: center;
  }

  .rodape-academico {
    text-align: center;
  }
}
