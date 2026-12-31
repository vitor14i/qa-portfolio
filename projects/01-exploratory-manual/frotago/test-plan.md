# Plano de Testes Exploratórios — FrotaGO

**Sistema avaliado:** [FrotaGO (Locadora de Veículos)](https://github.com/vitor14i/Locadora_Veiculos)  
**Tipo de aplicação:** Desktop (WPF, C# / .NET 8, Entity Framework Core 8, SQL Server LocalDB)  
**Escopo:** Fluxos principais de acesso, reserva, locação, devolução e regras de negócio por perfil de usuário.

## 1. Objetivo
Validar o funcionamento fim a fim das regras de negócio críticas do FrotaGO e identificar falhas de validação, cálculo, persistência no banco e controle de acesso entre perfis (`Cliente`, `Atendente` e `Gerente`).

## 2. Ambiente e massa de testes
- **SO:** Windows 11
- **Execução:** Visual Studio 2022 (`FrotaGO.sln`) com SQL Server LocalDB inicializado via `DbSeeder`
- **Apoio técnico:** SQL Server Object Explorer / SSMS (para conferência das tabelas `Usuarios`, `Veiculos`, `Reservas`, `Contratos` e `Devolucoes`)
- **Contas de teste (`DbSeeder`):**
  - Gerente: `gerente@frotago.com`
  - Atendente: `ana@frotago.com`
  - Cliente PF: `maria@email.com`
  - Cliente PJ: `contato@capixaba.com`
  - Senha padrão: `Frotago@123`

## 3. Missões exploratórias (Charters)
| Sessão | Perfil | Foco da exploração | Tempo sugerido |
| :--- | :--- | :--- | :--- |
| S1 | Visitante / Cliente | Cadastro (`CriarContaView`), validação de senha (mín. 8 caracteres) e persistência de CPF/CNPJ sem máscara | 20 min |
| S2 | Cliente PF/PJ | Busca (`BuscaVeiculosView`), revisão e criação de reserva (`RevisarReservaView`) conferindo cálculo de diária para Moto, Carro manual e Carro automático (+10%) | 30 min |
| S3 | Atendente | Conversão de reserva em locação (`IniciarLocacaoView`), pagamento via Cartão/Pix e registro de devolução com atraso (`RegistrarDevolucaoView`), vistoria e multa | 30 min |
| S4 | Cliente / Atendente / Gerente | Fronteiras de status da reserva (`Agendada`, `Convertida`, `Cancelada`, `Expirada`) e bloqueio de telas administrativas por perfil | 20 min |

## 4. Fora de escopo nesta rodada
- Testes de carga/performance em múltiplas instâncias simultâneas.
- Instalação/disponibilidade do LocalDB em máquina limpa sem Visual Studio (opcional como risco adicional).
- Geração de relatórios consolidados por longos períodos (`RelatoriosView`).

## 5. Riscos e pontos de atenção
- **Cálculos financeiros:** divergência de arredondamento `decimal` ao aplicar `Carro.AcrescimoCambioAutomatico` (10%) ou dias de atraso na devolução.
- **Integridade no banco (TPH):** conferir se o `Discriminator` e campos opcionais (`PF`/`PJ`, `Carro`/`Moto`, `Cartao`/`Pix`) são salvos corretamente após cada fluxo.
- **Estados inválidos:** impedir que uma reserva já `Cancelada` ou `Convertida` seja expirada ou convertida novamente.
