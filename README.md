# Constituição e códigos da Cidade Nexus

Site do Poder Judiciário Nexus: https://juridico.cidadenexus.com

## Como editar

O texto fica em `conteudo/`, um arquivo por código. Para editar, use o painel do Pages CMS (https://app.pagescms.org): abra o código no menu da esquerda, altere o texto e clique em **Save**. O site atualiza sozinho em cerca de 1 minuto.

Para manter o padrão:

- **Artigo novo:** comece o parágrafo com o número em negrito (`**Art. 103**` ou, no Código Penal, `**85**`). É o negrito que gera o link do artigo.
- **Título, capítulo ou seção novos:** use o estilo de título do editor, no mesmo nível dos vizinhos, e escreva `CAPÍTULO XII — NOME DO CAPÍTULO`, com o travessão.

## Como funciona

`index.html` lê os quatro arquivos de `conteudo/` e monta a página. O sumário e os links dos artigos são gerados automaticamente. Não há etapa de build: o GitHub Pages serve os arquivos como estão.
