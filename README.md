# FluênciaAR

Aplicativo de realidade aumentada que ajuda a treinar técnicas de fluência da fala, usando cartões impressos e a câmera do celular.

- **Autor:** Leonam Uirley do Nascimento Cassemiro
- **Tipo de projeto:** Protótipo acadêmico
- **Disciplina:** Realidade Virtual e Aumentada, UNINTER (orientação do professor Jadson de Araujo Almeida)
- **Endereço do aplicativo:** https://leonamcassemir0.github.io/fluenciar/fluenciaar/

> **Aviso importante**
>
> O FluênciaAR é um apoio **educativo**. Ele não faz diagnóstico, não trata a gagueira e **não substitui o acompanhamento com um fonoaudiólogo**. Quem convive com a gagueira deve procurar um profissional para orientação individual.

## Índice

1. [Visão geral](#visão-geral)
2. [Objetivo](#objetivo)
3. [Funcionalidades](#funcionalidades)
4. [Como funciona](#como-funciona)
5. [Tecnologias utilizadas](#tecnologias-utilizadas)
6. [Estrutura do repositório](#estrutura-do-repositório)
7. [Requisitos](#requisitos)
8. [Como usar](#como-usar)
9. [Como publicar o seu próprio exemplar](#como-publicar-o-seu-próprio-exemplar)
10. [Como personalizar](#como-personalizar)
11. [Limitações conhecidas](#limitações-conhecidas)
12. [Solução de problemas](#solução-de-problemas)
13. [Histórico de decisões](#histórico-de-decisões)
14. [Ideias para o futuro](#ideias-para-o-futuro)
15. [Licença e créditos](#licença-e-créditos)

## Visão geral

O FluênciaAR é uma página web que usa a câmera do celular para reconhecer três cartões impressos. Quando a câmera encontra um cartão, o aplicativo mostra um conteúdo em realidade aumentada por cima dele, como se o desenho flutuasse sobre o papel.

O projeto funciona direto no navegador do celular. Não é preciso instalar nenhum aplicativo.

## Objetivo

Muitas técnicas usadas para apoiar a fluência da fala, como falar em ritmo calmo, respirar com calma e fazer pausas, precisam de prática frequente. O objetivo do projeto é transformar o celular em um guia visual para essa prática, em qualquer lugar.

O projeto também atende a uma atividade acadêmica: criar um protótipo de realidade aumentada com utilidade objetiva e mostrá-lo em funcionamento em um celular.

## Funcionalidades

O aplicativo tem três cartões. Cada um mostra um tipo de exercício.

| Cartão | O que aparece | Como usar |
|---|---|---|
| Ritmo | A frase "Olá, tudo bem" dividida em sílabas (O-, LÁ, TU-, DO, BEM) e uma bolinha que pula de sílaba em sílaba. A sílaba atual fica maior. | Fale uma sílaba a cada pulo da bolinha. Use o controle de velocidade, na parte de baixo da tela, de 30 a 120 batidas por minuto. |
| Respiração | Uma esfera que cresce e diminui, com os avisos INSPIRE e EXPIRE. | Inspire enquanto a esfera cresce (4 segundos) e expire enquanto ela diminui (6 segundos). |
| Pausas | Uma frase em trechos, com o aviso "pausa e respira" entre eles. Cada item fica em destaque, um de cada vez. | Leia o trecho em destaque e respire durante as pausas. |

## Como funciona

1. O navegador pede permissão para usar a câmera.
2. A biblioteca MindAR compara o que a câmera vê com as imagens dos três cartões, guardadas no arquivo `targets.mind`.
3. Quando um cartão é reconhecido, o aplicativo mostra o conteúdo certo sobre ele e acompanha o movimento do papel.
4. Se o cartão sai da imagem, o conteúdo some e a mensagem na tela volta a pedir que o usuário aponte para um cartão.

Os textos que aparecem sobre os cartões são desenhados em um canvas e depois colocados como imagem na cena 3D. Isso garante que as letras acentuadas apareçam corretamente. Se o texto for maior que a caixa, o tamanho da letra diminui sozinho.

## Tecnologias utilizadas

| Tecnologia | Função no projeto |
|---|---|
| HTML, CSS e JavaScript | Estrutura, aparência e lógica da página. |
| A-Frame 1.5.0 | Criação da cena 3D no navegador. |
| MindAR 1.2.5 | Reconhecimento e rastreamento das imagens dos cartões. |
| GitHub Pages | Publicação gratuita da página em um endereço seguro (https), que é exigido para usar a câmera. |

As bibliotecas A-Frame e MindAR são carregadas pela internet quando a página abre. Por isso o celular precisa estar conectado.

## Estrutura do repositório

```
fluenciar/
  fluenciaar/
    index.html      Página do aplicativo (cena, componentes e lógica)
    targets.mind    Arquivo com as imagens dos cartões já processadas
  LICENSE           Licença MIT
  README.md         Descrição do projeto
```

Os arquivos `index.html` e `targets.mind` precisam ficar sempre na mesma pasta.

As imagens dos cartões em formato PNG e o arquivo PDF para impressão (três cartões de 10 por 10 centímetros em uma folha A4) também fazem parte do projeto. Se quiser, adicione-os ao repositório em uma pasta chamada `cartoes`.

## Requisitos

### Para usar o aplicativo

- Um celular com câmera e navegador atualizado, como o Chrome no Android.
- Conexão com a internet.
- Os três cartões impressos, de preferência em papel fosco, com 10 por 10 centímetros.
- Boa iluminação, sem reflexo sobre o papel.

O projeto foi testado em um Samsung Galaxy A07. Esse aparelho não é compatível com o ARCore, e mesmo assim o aplicativo funcionou, porque o reconhecimento das imagens é feito pelo próprio navegador.

### Para modificar o projeto

- Um editor de texto.
- Uma conta no GitHub.
- Acesso ao compilador de imagens do MindAR, na internet.

## Como usar

1. Imprima os três cartões. Use a impressão em 100%, sem a opção de ajustar à página, para que cada cartão fique com 10 centímetros.
2. No celular, abra o endereço do aplicativo no navegador.
3. Permita o uso da câmera quando o navegador pedir.
4. Aponte a câmera para um cartão, a uma distância de 20 a 40 centímetros.
5. Siga o exercício que aparecer. No cartão de ritmo, ajuste a velocidade pelo controle na parte de baixo da tela.

**Dica:** para testar no computador, abra o endereço no notebook, deixe a webcam ativa e mostre a imagem do cartão na tela de outro aparelho.

## Como publicar o seu próprio exemplar

### 1. Gerar o arquivo targets.mind

1. Abra o compilador de imagens do MindAR, no site da biblioteca.
2. Envie as três imagens dos cartões **nesta ordem**: ritmo, respiração, pausas. Uma forma simples de manter a ordem é nomear os arquivos como `1_ritmo.png`, `2_respiracao.png` e `3_pausas.png`.
3. Clique para iniciar a compilação e baixe o arquivo `targets.mind`.

A ordem é importante porque o aplicativo identifica os cartões por número: o ritmo é o 0, a respiração é o 1 e as pausas são o 2.

### 2. Publicar no GitHub Pages

1. Crie um repositório público no GitHub.
2. Envie o `index.html` e o `targets.mind`.
3. Abra **Settings** e depois **Pages**.
4. Em **Branch**, escolha **main** e a pasta **/ (root)**, e salve.
5. Aguarde de um a dois minutos. O endereço aparece no topo da página de configuração.

Se os arquivos estiverem dentro de uma pasta, o endereço final inclui o nome dela, como em `https://usuario.github.io/repositorio/pasta/`.

## Como personalizar

### Trocar as sílabas do cartão de ritmo

No arquivo `index.html`, procure o bloco do cartão 0. Cada sílaba é uma linha como esta:

```html
<a-entity class="syl" position="-0.4 0 0.05"
  ctext="text: O-; color: #0B3C5D; bg: #ffffff; w: 0.17; h: 0.2; px: 150"></a-entity>
```

- `position`: posição no cartão. O primeiro número é o deslocamento para os lados. O cartão tem largura 1, então os valores úteis vão de -0.45 a 0.45.
- `text`: a sílaba exibida.
- `w` e `h`: largura e altura da caixa. Mantenha a largura menor que a distância entre as sílabas, para que as caixas não encostem uma na outra.
- `px`: tamanho da letra.

A bolinha percorre todas as sílabas que tiverem a classe `syl` dentro do cartão 0. Ao mudar a quantidade de sílabas, ajuste também as posições.

### Mudar a velocidade inicial

Procure pela linha `window.FLUENCIA_BPM = 60;` e troque o número. O controle na tela vai de 30 a 120.

### Mudar o tempo da respiração

No componente `breathing`, o ciclo completo dura 10 segundos (`cycle = 10000`), sendo 4 de inspiração e 6 de expiração. Altere esses valores em milissegundos.

### Mudar as frases do cartão de pausas

No cartão 2, cada linha com a classe `seq` é um trecho ou uma pausa. Troque o valor de `text` para mudar a frase.

### Criar um novo cartão

1. Crie a imagem do cartão. Use muitos detalhes e contraste, e evite fundos lisos ou só com texto.
2. Gere o `targets.mind` novamente, incluindo todas as imagens na ordem desejada.
3. No `index.html`, crie um bloco com `mindar-image-target="targetIndex: N"`, em que N é a posição da imagem na lista.

## Limitações conhecidas

- O aplicativo só reconhece os três cartões cadastrados. Ele não reconhece objetos nem lê textos livres.
- A qualidade do reconhecimento depende da luz, do reflexo e da nitidez da impressão.
- Os exercícios usam uma frase fixa. O aplicativo não escuta a voz do usuário e não avalia a fala.
- Precisa de internet para carregar as bibliotecas.
- É um protótipo de estudo. Não foi validado por profissionais de saúde.

## Solução de problemas

| Problema | O que fazer |
|---|---|
| A câmera não abre | Confira se o endereço começa com https e se a permissão da câmera foi liberada nas configurações do navegador. |
| A página abre, mas nada aparece sobre o cartão | Verifique se o `targets.mind` está na mesma pasta do `index.html` e se os cartões foram compilados na ordem correta. |
| O cartão não é reconhecido | Melhore a iluminação, evite reflexo, aproxime ou afaste o celular e confirme que a impressão tem 10 centímetros. |
| O conteúdo treme | Use papel fosco, boa luz e mantenha o celular mais firme. |
| Depois de atualizar o arquivo, o layout antigo continua aparecendo | Limpe o cache do navegador ou abra a página em uma aba anônima. |
| Erro 404 ao abrir o endereço | Confira o nome da pasta no endereço e aguarde alguns minutos após o envio dos arquivos. |

## Histórico de decisões

A primeira versão do projeto foi planejada no Unity, com AR Foundation e ARCore, que é a combinação mais comum em cursos de realidade aumentada. Durante o desenvolvimento, o celular usado nos testes se mostrou incompatível com o ARCore, e o aplicativo do Google Play Services para RA não estava disponível para instalação.

Como o enunciado da atividade permite o uso de outro software, o projeto foi refeito como realidade aumentada na web. Essa mudança trouxe vantagens:

- Não depende do ARCore.
- Não exige instalação de aplicativo nem cabo para testar.
- Qualquer pessoa pode abrir pelo endereço do navegador.

As ideias, as imagens dos cartões e o conteúdo dos exercícios foram aproveitados da primeira versão.

## Ideias para o futuro

- Ler trechos de livros pela câmera e mostrá-los divididos em sílabas, com a bolinha de ritmo.
- Reconhecer objetos e sugerir frases para treino.
- Registrar o progresso do usuário ao longo do tempo.
- Revisar os exercícios com um fonoaudiólogo antes de qualquer uso mais amplo.

Essas ideias não fazem parte da versão atual.

## Licença e créditos

O código deste repositório está sob a licença MIT, conforme o arquivo `LICENSE`.

- A-Frame: biblioteca de realidade virtual e aumentada para a web.
- MindAR: biblioteca de reconhecimento de imagens para realidade aumentada na web.
- As imagens dos cartões foram geradas por código para este projeto e podem ser usadas livremente nele.

---

FluênciaAR - Projeto acadêmico de Realidade Virtual e Aumentada. Material educativo, que não substitui o acompanhamento profissional.
