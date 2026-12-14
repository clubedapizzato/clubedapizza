# Clube da Pizza — Sistema de Pedidos

| Página | Para quem | O que faz |
|---|---|---|
| `index.html` | **Cliente** (endereço principal) | Cardápio por categoria, monta pizza (meio a meio + adicional), nome/telefone, endereço com **mapa e pino arrastável**, pagamento (Pix / dinheiro com troco / cartão), resumo e **acompanhamento em tempo real** |
| `cozinha.html` | **Cozinha** | Painel com colunas *Novos → Em produção → 📦 Prontos → 🛵 Em rota → Entregues*, alerta sonoro, **impressão automática**, confirmação manual do Pix, WhatsApp por fase, **alerta vermelho de pedido não entregue** (reenviar / cancelar) e baixa de estoque ao iniciar a produção |
| `entregador.html` | **Entregador** (login próprio) | Escolhe os pedidos prontos → **rota otimizada** saindo da pizzaria, mapa com paradas numeradas, **🧭 Navegar** no Google Maps, valor a cobrar/troco, ✅ Entregue / ❌ Não entregue com motivo. Mensagens ao cliente vão para a **fila da cozinha** (exceto o dono) |
| `balcao.html` | **Balcão** (login da cozinha) | Tela rápida de caixa: toca nos itens → *Comer aqui / Para levar* → Pix/Dinheiro (troco)/Cartão → pedido já PAGO, recebe número na hora e vai para a cozinha (impresso pela auto-impressão). **🛵 Delivery** para pedidos de WhatsApp/telefone: telefone (busca o endereço do último pedido), mapa com pino e taxa como na loja, pagamento na entrega ou Pix, e confirmação pronta no WhatsApp |
| `relatorios.html` | **Gestão** (login da cozinha) | **Relatórios:** faturamento, ticket médio, pedidos por dia/origem, pizzas por sabor e tamanho, bebidas, pagamentos, **lucro bruto por produto e CMV**, **entregas por entregador**, CSV. **📦 Produtos & Estoque:** cadastro, preços, margem, compras, ajustes, sachês e cortesia |
| `clientes.html` | **Gestão** (login da cozinha) | **👥 Clientes:** lista por telefone com segmentos (VIP, Frequente, Novo, Em risco, Inativo), ficha do cliente (o que compra, histórico), WhatsApp com mensagem pronta, 🎁 fidelidade (simulador), rankings e CSV. Acesso pelo endereço `/clientes.html` |
| `caixa.html` | **Gestão** (login da cozinha; entregador sem acesso) | **💰 Caixa / Financeiro:** painel de saldos por conta, caixa do dia (abertura, sangria, suprimento, fechamento com conferência), vendas automáticas dos pedidos, lançamentos, contas a pagar/receber com recorrência e parcelas, fiados, funcionários e folha, DRE, fluxo, previsão e ponto de equilíbrio. Acesso pelo botão **💰 Caixa** na Gestão |
| `loja.html` | — | Redireciona para o endereço principal (links antigos) |

## Arquivos
| Arquivo | Função |
|---|---|
| `js/config.js` | **Único arquivo a editar**: nome, WhatsApp, taxa de entrega, chave Pix, centro do mapa, Firebase |
| `js/cardapio.js` | Sabores, preços P/M/G, bebidas, regra do meio a meio, mensagens de WhatsApp |
| `js/pix.js` | Gera o Pix "copia e cola" + QR Code com o valor exato (padrão BACEN, sem API) |
| `js/impressora.js` | Ticket 58 mm — Bluetooth ESC/POS (JP58H) ou impressão do navegador |
| `js/db.js` | Banco de dados (Firebase) ou modo demonstração — pedidos, produtos, estoque (transações) |
| `js/catalogo.js` | Lê o catálogo do Firestore (`produtos`, `config/loja`); se vazio/offline usa `js/cardapio.js` |
| `js/endereco.js` | Endereço com mapa, pino, busca e taxa — usado pela loja e pelo delivery do balcão |
| `js/rota.js` | Rota do entregador (vizinho mais próximo + 2-opt/or-opt) e links do Google Maps |
| `js/fidelidade.js` | Fidelidade no Firestore (coleção privada `fidelidade`) + migração do aparelho + saldo de um cliente (mensagem de "entregue") |
| `js/clientes.js` | Cálculos da página de clientes (agrupamento por telefone, segmentos, fidelidade, CSV) — só leitura |
| `js/fincalc.js` | Cálculos do financeiro (recorrência, saldos, caixa, folha, DRE, previsão, ponto de equilíbrio, CSV) — sem tela e sem banco |
| `js/financeiro.js` | Gravação do financeiro nas coleções privadas `fin_*` (lote atômico); modo demo em `localStorage` |
| `js/caixa.js` | Tela do `caixa.html` |
| `firestore.rules` | Regras de segurança do Firebase |

## Logo e rodapé (padrão de todas as páginas)
Toda página com interface tem a **logo marrom completa** (forno + nome + "delivery"; `img/cdp-cabecalho-*`) + o nome "Clube da Pizza" no canto superior esquerdo do cabeçalho (toque = volta ao topo) e o rodapé **"2024-2026 Clube da Pizza Delivery. Todos os direitos reservados."**. A loja mostra a logo grande no topo do cardápio (`img/cdp-loja-*`). Páginas novas devem seguir o mesmo padrão — regra registrada em `CLAUDE.md`. Ícones: `img/cdp-icone-32/180/192.png`; prévia no WhatsApp (`og:image`): `https://clubedapizzato.com.br/img/cdp-og.jpg`. Impressão e ticket não mudam.

## Testar agora (modo demonstração)
Com `firebase: null` no `config.js`, abra `index.html` e `cozinha.html` em **duas abas do mesmo navegador**. O pedido feito na loja aparece na cozinha na hora.

## Colocar em produção (Firebase, grátis no plano Spark)
1. Acesse https://console.firebase.google.com → **Criar projeto**.
2. **Firestore Database** → Criar banco (modo produção, região `southamerica-east1`).
3. Aba **Regras** → cole o conteúdo de `firestore.rules` → Publicar.
4. **Authentication** → Começar → ativar **E-mail/senha** → aba Usuários → **Adicionar usuário** (login da cozinha).
5. Configurações do projeto (⚙️) → **Seus apps** → ícone `</>` (Web) → copie o `firebaseConfig` e cole em `CONFIG.firebase` no `js/config.js`.
6. Authentication → Configurações → **Domínios autorizados** → adicione `clubedapizzato.com.br` e `www.clubedapizzato.com.br`.
7. Preencha `pix.chave`, `loja.whatsapp` e `entrega.localLoja` (coordenadas da pizzaria) no `config.js`.

Links: cliente → **https://clubedapizzato.com.br** • cozinha → `https://clubedapizzato.com.br/cozinha.html` • balcão → `https://clubedapizzato.com.br/balcao.html`

O domínio próprio é definido no arquivo `CNAME` (GitHub Pages). O endereço antigo `henriquesilva-tjto.github.io/clubedapizza` redireciona para ele.

## Horário e agendamento
Editável em **Gestão → 📦 Produtos & Estoque → 🕒 Horário de funcionamento** (salvo em `config/loja.horario`, vale na hora, sem atualizar o site). `CONFIG.horario` no `js/config.js` é só o padrão se o Firebase não responder.
- Uma linha por dia: aberto/fechado, abre e fecha (horários diferentes por dia). Fechar depois da meia-noite (ex.: 18:30–00:30) conta como turno do dia em que abriu — pedidos das 00:15 entram no dia anterior e a cozinha continua nele.
- **📅 Exceções:** datas fechadas (feriado/folga) ou com horário especial, com motivo.
- **🔴 Fechar a loja agora:** emergência (gás, energia). A loja mostra "Fechado no momento" e só aceita agendamento para o próximo turno; volta sozinha no próximo dia de atendimento, ou pelo botão "Reabrir" na Gestão/cozinha.
- **Agendamento:** com a loja aberta, os próximos horários de 30 em 30 min do turno; antes de abrir, a partir do **primeiro horário de agendamento** (padrão 19:00; se abrir depois dele, abertura + 30 min) até fecha − 30 min.
- Cozinha: agendados ficam em **📅 Agendados** e entram em *Novos* (com alarme e auto-impressão) 40 min antes do horário. O balcão não tem restrição de horário.

## Impressão na cozinha
- Marque **🖨️ Auto-imprimir** em **apenas um** aparelho (o que está ligado à impressora).
- **Bluetooth (JP58H):** botão *Conectar JP58H* (Chrome no Android/PC).
- **Impressora USB/rede no PC:** sem janela de confirmação, abra o Chrome com `--kiosk-printing` (atalho: `chrome.exe --kiosk-printing https://.../cozinha.html`) e defina a térmica como padrão.

## Fases atuais e próximas
| Recurso | Agora (v1) | Próxima fase |
|---|---|---|
| WhatsApp ao cliente | Ao mudar a fase, o WhatsApp abre com a mensagem pronta → toque em *Enviar* | Envio 100% automático via API (Z-API, Evolution API ou WhatsApp Cloud API) |
| Confirmação do Pix | QR/copia e cola com valor exato + comprovante via WhatsApp → cozinha toca em **Confirmar Pix** | Confirmação automática via API de cobrança (Mercado Pago, Efí, Asaas) com webhook |
| Taxa de entrega | Grátis até 5 km; acima, R$ 5 por km (ou fração) excedente, pela distância em linha reta até o pino | Distância pelas ruas (rota real) |

## Fluxo de entrega (status)
| Tipo | Fases |
|---|---|
| Entrega | `novo` → `producao` → **`pronto`** (📦 Pronto p/ entrega) → `saiu` (entregador iniciou a rota) → `entregue` ou **`nao_entregue`** |
| Retirada / balcão | `novo` → `producao` → `saiu` ("Pronto") → `entregue` |

- `CONFIG.equipe` (`js/config.js`): e-mail de login → `{ nome, papel }` (`entregador`, `cozinha`, `admin`). Quem não está na lista entra como cozinha. Login de entregador abrindo cozinha/balcão/gestão é levado para `entregador.html`.
- **WhatsApp dos entregadores:** ninguém que entrega (nem o dono) abre o WhatsApp do cliente no celular: "📨 Avisar saída (fila)", ✅ Entregue e ❌ Não entregue gravam a mensagem no pedido (`msgPendentes`) e ela aparece na cozinha em **☰ Menu → 💬 Mensagens a enviar** (contador + bipe curto). A loja toca em **Enviar** (abre o WhatsApp da loja com o texto pronto) ou **Descartar**.
- **Cadastrar um entregador novo:** (1) Firebase → **Authentication → Usuários → Adicionar usuário** (e-mail e senha dele); (2) em `js/config.js`, dentro de `equipe`, acrescente `'email@dele': { nome: 'Nome Sobrenome', papel: 'entregador' },` (sem `dono`); (3) troque o `?v=` das páginas (ver "Atualizações e cache"). Ele entra em `entregador.html` com esse e-mail.
- Não entregue: o entregador escolhe o motivo (obrigatório; "Outro" exige observação). Na cozinha aparece em vermelho com **🔁 Reenviar para entrega** (volta para Pronto) ou **Cancelar** (devolve o estoque).
- A rota usa distância em linha reta para decidir a ordem; o caminho pelas ruas é do Google Maps (até 9 paradas intermediárias por link — acima disso a rota é dividida em trechos).

## Produtos, estoque e sachês
- Coleção `produtos` (leitura pública, escrita logado). **Gestão → 📦 Produtos & Estoque → Importar cardápio atual** cria tudo a partir de `js/cardapio.js` (bebidas entram sem controle de estoque para não sumirem da loja; o controle liga na 1ª entrada de compra).
- **Preço sugerido** = (custo + extras) ÷ (1 − margem − taxa da maquininha). A gestão mostra margem real e lucro por unidade com o preço atual.
- **Entrada de compra** recalcula o **custo médio ponderado**; **Ajuste** (perda, avaria, consumo interno, contagem). Histórico em `movimentos`.
- **Baixa automática**: balcão baixa ao criar o pedido; site baixa quando a cozinha clica *Iniciar produção* (transação + `estoqueBaixado: true`, nunca duas vezes). Cancelar devolve (movimento `estorno`). Falta de estoque na produção só avisa (o estoque fica negativo, em vermelho na gestão).
- **Sachês**: categoria "Sachês" com preço automático pela margem a cada compra. Cortesia **por tamanho de pizza** em `config/loja.cortesiaSachesPorPizza` = `{ P, M, G }` (Gestão → ⚙️ Configurações), aplicada aos sachês mais baratos. Exemplo: com P 1, M 2 e G 3, um pedido com 1 G + 1 M ganha 5 grátis. O pedido grava a cortesia em `cortesiaPorPizza`. Pedidos e configurações antigos, com um número só, continuam valendo para todos os tamanhos (`Preco.saches` aceita número ou objeto).
- O item vendido guarda `custoUnitario` do momento → relatório de lucro bruto/CMV fiel.

## Acompanhamento por código, fila e previsão
- Pedido do site e delivery do balcão ganham um **código de 6 caracteres** (sem 0/O, 1/I/L), ex.: `K7P3QX`, gravado em `rastreio/{codigo}` → `{ pedidoId }` na mesma transação do pedido (o cliente abre pelo código, mas não lista nada).
- Código + link `https://clubedapizzato.com.br/?codigo=...` vão em todas as mensagens de WhatsApp (comprovante Pix, confirmação do balcão, cada fase da cozinha/entregador).
- Loja: botão **📦 Acompanhar pedido** (aceita minúsculas, espaço e hífen), `?codigo=` na URL e **"Seus pedidos de hoje"** (últimos 5 pedidos guardados no aparelho).
- **Fila e previsão:** a cozinha (aberta e logada) publica `config/fila` sem dados pessoais (número, data, status, hora) a cada mudança e um "sinal de vida" a cada 4 min. O cliente vê "Há N pedidos na sua frente" e a faixa de previsão (preparo + 5 min por pedido à frente + ajuste de movimento + entrega + min/km, ±7 min). Tempos em **Gestão → ⚙️ Configurações**; ajuste rápido na cozinha: **⏱️ Movimento Normal / +15 / +30**. Sem atualização há mais de 10 min, a fila some e fica só o status.

## 🥟 Esfirras (Gestão → 📦 Produtos & Estoque → 🥟 Esfirras)
- Tamanho único. Cada esfirra é um produto `tipo: 'produto'`, `esfirra: true`, `categoria: 'Esfirras'`, `controlaEstoque: false`, `precoVenda`, `desc` e `ordem` (`produtos/esfirra-<nome>`). A loja e o balcão já mostram a categoria "Esfirras", vendida por unidade, e a loja mostra os ingredientes (`desc`) embaixo do nome; a cozinha e o ticket mostram como os outros produtos.
- Botões: **➕ Nova esfirra**, ✏️ editar, **📄 duplicar** (copia preço e ficha), 📋 ficha técnica e **🗑️ excluir/desativar**. Uma esfirra já vendida só pode ser desativada; uma nunca vendida é excluída com confirmação na tela e fica marcada `excluido: true`.
- **Ficha técnica** em `fichas/{id}.U` (tamanho Único, sem base comum). O `js/ficha.js` dá baixa nos insumos dos produtos que têm ficha `U`, no mesmo momento das pizzas. Uma esfirra vendida sem ficha gera o aviso "sem ficha". A Gestão grava o custo da ficha em `custoUnitario`, e esse valor vai para o pedido e para o lucro bruto.
- **Relatórios**: card **🥟 Esfirras** (quantidade e R$). As esfirras não entram em "Bebidas, sachês e outros".
- **No balcão**, venda com esfirra (mesmo sem pizza) **vai para a cozinha**, porque precisa assar, como as pizzas.

## Sabores de pizza (Gestão → 📦 Produtos & Estoque → 🍕 Sabores de pizza)
- **➕ Novo sabor**: nome (sem repetir), ingredientes/descrição, ativo, posição no cardápio e preços P/M/G (> 0). Grava em `produtos/pizza-<nome-sem-acento>` com `tipo: 'sabor'`, igual aos importados — a loja, o balcão, a cozinha e o ticket já leem daí, sem mudar essas páginas. Ao criar, abre a 📋 Ficha técnica.
- **📄 Duplicar**: cria um sabor parecido copiando preços, descrição e ficha técnica.
- **🗑️ Excluir / desativar** (no ✏️): já vendido → só **desativa** (pedidos antigos e relatórios usam o nome). Nunca vendido → **exclui** com confirmação na própria tela: o documento fica marcado `excluido: true`, inativo e renomeado "(EXCLUÍDO dd/mm/aaaa)", e some da Gestão, da loja e do balcão. Ele não é apagado do banco porque o `db.js` (usado também pela loja) não tem função de apagar.

- Gestão → 📦 Produtos & Estoque → **➕ Adicionais da pizza**: produtos `tipo: 'adicional'` com preço P/M/G, ativo e ordem. Padrão: Catupiry e Cheddar (P 3 • M 5 • G 7). Preço da pizza = regra do meio a meio + soma dos adicionais do tamanho. Item do pedido: `adicionais: [{ id, nome, preco }]` (pedidos antigos com `adicional: true` continuam valendo).
- **Estoque do adicional = insumos da ficha técnica** (`fichas/{adicionalId}` por tamanho). O adicional não tem mais estoque próprio: `controlaEstoque`/`estoqueAtual`/`estoqueMinimo` antigos ficam guardados, mas não são lidos nem baixados. A baixa é só pelos insumos (`DB.baixarInsumos`), sem baixa em dobro. A Gestão mostra as **porções** por tamanho (menor estoque ÷ quantidade da ficha) e os insumos de cada uma.
- **Disponibilidade**: o adicional fica esgotado no tamanho em que algum insumo da ficha **que controla estoque** não dá 1 porção. Insumo que não controla estoque não bloqueia; adicional sem ficha está sempre disponível. Interruptor **"Esconder adicional quando o insumo acabar"** (`config/loja.esconderAdicionalSemInsumo`, padrão ligado).
- A loja (anônima) não lê `insumos`/`fichas`: as páginas logadas (Gestão, cozinha, balcão) publicam `config/disponibilidade` = `{ adicionais: { [id]: { P, M, G } }, atualizadoEm }` (sem custos) sempre que insumos, fichas ou catálogo mudam (com espera de 1,5 s; só grava se mudou). Loja e balcão leem só esse documento. Na loja o adicional esgotado some da montagem e, se já estiver no carrinho, a finalização avisa "Bacon sem estoque"; no balcão some da montagem, mas um carrinho já montado nunca é travado. Cozinha/balcão só avisam quando o insumo fica negativo.

## Ficha técnica (custo, CMV e lucro) — só Gestão
- Gestão → **📋 Ficha técnica**:
  - **🧂 Insumos** (`insumos/{id}`): unidade, preço de compra ÷ quantidade da embalagem = custo por kg/L/un, perda % (custo ÷ (1 − perda)), fornecedor, histórico de preço ("💲 Atualizar preço" recalcula as fichas na hora).
  - **Fichas** (`fichas/{saborId|adicionalId}`): insumo + quantidade por tamanho (P/M/G; aceita "280g" num insumo em kg), copiar de outro tamanho (com fator) ou de outro sabor. **Base comum** (`fichas/_base`: massa, caixa, gás…) entra em todos os sabores. Resultado: CMV %, maquininha, lucro, margem e preço sugerido pelo **CMV alvo**.
  - Visão geral de todos os sabores × tamanhos + CSV.
- Meio a meio: custo = média das metades (ou a mais cara, se `CONFIG.meioAMeio = 'maior'`) + base + adicionais. O custo é gravado no item do pedido na baixa (cozinha/balcão logados); pedidos sem custo usam a ficha atual e aparecem como "estimado".
- **Custos são privados**: `insumos` e `fichas` só para usuário logado (a loja do cliente não carrega nada disso).

## Estoque de insumos — Gestão → 🧂 Estoque de insumos
- **No insumo** (✏️ na aba Ficha técnica): `controlaEstoque`, `estoqueAtual` (na unidade do insumo; muda só por movimento), `estoqueMinimo`, `estoqueIdeal` (opcional). Cores: 🔴 no mínimo ou abaixo • 🟡 até 1,5 × o mínimo • 🟢 ok • fundo vermelho = negativo.
- **Movimentos** ficam na coleção `movimentos` já existente com `tipoItem: 'insumo'` (sem coleção nova → **regras do Firebase não mudam**). Um documento por movimento com `itens: [{ insumoId, nome, unidade, qtd (+/−), custoUnit, valor, saldoDepois }]`, `data`, `em`, `usuario`, `obs`:
  - `compra`: nota com vários insumos (fornecedor, nº da nota, total). Quantidade em **embalagens** (3 botijões, 2 pacotes de 50 caixas) ou direto em kg/g/L/ml/un. Custo pelo **custo médio ponderado** (gravado em `precoCompra` da embalagem, com histórico) → fichas recalculadas na hora.
  - `ajuste`: perda/vencido, avaria, consumo interno, correção (+/−).
  - `inventario`: contagem de todos de uma vez; a diferença vira ajuste com valor em R$ (`antes`, `contado`, `valorContado`).
  - `consumo` (`movimentos/ins-consumo-{pedidoId}`): baixa pela ficha no **mesmo momento** da baixa de produtos (balcão ao criar; site em *Iniciar produção*). Meio a meio = metade de cada sabor; + base comum do tamanho + adicionais. Quantidade bruta = ficha ÷ (1 − perda %). Converte g↔kg e ml↔L. Pedido ganha `estoqueInsumosBaixado: true` (nunca baixa duas vezes). Sabor/adicional sem ficha → aviso `semFicha` (aparece na Gestão) e só ele não baixa. Insumo sem `controlaEstoque` é ignorado. Falta de estoque **nunca** bloqueia (fica negativo).
  - `estorno` (`ins-estorno-{pedidoId}`): cancelar depois da baixa devolve exatamente o que baixou.
- **Alertas**: card "⚠️ Insumos abaixo do mínimo" na Gestão e "⚠️ N insumos acabando" discreto na cozinha (link para a Gestão).
- **🛒 Lista de compras**: abaixo do mínimo → ideal − atual (ideal vazio = 2 × mínimo) arredondado para embalagens inteiras, custo estimado, agrupada por fornecedor, **Copiar** / **Enviar no WhatsApp**. "Dura ~N dias" = estoque ÷ consumo médio dos últimos 14 dias com baixa.
- **Relatório do período**: consumo por insumo (qtd e R$), compras, perdas/ajustes, diferença de inventário, valor parado e **CMV teórico × real** (real = estoque inicial + compras − estoque final, entre o último inventário antes do período — ou o 1º dentro dele — e o último dentro; por insumo contado nos dois). CSV das movimentações.
- Trocar a unidade de um insumo (kg↔g, L↔ml) converte embalagem, estoque, mínimo/ideal e as fichas.

## Clientes — `clientes.html` (só leitura)
- Lê os pedidos do período escolhido (30 dias, **90 dias** (padrão), este ano, tudo ou datas) — mesma consulta dos relatórios, **regras do Firebase não mudam**.
- Cliente = telefone só com dígitos (com/sem 55, com/sem 9 no celular antigo); nome = o mais recente. Pedidos sem telefone (balcão comer aqui/levar) ficam em "🏪 Balcão sem identificação". Cancelados e não entregues ficam fora do gasto.
- Segmentos (nesta prioridade): ⭐ VIP (top 10% em gasto ou 8+ pedidos) • 💤 Inativo (60+ dias) • ⚠️ Em risco (2+ pedidos, 31–59 dias) • 🔁 Frequente (3+ pedidos, ≤ 30 dias) • 🆕 Novo (1º pedido ≤ 30 dias) • 🙂 Ocasional. "Novo/1ª compra" consideram só o período carregado.
- 🎁 Fidelidade: controle interno (a loja não muda), salvo na coleção **privada** `fidelidade` (só logado) e válido em todos os aparelhos: `fidelidade/config` = regra `{ tipo, meta, valor, recompensa, inicio, atualizadoEm, atualizadoPor }`; `fidelidade/{telefone}` = `{ entregas: [{ em, por, obs }] }`. Lógica em `js/fidelidade.js` (usa o mesmo app Firebase do `db.js`; modo demo em `localStorage`).
- Versão antiga guardava a fidelidade só no aparelho (`cdp_fidelidade_regra`, `cdp_fidelidade_entregues`): a página mostra **⬆️ Enviar dados deste aparelho para o Firebase** (mescla sem duplicar e depois apaga do aparelho).

## Financeiro / Caixa — `caixa.html`
- **Coleções privadas (só logado):** `fin_config/geral` (contas caixa/banco/pix com saldo inicial e data, categorias com grupo do DRE, conta de cada forma de venda, taxa da maquininha, meta, meses fechados), `fin_lancamentos`, `fin_contas`, `fin_fiados` (um doc por telefone), `fin_funcionarios`, `fin_folha` (vales/descontos/bônus e folhas), `fin_caixas` (turnos). **Exigem as regras novas do `firestore.rules`.**
- **Vendas automáticas:** lidas dos pedidos (cancelado e não entregue ficam fora) a partir de "Importar vendas a partir de"; dinheiro/Pix/cartão entram na conta configurada, cartão com a taxa estimada como saída. **Nada é gravado nos pedidos.** Venda lançada à mão em dia já importado gera alerta de duplicidade. Pedido lançado como fiado (nº + dia) sai da forma original e vira "fiado"; o pagamento do fiado entra como "Recebimento de fiado".
- **Caixa do dia:** esperado em dinheiro = troco inicial + vendas em dinheiro + suprimentos − sangrias + entradas − saídas em dinheiro do dia. Sangria/suprimento viram transferência entre contas (ou retirada/aporte do dono). Diferença no fechamento vira "Sobra/Quebra de caixa" (justificativa obrigatória).
- **Contas a pagar/receber:** recorrência única/diária/semanal/quinzenal (15 dias)/mensal/bimestral/trimestral/semestral/anual com data final ou nº de vezes; pagar gera o lançamento e a próxima ocorrência; compra parcelada cria as N parcelas de uma vez. "Desfazer" apaga o lançamento e a próxima ocorrência.
- **Folha:** semanal (semana que termina no dia de pagamento), quinzenal (1–15 / 16–fim), mensal, diarista (dias marcados, ½ dia). Comissão por entrega (R$ e/ou % da taxa) pelos pedidos entregues com o nome do entregador. Vale sai do caixa na hora e é descontado na folha. Recibo 58/80 mm ou A4 e WhatsApp.
- **DRE:** receita pelos pedidos (competência) − taxas − CMV (custo gravado nos itens/ficha; sem isso, as compras do grupo CMV; sem nenhum, "não disponível") − variáveis − fixas − folha. Aporte, recebimento de fiado e retirada do dono não entram no lucro (retirada aparece abaixo, com alerta se passar do lucro).
- **Fechamento mensal:** mês fechado não aceita lançamento, edição nem exclusão com data nele (dá para reabrir).

## Balcão: entregue direto, 📒 Fiado e 🍽️ Consumo interno
- **Sem pizza nem esfirra → já entregue:** comer aqui/para levar só com bebidas/produtos nasce `status: 'entregue'` (histórico novo→entregue, `entregueEm`), sem fila da cozinha nem alarme; estoque baixa igual. Comprovante opcional no balcão. A cozinha mostra em Entregues e permite **Cancelar** (devolve o estoque e estorna o fiado).
- **Fiado:** forma `fiado` no balcão (inclusive delivery). Escolhe/cadastra o cliente (telefone normalizado), mostra saldo e limite; acima do limite ou com atraso exige "Autorizar mesmo assim". O pedido grava `pagamento: { forma: 'fiado', confirmado: false, fiadoId, fiadoVencimento, fiadoSaldo }` e, **na mesma transação**, a compra `ped-{pedidoId}` em `fin_fiados` (vencimento padrão em ⚙️ Config. do Caixa, ou data específica). Não entra em dinheiro/Pix/cartão nem no esperado do caixa; o recebimento (aba Fiados) gera "Recebimento de fiado". Comprovante com saldo e assinatura.
- **Consumo interno:** forma `consumo_interno` (funcionário, dono, cortesia, degustação, perda): total R$ 0, `valorReferencia` = preço de venda, `consumoInterno: { tipo, quem, funcionarioId, motivo, descontar, descontarModo }`. Estoque e insumos baixam normalmente (movimentos com `consumoInterno`). Fica fora de faturamento, ticket, rankings, Clientes e fidelidade. No DRE do Caixa entra o **custo** em "Consumo interno" (funcionário → alimentação, cortesia/degustação → marketing, perda → perdas; dono → retirada). "Descontar do funcionário" cria `fin_folha/ci-{pedidoId}` (custo ou venda). Limite por funcionário/dia opcional.
- Regras: logado pode criar pedido de balcão já `entregue`; o site continua só `novo`.

## Promoção Fidelidade por tamanho
- **Clientes → 🎁 Fidelidade → Conta por: 📏 Pizzas do mesmo tamanho**: a cada *N* pizzas do mesmo tamanho o cliente ganha 1 pizza desse tamanho. Cada tamanho conta separado (10 P = 1 P; P, M e G não se somam). Pizza com preço zero (o próprio prêmio) não conta.
- **Contar pedidos desde / até** limitam os pedidos que contam; **Resgate até** é o prazo do prêmio (depois dele nada fica "a entregar").
- Ao marcar **✅ Entregue** (entregador ou cozinha), a mensagem do WhatsApp leva o **saldo do cliente** por tamanho. São só 3 leituras pequenas (regra, prêmios e pedidos daquele telefone); sem resposta em 5 s a mensagem vai sem o saldo. Fora do período ou com outra regra, nada muda.
- ✅ Marcar recompensa entregue grava de qual tamanho saiu o prêmio (`entregas[].tamanho`).

## Atualizações e cache
> Depois de cada atualização, se o site não mudar: confira em GitHub → Actions se o "pages build and deployment" terminou (ícone verde) e aperte Ctrl+F5.

As páginas carregam `js/*.js` e `css/app.css` com `?v=AAAAMMDD`. **Ao alterar qualquer JS/CSS, troque esse número em todas as páginas** (mesmo valor), para o navegador não misturar página nova com script antigo — isso causava "Erro ao salvar" logo após um deploy. Exceção: a loja do cliente (`index.html`) pode manter o número antigo quando a mudança não mexe no que ela usa (ex.: estoque de insumos, só nas páginas logadas). Se mexer em `db.js`/`catalogo.js` de forma que a loja use, troque também na loja (ex.: disponibilidade dos adicionais).

## Cadastro de entregadores
**Gestão → 🛵 Entregadores**: nome, telefone, e-mail de login e senha inicial. O login é criado na hora no Firebase Authentication (numa instância separada, sem deslogar a Gestão) e o cadastro fica em `equipe/{email}` (só logado lê; entregador não altera). Botões: ✏️ editar, 🔑 Senha (e-mail de redefinição do Firebase) e Desativar/Reativar (desativado não entra na página do entregador; para bloquear de vez, desative também em Firebase → Authentication). O cadastro vale mais que `CONFIG.equipe`, que continua como reserva.
