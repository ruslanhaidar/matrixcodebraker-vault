---
title: "Instalação do zero — Matrix Code Braker"
tipo: documentacao
publico: cliente-final
---

# Instalação do zero — Matrix Code Braker

> Guia completo pra quem **nunca usou o Claude Code**. Do download até a entrevista de calibração, todos os cliques. ~15 minutos no total.
> Se a pessoa que te convidou te mandou 3 textos prontos no WhatsApp/Telegram — eles entram no **Passo 4**. Guarda eles.

---

## O que você vai fazer (visão geral)

1. Baixar e instalar o **Claude Code** (o programa onde você conversa com a IA)
2. Criar uma pasta vazia no computador (vai virar seu caderno de trabalho)
3. Abrir essa pasta no Claude Code
4. Colar 3 textos prontos na conversa (eles instalam tudo)
5. Responder 5 perguntinhas (~2 min) — e pronto, seu assistente tá calibrado

**Você precisa de:** um computador com internet (Windows ou Mac) + seu e-mail.

**Ao longo do guia:** 🍎 = passo só do Mac · 🪟 = passo só do Windows. Todo o resto é igual nos dois.

---

## Passo 1 — Instalar o Claude Code (5 min)

1. Abre o navegador e vai em **[claude.com/claude-code](https://claude.com/claude-code)**
2. Clica em **Download** e escolhe seu sistema (Windows ou Mac)
3. Quando baixar, abre o arquivo e segue o instalador (Avançar → Avançar → Concluir)
4. Abre o Claude Code
5. Ele vai pedir pra você **entrar com sua conta Claude** (a mesma do claude.ai). Se não tiver, a própria tela deixa criar — leva 1 minuto

✅ **Deu certo quando:** você vê uma tela de conversa (tipo chat), com um campo pra digitar embaixo.

❌ **Travou?**
- *O instalador não abre:* clica com o botão direito no arquivo → **Abrir**.
- *Windows bloqueou com um aviso azul (SmartScreen):* clica em **Mais informações** → **Executar assim mesmo**. É o instalador oficial.

---

## Passo 2 — Criar sua pasta de trabalho (1 min)

1. Abre o **Explorador de Arquivos** (Windows) ou **Finder** (Mac)
2. Vai em **Documentos**
3. Cria uma pasta nova chamada `matrixcodebraker` (sem acento, tudo junto)

Essa pasta vai guardar tudo que você fizer com o Claude — suas anotações, seus projetos, suas ideias.

---

## Passo 3 — Abrir a pasta no Claude Code (1 min)

1. No Claude Code, vai em **Arquivo → Abrir Pasta** (ou **File → Open Folder**)
2. Escolhe a pasta `matrixcodebraker` que você criou em Documentos
3. Confirma

✅ **Deu certo quando:** o nome da pasta aparece no topo ou na lateral do Claude Code.

---

## Passo 4 — Colar os 3 textos de instalação (3 min)

**🍎 Só no Mac — antes do primeiro texto**, cola isso e espera terminar:

```text
Verifica se meu Mac tem as Command Line Tools instaladas. Se não tiver, roda xcode-select --install pra mim.
```

Vai abrir uma **janela do próprio Mac** perguntando se pode instalar — clica em **Instalar**, aceita os termos e espera concluir (5 a 10 min). Sem isso o Mac bloqueia os próximos passos. No Windows isso não existe, pode pular direto pros 3 textos.

Na conversa do Claude Code, cola **um de cada vez** e espera cada um terminar antes de colar o próximo. Esses 3 textos são a **única coisa que só você pode fazer** (ele não consegue disparar esses comandos sozinho) — **todo o resto ele faz por você**: cria pasta, instala peças, organiza tudo. Você só responde as perguntas e clica em "Sim"/"Instalar" se alguma janelinha do sistema aparecer.

```text
/plugin marketplace add ruslanhaidar/matrixcodebraker-vault
```

```text
/plugin install matrixcodebraker@matrixcodebraker-vault
```

```text
/matrixcodebraker:desabrochar
```

- Se aparecer uma pergunta pedindo **permissão** pra baixar ou rodar algo, responde **sim / permitir**
- O terceiro texto começa sua entrevista

❌ **Travou?**
- *Erro logo no primeiro texto:* confere se você está logado (seu e-mail aparece no canto da tela?). Se não, digita `/login`.
- *Mac: erro falando de "developer tools" logo no primeiro texto:* faltam as Command Line Tools — volta pro passo 🍎 de cima e segue a janela do Mac.
- *O Claude te mandou baixar algo no site da Apple (Apple Developer)?* Não precisa — e ele não devia ter mandado. Cola: `roda xcode-select --install pra mim` e segue a janela do Mac.
- *"Comando não reconhecido":* seu Claude Code pode estar desatualizado. Fecha, baixa de novo em [claude.com/claude-code](https://claude.com/claude-code) e repete.
- *Qualquer outra coisa:* tira um **print da tela** e manda pra pessoa que te convidou.

---

## Passo 5 — A entrevista (2 min)

O Claude vai te fazer **5 perguntas rápidas** — seu nome, sua cidade, o que você faz, onde você divulga, e sua maior dificuldade hoje.

- Não tem certo nem errado
- Responde do seu jeito, com suas palavras
- Ele pode pedir algum material seu (texto, PDF, link) — é opcional, pode dizer "nenhum"

No final, ele configura tudo sozinho e te entrega sua **primeira tarefa** — algo útil pro seu trabalho, visível em 5 minutos.

---

## Depois da entrevista — o caderno visual (5 min, guiado)

Quando terminar a primeira tarefa, o Claude vai te oferecer deixar seu **caderno digital** pronto: um programa grátis chamado **Obsidian** (mostra seus arquivos com cara de caderno bonito) + suas pastas organizadas.

É só responder **"bora"** — ele te guia clique a clique. Você não precisa configurar nada sozinha.

---

## Perguntas frequentes

**P: Custa alguma coisa?**
R: O Obsidian é grátis. O Claude Code funciona com sua conta Claude — os planos e preços atuais estão em [claude.com/pricing](https://claude.com/pricing).

**P: Preciso usar o Claude Code? Já uso outro app de IA (Codex, Kimi, ChatGPT).**
R: Seu caderno de trabalho é texto puro — qualquer programa lê depois. Mas a instalação guiada, os comandos e o acompanhamento do curso são todos no Claude Code. Se você prefere outro app, instala o Claude Code só pra esse setup — leva 5 minutos e os dois convivem no mesmo computador.

**P: O Claude me mandou instalar ou abrir alguma coisa sozinha. É isso mesmo?**
R: Quase nunca. Responde: **"você não consegue fazer isso pra mim?"** — na maioria das vezes ele consegue. Você só precisa agir em duas situações: colar um texto que o guia mandar, e clicar "Sim"/"Instalar" quando uma janelinha do Windows/Mac aparecer.

**P: Preciso saber programar?**
R: Não. Você só cola textos prontos e responde perguntas. Nunca vai ver uma linha de código.

**P: E se eu fechar o programa no meio?**
R: Nada se perde. Abre de novo a mesma pasta e fala "continua" — o Claude retoma de onde parou.

**P: Posso apagar a pasta depois?**
R: Poder, pode — mas ela é seu caderno de trabalho. Tudo que o Claude lembra sobre você mora ali.

---

## Próximo passo

Depois de instalado e calibrado, sua primeira semana tem missões curtas (todas opcionais) — o Claude te apresenta uma por vez. É só voltar e conversar.
