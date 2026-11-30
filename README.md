<p align="center"><img src="icon.png" width="120" alt="Auditoria IA"></p>

<h1 align="center">Auditoria IA</h1>
<p align="center">Auditoria das OS de visita técnica do IXC com fotos conferidas por IA — para Windows.</p>

<p align="center">
  <a href="https://github.com/FilipeA26/Auditoria-App/releases/latest"><b>⬇ Baixar a versão mais recente</b></a>
</p>

---

## Instalar

1. Abra **[Releases → versão mais recente](https://github.com/FilipeA26/Auditoria-App/releases/latest)** e baixe o arquivo **`Auditoria-IA-Setup-x.y.z.exe`**.
2. Execute o instalador.
   Se aparecer **“O Windows protegeu o computador”**, clique em **Mais informações → Executar assim mesmo** (o instalador não tem assinatura digital paga).
3. O atalho **Auditoria IA** fica na área de trabalho.

> O instalador verifica se o **Google Chrome** está instalado — o app abre o IXC sempre no Chrome.

## Primeiro uso

1. **Entrar:** use o login do app criado pelo administrador (ou clique em *Primeiro acesso* e aguarde a liberação).
2. **Conexão IXC:** na aba *Conexão IXC*, cole o **seu token da API do IXC** e clique em *Salvar e testar*.
   A URL do IXC já vem preenchida. O token fica cifrado só no seu computador.
3. **IA:** em *Configurações → IA das auditorias*, escolha a IA (Claude, ChatGPT/Codex ou Gemini),
   clique em *Instalar* (se precisar), *Fazer login* com a **sua** conta e *Testar*.
   O Gemini funciona com conta Google gratuita.
4. **IXC no Chrome:** clique em *Abrir IXC* e faça login. A auditoria lê as fotos das OS por essa mesma sessão.

## Atualizações automáticas

O app procura versões novas aqui ao abrir e a cada 4 horas. A atualização é baixada em segundo plano
e instalada quando você fecha o app (ou em *Configurações → Atualizações → Reiniciar e atualizar*).
Não é preciso baixar o instalador de novo.

## Privacidade

- O app **só lê** do IXC — nunca altera dados.
- Token do IXC e chaves ficam cifrados no Windows de cada computador; nada disso é publicado aqui.
- Nome, CPF, telefone e endereço dos clientes **não** são enviados para a IA.
