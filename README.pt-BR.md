# Rascunhos

[English](README.md) | **Português**

Um guia para criar e comparar versões de uma página antes de mudar o projeto. Os rascunhos
ficam só na máquina do desenvolvedor e usam cópias locais, sem acesso ao sistema oficial. O
guia não depende de linguagem, framework ou identidade visual.

Uma lista em árvore mostra todos os rascunhos, organizados em pastas. Os que não têm grupo
ficam na raiz, depois das pastas.

![Lista em árvore com todos os rascunhos da máquina](example/images/pt-BR/01-list.png)

Cada rascunho abre em um iframe, separado do sistema. Um menu na lateral esquerda muda o
dispositivo, o tema, o layout, os dados e a variação. Ele funciona com ou sem o
[DevTools](https://github.com/brBertolli/devtools), que fica na lateral direita.

![Rascunho com o menu de configuração aberto na lateral esquerda](example/images/pt-BR/03-draft.png)

Este repositório tem um guia e um exemplo funcional. Ele não é um pacote para instalar: você
cria a ferramenta no seu projeto seguindo as regras do guia.

## Regras principais

- Cada página tem um só rascunho, com várias opções de layout, dados e variações.
- Um rascunho nunca usa arquivos oficiais, só cópias locais.
- Ele usa só dados fictícios e não acessa o sistema.
- Os rascunhos ficam fora do Git, dos builds e dos servidores. A única exceção é o uso de IA
  na nuvem, com limites.
- O acesso só é permitido no ambiente local, na própria máquina e, se o projeto tiver login,
  para quem está autenticado.
- Só o que foi aprovado vai para o projeto, depois de uma prévia e de uma confirmação.

> [!IMPORTANT]
> Usar só o `.gitignore` e `APP_ENV=local` não protege os rascunhos. Um build local pode
> incluí-los, e um túnel pode deixá-los acessíveis pela internet. Siga todas as proteções do
> guia.

## Como começar

1. Baixe ou clone este repositório.
2. Abra `example/drafts.pt-BR.html` no navegador. Não é preciso instalar nada nem ter
   internet.
3. Leia o [guia](drafts.pt-BR.md) e siga as etapas de
   [Como adaptar a um projeto](drafts.pt-BR.md#como-adaptar-a-um-projeto). Comece pelo teste
   pequeno.
4. Use a [lista de verificação](drafts.pt-BR.md#lista-de-verificação) para revisar o
   resultado.

O exemplo mostra o visual e simula as ações. Ele não tem servidor e não garante o isolamento
dos arquivos, a porta separada nem as travas exigidas pelo guia.

## O que está incluído

| Conteúdo | Inglês | Português |
|---|---|---|
| Guia | [drafts.md](drafts.md) | [drafts.pt-BR.md](drafts.pt-BR.md) |
| Exemplo funcional | [drafts.html](example/drafts.html) | [drafts.pt-BR.html](example/drafts.pt-BR.html) |
| Prints | [images/en](example/images/en) | [images/pt-BR](example/images/pt-BR) |

No GitHub, os links dos exemplos mostram o código. Para ver um exemplo funcionando, abra no
navegador o arquivo que você baixou.

## Licença

Disponível sob a [licença MIT](LICENSE). Você pode usar, modificar e distribuir este
material. Inclua o aviso de autoria e a licença em todas as cópias ou partes substanciais.
