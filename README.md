<p align="center">
  <img src="icon-192.png" alt="TransferDU" width="110">
</p>

<h1 align="center">TransferDU</h1>

<p align="center">
  Controle simples de transferências de veículos: em que etapa cada carro está, prazos, documentos e lucro do mês.
</p>

<p align="center">
  <a href="https://eduardo-loures.github.io/transferdu/"><b>Abrir o TransferDU</b></a>
</p>

---

## O que ele faz

- **Mostra onde cada transferência está:** ATPV preenchido, senha, vistoria, taxa paga, entrada no Detran, documento pronto, placa Mercosul, PDF enviado e pagamento do cliente.
- **Separa três tipos de transferência:**
  - **RENAVE:** entrada de veículo no estoque.
  - **Cliente:** venda para cliente.
  - **Terceiro:** serviço de transferência para outra pessoa.
- **Conta o prazo de 30 dias** a partir do preenchimento do ATPV e avisa quando está vencendo ou já venceu.
- **Guarda os arquivos de cada carro:** ATPV, CRLV, RG/CNH, comprovantes, prints etc., cada carro na sua pasta.
- **Avisa quando um arquivo passa de 1,5 MB**, o limite do site do Detran, e reduz fotos grandes com um clique.
- **Pega documentos direto da pasta do scanner** e já salva com o nome certo, por exemplo `ATPV TRACKER 18.pdf`.
- **Cola prints com Ctrl+V** direto na ficha.
- **Envia o CRLV pelo WhatsApp** com uma mensagem pronta.
- **Mostra o lucro do mês**, que é a soma da mão de obra das transferências pagas, e o que ainda falta receber.
- **Tem modo claro e modo noturno.**

## Privacidade

O TransferDU **não tem servidor nem banco de dados na internet**. Este repositório guarda só a tela do app (HTML, ícones e arquivos de instalação).

Todos os dados (clientes, placas, valores, documentos e prints) ficam **numa pasta do próprio computador** escolhida por quem usa. Nada é enviado para o GitHub nem para nenhum outro lugar.

## Como instalar

1. Abra **https://eduardo-loures.github.io/transferdu/** no **Google Chrome** ou no **Microsoft Edge**.
2. Clique em **⬇ Instalar TransferDU**, no topo do app, ou no ícone de instalar na barra de endereço.
   - Outro caminho: menu **⋮** → *Transmitir, salvar e compartilhar* → *Instalar página como app*.
3. Na primeira vez, escolha **"Numa pasta do computador"** e selecione (ou crie) a pasta onde os dados vão ficar.
   - Uma pasta dentro do OneDrive deixa uma cópia na nuvem.
4. Aceite a permissão do navegador. Com o app instalado, ela fica salva e não é pedida de novo.

Depois disso, abra sempre pelo ícone do **TransferDU** na área de trabalho ou no menu Iniciar.

## Como usar

| Ação | Como fazer |
|---|---|
| Nova transferência | **+ Nova transferência** → escolha o tipo, preencha modelo, placa e cliente |
| Marcar uma etapa | Marque na ficha, ou clique direto na etiqueta da etapa na lista |
| Anexar documento escaneado | **📠 Pegar do scanner** → escolha o tipo → **Anexar** |
| Anexar outros arquivos | Arraste para a ficha, clique para escolher, ou **Ctrl+V** para prints |
| Placa Mercosul | Marque *"Precisa trocar a placa (Mercosul)"* para aparecer a etapa da placa |
| Enviar o documento | **📤 Enviar CRLV no WhatsApp**, na etapa "PDF enviado ao cliente" |
| Ver o lucro | Painel no topo: lucro do mês atual e dos meses anteriores |
| Ver o histórico | Filtro **Concluídas** |

### Pasta do scanner

O navegador não controla o scanner diretamente. Configure o programa do scanner para salvar sempre na mesma pasta (por exemplo `Documentos › Scanned Documents`). Na primeira vez que usar **📠 Pegar do scanner**, escolha essa pasta. Para trocar depois, vá em ⚙ → *Escolher a pasta do scanner*.

## Onde os dados ficam

```
Pasta escolhida (ex.: TransferDU)
├── dados.json            ← lista de transferências e etapas
├── dados.anterior.json   ← cópia automática da versão anterior
└── arquivos
    ├── POLO 07
    │   ├── ATPV POLO 07.pdf
    │   └── CRLV POLO 07.pdf
    └── TRACKER 18
        └── ATPV TRACKER 18.pdf
```

> ⚠️ Não renomeie nem mova esses arquivos pelo Windows. Faça tudo pelo app, que mantém a lista e as pastas sincronizadas.

**Backup:** ⚙ → *Baixar backup completo* gera um único arquivo `.json` com todos os dados e documentos. Para recuperar, use ⚙ → *Restaurar backup*.

## Atualizar o app

1. No GitHub, abra este repositório e clique em **Add file → Upload files**.
2. Envie o `index.html` novo e clique em **Commit changes**.
3. Espere 1 ou 2 minutos e abra o TransferDU de novo. Ele já vem atualizado.

Os dados não são afetados, porque ficam na pasta do computador.

## Arquivos deste repositório

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro (tela, estilos e código) |
| `manifest.webmanifest` | Nome, cores e ícones para instalar como aplicativo |
| `sw.js` | Permite instalar e abrir o app mesmo sem internet |
| `icon-192.png`, `icon-512.png` | Ícones do app |

## Tecnologia

- HTML, CSS e JavaScript puros, num arquivo só, sem bibliotecas nem servidor.
- **File System Access API** para ler e gravar na pasta do computador.
- **IndexedDB** para lembrar a pasta escolhida e as preferências.
- **PWA** (manifest e service worker) para instalar como aplicativo e manter a permissão da pasta.
- Funciona no **Google Chrome** e no **Microsoft Edge** para computador.
