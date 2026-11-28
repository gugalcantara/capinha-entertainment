# Capinha

Transforma a capa de uma música num GIF animado de álbum, pronto para guias da Steam, e
monta a mensagem "Now Playing" da música para colar no guia.

## Como abrir

1. Baixe o arquivo **`Capinha_Setup.exe`**.
2. Coloque ele numa pasta só dele (por exemplo, `Documentos\Capinha`) e abra com
   dois cliques. Não precisa instalar nada.
3. Na primeira vez, o Windows pode mostrar **"O Windows protegeu o computador"**. Isso
   acontece com programas que não têm uma assinatura digital paga. Clique em
   **Mais informações** e depois em **Executar assim mesmo**.

## Como usar

1. **Capa:** arraste a imagem, cole com **Ctrl+V** ou pesquise pelo nome da música
   (a pesquisa já preenche título, artista e duração).
2. **Modelo:** escolha entre Jewel Vinyl e Acrylic Case.
3. **Ajustes:** mude cores e detalhes. A prévia gira na hora, do jeito que o GIF vai ficar.
4. **Música:** confira título, artista, link e duração.
5. Clique em **Gerar GIF**.

Depois, é só usar o GIF no seu guia e copiar a mensagem **Now Playing** (botão de copiar)
para a descrição.

## Onde ficam os arquivos

- Os GIFs vão para a pasta **`saida`**, criada ao lado do programa. O painel **Recentes**
  mostra todos eles; o botão de pasta abre essa pasta.
- Seus ajustes ficam em `preferencias.json`, também ao lado do programa.
- Se mudar o programa de lugar, leve a pasta `saida` junto.
- Se o programa estiver numa pasta protegida (como "Arquivos de Programas"), onde ele não
  consegue gravar, os GIFs e ajustes vão para `%LOCALAPPDATA%\Capinha`. O botão de pasta do
  painel **Recentes** abre o lugar certo, seja qual for.

## Atualizações

Ao abrir com internet, o programa confere se há uma versão nova. Se houver, ele pede para
atualizar, baixa sozinho e reabre já atualizado. Seus GIFs e ajustes continuam onde estão.
Sem internet, ele abre normalmente.

## Requisitos

- Windows 10 ou 11.
- Internet só para pesquisar capas e para atualizar. Todo o resto funciona offline.

---

Desenvolvido por **[Gustavo Alcântara](https://github.com/gugalcantara)** ·
[Steam](https://steamcommunity.com/id/simontori/) ·
[LinkedIn](https://www.linkedin.com/in/gugalcantara/)

© 2026 Gustavo Alcântara. Todos os direitos reservados. O programa é gratuito: veja a
[licença](LICENSE) para saber o que pode e o que não pode ser feito com ele.
