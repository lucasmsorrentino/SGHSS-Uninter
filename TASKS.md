# Quadro de Tarefas - SGHSS

## ✅ Done (Concluído - MVP)
* **Configuração Inicial:**
    - [x] Estrutura de pastas Flask (MVC).
    - [x] Configuração do SQLAlchemy e SQLite.
    - [x] Configuração do Git/GitHub.
* **Autenticação & Segurança:**
    - [x] Model de Usuário com Hash de Senha.
    - [x] Rota de Login (JWT Token).
    - [x] Proteção de rotas com `@jwt_required`.
* **Pacientes:**
    - [x] Model de Paciente (Relacionamento 1:1 com User).
    - [x] Rota POST (Cadastro).
    - [x] Rota GET (Listagem).
* **Agendamentos:**
    - [x] Model de Appointment (Relacionamento N:1).
    - [x] Rota POST (Agendar Consulta/Telemedicina).
    - [x] Validações de entrada (Try/Except/Rollback).
* **Qualidade:**
    - [x] Testes manuais via Postman (Prints coletados).
    - [x] Logs de aplicação configurados.

## 🚀 Doing (Em Execução)
* [x] Revisão final do PDF (ABNT).
* [x] Submissão no AVA Univirtus.

## 📋 Product Backlog (Escopo Futuro / Não Implementado)
*Estes itens foram analisados no estudo de caso, mas definidos para etapas futuras:*
* **Gestão Administrativa:** Implementar controle de Leitos e Estoque.
* **Financeiro:** Criar relatórios de faturamento.
* **Prontuário:** Criar tabela de evolução clínica e upload de exames.
* **Notificações:** Implementar envio de e-mail confirmando a consulta.