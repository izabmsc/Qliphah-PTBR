# Qliphah PT-BR

Patch experimental em português brasileiro para **Qliphah in Providence’s Shadow**, no Nintendo Switch.

## Download

[Baixar a v0.2](downloads/Qliphah-PTBR-v0.2-somente-textos.zip)

## Sobre

Tradução automática do russo para português, com ajustes pontuais de interface. Inclui 6.308 entradas traduzidas do arquivo de localização: menus, diálogos e legendas presentes nesse arquivo. Não houve revisão humana integral; nomes e frases podem conter erros.

**Imagens e vídeos não foram traduzidos.** A v0.2 mantém as imagens originais do jogo. O início foi testado pela responsável pelo projeto sem problemas percebidos até aquele momento; a campanha completa ainda não foi validada.

## Instalação

1. Feche o jogo e extraia o ZIP.
2. Copie a pasta atmosphere para a raiz do cartão SD.
3. Se já usa o mod russo ou o PT-BR v0.1, faça backup e retire os arquivos aki-Switch_P.ucas e aki-Switch_P.utoc da pasta do patch no SD. Substitua aki-Switch_P.pak pelo arquivo da v0.2. Copiar por cima não remove os dois arquivos antigos.
4. Abra o jogo e selecione inglês, quando disponível. O PT-BR ocupa esse recurso; não foi adicionada uma opção Português ao menu.

O arquivo do patch deve ficar em:

    atmosphere/contents/01008E20257E0000/romfs/aki/Content/Paks/aki-Switch_P.pak

**Não remova os arquivos base sem _P:** aki-Switch.pak, aki-Switch.ucas e aki-Switch.utoc.

Para desinstalar, retire apenas o arquivo do patch ou restaure o backup.

## Compatibilidade

- Title ID: 01008E20257E0000.
- A extração usada informa versão 1.0.5; o mod russo indica atualização 196608. Compatibilidade completa entre versões ainda não foi confirmada.
- A v0.2 usa as fontes originais. Verifique acentos, ícones e textos cortados ao jogar.

## Reportar problemas

Abra uma issue com uma foto da tela, o texto com problema, o capítulo ou local e a versão do jogo.

## Créditos

- **ReiKatari:** autor do mod russo de 15/10/2026, conforme as instruções do mod.
- **PT-BR:** tradução automática pelo Google Tradutor, com apoio do Codex na preparação, ajustes pontuais e empacotamento.
- [repak](https://github.com/trumank/repak): extração e montagem dos pacotes.

Projeto de fãs, sem afiliação oficial. Este repositório contém o patch e instruções; não inclui jogo, atualização NSP, executáveis ou chaves.
