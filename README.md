# Estoque de Modeladores

Controle de estoque de modeladores pós-operatórios da **Miguel Bailak Cirurgia Plástica**.
Funciona no celular, tablet e computador, pela internet.

- **Operador** (recepção/secretária): registra entradas e saídas, consulta o estoque, **cadastra produtos novos** (não altera os já cadastrados) e **imprime etiquetas** — não vê custos nem margens.
- **Gerente de estoque**: tudo do estoque — cadastra e edita produtos, ajusta contagem, aprova estornos, etiquetas, próteses e relatórios de estoque — **sem** custos, lucro, margem, faturamento, usuários, auditoria e backup.
- **Administrador**: tudo do operador + painel, produtos e preços, ajustes de inventário, aprovação de estornos, relatórios, usuários, auditoria e backup.

O site fica no **GitHub Pages** (grátis) e os dados ficam num banco **Supabase** (grátis), protegido por senha.

---

## Como colocar no ar (uma vez só, ~15 minutos)

### 1. Criar o banco de dados no Supabase

1. Acesse **https://supabase.com** → *Start your project* → entre com sua conta (pode ser a do GitHub).
2. Clique em **New project**:
   - *Name*: `estoque-modeladores`
   - *Database Password*: crie uma senha forte e guarde (não é usada no aplicativo, mas guarde)
   - *Region*: **South America (São Paulo)**
   - Clique em *Create new project* e espere uns 2 minutos.
3. No menu da esquerda, abra **SQL Editor** → **New query**.
4. Abra o arquivo [`supabase/schema.sql`](supabase/schema.sql) aqui no GitHub, clique no botão de **copiar** (ícone de duas folhas, no canto do arquivo), cole no SQL Editor e clique em **Run**.
   Deve aparecer *Success. No rows returned*.

### 2. Pegar a URL e a chave pública

No Supabase, vá em **Project Settings** (engrenagem) → **API Keys** / **Data API**:

- **Project URL** — algo como `https://abcdefghijkl.supabase.co`
- **Publishable key** (começa com `sb_publishable_…`) — ou, em projetos antigos, a chave **anon public**

> ⚠️ Use **somente** a chave pública. Nunca copie a chave *secret* / *service_role*.

### 3. Colocar a URL e a chave no aplicativo

1. Aqui no GitHub, abra o arquivo [`js/config.js`](js/config.js) e clique no **lápis** (Edit).
2. Preencha entre as aspas:
   ```js
   SUPABASE_URL: "https://abcdefghijkl.supabase.co",
   SUPABASE_KEY: "sb_publishable_xxxxxxxxxxxxxxxx",
   ```
3. Clique em **Commit changes…** → **Commit changes**.

### 4. Publicar o site (GitHub Pages)

1. No repositório: **Settings** → **Pages**.
2. Em *Build and deployment* → *Source*: **Deploy from a branch**; *Branch*: **main** e pasta **/ (root)** → **Save**.
3. Em 1–2 minutos o endereço aparece no topo da página:
   **https://miguelbailak-rgb.github.io/estoque-modeladores/**

### 5. Primeiro acesso

- Usuário: **admin**
- Senha: **admin123**

O sistema obriga a trocar a senha no primeiro acesso. Depois:

1. **Configurações** → confira as listas de tipos, tamanhos, formas de pagamento e cirurgias.
2. **Produtos** → **+ Novo produto** (dá para marcar vários tamanhos de uma vez; cada tamanho vira um item).
3. **Entrada** → lance o estoque inicial (motivo *Compra de fornecedor* ou *Outro*).
4. **Usuários** → crie os operadores (cada um cria a própria senha no primeiro acesso).

### Tela Início

O app abre no **Início**, com botões grandes: **Saída**, **Entrada**, **Estoque** e **Produto novo**, e o botão **Ler código de barras** — leia a etiqueta e escolha *Saída* ou *Entrada*; a tela já abre com o produto escolhido. Avisos de itens no mínimo e de estornos pendentes aparecem no alto.
O menu de baixo tem só **Início, Saída, Entrada, Estoque** e **Mais**; em *Mais* as outras telas ficam separadas em Consultas, Cadastros e Administração.

### Depois de registrar

O comprovante não abre mais sozinho: aparece um aviso no alto com o botão **Imprimir comprovante**.
- Na **Saída** para paciente: **+ Outra peça para [paciente]** repete nome, cirurgia, motivo e forma de pagamento — falta só escolher o produto.
- Na **Entrada**: **+ Outro produto desta compra** repete motivo, fornecedor, nota fiscal e observação.

### Cadastro rápido (produto que chegou)

Em **Produtos › + Novo produto** (ou em **Início › Produto novo**, ou **Entrada › Produto novo?**): toque no tipo, escreva o modelo (aparecem os modelos já cadastrados daquele tipo), marque os tamanhos e o preço.
Se o modelo já existe, o app mostra os tamanhos já cadastrados (ficam riscados e bloqueados — o que chegou deles vai pela **Entrada**) e copia preço, marca, fornecedor e estoque mínimo. Ao editar um produto, **+ Outro tamanho deste modelo** abre o cadastro já preenchido. Para cada tamanho marcado, leia o código de barras e informe **quantas chegaram** — o botão vira *Salvar e dar entrada* e o estoque já entra junto (motivo *Compra de fornecedor*). Cor, marca, fornecedor e estoque mínimo ficam em **Mais opções**.

Na **Saída**, *Venda à paciente* já vem marcada, o valor vem do cadastro e a forma de pagamento é escolhida com um toque; nos outros motivos, valor e pagamento somem. Na **Entrada**, *Compra de fornecedor* já vem marcada.

### Próteses mamárias

- **Cadastro** (Produtos › + Novo produto › Tipo *Prótese mamária*): marca, linha, formato, perfil, superfície e os **volumes em ml** — digite vários de uma vez (ex.: `250 275 300`) e cada volume vira um item. Grave o código de barras (GTIN) de cada volume, se quiser ler pela caixa. Próteses **não têm valores** (são pagas pela paciente) nem validade.
- **Entrada**: escolha o volume e leia o **código de barras da caixa** — nº de série e lote são preenchidos sozinhos (padrão GS1). Uma linha por prótese. Motivo *Consignação recebida* para as consignadas.
- **Saída**: marque (ou leia) a prótese exata, o **lado** (direita/esquerda) e a paciente. Motivos: *Implantada na paciente*, *Troca*, *Devolução ao fornecedor*, *Perda / avaria*.
- **Tela Próteses**: estoque por volume com cada nº de série, e o histórico de implantadas — busca por paciente, nº de série ou lote (rastreabilidade).

### Liberação temporária para alterar produtos

O operador cadastra produtos novos sempre, mas só altera produtos já cadastrados com liberação.
Em **Usuários**, no operador, toque em **Liberar alteração de produtos** e escolha o prazo (fim do dia, 24 horas, 7 dias ou data/hora; no máximo 90 dias).
Enquanto durar, aparece o botão **Editar** em Produtos (nome, tamanho, preço de venda, estoque mínimo, código de barras). Ele continua sem ver custos, sem ajustar contagem, apagar ou inativar produtos.
A liberação termina sozinha; dá para encerrar antes com **Encerrar liberação**. Tudo fica na Auditoria.

### Banco sempre acordado (plano gratuito do Supabase)

O plano gratuito do Supabase **pausa o projeto depois de cerca de 7 dias sem uso**; o app então mostra "Sem conexão com o servidor". Para evitar isso, o agendamento `.github/workflows/keepalive.yml` acessa o banco duas vezes por dia (função `ping`, que não devolve dado nenhum). Se o acesso falhar, o GitHub manda um e-mail avisando.

Se mesmo assim o projeto pausar: entre em supabase.com, abra o projeto e clique em **Resume project**. Os dados ficam guardados.

### Proteções contra erro

- **Cadastro repetido**: o app não deixa cadastrar de novo um produto com o mesmo tipo, modelo, tamanho e cor (o estoque ficaria dividido em dois); avisa qual já existe e manda usar a **Entrada**.
- **Internet caiu no meio**: se a gravação de vários tamanhos parar na metade, ao tentar de novo o app só grava o que faltou (não repete produto nem entrada).
- **Servidor sem resposta**: depois de 25 segundos o app avisa e libera o botão; em entradas e saídas, lembra de conferir em **Lançamentos** antes de repetir.
- **Formulário preenchido** não fecha com um toque fora da janela (só em Cancelar, no × ou com Esc).

### Etiquetas (folha Pimaco A4360/A4260)

Cada folha é montada em milímetros exatos (3 × 7, 63,5 × 38,1 mm). Na janela de impressão: papel **A4**, escala **100%** e **desmarque "Imprimir cabeçalhos e rodapés"**.
Dá para **começar na etiqueta nº** (aproveitar folha já usada) e fazer **ajuste fino** vertical/horizontal em mm, que fica guardado no aparelho.

### Leitor de código de barras

- **Câmera**: toque em **Ler código** e aponte para o código de barras ou QR code. Na primeira vez o celular/iPad pede permissão para usar a câmera — toque em **Permitir**.
  Se negou sem querer: iPhone/iPad → Ajustes › Safari › Câmera › Permitir; Android → cadeado ao lado do endereço › Permissões › Câmera.
- **Leitor de mão (USB ou Bluetooth)**: use um leitor no modo teclado (o padrão da maioria) que envia *Enter* no final. É só ler o código com a tela de Saída, Entrada, Estoque ou Produtos aberta. No iPad, pareie o leitor pelo Bluetooth como se fosse um teclado.
- **Cadastrar o código de um produto**: no cadastro de qualquer produto (modelador, meia, placa ou prótese), ao marcar os tamanhos aparece um campo de código **para cada tamanho** — leia uma embalagem após a outra (o cursor pula sozinho para o próximo). Ou leia o código na Entrada; se ele não estiver cadastrado, escolha o produto e o código fica gravado. Ou em Produtos › Editar › *Código de barras do fabricante*.
- Cada tamanho/cor tem o seu próprio código de barras.

### Instalar no celular como aplicativo

Abra o endereço no celular e:
- **iPhone (Safari)**: botão Compartilhar → **Adicionar à Tela de Início**.
- **Android (Chrome)**: menu ⋮ → **Adicionar à tela inicial** / **Instalar app**.

---

## Como funciona

| Tela | Quem vê | O que faz |
|---|---|---|
| Início | todos | Atalhos grandes (Saída, Entrada, Estoque, Produto novo), leitura de código com escolha de saída/entrada e avisos de reposição e estornos. |
| Leitor de código | todos | Botão **Ler código** (câmera do celular/iPad) e **leitor de mão** USB/Bluetooth nas telas de Saída, Entrada, Estoque e Produtos. Lê código de barras do fabricante (EAN) e QR code. Código desconhecido: grava-se o código no produto na hora. |
| Saída | todos | Venda à paciente, incluído no pacote cirúrgico, cortesia, troca, perda/avaria, uso interno. Não deixa sair mais do que há em estoque. Gera comprovante para imprimir. |
| Entrada | todos | Compra de fornecedor, devolução de paciente, troca recebida, outro. |
| Estoque | todos | Saldo de cada item, alerta de reposição. Admin vê custos e faz ajuste de inventário (contagem física, com justificativa). |
| Lançamentos | todos | Lançamentos do dia. Operador vê só os seus e pode **pedir estorno**; admin estorna direto. |
| Painel | admin | Valor do estoque (custo e venda), itens para repor, faturamento, lucro e margem do mês, gráficos. |
| Produtos | todos | Cadastro de produtos novos (todos) e edição (admin/gerente), preços, estoque mínimo e código de barras. Custo, histórico de preços e **apagar produto** só o admin; inativar só admin/gerente. Apagar um produto com estoque baixa as peças; se ele já teve movimentação, o histórico continua nos relatórios. |
| Etiquetas | todos | Imprime etiquetas com QR code (folha A4, 3×7, 63,5×38,1 mm — Pimaco A4360) para modeladores sem código de barras. |
| Estornos | admin | Aprovar ou recusar pedidos dos operadores. |
| Relatórios | admin | Posição de estoque, extrato, vendas e margem, saídas por cirurgia, reposição, perdas/cortesias, por operador, curva ABC. Exporta para **Excel** e **PDF**. |
| Usuários | admin | Criar, desativar, redefinir senha (também desbloqueia). **Liberar alteração de produtos** temporária para um operador. |
| Auditoria | admin | Registro permanente de todas as ações. |
| Configurações | admin | Listas editáveis, **backup completo**, tema claro/escuro. |

### Segurança

- Senhas guardadas com criptografia (bcrypt); ninguém, nem o administrador, consegue ver a senha de outra pessoa.
- Bloqueio de 15 minutos após 5 senhas erradas.
- A sessão termina após 30 minutos sem uso.
- Os dados ficam numa área privada do banco: o site só acessa através de funções que conferem o usuário e o perfil a cada operação. O operador nunca recebe valores de custo.
- Movimentações e auditoria **não podem ser apagadas nem alteradas** — correções são feitas por estorno ou ajuste, que ficam registrados.
- O código no GitHub é público, mas **não contém dados nem senhas**. A chave do `config.js` é a chave pública do Supabase, feita para ficar no site.
- LGPD: o sistema só guarda o nome da paciente e a cirurgia, o mínimo para rastrear a saída do modelador.

### Backup

O plano gratuito do Supabase **não** faz backups automáticos que você possa restaurar.
Por isso, faça em **Configurações → Baixar backup completo** pelo menos **uma vez por semana** e guarde o arquivo num local seguro (ele contém nomes de pacientes).
Se quiser backup diário automático, o plano **Pro** do Supabase inclui.

> Observação: no plano gratuito, o Supabase pausa projetos que ficam **7 dias sem nenhum acesso**. Com uso diário isso não acontece; se acontecer, basta entrar no painel do Supabase e clicar em *Restore*.

---

## Atualizar o banco depois de mudanças

Se o arquivo `supabase/schema.sql` for atualizado, basta rodá-lo de novo no SQL Editor — ele recria as funções e **mantém todos os dados**.

## Estrutura dos arquivos

```
index.html              página do aplicativo
css/style.css           visual (fonte grande, pensado para celular)
js/config.js            URL e chave do Supabase  ← editar
js/app.js               telas e regras do aplicativo
supabase/schema.sql     banco de dados, segurança e funções
manifest.webmanifest    instalação como app no celular
icons/                  ícones
```
