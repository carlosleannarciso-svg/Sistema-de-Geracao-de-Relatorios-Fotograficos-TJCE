# Sistema de Geração de Relatórios Fotográficos – Manutenção Predial – TJCE

Aplicativo web para vistoria dos Fóruns: checklist de áreas externas, ambientes internos e coberta, fotos pelo celular e geração do relatório fotográfico em PDF no padrão do TJCE.

Desenvolvido por **Carlos Narciso** – Técnico Judiciário – TJCE.

- Funciona no celular (Android/iPhone) e no computador, direto no navegador.
- Depois de aberto uma vez, funciona sem internet (útil em fóruns com sinal fraco).
- As fotos e vistorias ficam **somente no aparelho** de quem usa; nada é enviado a servidor.
- Use **Backup** para guardar a vistoria num arquivo `.json` e **Restaurar backup** para continuar em outro aparelho.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `relatorio-fotografico`).
2. Envie todos os arquivos desta pasta para a raiz do repositório (botão **Add file → Upload files**).
3. Vá em **Settings → Pages**, em *Source* escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e salve.
4. Em 1 a 2 minutos o endereço aparece no topo da página de Pages, no formato
   `https://SEU-USUARIO.github.io/relatorio-fotografico/`.

## Como instalar no celular

- **Android (Chrome):** abra o endereço → menu ⋮ → **Instalar app** (ou *Adicionar à tela inicial*).
- **iPhone (Safari):** abra o endereço → botão Compartilhar → **Adicionar à Tela de Início**.
- **Computador (Chrome/Edge):** ícone de instalar na barra de endereço.

## Atualizar o app

Basta enviar o `index.html` novo por cima do antigo (Add file → Upload files). Com internet, o app sempre abre a versão mais nova; sem internet, usa a última cópia guardada no aparelho.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O aplicativo inteiro (tela, checklist e gerador do PDF) |
| `jspdf.umd.min.js` | Biblioteca que monta o PDF (jsPDF 2.5.1, licença MIT – ver `LICENSE-jspdf.txt`) |
| `sw.js` | Guarda o app no aparelho para uso sem internet |
| `manifest.webmanifest`, `icone-*.png` | Nome, cor e ícone do app instalado |
