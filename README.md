<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dashboard Executivo - EPO Certificada Manutenção Presidente Prudente (v4)</title>
<style>
  :root {
    --claro-red: #DA291C;
    --dark-bg: #1E2229;
    --card-bg: #FFFFFF;
    --bg-page: #F3F4F6;
    --text-main: #111827;
    --text-muted: #6B7280;
    --green-bg: #DCFCE7;
    --green-txt: #166534;
    --red-bg: #FEE2E2;
    --red-txt: #991B1B;
    --blue-bg: #DBEAFE;
    --blue-txt: #1E40AF;
  }
  * { box-sizing: border-box; font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; }
  body { margin: 0; background: var(--bg-page); color: var(--text-main); }
  header {
    background: linear-gradient(90deg, var(--claro-red) 0%, #A61C12 100%);
    color: white; padding: 18px 28px; display: flex; justify-content: space-between; align-items: center;
    box-shadow: 0 2px 8px rgba(0,0,0,0.15); flex-wrap: wrap; gap: 10px;
  }
  header h1 { margin: 0; font-size: 1.35rem; letter-spacing: 0.5px; }
  header span { font-size: 0.85rem; opacity: 0.9; }
  .container { max-width: 1500px; margin: 20px auto; padding: 0 20px; }
  
  /* Barra de Ferramentas */
  .toolbar {
    background: var(--card-bg); border-radius: 10px; padding: 14px 18px; margin-bottom: 18px;
    box-shadow: 0 1px 4px rgba(0,0,0,0.08); display: flex; flex-wrap: wrap; gap: 10px; align-items: center;
    justify-content: space-between;
  }
  .toolbar-group { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
  .toolbar input[type="text"] {
    min-width: 220px; padding: 9px 12px; border: 1px solid #D1D5DB; border-radius: 6px; font-size: 0.88rem;
  }
  .btn {
    background: var(--claro-red); color: white; border: none; padding: 9px 14px; border-radius: 6px;
    font-weight: 600; cursor: pointer; transition: 0.2s; font-size: 0.85rem; display: inline-flex; align-items: center; gap: 5px;
  }
  .btn:hover { background: #B81D13; }
  .btn-sec { background: #374151; }
  .btn-sec:hover { background: #1F2937; }
  .btn-green { background: #15803D; }
  .btn-green:hover { background: #166534; }
  .btn-blue { background: #1D4ED8; }
  .btn-blue:hover { background: #1E40AF; }
  .btn-amber { background: #B45309; }
  .btn-amber:hover { background: #92400E; }
  .btn-outline { background: white; color: #374151; border: 1px solid #D1D5DB; }
  .btn-outline:hover { background: #F3F4F6; }
  
  /* Seção KPI Cards */
  .kpi-section-header {
    display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; flex-wrap: wrap; gap: 8px;
  }
  .kpi-section-title {
    font-size: 0.85rem; font-weight: 700; color: #4B5563; text-transform: uppercase; letter-spacing: 0.5px;
  }
  .kpi-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 16px; margin-bottom: 22px;
  }
  .kpi-card {
    background: var(--card-bg); border-radius: 10px; padding: 16px; box-shadow: 0 1px 4px rgba(0,0,0,0.08);
    border-top: 4px solid var(--claro-red); position: relative; transition: transform 0.15s;
  }
  .kpi-card:hover { transform: translateY(-2px); }
  .kpi-title { font-size: 0.78rem; font-weight: 700; color: var(--text-muted); text-transform: uppercase; padding-right: 18px; }
  .kpi-value { font-size: 1.8rem; font-weight: 800; margin: 6px 0; }
  .kpi-meta { font-size: 0.8rem; display: flex; justify-content: space-between; align-items: center; }
  .badge { padding: 3px 8px; border-radius: 12px; font-weight: 700; font-size: 0.72rem; }
  .ok { background: var(--green-bg); color: var(--green-txt); }
  .nok { background: var(--red-bg); color: var(--red-txt); }
  .unpin-btn {
    position: absolute; top: 10px; right: 10px; background: none; border: none; color: #9CA3AF;
    cursor: pointer; font-size: 0.9rem; padding: 2px 5px; border-radius: 4px;
  }
  .unpin-btn:hover { background: #FEE2E2; color: #DC2626; }

  /* Tabela */
  .panel {
    background: var(--card-bg); border-radius: 10px; padding: 18px; box-shadow: 0 1px 4px rgba(0,0,0,0.08);
  }
  .panel-header {
    display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 14px;
  }
  .filters { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }
  select, .search-box {
    padding: 8px 12px; border: 1px solid #D1D5DB; border-radius: 6px; font-size: 0.86rem;
  }
  .edit-hint {
    background: var(--blue-bg); color: var(--blue-txt); padding: 8px 14px; border-radius: 6px;
    font-size: 0.84rem; margin-bottom: 12px; display: none; justify-content: space-between; align-items: center;
  }
  .table-wrap { overflow-x: auto; max-height: 640px; border: 1px solid #E5E7EB; border-radius: 6px; }
  table { width: 100%; border-collapse: collapse; font-size: 0.82rem; white-space: nowrap; }
  th {
    background: var(--dark-bg); color: white; padding: 10px 8px; position: sticky; top: 0; z-index: 2; text-align: center;
  }
  th:first-child, td:first-child {
    position: sticky; left: 0; z-index: 1; text-align: left; font-weight: 700; background: #F9FAFB; border-right: 2px solid #E5E7EB;
  }
  th:first-child { background: var(--dark-bg); z-index: 3; }
  td { padding: 7px 8px; border-bottom: 1px solid #E5E7EB; border-right: 1px solid #F3F4F6; text-align: center; }
  tr:hover td { background-color: #F3F4F6; }
  .cell-ok { background-color: var(--green-bg) !important; color: var(--green-txt); font-weight: 700; }
  .cell-nok { background-color: var(--red-bg) !important; color: var(--red-txt); font-weight: 700; }
  .meta-col { background: #E5E7EB !important; font-weight: 700; }
  .meta-editable { cursor: pointer; transition: 0.15s; }
  .meta-editable:hover { background: #FDE68A !important; color: #92400E; }
  
  /* Estrela de Fixar nos Cards direto na Tabela */
  .star-btn {
    background: none; border: none; cursor: pointer; font-size: 1rem; margin-right: 6px; padding: 0;
    color: #D1D5DB; transition: 0.15s; vertical-align: middle;
  }
  .star-btn.active { color: #F59E0B; }
  .star-btn:hover { transform: scale(1.2); }

  /* Célula Editável */
  td.editable-cell { cursor: pointer; position: relative; }
  td.editable-cell:hover { outline: 2px solid #2563EB; z-index: 1; }
  .cell-input {
    width: 68px; padding: 3px 4px; text-align: center; font-size: 0.82rem; font-weight: 700;
    border: 2px solid #2563EB; border-radius: 4px; outline: none;
  }
  .del-col-btn {
    background: rgba(255,255,255,0.2); border: none; color: #FCA5A5; cursor: pointer;
    font-size: 0.7rem; margin-left: 4px; padding: 1px 4px; border-radius: 3px;
  }
  .del-col-btn:hover { background: #DC2626; color: white; }

  /* Modais */
  .modal-backdrop {
    display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 50; align-items: center; justify-content: center;
  }
  .modal-box {
    background: white; padding: 24px; border-radius: 10px; width: 92%; max-width: 640px; box-shadow: 0 10px 25px rgba(0,0,0,0.2);
    max-height: 88vh; display: flex; flex-direction: column;
  }
  .modal-scroll { overflow-y: auto; padding-right: 6px; margin: 10px 0; }
  .form-group { margin-bottom: 14px; }
  .form-group label { display: block; font-size: 0.85rem; font-weight: 600; margin-bottom: 5px; }
  .form-group input, .form-group select { width: 100%; padding: 9px 12px; border: 1px solid #D1D5DB; border-radius: 6px; }
  textarea { width: 100%; height: 150px; margin: 10px 0; padding: 10px; border: 1px solid #D1D5DB; border-radius: 6px; font-family: monospace; }

  /* Lista de Seleção de Cards */
  .chk-item {
    display: flex; align-items: center; justify-content: space-between; padding: 8px 10px;
    border-bottom: 1px solid #F3F4F6; cursor: pointer; border-radius: 6px;
  }
  .chk-item:hover { background: #F9FAFB; }
  .chk-item label { display: flex; align-items: center; gap: 10px; cursor: pointer; font-size: 0.88rem; font-weight: 600; flex: 1; }
  .chk-item input[type="checkbox"] { width: 17px; height: 17px; accent-color: var(--claro-red); cursor: pointer; }

  /* Tabela de Edição em Lote de Metas */
  .meta-edit-table { width: 100%; border-collapse: collapse; font-size: 0.84rem; }
  .meta-edit-table th { position: static; background: #374151; color: white; padding: 8px; text-align: left; }
  .meta-edit-table td { padding: 6px 8px; border-bottom: 1px solid #E5E7EB; text-align: left; }
  .meta-edit-table input[type="text"], .meta-edit-table input[type="number"], .meta-edit-table select {
    padding: 5px 8px; border: 1px solid #D1D5DB; border-radius: 5px; font-size: 0.83rem; width: 100%;
  }
</style>
</head>
<body>

<header>
  <div>
    <h1>EPO CERTIFICADA MANUTENÇÃO — PRESIDENTE PRUDENTE</h1>
    <span>Painel Executivo de Indicadores (Link HTML + Edição Manual Infinita + Gestão de Metas)</span>
  </div>
  <div style="display:flex; gap:10px; align-items:center;">
    <span id="statusSync" style="font-size:0.82rem; background:rgba(0,0,0,0.25); padding:6px 12px; border-radius:6px;">
      Período ativo: ago/25 até <b id="lblUltimoMes">nov/26</b>
    </span>
  </div>
</header>

<div class="container">
  <!-- Barra Superior de Ações -->
  <div class="toolbar">
    <div class="toolbar-group">
      <button class="btn btn-green" onclick="abrirModalNovaData()">➕ Nova Data / Mês</button>
      <button class="btn btn-blue" id="btnModoEdicao" onclick="alternarModoEdicao()">✏️ Edição Manual</button>
      <button class="btn btn-amber" onclick="abrirModalEditarMetas()">🎯 Editar Metas</button>
      <button class="btn btn-outline" onclick="abrirModalNovoInd()">📊 Novo Indicador</button>
      <button class="btn btn-outline" onclick="abrirModalEscolherCards()">⭐ Cards do Topo</button>
    </div>

    <div class="toolbar-group">
      <input type="text" id="urlIntranet" placeholder="Link HTML da intranet (ex: http://intranet/epo.html)">
      <button class="btn" onclick="sincronizarLink()">🔄 Sincronizar</button>
      <button class="btn btn-sec" onclick="abrirModalHtml()">📋 Colar HTML</button>
      <button class="btn btn-outline" onclick="exportarCSV()" title="Baixar tabela atualizada em CSV para Excel">📥 CSV</button>
    </div>
  </div>

  <!-- Aviso quando Modo Edição está ativo -->
  <div class="edit-hint" id="editBanner">
    <span><b>Modo de Edição Manual Ativo:</b> Clique em qualquer célula de valor ou na coluna <b>META</b> para alterar. Salvo automaticamente!</span>
    <button class="btn btn-outline" style="padding:4px 10px; font-size:0.78rem;" onclick="resetarPadrao()">Restaurar Dados Originais</button>
  </div>

  <!-- Cabeçalho dos Cards + Seletor Rápido -->
  <div class="kpi-section-header">
    <span class="kpi-section-title">📌 Indicadores em Destaque (<span id="qtdCardsAtivos">5</span> selecionados) — clique na ⭐ da tabela ou no botão ao lado para personalizar</span>
    <button class="btn btn-outline" style="padding:5px 10px; font-size:0.78rem;" onclick="abrirModalEscolherCards()">⚙️ Personalizar Cards</button>
  </div>

  <!-- Cards Principais -->
  <div class="kpi-grid" id="kpiCards"></div>

  <!-- Tabela Completa -->
  <div class="panel">
    <div class="panel-header">
      <h2 style="margin:0; font-size:1.05rem;">Matriz Histórico de Indicadores (<span id="qtdMeses">16</span> períodos) — <span style="font-weight:400; font-size:0.85rem; color:#6B7280;">Clique em qualquer meta para editar</span></h2>
      <div class="filters">
        <input type="text" class="search-box" id="buscaInd" placeholder="Filtrar indicador..." onkeyup="renderTabela()">
        <select id="filtroStatus" onchange="renderTabela()">
          <option value="TODOS">Todos os Status (Última Data)</option>
          <option value="OK">✔ Dentro da Meta</option>
          <option value="NOK">✖ Fora da Meta</option>
          <option value="FAV">⭐ Apenas Fixados no Topo</option>
        </select>
      </div>
    </div>
    <div class="table-wrap">
      <table id="tabelaIndicadores"></table>
    </div>
  </div>
</div>

<!-- Modal 0: Escolher Quais Indicadores Aparecem nos Cards do Topo -->
<div class="modal-backdrop" id="modalEscolherCards">
  <div class="modal-box">
    <h3 style="margin:0 0 6px 0;">⭐ Escolher Indicadores em Destaque (Cards do Topo)</h3>
    <p style="font-size:0.84rem; color:#4B5563; margin:0 0 10px 0;">Marque quais indicadores você deseja visualizar nos cartões principais acima da tabela. A seleção fica salva automaticamente.</p>
    <div style="display:flex; gap:8px; margin-bottom:8px;">
      <input type="text" id="buscaModalCard" placeholder="Buscar indicador..." onkeyup="filtrarListaCards()" style="flex:1; padding:7px 10px; border:1px solid #D1D5DB; border-radius:6px;">
      <button class="btn btn-outline" style="padding:6px 10px; font-size:0.78rem;" onclick="selecionarCardsPadrao()">Padrão (5)</button>
      <button class="btn btn-outline" style="padding:6px 10px; font-size:0.78rem;" onclick="limparSelecaoCards()">Desmarcar Todos</button>
    </div>
    <div class="modal-scroll" id="listaCheckboxesCards"></div>
    <div style="display:flex; justify-content:flex-end; gap:10px; margin-top:12px; border-top:1px solid #E5E7EB; padding-top:12px;">
      <button class="btn btn-green" onclick="fecharModais()">Concluir</button>
    </div>
  </div>
</div>

<!-- Modal Editar Metas (Individual ou Geral) -->
<div class="modal-backdrop" id="modalEditarMetas">
  <div class="modal-box" style="max-width: 720px;">
    <h3 style="margin:0 0 6px 0;">🎯 Editar Metas e Regras de Avaliação</h3>
    <p style="font-size:0.84rem; color:#4B5563; margin:0 0 10px 0;">Altere o valor numérico da meta, o texto exibido ou a regra (Maior/Menor que a meta). Todas as cores verde/vermelho da tabela e dos cards serão recalculadas na hora.</p>
    <div style="display:flex; gap:8px; margin-bottom:8px;">
      <input type="text" id="buscaModalMeta" placeholder="Filtrar indicador para editar meta..." onkeyup="renderTabelaEdicaoMetas()" style="flex:1; padding:7px 10px; border:1px solid #D1D5DB; border-radius:6px;">
    </div>
    <div class="modal-scroll">
      <table class="meta-edit-table">
        <thead>
          <tr>
            <th style="width:42%;">Indicador</th>
            <th style="width:18%;">Valor Meta</th>
            <th style="width:22%;">Regra</th>
            <th style="width:18%;">Rótulo Exibido</th>
          </tr>
        </thead>
        <tbody id="tbodyEdicaoMetas"></tbody>
      </table>
    </div>
    <div style="display:flex; justify-content:space-between; align-items:center; margin-top:12px; border-top:1px solid #E5E7EB; padding-top:12px;">
      <span style="font-size:0.8rem; color:#6B7280;">Dica: Deixe o "Valor Meta" vazio para indicadores sem meta (ex: "-").</span>
      <button class="btn btn-green" onclick="salvarMetasEmLote()">💾 Salvar Metas</button>
    </div>
  </div>
</div>

<!-- Modal 1: Adicionar Nova Data / Período Infinito -->
<div class="modal-backdrop" id="modalNovaData">
  <div class="modal-box">
    <h3 style="margin-top:0;">➕ Adicionar Nova Data / Período</h3>
    <p style="font-size:0.86rem; color:#4B5563;">Adicione quantos meses, semanas ou dias quiser (ex: <b>dez/26</b>, <b>jan/27</b>, <b>05/01/27</b>).</p>
    <div class="form-group">
      <label>Rótulo da Nova Data / Período:</label>
      <input type="text" id="inputNovaData" placeholder="Ex: dez/26">
    </div>
    <div class="form-group">
      <label>Preenchimento inicial das células:</label>
      <select id="tipoPreenchimentoData">
        <option value="VAZIO">Em branco (-) para eu preencher manualmente</option>
        <option value="COPIAR">Copiar valores do último período como base</option>
      </select>
    </div>
    <div style="display:flex; justify-content:flex-end; gap:10px; margin-top:18px;">
      <button class="btn btn-sec" onclick="fecharModais()">Cancelar</button>
      <button class="btn btn-green" onclick="confirmarNovaData()">Adicionar Coluna</button>
    </div>
  </div>
</div>

<!-- Modal 2: Adicionar Novo Indicador -->
<div class="modal-backdrop" id="modalNovoInd">
  <div class="modal-box">
    <h3 style="margin-top:0;">📊 Cadastrar Novo Indicador</h3>
    <div class="form-group">
      <label>Nome do Indicador:</label>
      <input type="text" id="novoIndNome" placeholder="Ex: RETRABALHO FIBRA">
    </div>
    <div class="form-group">
      <label>Formato do Valor:</label>
      <select id="novoIndTipo">
        <option value="%">Percentual (%)</option>
        <option value="NUM">Decimal (ex: 85,5)</option>
        <option value="INT">Número Inteiro (ex: 3)</option>
      </select>
    </div>
    <div class="form-group">
      <label>Valor Numérico da Meta (deixe vazio se não houver):</label>
      <input type="number" step="any" id="novoIndAlvo" placeholder="Ex: 90">
    </div>
    <div class="form-group">
      <label>Regra da Meta:</label>
      <select id="novoIndInv">
        <option value="false">Maior ou igual à meta é BOM (ex: >= 90%)</option>
        <option value="true">Menor ou igual à meta é BOM (ex: <= 4%)</option>
      </select>
    </div>
    <div class="form-group">
      <label style="display:flex; align-items:center; gap:8px; cursor:pointer;">
        <input type="checkbox" id="novoIndDestaque" checked style="width:auto;"> Exibir nos Cards do Topo
      </label>
    </div>
    <div style="display:flex; justify-content:flex-end; gap:10px; margin-top:18px;">
      <button class="btn btn-sec" onclick="fecharModais()">Cancelar</button>
      <button class="btn btn-green" onclick="confirmarNovoInd()">Criar Indicador</button>
    </div>
  </div>
</div>

<!-- Modal 3: Colar HTML da Intranet -->
<div class="modal-backdrop" id="modalHtml">
  <div class="modal-box">
    <h3 style="margin-top:0;">📋 Atualizar via Código HTML da Rede Corporativa</h3>
    <p style="font-size:0.86rem; color:#4B5563;">Cole abaixo o código HTML da tabela da intranet (<code>&lt;table&gt;...&lt;/table&gt;</code>) para atualizar os indicadores automaticamente:</p>
    <textarea id="htmlInput" placeholder="Cole aqui o HTML da tabela..."></textarea>
    <div style="display:flex; justify-content:flex-end; gap:10px;">
      <button class="btn btn-sec" onclick="fecharModais()">Cancelar</button>
      <button class="btn" onclick="processarHtmlColado()">Processar HTML</button>
    </div>
  </div>
</div>

<script>
const STORAGE_KEY = "epo_prudente_dados_v4";

const mesesPadrao = ["ago/25","set/25","out/25","nov/25","dez/25","jan/26","fev/26","mar/26","abr/26","mai/26","jun/26","jul/26","ago/26","set/26","out/26","nov/26"];

const destaquesPadrao = [
  "TEC1 MANUTENÇÃO (COP)",
  "CERTIDÃO DE ATENDIMENTO (NOVO)",
  "TNPS JORNADA TÉCNICA",
  "BAIXA TOA",
  "REVISITA U.N"
];

const indicadoresPadrao = [
  { nome: "TÉCNICO CERTIFICADO", tipo: "%", vals: [66.7,33.3,0.0,50.0,0.0,50.0,100.0,100.0,0.0,0.0,100.0,100.0,0.0,50.0,50.0,0.0], meta: "75%", alvo: 75, inv: false },
  { nome: "Ad. NR35", tipo: "%", vals: [100.0,96.0,99.1,100.0,69.6,100.0,66.7,87.0,100.0,80.0,100.0,100.0,86.2,95.8,90.0,91.3], meta: "95%", alvo: 95, inv: false },
  { nome: "TNPS JORNADA TÉCNICA", tipo: "NUM", vals: [50.0,66.7,-7.7,41.7,64.7,33.0,58.8,0.0,0.0,61.1,50.0,41.2,100.0,68.8,81.3,71.4], meta: "45", alvo: 45, inv: false },
  { nome: "TNPS VISITA NÃO REALIZADA", tipo: "%", vals: [0.0,0.0,0.0,8.3,0.0,0.0,6.7,12.5,7.1,0.0,0.0,7.1,0.0,7.7,0.0,0.0], meta: "<0,3%", alvo: 0.3, inv: true },
  { nome: "TNPS VISITA NÃO RESOLVIDA", tipo: "%", vals: [16.7,12.5,30.0,9.1,7.7,20.0,18.8,25.0,33.3,11.8,7.1,23.1,0.0,7.7,6.7,5.6], meta: "<4%", alvo: 4.0, inv: true },
  { nome: "% avaliação TNPS x VT", tipo: "%", vals: [2.5,3.6,7.1,5.0,4.5,4.7,7.7,3.6,4.5,9.0,9.0,7.6,3.8,7.4,7.0,8.5], meta: "15%", alvo: 15, inv: false },
  { nome: "LOG VT", tipo: "%", vals: [1.73,1.44,5.63,1.32,2.83,1.93,1.33,2.67,0.60,0.31,0.32,0.00,2.39,0.91,0.55,1.52], meta: "1,3%", alvo: 1.3, inv: true },
  { nome: "REVISITA U.N", tipo: "%", vals: [4.0,7.6,9.2,7.1,7.8,5.8,4.6,7.0,8.4,7.4,5.4,4.2,8.4,5.3,7.1,12.8], meta: "7%", alvo: 7.0, inv: true },
  { nome: "AT5 - Cidade", tipo: "%", vals: [83.92,79.71,75.89,80.47,78.65,80.20,75.87,82.48,77.88,80.94,84.54,86.94,79.79,85.71,81.79,72.41], meta: "80%", alvo: 80, inv: false },
  { nome: "CHECKLIST CONSULTIVO", tipo: "%", vals: [62.71,87.50,87.25,87.39,37.85,83.48,53.01,70.41,89.16,77.91,69.01,51.76,16.67,0.00,0.81,0.00], meta: "90%", alvo: 90, inv: false },
  { nome: "RECOMENDAÇÕES MESH", tipo: "%", vals: [5.00,37.04,43.33,48.08,34.55,84.00,72.73,95.83,90.91,88.24,69.57,69.57,38.89,69.57,3.45,48.39], meta: "90%", alvo: 90, inv: false },
  { nome: "FLAG 24 HRS", tipo: "%", vals: [89.89,79.05,93.82,82.11,73.55,78.87,74.42,83.53,82.21,80.30,89.80,77.67,76.19,76.64,86.43,77.92], meta: "88 / 92%", alvo: 88, inv: false },
  { nome: "C. A. FALHA (VAL. E Ñ VAL.)", tipo: "%", vals: [25.43,24.69,26.19,30.94,50.57,25.96,24.00,19.23,27.96,26.05,23.33,22.04,20.21,20.63,22.15,32.21], meta: "-", alvo: null, inv: true },
  { nome: "C. A. SEM FALHA (VAL. E Ñ VAL.)", tipo: "%", vals: [null,null,null,null,null,null,null,null,null,73.94,76.66,77.95,79.78,78.57,76.64,67.79], meta: "80%", alvo: 80, inv: false },
  { nome: "CERTIDÃO DE ATENDIMENTO (NOVO)", tipo: "%", vals: [70.50,91.40,83.90,81.60,35.70,78.80,72.00,88.50,84.70,79.00,84.40,83.50,78.70,91.30,91.00,91.90], meta: "90%", alvo: 90, inv: false },
  { nome: "BAIXA TOA", tipo: "%", vals: [96.1,93.1,95.9,96.0,99.3,94.8,94.6,99.1,98.3,96.1,99.0,99.2,100.0,99.3,94.7,92.6], meta: "95%", alvo: 95, inv: false },
  { nome: "MANIFESTOS", tipo: "INT", vals: [3,3,2,2,3,2,0,3,1,5,6,6,6,4,4,4], meta: "-", alvo: null, inv: true },
  { nome: "QUEBRA QUALIFICADA", tipo: "%", vals: [6.7,7.5,13.1,4.5,4.6,3.8,8.8,13.0,5.7,2.3,2.7,6.4,7.7,3.4,10.2,16.7], meta: "-", alvo: null, inv: true },
  { nome: "NÃO COMPARECIMENTO", tipo: "%", vals: [null,null,null,null,null,null,null,null,null,null,null,null,0.00,0.63,0.00,0.00], meta: "0,70%", alvo: 0.70, inv: true },
  { nome: "REVISITA 30 DIAS", tipo: "%", vals: [null,null,null,null,null,null,null,null,null,null,15.05,9.60,14.58,13.68,12.74,18.00], meta: "12%", alvo: 12, inv: true },
  { nome: "VT PME - Início em 4h", tipo: "%", vals: [null,null,null,null,null,null,null,null,null,null,null,73.58,56.60,65.57,73.47,56.92], meta: "80%", alvo: 80, inv: false },
  { nome: "DIMENSIONAMENTO DE EQUIPES", tipo: "INT", vals: [2,2,2,2,2,2,2,1,1,1,1,1,1,1,1,2], meta: "2", alvo: 2, inv: false },
  { nome: "TEC1 MANUTENÇÃO (COP)", tipo: "%", vals: [98.4,95.8,95.7,98.5,99.0,95.3,98.5,98.3,95.7,94.7,97.2,97.5,95.0,97.2,98.2,97.7], meta: "95%", alvo: 95, inv: false }
];

let estado = carregarEstado();
let modoEdicao = false;

function carregarEstado() {
  const salvo = localStorage.getItem(STORAGE_KEY)
             || localStorage.getItem("epo_prudente_dados_v3")
             || localStorage.getItem("epo_prudente_dados_v2");
  if (salvo) {
    try {
      const parsed = JSON.parse(salvo);
      if (!parsed.destaques) parsed.destaques = JSON.parse(JSON.stringify(destaquesPadrao));
      return parsed;
    } catch (e) {}
  }
  return {
    meses: JSON.parse(JSON.stringify(mesesPadrao)),
    indicadores: JSON.parse(JSON.stringify(indicadoresPadrao)),
    destaques: JSON.parse(JSON.stringify(destaquesPadrao))
  };
}

function salvarEstado() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(estado));
  document.getElementById("lblUltimoMes").innerText = estado.meses[estado.meses.length - 1] || "-";
  document.getElementById("qtdMeses").innerText = estado.meses.length;
  document.getElementById("qtdCardsAtivos").innerText = estado.destaques.length;
}

function resetarPadrao() {
  if (!confirm("Deseja apagar as edições manuais e restaurar a tabela e metas originais?")) return;
  localStorage.removeItem(STORAGE_KEY);
  localStorage.removeItem("epo_prudente_dados_v3");
  localStorage.removeItem("epo_prudente_dados_v2");
  estado = carregarEstado();
  renderTudo();
}

function alternarModoEdicao() {
  modoEdicao = !modoEdicao;
  const btn = document.getElementById("btnModoEdicao");
  const banner = document.getElementById("editBanner");
  if (modoEdicao) {
    btn.innerHTML = "✅ Concluir Edição";
    btn.style.background = "#15803D";
    banner.style.display = "flex";
  } else {
    btn.innerHTML = "✏️ Edição Manual";
    btn.style.background = "#1D4ED8";
    banner.style.display = "none";
  }
  renderTabela();
}

// ==========================================
// GESTÃO E EDIÇÃO DE METAS
// ==========================================
function abrirModalEditarMetas(filtroInicial = "") {
  document.getElementById("buscaModalMeta").value = filtroInicial;
  renderTabelaEdicaoMetas();
  document.getElementById("modalEditarMetas").style.display = "flex";
}

function renderTabelaEdicaoMetas() {
  const termo = document.getElementById("buscaModalMeta").value.toLowerCase();
  const tbody = document.getElementById("tbodyEdicaoMetas");
  tbody.innerHTML = "";

  estado.indicadores.forEach((ind, idx) => {
    if (termo && !ind.nome.toLowerCase().includes(termo)) return;
    const alvoVal = (ind.alvo === null || ind.alvo === undefined) ? "" : ind.alvo;
    tbody.innerHTML += `
      <tr>
        <td style="font-weight:700;">${ind.nome} <span style="font-weight:400; color:#6B7280;">(${ind.tipo})</span></td>
        <td>
          <input type="number" step="any" id="meta_alvo_${idx}" value="${alvoVal}" placeholder="Sem meta" oninput="atualizarPreviewRotuloMeta(${idx})">
        </td>
        <td>
          <select id="meta_inv_${idx}" onchange="atualizarPreviewRotuloMeta(${idx})">
            <option value="false" ${!ind.inv ? "selected" : ""}>&ge; Maior/Igual é BOM</option>
            <option value="true" ${ind.inv ? "selected" : ""}>&le; Menor/Igual é BOM</option>
          </select>
        </td>
        <td>
          <input type="text" id="meta_rotulo_${idx}" value="${ind.meta}">
        </td>
      </tr>
    `;
  });
}

function atualizarPreviewRotuloMeta(idx) {
  const ind = estado.indicadores[idx];
  const alvoInput = document.getElementById(`meta_alvo_${idx}`).value;
  const inv = document.getElementById(`meta_inv_${idx}`).value === "true";
  const rotuloInput = document.getElementById(`meta_rotulo_${idx}`);

  if (alvoInput === "") {
    rotuloInput.value = "-";
  } else {
    const numFormatado = String(parseFloat(alvoInput)).replace(".", ",");
    rotuloInput.value = (inv ? "<" : "") + numFormatado + (ind.tipo === "%" ? "%" : "");
  }
}

function salvarMetasEmLote() {
  estado.indicadores.forEach((ind, idx) => {
    const elAlvo = document.getElementById(`meta_alvo_${idx}`);
    if (!elAlvo) return; // Caso esteja filtrado na busca do modal
    const alvoRaw = elAlvo.value.trim();
    const inv = document.getElementById(`meta_inv_${idx}`).value === "true";
    const rotulo = document.getElementById(`meta_rotulo_${idx}`).value.trim();

    ind.alvo = alvoRaw === "" ? null : parseFloat(alvoRaw);
    ind.inv = inv;
    ind.meta = rotulo || (ind.alvo === null ? "-" : String(ind.alvo).replace(".", ","));
  });

  salvarEstado();
  fecharModais();
  renderTudo();
}

// ==========================================
// SELEÇÃO DOS CARDS DO TOPO
// ==========================================
function toggleDestaque(nomeInd) {
  const idx = estado.destaques.indexOf(nomeInd);
  if (idx >= 0) {
    estado.destaques.splice(idx, 1);
  } else {
    estado.destaques.push(nomeInd);
  }
  salvarEstado();
  renderKPIs();
  renderTabela();
}

function abrirModalEscolherCards() {
  document.getElementById("buscaModalCard").value = "";
  renderListaCheckboxesCards();
  document.getElementById("modalEscolherCards").style.display = "flex";
}

function renderListaCheckboxesCards() {
  const termo = document.getElementById("buscaModalCard").value.toLowerCase();
  const container = document.getElementById("listaCheckboxesCards");
  container.innerHTML = "";
  estado.indicadores.forEach(ind => {
    if (termo && !ind.nome.toLowerCase().includes(termo)) return;
    const marcado = estado.destaques.includes(ind.nome);
    const { valor, mes } = obterUltimoValorValido(ind);
    container.innerHTML += `
      <div class="chk-item">
        <label>
          <input type="checkbox" ${marcado ? "checked" : ""} onchange="toggleDestaque('${ind.nome.replace(/'/g, "\'")}')">
          <span>${ind.nome}</span>
        </label>
        <span style="font-size:0.8rem; color:#6B7280;">Últ: <b>${formatar(ind, valor)}</b> (${mes})</span>
      </div>
    `;
  });
}

function filtrarListaCards() { renderListaCheckboxesCards(); }

function selecionarCardsPadrao() {
  estado.destaques = JSON.parse(JSON.stringify(destaquesPadrao));
  salvarEstado();
  renderListaCheckboxesCards();
  renderKPIs();
  renderTabela();
}

function limparSelecaoCards() {
  estado.destaques = [];
  salvarEstado();
  renderListaCheckboxesCards();
  renderKPIs();
  renderTabela();
}

// ==========================================
// CÁLCULOS E RENDERIZAÇÃO
// ==========================================
function calcularMediaAcumulada(ind) {
  const validos = ind.vals.filter(v => v !== null && v !== undefined && !isNaN(v));
  if (!validos.length) return "-";
  const media = validos.reduce((a, b) => a + b, 0) / validos.length;
  return formatar(ind, media);
}

function avaliar(ind, v) {
  if (v === null || v === undefined || ind.alvo === null) return null;
  return ind.inv ? (v <= ind.alvo) : (v >= ind.alvo);
}

function formatar(ind, v) {
  if (v === null || v === undefined) return "-";
  if (ind.tipo === "%") return Number(v).toFixed(1).replace(".", ",") + "%";
  if (ind.tipo === "NUM") return Number(v).toFixed(1).replace(".", ",");
  return Math.round(Number(v));
}

function obterUltimoValorValido(ind) {
  for (let i = ind.vals.length - 1; i >= 0; i--) {
    if (ind.vals[i] !== null && ind.vals[i] !== undefined) {
      return { valor: ind.vals[i], mes: estado.meses[i] };
    }
  }
  return { valor: null, mes: "-" };
}

function renderKPIs() {
  const grid = document.getElementById("kpiCards");
  grid.innerHTML = "";
  if (!estado.destaques.length) {
    grid.innerHTML = `<div style="background:white; padding:18px; border-radius:10px; color:#6B7280; font-size:0.9rem; grid-column:1/-1; text-align:center; border:1px dashed #D1D5DB;">
      Nenhum indicador selecionado para os cards do topo. Clique em <b>"⭐ Cards do Topo"</b> ou na estrela ao lado de qualquer indicador na tabela.
    </div>`;
    return;
  }

  estado.destaques.forEach(nome => {
    const ind = estado.indicadores.find(i => i.nome === nome);
    if (!ind) return;
    const { valor, mes } = obterUltimoValorValido(ind);
    const ok = avaliar(ind, valor);
    const mediaAtual = calcularMediaAcumulada(ind);
    grid.innerHTML += `
      <div class="kpi-card">
        <button class="unpin-btn" title="Remover este card do topo" onclick="toggleDestaque('${ind.nome.replace(/'/g, "\'")}')">✖</button>
        <div class="kpi-title">${ind.nome} <span style="color:#DA291C;">(${mes})</span></div>
        <div class="kpi-value">${formatar(ind, valor)}</div>
        <div class="kpi-meta">
          <span style="cursor:pointer;" title="Clique para editar esta meta" onclick="abrirModalEditarMetas('${ind.nome.replace(/'/g, "\'")}')">Meta: <b>${ind.meta}</b> ✎ | Méd: <b>${mediaAtual}</b></span>
          <span class="badge ${ok === null ? '' : (ok ? 'ok' : 'nok')}">${ok === null ? 'INFO' : (ok ? 'META OK' : 'ATENÇÃO')}</span>
        </div>
      </div>`;
  });
}

function renderTabela() {
  const busca = document.getElementById("buscaInd").value.toLowerCase();
  const filtro = document.getElementById("filtroStatus").value;
  const tbl = document.getElementById("tabelaIndicadores");
  
  let html = "<thead><tr><th>INDICADOR (⭐ = Destaque)</th>";
  estado.meses.forEach((m, mIdx) => {
    const delBtn = (modoEdicao && estado.meses.length > 1)
      ? `<button class="del-col-btn" title="Excluir coluna ${m}" onclick="excluirData(${mIdx})">✖</button>` : "";
    html += `<th>${m}${delBtn}</th>`;
  });
  html += "<th>META ✎</th><th>MÉDIA PERÍODO</th></tr></thead><tbody>";

  estado.indicadores.forEach((ind, indIdx) => {
    const isFav = estado.destaques.includes(ind.nome);
    if (busca && !ind.nome.toLowerCase().includes(busca)) return;
    if (filtro === "FAV" && !isFav) return;
    const { valor: ult } = obterUltimoValorValido(ind);
    const statusUlt = avaliar(ind, ult);
    if (filtro === "OK" && statusUlt !== true) return;
    if (filtro === "NOK" && statusUlt !== false) return;

    const starHtml = `<button class="star-btn ${isFav ? 'active' : ''}" title="${isFav ? 'Remover dos cards do topo' : 'Fixar nos cards do topo'}" onclick="toggleDestaque('${ind.nome.replace(/'/g, "\'")}')">★</button>`;
    html += `<tr><td>${starHtml}${ind.nome}</td>`;
    ind.vals.forEach((v, colIdx) => {
      const st = avaliar(ind, v);
      const cls = st === true ? "cell-ok" : (st === false ? "cell-nok" : "");
      const editCls = modoEdicao ? "editable-cell" : "";
      const clickAttr = modoEdicao ? `onclick="editarCelula(this, ${indIdx}, ${colIdx})"` : "";
      html += `<td class="${cls} ${editCls}" ${clickAttr}>${formatar(ind, v)}</td>`;
    });
    html += `<td class="meta-col meta-editable" title="Clique para editar a meta de ${ind.nome}" onclick="abrirModalEditarMetas('${ind.nome.replace(/'/g, "\'")}')">${ind.meta}</td>`;
    html += `<td class="meta-col">${calcularMediaAcumulada(ind)}</td></tr>`;
  });
  html += "</tbody>";
  tbl.innerHTML = html;
}

function editarCelula(td, indIdx, colIdx) {
  if (td.querySelector("input")) return;
  const valorAtual = estado.indicadores[indIdx].vals[colIdx];
  const valTexto = (valorAtual === null || valorAtual === undefined) ? "" : String(valorAtual).replace(".", ",");
  
  td.innerHTML = `<input type="text" class="cell-input" value="${valTexto}">`;
  const input = td.querySelector("input");
  input.focus();
  input.select();

  const salvarCelula = () => {
    const bruto = input.value.trim().replace("%", "").replace(",", ".");
    if (bruto === "" || bruto === "-") {
      estado.indicadores[indIdx].vals[colIdx] = null;
    } else {
      const num = parseFloat(bruto);
      if (!isNaN(num)) {
        estado.indicadores[indIdx].vals[colIdx] = num;
      }
    }
    salvarEstado();
    renderKPIs();
    renderTabela();
  };

  input.addEventListener("blur", salvarCelula);
  input.addEventListener("keydown", (e) => {
    if (e.key === "Enter") salvarCelula();
    if (e.key === "Escape") renderTabela();
  });
}

function abrirModalNovaData() {
  document.getElementById("inputNovaData").value = "";
  document.getElementById("modalNovaData").style.display = "flex";
  document.getElementById("inputNovaData").focus();
}

function confirmarNovaData() {
  const rotulo = document.getElementById("inputNovaData").value.trim();
  if (!rotulo) return alert("Digite o nome da nova data/período (ex: dez/26).");
  const modo = document.getElementById("tipoPreenchimentoData").value;

  estado.meses.push(rotulo);
  estado.indicadores.forEach(ind => {
    if (modo === "COPIAR" && ind.vals.length > 0) {
      ind.vals.push(ind.vals[ind.vals.length - 1]);
    } else {
      ind.vals.push(null);
    }
  });

  salvarEstado();
  fecharModais();
  if (!modoEdicao) alternarModoEdicao();
  renderTudo();
  const wrap = document.querySelector(".table-wrap");
  wrap.scrollLeft = wrap.scrollWidth;
}

function excluirData(colIdx) {
  const nomeMes = estado.meses[colIdx];
  if (!confirm(`Remover a coluna "${nomeMes}"?`)) return;
  estado.meses.splice(colIdx, 1);
  estado.indicadores.forEach(ind => ind.vals.splice(colIdx, 1));
  salvarEstado();
  renderTudo();
}

function abrirModalNovoInd() {
  document.getElementById("novoIndNome").value = "";
  document.getElementById("novoIndAlvo").value = "";
  document.getElementById("modalNovoInd").style.display = "flex";
}

function confirmarNovoInd() {
  const nome = document.getElementById("novoIndNome").value.trim().toUpperCase();
  if (!nome) return alert("Informe o nome do indicador.");
  const tipo = document.getElementById("novoIndTipo").value;
  const alvoRaw = document.getElementById("novoIndAlvo").value;
  const alvo = alvoRaw === "" ? null : parseFloat(alvoRaw);
  const inv = document.getElementById("novoIndInv").value === "true";
  const destaque = document.getElementById("novoIndDestaque").checked;
  const metaLabel = alvo === null ? "-" : (inv ? "<" : "") + String(alvo).replace(".", ",") + (tipo === "%" ? "%" : "");

  estado.indicadores.push({
    nome: nome,
    tipo: tipo,
    vals: new Array(estado.meses.length).fill(null),
    meta: metaLabel,
    alvo: alvo,
    inv: inv
  });

  if (destaque && !estado.destaques.includes(nome)) {
    estado.destaques.push(nome);
  }

  salvarEstado();
  fecharModais();
  renderTudo();
}

async function sincronizarLink() {
  const url = document.getElementById("urlIntranet").value.trim();
  if (!url) return alert("Cole o link HTML da intranet primeiro.");
  try {
    const resp = await fetch(url, { credentials: "include" });
    const texto = await resp.text();
    parsearTabelaHTML(texto);
    document.getElementById("statusSync").innerText = "Sincronizado: " + new Date().toLocaleTimeString();
  } catch (e) {
    alert("Bloqueio de segurança do navegador (CORS) na intranet. Use 'Colar HTML' ou preencha manualmente.");
  }
}

function abrirModalHtml() { document.getElementById("modalHtml").style.display = "flex"; }
function fecharModais() {
  document.querySelectorAll(".modal-backdrop").forEach(m => m.style.display = "none");
}

function processarHtmlColado() {
  const txt = document.getElementById("htmlInput").value;
  parsearTabelaHTML(txt);
  fecharModais();
}

function parsearTabelaHTML(htmlText) {
  const parser = new DOMParser();
  const doc = parser.parseFromString(htmlText, "text/html");
  const rows = doc.querySelectorAll("table tr");
  if (!rows.length) return alert("Nenhuma tabela <table> encontrada.");
  
  let atualizados = 0;
  rows.forEach(tr => {
    const cols = Array.from(tr.querySelectorAll("td, th")).map(c => c.innerText.trim());
    if (cols.length > 3) {
      const ind = estado.indicadores.find(i => cols[0].toUpperCase().includes(i.nome.split(" ")[0]));
      if (ind) {
        const novos = cols.slice(1, estado.meses.length + 1).map(v => {
          const num = parseFloat(v.replace("%","").replace(",","."));
          return isNaN(num) ? null : num;
        });
        if (novos.some(n => n !== null)) {
          while (novos.length < estado.meses.length) novos.push(null);
          ind.vals = novos;
          atualizados++;
        }
      }
    }
  });
  salvarEstado();
  renderTudo();
  alert(`${atualizados} indicadores atualizados!`);
}

function exportarCSV() {
  let linhas = [];
  linhas.push(["INDICADOR", ...estado.meses, "META", "MEDIA_PERIODO"].join(";"));
  estado.indicadores.forEach(ind => {
    const valsFmt = ind.vals.map(v => formatar(ind, v));
    linhas.push([ind.nome, ...valsFmt, ind.meta, calcularMediaAcumulada(ind)].join(";"));
  });
  const blob = new Blob(["﻿" + linhas.join("\n")], { type: "text/csv;charset=utf-8;" });
  const link = document.createElement("a");
  link.href = URL.createObjectURL(blob);
  link.download = "Indicadores_EPO_Presidente_Prudente.csv";
  link.click();
}

function renderTudo() {
  salvarEstado();
  renderKPIs();
  renderTabela();
}

renderTudo();
</script>
</body>
</html>
