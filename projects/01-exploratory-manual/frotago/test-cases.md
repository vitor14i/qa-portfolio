# Cenários de Teste — FrotaGO

Baseados nas regras de negócio implementadas em `Models/` (`Reserva`, `Carro`, `Moto`, `Devolucao`), `Helpers/` (`DocumentoHelper`, `PasswordHasher`) e `Views/`.

## CT-001 [Positivo] Cálculo de tarifa com acréscimo de 10% para carro automático
- **Perfil:** Cliente (`maria@email.com`)
- **Tela:** `BuscaVeiculosView` → `RevisarReservaView`
- **Pré-condição:** Existir um carro com câmbio automático disponível no catálogo (ex.: diária base `D`).
- **Passos:**
  1. Faça login como cliente e acesse a busca de veículos.
  2. Selecione um carro com câmbio automático para um período de 3 dias.
  3. Avance para a revisão da reserva (`RevisarReservaView`).
- **Resultado esperado:** O valor total exibido deve refletir `(D × 1,10) × 3`, e o mesmo cálculo não deve aplicar os 10% quando o veículo selecionado for moto ou carro manual (`D × 3`).
- **Status:** `[~] Parcial (código/seed conferidos: Onix automático 3 dias = R$ 495, Mobi manual = R$ 360, CG 160 = R$ 240 — execução na WPF e print pendentes)`

## CT-002 [Positivo] Cadastro de cliente com CPF/CNPJ mascarado salvo sem máscara e senha em hash
- **Perfil:** Visitante
- **Tela:** `CriarContaView`
- **Pré-condição:** E-mail e CPF/CNPJ ainda não cadastrados no banco.
- **Passos:**
  1. Preencha os dados do novo cliente informando CPF com máscara (ex.: `123.456.789-01`) e senha válida com pelo menos 8 caracteres (ex.: `Teste@123`).
  2. Conclua o cadastro.
  3. Consulte a tabela `Usuarios` no LocalDB.
- **Resultado esperado:** O registro é salvo com o documento contendo apenas números (`12345678901`, via `DocumentoHelper.SomenteNumeros()`), e a coluna de senha armazena um hash (nunca a senha em texto puro).
- **Status:** `[~] Parcial (código e SQL conferidos: 7 hashes em Usuarios e documentos sem máscara — novo cadastro na WPF e print pendentes)`

## CT-003 [Positivo] Devolução com atraso, vistoria e registro de multa
- **Perfil:** Atendente (`ana@frotago.com`)
- **Tela:** `LocacoesAtivasView` → `RegistrarDevolucaoView`
- **Pré-condição:** Existir uma locação ativa cujo prazo previsto (`dataFimPrevista`) seja anterior à data informada na devolução (ex.: 2 dias de atraso).
- **Passos:**
  1. Acesse `LocacoesAtivasView` e selecione o contrato em andamento.
  2. Abra `RegistrarDevolucaoView`, informe a data de devolução com 2 dias de atraso, registre uma vistoria e adicione uma multa.
  3. Confirme a devolução e confira o banco (`Devolucoes`, `Vistorias`, `Multas`).
- **Resultado esperado:** O sistema calcula exatamente 2 dias de atraso (`Math.Max(0, (DataDevolucao.Date - dataFimPrevista.Date).Days)`), grava a devolução vinculada ao contrato com a vistoria e a multa associadas e libera o status da locação conforme regra.
- **Status:** `[~] Parcial (código e SQL conferidos: 5 devoluções, 5 vistorias e 1 multa de atraso — nova devolução na WPF e print pendentes)`

## CT-004 [Negativo] Cadastro com senha menor que 8 caracteres
- **Perfil:** Visitante
- **Tela:** `CriarContaView`
- **Pré-condição:** Estar na tela de criação de conta.
- **Passos:**
  1. Preencha os demais campos com dados válidos.
  2. Informe uma senha com 7 caracteres (ex.: `Abc@123`) e tente criar a conta.
- **Resultado esperado:** O cadastro deve ser bloqueado com mensagem clara de validação informando o mínimo de 8 caracteres, sem gravar nenhum registro na tabela `Usuarios`.
- **Status:** `[~] Parcial (controller bloqueia senha < 8 caracteres — validação na WPF e print pendentes)`

## CT-005 [Negativo / Borda] Reserva com mesma data de início e fim (duração mínima) e transição inválida de status
- **Perfil:** Cliente (`maria@email.com`) e Atendente (`ana@frotago.com`)
- **Tela:** `RevisarReservaView` → `MinhasReservasView` → `IniciarLocacaoView`
- **Pré-condição:** Veículo disponível no catálogo.
- **Passos:**
  1. Crie uma reserva com `DataInicio` e `DataFim` no mesmo dia e verifique o valor cobrado.
  2. Cancele a reserva pela conta do cliente (`Cancelada`).
  3. Com a conta de atendente, tente iniciar uma locação (converter) ou expirar essa reserva já cancelada.
- **Resultado esperado:** A reserva criada com datas no mesmo dia cobra no mínimo 1 diária (`Math.Max(1, ...)`). Após cancelada, o sistema não pode permitir transição para `Convertida` nem para `Expirada`.
- **Status:** `[~] Parcial (código garante mín. 1 diária e bloqueia conversão/expiração fora de Agendada — execução na WPF e print pendentes)`

## CT-006 [Negativo / Segurança] Bloqueio de acesso a telas de gestão por perfis sem permissão
- **Perfil:** Cliente (`maria@email.com`) e Atendente (`ana@frotago.com`)
- **Tela:** Menus de navegação (`HomeClienteView`, `HomeFuncionarioView` e `Gestao/*`)
- **Pré-condição:** Contas ativas com perfis distintos.
- **Passos:**
  1. Faça login como Cliente e verifique se há qualquer acesso/atalho para telas de `AreaFuncionario` ou `Gestao` (ex.: `ClientesView`, `VeiculosView`, `RelatoriosView`).
  2. Faça login como Atendente e tente acessar telas exclusivas de Gerente (`VeiculosView`, `ManutencoesView`, `AtendentesView`, `RelatoriosView`).
- **Resultado esperado:** Cada perfil visualiza e consegue navegar apenas nas telas permitidas ao seu papel; o atendente não consegue cadastrar veículos, gerenciar atendentes/manutenções nem abrir relatórios gerenciais.
- **Status:** `[~] Parcial (menus por perfil conferidos no código — verificação visual na WPF e print pendentes)`
