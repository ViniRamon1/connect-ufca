---
title: Modulo-Gestao-Eventos
---
# Módulo — Gestão de Eventos Institucionais

## O que é

Gerencia o ciclo completo de eventos acadêmicos da UFCA — da criação ao certificado — sem depender de Google Forms, planilhas ou envio manual de e-mails. Cobre semanas acadêmicas, hackathons, palestras, colóquios de pós-graduação e workshops.

---

## Fluxo Completo

```
Criação do evento
      |
      v
Configuração (data, local, vagas, trilhas, programação)
      |
      v
Abertura das inscrições
      |
      v
Controle de vagas + lista de espera automática
      |
      v
QR Code gerado por inscrição
      |
      v
Check-in no dia (leitura por QR Code)
      |
      v
Confirmação de presença em tempo real
      |
      v
Certificado gerado automaticamente em PDF
      |
      v
Participante acessa pelo painel (sem solicitação manual)
```

---

## Funcionalidades

### Criação e Configuração

| Campo | Descrição |
|---|---|
| Nome do evento | Título público do evento |
| Data e horário | Início e término |
| Local | Presencial (sala/bloco) ou online (link) |
| Capacidade | Número máximo de participantes |
| Trilhas | Suporte a múltiplas trilhas simultâneas no mesmo dia |
| Programação | Grade com horários, palestrantes e descrições |
| Organizadores | Equipe responsável pelo evento |
| Tipo | Semana acadêmica · Hackathon · Palestra · Workshop · Colóquio |

---

### Inscrições

- Formulário configurável por tipo de participante: **ouvinte**, **apresentador**, **voluntário**
- Controle automático de vagas por modalidade
- **Lista de espera** ativada automaticamente ao atingir a capacidade
- QR Code individual gerado no momento da inscrição confirmada
- Exportação da lista de inscritos em CSV

---

### Check-in no Dia

- Voluntários leem o QR Code do participante na entrada
- Painel em tempo real com taxa de presença por sessão
- Lista de presença exportável ao final do evento
- Funciona offline — sincroniza quando voltar à rede

---

### Certificados Automáticos

> **Diferencial principal:** o certificado é gerado automaticamente após o check-in ser confirmado. O participante não precisa solicitar nada.

- PDF gerado com nome do participante, nome do evento, data e carga horária
- QR Code de validação pública incorporado ao certificado
- Disponível no painel do participante imediatamente após o evento
- Tipos: participante · palestrante · organizador · voluntário

---

### Tipos de Evento Suportados

| Tipo | Características específicas |
|---|---|
| Semana acadêmica | Múltiplos dias, múltiplas trilhas simultâneas |
| Hackathon | Formação de equipes, submissão de soluções, avaliação por juízes |
| Palestra / Workshop | Evento único, inscrição simples |
| Colóquio de pós-graduação | Submissão de resumos, programação de apresentações |
| Evento cultural (PROCULT) | Integrado com a pró-reitoria de cultura |

---

## O que o módulo substitui

| Hoje | Com o UFCA Connect |
|---|---|
| Google Forms para inscrições | Formulário nativo com controle de vagas |
| Planilha para controle de presença | Check-in por QR Code em tempo real |
| E-mail manual de certificado | Certificado automático no painel |
| Google Drive para lista de inscritos | Exportação direta do sistema |

---

## Perfis que usam este módulo

| Perfil | O que faz |
|---|---|
| Organizador de eventos | Cria, configura e gerencia o evento completo |
| Voluntário | Realiza check-in por QR Code no dia |
| Participante (qualquer perfil) | Inscreve-se, faz check-in e acessa certificado |
