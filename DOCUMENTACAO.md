# Contábil Varejo — Sistema de Controle Departamental

Documentação técnica e funcional de [Controle_Organograma.html](Controle_Organograma.html).

---

## 1. Visão geral

Aplicação web de **arquivo único** (~3.700 linhas: HTML + CSS + JavaScript no mesmo `.html`), sem build, sem servidor e sem dependências instaladas. Basta abrir o arquivo no navegador.

Ela gerencia a operação de um departamento contábil de varejo: carteira de empresas clientes, quadro de colaboradores, organograma, mapa de assentos do escritório, férias, escala híbrida e um cofre de acessos a sistemas de clientes.

| Característica | Valor |
| --- | --- |
| Arquivo principal | `Controle_Organograma.html` (~318 KB) |
| Idioma da interface | Português (pt-BR) |
| Persistência | `localStorage` (cache local) + Firebase Realtime Database (fonte compartilhada) |
| Autenticação | Firebase Auth (e-mail + senha) |
| Base semente | 429 empresas, 34 colaboradores embutidos no código |
| Abas | Dashboard, Cadastro, Organograma, Carteiras, Lugares, Gestão de Férias, Controle Híbrido, Banco de Horas, Senhas e Usuários |

### Dependências externas (todas via CDN, carregadas em runtime)

- **Firebase 10.13.2** (`app-compat`, `database-compat`, `auth-compat`) — sincronização e login.
- **Tabler Icons 3.19.0** (webfont) — ícones `ti-*`.
- **Google Fonts / Inter** — tipografia.
- **ExcelJS 4.4.0** — carregado sob demanda por `loadExcelJS()` apenas quando o usuário exporta ou importa Excel.
- **pdf.js 3.11.174** (build legacy) — carregado sob demanda por `loadPdfJS()` apenas quando o usuário importa o relatório de banco de horas em PDF.

Sem internet, o Firebase, o ExcelJS e o pdf.js falham silenciosamente e o sistema segue funcionando localmente com o `localStorage` (sem a importação do PDF).

---

## 2. Como executar

Abra `Controle_Organograma.html` em um navegador moderno (Chrome/Edge). Na inicialização o script roda `refreshAll()` e em seguida `initFirebase()`:

1. Se o SDK do Firebase carregar, a tela de login (`#login-overlay`) aparece e bloqueia o uso até a autenticação.
2. Autenticado, `connectFirebaseData()` baixa o estado da nuvem, sobrescreve o `localStorage` e registra os listeners de tempo real.
3. Se o SDK não carregar ou o banco estiver indisponível, o login é dispensado e o sistema opera só naquele computador (um *toast* avisa).

O arquivo `ContabilVarejo_backup_2026-07-06_16h05.json` (~1,1 MB) é um backup gerado pela própria aplicação — veja a seção 7.

---

## 3. Arquitetura

Não há framework. O padrão é sempre o mesmo em todas as abas:

```
estado global (arrays JS)  →  render*()  →  innerHTML  →  onclick="funcao()" inline
                          ↑                                        │
                          └──────────── save*() ───────────────────┘
                                   (localStorage + fbPush)
```

- **Estado**: variáveis globais `dados`, `colabs`, `logs`, `mapLayout`, `mapPhotos`, `hibMarks`, `eventos`, `senhas`, `bancoHoras`.
- **Renderização**: funções `render*()` que reescrevem `innerHTML` inteiro do container. Não há diffing nem reatividade.
- **Persistência**: cada mutação chama um `save*()`, que grava no `localStorage` **e** empurra para o Firebase.
- **Sincronização global**: `refreshAll()` (linha ~1722) chama todos os renders de uma vez; é o que roda quando dados chegam da nuvem.
- **Navegação**: `tab(id)` e `subtab(id)` alternam classes `.active`. Todas as abas existem no DOM o tempo todo.

### Configuração central — `CHAIN`

O bloco em ~1123 é o coração da hierarquia. Adicionar um nível aqui (e o cargo correspondente em `CARGOS`) propaga automaticamente para organograma, formulários e alteração em massa:

```js
const CHAIN = [
  {key:'diretor',     label:'Diretor(a)',     cls:'lv-diretor'},
  {key:'gerente',     label:'Gerente',        cls:'lv-gerente'},
  {key:'supervisor',  label:'Supervisor(a)',  cls:'lv-supervisor'},
  {key:'coordenador', label:'Coordenador(a)', cls:'lv-coord'},
  {key:'equipe',      label:'Equipe',         cls:'lv-equipe'},
  {key:'colaborador', label:'Colaborador(a)', cls:'lv-colab'},
];
```

Constantes irmãs: `CARGOS` (10 cargos), `TRIBS` (6 regimes tributários), `CARGO_CLS`, `CARGO_TO_KEY`, `CARGO_COLOR`, `CARGO_ICON`, `PALETTE`.

`CARGO_TO_KEY` mapeia cargo → nível ocupado na cadeia. Repare que **Sub-gerente ocupa o nível de gerente**, por decisão de negócio (sub-gerentes lideram equipes).

### A regra de ouro: a cadeia vive no colaborador

`chainOf(d)` (~1681) é a função mais importante do domínio. A hierarquia de uma **empresa** não é armazenada na empresa: ela é **herdada em tempo de leitura** do colaborador responsável.

```js
function chainOf(d){
  const c = colabByNome(d.colaborador);
  const base = c ? {diretor:c.diretor, gerente:c.gerente, ...} : {/* campos legados da empresa */};
  if(c){ const own = CARGO_TO_KEY[c.cargo]; if(own) base[own] = c.nome; }
  return base;
}
```

Consequência prática: trocar o gerente de um colaborador reorganiza sozinho o organograma e todas as empresas sob ele. Os campos de cadeia gravados na empresa só servem de *fallback* para registros antigos sem colaborador vinculado.

### Situação do colaborador (soft delete)

Não há exclusão real na prática cotidiana: `isAtivo(c)` trata a ausência do campo `status` como `'Ativo'`. Indicadores, contadores e organograma consideram **apenas ativos** (`byCargo`, `nomesCargo`, `colabsAtivos`).

---

## 4. Modelo de dados

### `dados[]` — empresas

```js
{
  id:'e1_a3f9k', grupo:'SUP. SETE', cod:'5619',
  empresa:'AGRO 7 LTDA', cnpj:'31.135.761/0001-84',
  trib:'LP - Lucro Presumido',
  colaborador:'Leonardo D.',              // responsável — origem da cadeia
  diretor:'', gerente:'', supervisor:'', coordenador:'', equipe:'' // legado/fallback
}
```

### `colabs[]` — colaboradores

```js
{
  id:'leonardo', nome:'Leonardo D.', cargo:'Assistente',
  equipe:'Lucas C.',
  diretor:'Alberto', gerente:'Marcos N.', supervisor:'Lucas C.', coordenador:'',
  status:'Ativo',                         // ausente = Ativo
  aniversario:'--MM-DD' | 'AAAA-MM-DD', admissao:'AAAA-MM-DD',
  obs:'',
  ferias:{ vendidos:10, periodos:[{ano:2026, inicio:'2026-01-05', fim:'2026-01-24', reprog:false}] }
}
```

Note que `equipe` normalmente é o **nome do líder** (ex.: `'Lucas C.'`), não um nome de departamento.

### `mapLayout[]` — mapa de lugares

Lista de linhas de três tipos: `{type:'row', label, slots:[...]}`, `{type:'corredor'}` e `{type:'sep', label}`. Cada `row` tem **sempre 6 slots** (`SLOTS_PER_ROW`), onde `null` = lugar disponível.

### `hibMarks{}` — escala híbrida

Indexado por mês: `hibMarks['2026-07'][colabId][dia] = 'H'`. Chaves de tipo definidas em `DAY_TYPES`.

O objeto de dias tem ainda a **chave reservada `__auto`**, gravada por `hibAutoFill()`:

```js
hibMarks['2026-07']['leonardo'] = { 1:'P', 2:'P', 6:'H', 7:'AU', __auto:true }
```

`__auto:true` significa "o preenchimento automático já rodou para este colaborador neste mês" e impede que ele rode de novo. É o que preserva um dia que o usuário apagou de propósito: apagar é `delete` da chave do dia, indistinguível de um dia nunca preenchido, então sem a sentinela o Presencial voltaria na próxima seleção do mês.

Como `__auto` divide o objeto com os dias, **quem percorrer as chaves desse objeto precisa ignorar as que não são número**. Hoje ninguém percorre: `hibCellInfo()`, `renderHib()` e `xlsHib()` acessam sempre por dia específico.

### `bancoHoras[]` — banco de horas por colaborador

```js
{
  id:'bh_lz3k…', nome:'ANDRE LUIS DA SILVA PAVAN', // nome como sai no PDF do Sólides (maiúsculas)
  saldoMin:-268,                 // saldo acumulado em MINUTOS COM SINAL (negativo = deve horas)
  competencia:'07/2026',         // competência do relatório
  ate:'14/07/2026',              // data do "Saldo Acumulado até"
  plano:'Compensar 8h até 31/07',// plano de redução (manual — NUNCA sobrescrito pela importação)
  responsavel:'Lucas C.',        // gestor responsável (manual — NUNCA sobrescrito)
  atualizado:'2026-07-16T…'      // ISO da última importação deste colaborador
}
```

O saldo é guardado sempre em **minutos com sinal** (`bhParse`/`bhFmt` convertem de/para `"HH:MM"`/`"-HH:MM"`). A **situação** (`Positivo`/`Negativo`/`Zerado`) é derivada em tempo de leitura por `bhSituacao(min)`, nunca gravada. A deduplicação na importação usa o **nome normalizado** (`bhCanon`: maiúsculas, sem acentos, espaços colapsados) — se o colaborador já existe, só `saldoMin`/`competencia`/`ate`/`atualizado` são atualizados; `plano` e `responsavel` são preservados. Colaborador ausente é criado.

### `eventos[]` e `senhas[]`

```js
// evento — aplica-se a todos os colaboradores e bloqueia o dia
{ data:'2026-12-25', tipo:'Feriado', nome:'Natal' }

// acesso
{ id:'pw_1720…', cliente, sistema, metodo, login, senha, link,
  contato, tel1, tel2, tel3, obs, criado:ISO, alterado:ISO }
```

### Chaves de `localStorage`

`cv_dados`, `cv_colabs`, `cv_logs`, `cv_layout`, `cv_photos`, `cv_theme`, `cv_print_header`, `cv_hibmarks`, `cv_eventos`, `cv_senhas`, `cv_bancohoras`, mais `cv_seedver` e `cv_last_backup` (não incluídas no backup).

---

## 5. Sincronização e migrações

### Firebase

`fbPush(key, value)` grava um caminho inteiro (`set`, não `update`); `fbListen(key, fn)` escuta. Os caminhos são: `dados`, `colabs`, `logs`, `mapLayout`, `mapPhotos`, `hibMarks`, `eventos`, `senhas`, `bancoHoras`.

Duas peculiaridades importantes, ambas contornadas no código:

- **O Firebase descarta `null` em listas.** Por isso `mapLayout` é gravado **como string JSON** e passa por `normalizeMapLayout()` na volta, que reconstrói os 6 slots por fileira. Sem isso, os assentos vazios sumiam.
- **Listas podem voltar como objetos** (`{0:…, 1:…}`). `feriasDe()` trata isso com `Object.values()`.

`fbListenersOn` impede que os listeners sejam registrados mais de uma vez em ciclos de logout/login.

### `SEED_VERSION`

```js
const SEED_VERSION = 2;
```

Ao incrementar, o código apaga `cv_dados` e `cv_colabs` do `localStorage` na próxima abertura, forçando a recarga da base semente. Restaurar um backup grava `cv_seedver` com o valor atual justamente para não ser apagado logo em seguida.

### IIFE `migrar()`

Roda a cada carregamento (~1634) e conserta dados antigos: gera `id` faltante, renomeia `resp` → `colaborador`, converte o cargo extinto `Colaborador(a)` em `Assistente` e deduz `supervisor`/`coordenador` a partir do nome da equipe.

---

## 6. As nove abas

### Dashboard (`#dash`)
Cards com total de CNPJs, total de grupos econômicos e headcount por cargo (apenas ativos). Dois gráficos de barras em HTML puro: empresas por equipe e por regime tributário.

### Cadastro (`#cad`)
Duas sub-abas.

**Empresas** — tabela paginada (`PER = 15`), busca livre, filtros por tributação/equipe/gerente/responsável, ordenação por grupo e empresa, CRUD via modal com máscara de CNPJ e preview da cadeia herdada, exportação CSV. A **alteração em massa** (`bulk-bar`) permite mudar responsável, tributação ou grupo de vários registros selecionados.

**Colaboradores** — CRUD completo, filtro por cargo/equipe/status/mês de aniversário, alteração em massa de cargo, gerente, supervisor, coordenador e equipe. Daqui se abre o modal de férias e a ficha individual.

### Organograma (`#org`)
100% derivado dos dados. `buildTree()` percorre `CHAIN` recursivamente montando a árvore; `renderOrg()` desenha com CSS puro (linhas verticais/horizontais via `::before`). Clicar em um nó abre `showNodeDetail()`, que lista as empresas vinculadas àquele nível.

### Carteiras (`#cart`)
Reproduz o layout da planilha oficial: um bloco por líder (ordem fixa em `CART_ORDER = ['Taiane N.','Luciano H.','Lucas C.','Janaína P.','Daniella A.']`), colunas por colaborador, grupos econômicos listados dentro. Blocos iniciam recolhidos (`cartOpen`) e expandem-se sozinhos na exportação em PDF (`cartPrintAll`).

### Lugares (`#map`)
Planta do escritório em grade de 6 assentos por fileira, com corredores e área de gestão separada. Suporta **arrastar-e-soltar** para mover ou trocar pessoas de lugar (HTML5 Drag & Drop), clique em lugar vazio para alocar alguém, `×` no hover para liberar, e upload de **foto por colaborador** (lida como data URL e guardada em `mapPhotos`, sincronizada via Firebase). `resetMapLayout()` restaura o `MAP_DEFAULT` preservando as fotos.

### Gestão de Férias (`#gferias`)
Painel gerencial sobre a mesma fonte única `colabs[].ferias` — editar aqui reflete no cadastro e vice-versa.

- **Regra de prazo** (`prazoFerias`): 12 meses após a admissão ou após o último período concluído. `coberto:true` quando já existem férias em andamento ou programadas.
- **Status** (`statusPeriodo`): Concluída, Em andamento, Reprogramada, Programada — mais o estado derivado **Vencida**.
- Cards clicáveis que funcionam como filtro, 8 filtros combináveis, duas visões: **Grade** (edição inline, salva ao sair do campo) e **Calendário** (Gantt colaborador × 12 meses).
- `gfDup()` duplica um período usando `segundaMaisProxima()` para cair sempre numa segunda-feira.
- Exporta PDF, Excel e CSV. Ficha individual imprimível e envio por e-mail (`mailto:`).

### Controle Híbrido (`#hib`)
Grade mensal colaborador × dias. Pinta-se clicando (chip de tipo selecionado em `hibPaintSel`, padrão `'H'`).

Prioridade da célula em `hibCellInfo()`: **evento > férias > marca manual**. Eventos e férias bloqueiam a célula — o clique é recusado com um *toast*.

Os 10 tipos (`DAY_TYPES`) são Presencial, Híbrido, Férias (automático), Feriado, Recesso, Evento interno, Treinamento, Ausente, Atestado e Viagem. A paleta é propositalmente cinza, com duas exceções deliberadas: **Híbrido em verde** e **Ausente em vermelho** — ausência é exceção e deve saltar aos olhos.

A barra **Marcar como:** oferece três chips (Presencial, Híbrido e Ausente — filtro `['P','H','AU']` em `renderHib()`). Os demais tipos não se pintam à mão: vêm de evento ou de férias.

**Preenchimento automático** (`hibAutoFill(ano,mes)`): marca `'P'` (Presencial) em todo dia de segunda a sexta que esteja em branco. Sábados e domingos nunca são preenchidos, dias bloqueados por evento ou férias são pulados, e nada já gravado é sobrescrito. Roda **uma vez por colaborador/mês**, controlado pela sentinela `__auto` (veja a seção 4) — colaborador admitido depois é preenchido na próxima seleção do mês, sem tocar nos demais.

Dois gatilhos, ambos fora de `renderHib()`:

- `hibMesChange()` — `onchange` dos selects de mês e ano; preenche e redesenha.
- `hibPreencherMes()` — botão **Preencher dias úteis** na barra; atende ao mês corrente, que já vem selecionado na abertura sem passar pelo `onchange`.

O preenchimento **não pode** morar dentro de `renderHib()`: esse render roda no `refreshAll()` e no listener do Firebase, e gravar de dentro dele faria cada máquina escrever no banco ao receber dados da outra.

### Banco de Horas (`#banco`)
Acompanhamento do saldo de banco de horas por colaborador, alimentado pela importação do relatório em PDF do **Sólides** ("Banco de Horas Colaboradores"). Fonte de dados própria (`bancoHoras[]`), separada do cadastro de colaboradores — os nomes vêm do PDF em maiúsculas e completos (ex.: `ANDRE LUIS DA SILVA PAVAN`), enquanto o cadastro usa nomes curtos (`Leonardo D.`).

**Importação (`openBhImport` → `doBhImport`).** O botão **Importar Relatório (PDF)** abre um modal com seletor de arquivo. `parseBancoPdf()` carrega o pdf.js sob demanda (`loadPdfJS`), lê cada página e reconstrói as linhas visuais por posição vertical (`bhPageLines`, agrupa itens por `transform[5]` e insere espaço nas lacunas horizontais para não colar palavras de *runs* vizinhos). De cada página extrai **um** registro: o **nome** e o **Saldo Acumulado até DD/MM/AAAA: HH:MM** (regex única na página). O nome é a **única linha TODA em maiúsculas com 2+ palavras** (`bhIsNomeLinha`) — a faixa laranja do relatório —, já que o corpo do documento vem em Title Case ou com números; o *fallback* é a linha anterior a "Competência". Faz *upsert* por nome normalizado — atualiza saldo/competência/data/`atualizado` de quem já existe, cria quem falta, e **nunca** toca em `plano` nem `responsavel`.

**Tela.** Quatro cards no topo (última atualização com data+hora, total de colaboradores, saldo negativo, saldo positivo). Tabela com Colaborador, Banco de Horas (saldo com sinal, colorido), Situação (badge), Plano de Redução (botão → modal de texto livre), Responsável (edição inline), Última Atualização e, por linha, os botões **Gerar Relatório** e **Excluir** (`excluirBanco`, com confirmação — remove registros de importações antigas ou incorretos; se o colaborador voltar num PDF futuro, é recriado). Busca por nome/responsável, filtro por situação (positivo/negativo/zerado), ordenação por nome, maior ou menor saldo (o cabeçalho "Banco de Horas" alterna maior/menor), paginação (`BH_PER = 12`) e exportação PDF (impressão) e Excel (`xlsBanco`).

**Relatório Individual (`openBhRep`).** Documento profissional em tema claro, sempre, com cabeçalho em gradiente, dados do colaborador (cargo/equipe enriquecidos do cadastro por nome normalizado, quando casam), card de saldo colorido por situação, plano de compensação e observações. Imprime só o relatório via `body.print-bh-rep` (mesmo padrão da ficha de férias) e tem envio por e-mail (`mailto:`).

### Senhas e Usuários (`#pwd`)
Cofre de acessos a sistemas de clientes. Tabela ordenável e paginada, senha mascarada com revelar por linha (`pwdRevealed`), copiar login/senha, abrir link, duplicar registro. Auditoria de `criado`/`alterado` com o e-mail do usuário Firebase (`usuarioAtual()`).

**Importação via Excel** com planilha modelo para download e dois modos: *upsert* (atualiza existentes + inclui novos) ou *update* (só atualiza). A chave de deduplicação é `Cliente + Sistema + Login`, normalizada por `_canon()` (minúsculas, sem acentos, sem pontuação).

---

## 7. Backup, exportação e impressão

### Backup local
`downloadBackup()` serializa todas as `BACKUP_KEYS` num JSON com envelope `{app:'ContabilVarejo', version, exportedAt, data}`, nomeado `ContabilVarejo_backup_AAAA-MM-DD_HHhMM.json`. `restoreBackupFile()` valida o envelope, pede confirmação mostrando quantas empresas e colaboradores vêm no arquivo, restaura e recarrega a página. É a rede de segurança contra alterações acidentais — inclusive as feitas por outro usuário via Firebase.

### PDF
`exportPDF()` usa a **impressão do navegador**, não uma biblioteca. Marca a aba ativa com `.print-target`, pergunta o cabeçalho (persistido em `cv_print_header`) e chama `window.print()`. O bloco `@media print` (~259-304) faz o trabalho pesado: esconde navegação e controles, e aplica `zoom` calibrado por aba (`.55` no organograma, `.58` no mapa, `.66` no híbrido, `.7` no calendário de férias) para caber na folha.

### Excel
`exportExcel()` carrega o ExcelJS sob demanda e gera a planilha da aba ativa, com cabeçalho azul (`#2F5597`), bordas, orientação e larguras de coluna definidas. Existe um `xls*()` por aba: `xlsDash`, `xlsCad`, `xlsOrg`, `xlsCart`, `xlsMap`, `xlsGFerias`, `xlsHib`, `xlsBanco`, `xlsPwd`.

---

## 8. Tema e responsividade

Tema claro/escuro via variáveis CSS em `:root` e `html.light`, alternado por `toggleTheme()` e persistido em `cv_theme`. O escuro é o padrão. Toda a paleta (fundos, bordas, texto e as seis cores semânticas) é redefinida no tema claro — nenhuma cor é escrita fora das variáveis.

---

## 9. Pontos de atenção

Observações factuais sobre o estado atual do código, não necessariamente problemas a corrigir:

- **Credenciais em texto puro.** A aba Senhas guarda senhas de clientes sem criptografia, no `localStorage` e no Realtime Database. Qualquer usuário autenticado — e qualquer pessoa com acesso ao computador, pelo `localStorage` — lê tudo. Vale confirmar que as *rules* do Realtime Database exigem autenticação; a `FIREBASE_CONFIG` embutida no HTML é normal e não é segredo, mas as rules são a única barreira real.
- **Backup contém as senhas.** `cv_senhas` está em `BACKUP_KEYS`, então o `.json` baixado carrega o cofre inteiro em texto puro.
- **`fbPush` sobrescreve o caminho inteiro.** Dois usuários editando a mesma coleção ao mesmo tempo fazem o último gravador vencer; não há merge por registro.
- **XSS.** Os renders montam `innerHTML` com dados do usuário e `esc()` só escapa aspas — não neutraliza tags. O risco fica contido ao círculo de usuários autenticados, mas a importação de Excel é uma entrada externa.
- **Fotos como data URL** vivem dentro do JSON de `mapPhotos`; muitas fotos grandes engordam o payload sincronizado a cada alteração.
- **`SEED_VERSION` apaga dados locais.** Incrementar essa constante descarta `cv_dados`/`cv_colabs` do `localStorage` de todo mundo na próxima abertura. Com Firebase ativo a nuvem repõe os dados; sem Firebase, só o backup salva.
- **Banco de Horas casa por nome, não por vínculo.** O relatório do Sólides não traz identificador; a deduplicação e o enriquecimento (cargo/equipe no relatório individual) dependem do nome normalizado bater. Renomeações ou grafias diferentes entre PDF e cadastro criam registros duplicados ou deixam cargo/equipe como "não informado". `plano` e `responsavel` ficam órfãos se o nome no PDF mudar entre importações.

---

## 10. Histórico de alterações

Registro de toda mudança feita na aplicação, da mais recente para a mais antiga. Cada entrada traz **o que** mudou, **onde** e **por quê**. As seções acima são atualizadas junto, para que a documentação nunca descreva um sistema que não existe mais.

### 2026-07-16 — Nova aba Banco de Horas
- **Nova aba "Banco de Horas"** (`#banco`, entre Controle Híbrido e Senhas). Acompanha o saldo de banco de horas por colaborador, alimentado pela importação do relatório em PDF do Sólides. Motivo: centralizar o controle e a gestão do banco de horas junto às demais rotinas do departamento.
- **Novo estado `bancoHoras[]`** (chave `cv_bancohoras` no `localStorage`, caminho `bancoHoras` no Firebase, incluído em `BACKUP_KEYS`). Saldo guardado em minutos com sinal; situação derivada em leitura. Adicionado a `refreshAll()`, ao `connectFirebaseData()` (fetch inicial + `fbListen`).
- **Importação de PDF com pdf.js** (`loadPdfJS`, versão 3.11.174 legacy, carregado sob demanda como o ExcelJS). `parseBancoPdf()` reconstrói as linhas de cada página por posição, inserindo espaço nas lacunas horizontais (`bhPageLines`), e extrai o nome pela **linha toda em maiúsculas** (`bhIsNomeLinha`, a faixa laranja) + o "Saldo Acumulado até". *Upsert* por nome normalizado (`bhCanon`): atualiza saldo/competência/data de quem existe, cria quem falta, e **nunca** sobrescreve `plano` nem `responsavel`. Validado com o pdf.js real sobre as 24 páginas do relatório modelo (24 colaboradores, 24 nomes distintos). A primeira tentativa usava "linha anterior a Competência", que capturava a linha de corpo "Primeira Fase / Hora Excedente" e colapsava tudo num registro só — daí a regra de maiúsculas.
- **Recursos da aba:** 4 cards (última atualização, total, saldo negativo, saldo positivo), busca, filtro por situação, ordenação por nome/maior/menor saldo, paginação (`BH_PER = 12`), Plano de Redução (modal de texto livre), Responsável (edição inline), exclusão por linha com confirmação (`excluirBanco`, para limpar registros incorretos de importações antigas), exportação Excel (`xlsBanco`) e PDF (impressão).
- **Relatório Individual** (`openBhRep`/`buildBhRepHTML`): documento profissional em tema claro com cabeçalho, dados do colaborador (cargo/equipe enriquecidos do cadastro quando o nome casa), card de saldo por situação, plano e observações; impressão isolada via `body.print-bh-rep` e envio por `mailto:`.
- **Antes:** o controle de banco de horas era feito fora do sistema, a partir do PDF do Sólides, sem consolidação nem plano de redução por colaborador.

### 2026-07-15 — Controle Híbrido: preenchimento automático e status Ausente
- **Preenchimento automático dos dias úteis.** Nova `hibAutoFill(ano,mes)` (~2520) marca Presencial de segunda a sexta nos dias em branco; sábados, domingos e dias bloqueados por evento/férias ficam de fora e nada já gravado é sobrescrito. Antes a grade começava inteiramente vazia e o mês inteiro era pintado à mão.
- **Sentinela `__auto`** no objeto de dias de cada colaborador/mês, para o preenchimento rodar uma vez só. Sem ela, um dia apagado de propósito (que é um `delete`, indistinguível de dia nunca preenchido) voltaria a Presencial na próxima seleção do mês — o preenchimento automático desfaria a edição manual.
- **Gatilhos:** `onchange` dos selects de mês e ano passou de `renderHib()` para `hibMesChange()` (linhas 700-701), e a barra ganhou o botão **Preencher dias úteis** (`hibPreencherMes()`), necessário porque o mês corrente já vem selecionado na abertura sem disparar `onchange`. O preenchimento ficou fora de `renderHib()` porque aquele render roda no listener do Firebase — gravar de dentro dele faria cada máquina escrever no banco ao receber dados da outra.
- **Status Ausente** (~2478): o tipo `AU` foi renomeado de "Ausência" para "Ausente", com ícone `ti-user-x` e cor vermelha `#dc2626`. Reaproveitar a chave existente em vez de criar um tipo novo preserva as marcas já gravadas e faz impressão, Excel e Dashboard herdarem o novo nome sozinhos, por lerem `DAY_TYPES`. O chip entrou na barra "Marcar como:" (filtro `['P','H','AU']`, ~2537) e o card **Ausente** entrou nas métricas da aba (~2585).
- Edição manual (`hibClick()`) não mudou: já trocava e limpava qualquer status por data individual.

### 2026-07-15 — Documentação inicial
- Criado este arquivo documentando a aplicação como ela está hoje: arquitetura, modelo de dados, as oito abas, sincronização com Firebase, backup/exportação e pontos de atenção.
- Nenhuma alteração no comportamento de `Controle_Organograma.html`.
