# LAB #001: Notas de Reunião com IA 🎤

**Construído em:** 1h30 (2026-03-01)  
**Tech Stack:** HTML + Vanilla JS + OpenAI Whisper API + GPT-4o-mini  
**Deploy:** GitHub Pages (static, sem servidor)

---

## O Problema

Todo mundo odeia fazer ata de reunião. Você passa 1 hora em uma call e depois perde mais 30 minutos escrevendo resumo, action items, decisões... 

**E se a IA fizesse isso em 2 minutos?**

---

## A Solução

Upload de áudio → Whisper transcreve → GPT resume → Você economiza 30 minutos

### Features
- ✅ Transcrição automática (Whisper API)
- ✅ Resumo estruturado (Participantes, Tópicos, Decisões, Action Items)
- ✅ Interface limpa e responsiva
- ✅ Client-side apenas (sem servidor, zero custo de hospedagem)
- ✅ API key salva localmente (privacidade)
- ✅ Suporta MP3, M4A, WAV, OGG (até 25 MB)

### Não-Features (por enquanto)
- ❌ Diarização (quem falou o quê)
- ❌ Suporte a vídeo
- ❌ Integração com calendário

---

## Como Usar

1. **Pegue uma chave da OpenAI**  
   https://platform.openai.com/api-keys

2. **Cole a chave no campo** (ela fica só no seu navegador)

3. **Upload do áudio da reunião** (gravação do Zoom, Meet, WhatsApp, etc.)

4. **Aguarde 1-2 min** → pronto, você tem:
   - Transcrição completa
   - Resumo estruturado com action items

---

## Tech Decisions

### Por que client-side (sem backend)?
- **Zero custo:** GitHub Pages é grátis
- **Zero manutenção:** sem servidor pra cair ou escalar
- **Privacidade:** API key nunca sai do navegador do usuário
- **Simplicidade:** 1 arquivo HTML, deploy em 30 segundos

**Trade-off:** Usuário precisa de sua própria chave da OpenAI. Para um LAB proof-of-concept, vale a pena.

### Por que Whisper + GPT-4o-mini?
- **Whisper:** Melhor transcrição do mercado (especialmente PT-BR)
- **GPT-4o-mini:** Barato ($0.15/1M tokens de input), rápido, bom o suficiente pra resumos
- **Custo por reunião de 1h:** ~$0.10-0.20 (transcrição + resumo)

### Por que não usar Claude?
OpenAI tem Whisper integrado. Usar Claude exigiria 2 APIs (Whisper + Anthropic), mais complexo pra usuário configurar.

---

## Roadmap (se valesse a pena escalar)

**v2 (3-5h dev):**
- [ ] Diarização (identificar speakers)
- [ ] Exportar pra Notion/Google Docs
- [ ] Upload de vídeo (extrai áudio automaticamente)
- [ ] Suporte a múltiplos idiomas

**v3 (1-2 semanas dev):**
- [ ] Backend serverless (usuário não precisa de API key)
- [ ] Autenticação + histórico de reuniões
- [ ] Integração com Google Calendar / Outlook
- [ ] Templates customizáveis de resumo

**Produto Real (2-3 meses):**
- [ ] App mobile (gravar direto no celular)
- [ ] Transcrição em tempo real durante a call
- [ ] IA que sugere action items automaticamente
- [ ] Integração com Linear/Jira/Asana

---

## Como Buildar de Novo (ou Similar)

### Setup (5 min)
```bash
mkdir meeting-notes-lab
cd meeting-notes-lab
touch index.html robots.txt README.md
```

### Desenvolvimento (1h)
1. **Interface (30 min):** HTML + CSS (usar gradiente dark, badges, upload zone com drag-drop)
2. **Lógica (20 min):** JS pra chamar Whisper API + GPT API + exibir resultado
3. **Polimento (10 min):** Loading states, error handling, progress bar

### Deploy (5 min)
```bash
gh repo create rpedroni/project-meeting-notes --public
git init && git add . && git commit -m "LAB #001"
git remote add origin git@github.com:rpedroni/project-meeting-notes.git
git push -u origin main

# Enable GitHub Pages
gh api repos/rpedroni/project-meeting-notes/pages \
  --method POST \
  --field "source[branch]=main" \
  --field "source[path]=/"
```

**URL final:** https://rpedroni.github.io/project-meeting-notes/

---

## Learnings

### O que funcionou
- **Client-side é suficiente** pra 80% dos use cases
- **Whisper é MUITO bom** (mesmo com áudio comprimido de WhatsApp)
- **GPT-4o-mini é underrated** (barato, rápido, bom pra tarefas estruturadas)

### O que eu faria diferente
- Adicionar preview do áudio antes de processar
- Permitir editar a transcrição antes de gerar resumo
- Adicionar templates de resumo (reunião 1-1, sprint planning, brainstorm)

### Surpresas
- Whisper funciona bem até com áudio ruim (fundo de cafeteria, etc.)
- Resumo estruturado é mais útil que transcrição completa
- Pessoas não querem ler 5 páginas de transcrição — querem 5 bullets de action items

---

## Custos Estimados (se fosse produto real)

**Por usuário/mês (50 reuniões de 30min):**
- Whisper: 25h × $0.006/min = $9/mês
- GPT-4o-mini resumo: ~$1-2/mês
- **Total:** ~$11/mês em API costs

**Preço viável:** $29/mês → margem ~65%

**Break-even:** 100 usuários pagantes = $2,900/mês revenue - $1,100 API costs = $1,800 profit

---

## Use Cases Reais

**Quem usaria isso:**
- ✅ Founders fazendo customer interviews
- ✅ Gerentes de produto com 5+ reuniões/dia
- ✅ Consultores que precisam entregar relatórios
- ✅ Advogados documentando conversas com clientes
- ✅ Professores/tutores gravando aulas

**Quem NÃO usaria:**
- ❌ Quem já tem secretária/assistente fazendo isso
- ❌ Empresas grandes com compliance/privacidade (não podem usar OpenAI)
- ❌ Reuniões com info sensível (médica, jurídica)

---

## Conclusão

**Validação:** ✅ Funciona  
**Utilidade:** ✅ Economiza 30 min/reunião  
**Viabilidade:** ✅ Custo de API aceitável  
**Mercado:** ❓ Concorrência grande (Otter.ai, Fireflies, etc.)  

**Veredito:** Bom LAB project, **não é diferencial suficiente** pra produto standalone. Mas seria feature matadora dentro de um produto maior (ex: Calendário IA, CRM, etc.).

---

**Build time:** 1h30  
**Fun factor:** 8/10 🚀  
**Would build again:** Sim, mas como feature, não produto solo  
