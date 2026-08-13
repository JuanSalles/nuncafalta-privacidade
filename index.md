---
title: Política de Privacidade — Nunca Falta
description: O Nunca Falta guarda seus dados no seu próprio aparelho.
---

# Política de Privacidade — Nunca Falta

**Última atualização:** 13 de agosto de 2026

---

## O resumo, em três frases

O Nunca Falta guarda o que você tem em casa **no seu próprio aparelho**. Não existe conta,
não existe servidor nosso, e nada do que você cadastra é enviado para o desenvolvedor —
nem em forma anônima, nem agregada, nem para melhorar o produto.

A única exceção é a leitura de nota fiscal, que é opcional, e está explicada na íntegra
mais abaixo, inclusive no que ela tem de desconfortável.

---

## 1. Quem é o responsável

**Controlador dos dados:** Juan Salles
**Contato:** juansalles.eeng@gmail.com

Este aplicativo é feito por uma pessoa, não por uma empresa com equipe de dados. Isso não
reduz suas obrigações nem os seus direitos — só explica por que o contato é um e-mail e não
um formulário.

## 2. Quais dados o app trata

Tudo o que você cadastra ou o app calcula fica **no banco de dados local do seu aparelho**:

- **Itens da despensa** — nome, categoria, quantidade, unidade e o estado (tem, está
  acabando, acabou)
- **Histórico de reposição** — quando cada item voltou a ter estoque, e por qual caminho
  (você tocou, finalizou uma compra, ou importou uma nota)
- **Compras** — data, loja, valor total e as linhas de cada compra, com quantidade e preço
- **Lista de compras** — o que está pendente, o que foi riscado, o que você acrescentou à mão
- **Preferências** — tema, lembrete semanal e dicas já vistas
- **Contadores de uso** — números como "quantas compras você finalizou", usados só para o
  desenvolvedor entender se o produto funciona. **Eles também nunca saem do aparelho**, e
  só chegam a alguém se você exportar seus dados e enviar o arquivo por conta própria.

**Não coletamos:** seu nome, e-mail, telefone, localização, contatos, identificadores de
publicidade, nem qualquer identificador que permita reconhecer você entre aparelhos ou
sessões. Não há login. Não há analytics. Não há rastreadores de terceiros.

## 3. O que sai do seu aparelho, e quando

O app faz seis coisas que usam rede. **Cinco delas só acontecem se você mandar.**

| O quê | Quando | O que sai |
|---|---|---|
| **Consulta de nota fiscal** | ao escanear o QR Code de um cupom | a chave de acesso da nota — nada seu |
| **Verificação de conexão** | antes de tentar a consulta acima | apenas a pergunta "há internet?" ao sistema |
| **Atualização de conteúdo** | no máximo uma vez por dia | **nada** — o app só baixa a lista de itens sugeridos e o dicionário de nomes |
| **Compartilhar a lista** | quando você toca em compartilhar | o texto da lista, para onde você escolher |
| **Exportar seus dados** | quando você toca em exportar | o arquivo, para onde você escolher |
| **Enviar feedback** | quando você toca em enviar feedback | versão do app, modelo do aparelho e versão do sistema — **nada da sua despensa** |

Nenhuma dessas envia dados para o desenvolvedor. As três últimas entregam o conteúdo ao
app que **você** escolher no menu do sistema — e-mail, mensageiro, arquivos — e o que
acontece dali em diante é entre você e esse app.

## 4. A leitura de nota fiscal, com todos os detalhes

Esta é a única parte do app que fala com um servidor, e ela é **opcional**: quem nunca
escanear uma nota nunca envia nada a lugar nenhum.

**O que o app envia:** a chave de acesso de 44 dígitos impressa no seu cupom, aos servidores
públicos da Secretaria da Fazenda do seu estado. É o mesmo dado que qualquer pessoa pode
digitar no site da SEFAZ. **Nenhum dado seu acompanha a consulta.**

**O que volta, e é aqui que você precisa saber de uma coisa desconfortável:** a resposta é a
nota inteira — loja, itens, quantidades e preços. **Se você informou seu CPF no caixa, ele
vem junto**, porque está impresso na nota.

O app **descarta o CPF na leitura** e nunca o grava — isso é testado e verificado contra
notas reais. Mas descartar depois de receber não é o mesmo que nunca ter recebido:

> **A consulta trafega sem criptografia na maioria dos casos.** O endereço que o cupom
> imprime no QR Code é `http://`, não `https://`. Mesmo forçando `https://`, o certificado
> dos portais da SEFAZ é emitido pela ICP-Brasil, cuja raiz não vem instalada no Android
> nem no iPhone — então a conexão segura falha e o app volta ao endereço em claro.
>
> **Na prática:** ao escanear uma nota numa rede Wi-Fi aberta, alguém na mesma rede pode
> ver a chave da sua nota e o conteúdo dela, incluindo o CPF, se você o informou no caixa.
>
> Isso não é escolha nossa — é como os portais estaduais funcionam hoje —, mas é
> responsabilidade nossa te contar. **Se isso te incomodar, evite escanear notas em redes
> públicas**, ou não use a leitura de nota: o app funciona inteiro sem ela.

## 5. Permissões que o app pede, e para quê

| Permissão | Quando é pedida | Para quê |
|---|---|---|
| **Câmera** | só quando você toca em "Escanear nota", e depois de uma tela explicando | ler o QR Code do cupom. **Nenhuma imagem é salva, guardada ou enviada** — os quadros são analisados na memória e descartados |
| **Notificação** | só quando você ativa o lembrete semanal | mostrar o lembrete. É uma notificação local, gerada no seu aparelho — não vem de servidor nenhum |
| **Vibração** | não pede — é automática | o lembrete vibrar |
| **Internet** | não pede — é automática | as seis situações da seção 3 |

O app não pede nenhuma outra permissão. Não acessa contatos, localização, microfone,
galeria de fotos nem armazenamento externo.

## 6. Por quanto tempo os dados ficam

Enquanto você quiser. Eles vivem no seu aparelho e **desaparecem junto com o app** se você
o desinstalar. Não temos cópia, então não temos como restaurar nada — se quiser guardar,
use a exportação.

## 7. Seus direitos, e como exercer

A LGPD te dá direito de acessar, corrigir, exportar e apagar seus dados. Como tudo está no
seu aparelho, **os quatro estão nas suas mãos e não dependem de pedido**:

- **Acessar e corrigir** — as próprias telas do app; tudo é editável
- **Exportar** — Configurações → "Exportar meus dados", que gera um arquivo com **tudo**
  o que o app guarda, em formato legível
- **Apagar** — Configurações → "Apagar todos os dados", com dupla confirmação. Apaga de
  verdade e sem volta

Se você tiver dúvida sobre qualquer um desses direitos, escreva para o contato da seção 1.

## 8. Crianças

O app não é direcionado a crianças e não coleta dados de ninguém — o que vale para
qualquer idade.

## 9. Mudanças nesta política

Se ela mudar, a data no topo muda junto, e a versão nova fica neste mesmo endereço.

**O app não avisa quando isso acontece**, e preferimos dizer isso a prometer o contrário:
ele não tem — e não terá nesta versão — nenhum mecanismo que verifique se esta página
mudou. Se o assunto te interessa, vale reler o endereço de vez em quando. Uma política
que prometesse um aviso que o produto não sabe dar seria exatamente o tipo de promessa
que ela existe para não fazer.

