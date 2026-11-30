# 📦 Entrega Fácil Mobile

![Versão](https://img.shields.io/badge/versão-3.1%20Mobile-14654e)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange)
![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8)

**Aplicação web para organização de pacotes, leitura de etiquetas, planejamento de rotas e acompanhamento de entregas.**

O Entrega Fácil Mobile foi desenvolvido como um projeto prático de Análise e Desenvolvimento de Sistemas, a partir de dificuldades encontradas na organização manual de encomendas. A proposta é concentrar as etapas de preparação e acompanhamento das entregas em uma interface simples, responsiva e acessível pelo celular ou computador.

> **Status:** protótipo funcional em desenvolvimento. A leitura de etiquetas é experimental, e a versão ainda precisa de testes em dispositivos físicos antes do uso operacional.

## Índice

- [Sobre o projeto](#sobre-o-projeto)
- [Objetivos](#objetivos)
- [Funcionalidades](#funcionalidades)
- [Como funciona](#como-funciona)
- [Planejamento de rotas](#planejamento-de-rotas)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Executando localmente](#executando-localmente)
- [Publicação da demonstração](#publicação-da-demonstração)
- [Instalação no celular](#instalação-no-celular)
- [Armazenamento e privacidade](#armazenamento-e-privacidade)
- [Limitações conhecidas](#limitações-conhecidas)
- [Solução de problemas](#solução-de-problemas)
- [Melhorias futuras](#melhorias-futuras)

## Sobre o projeto

A organização manual de entregas pode envolver a leitura repetida de etiquetas, a separação de pacotes por endereço, a busca de trajetos e a conferência das encomendas entregues ou pendentes. Quando essas informações ficam distribuídas entre fotografias, anotações e aplicativos diferentes, aumenta a possibilidade de erros e retrabalho.

O Entrega Fácil reúne essas atividades em uma aplicação web estática. A versão Mobile permite cadastrar endereços manualmente ou utilizar reconhecimento óptico de caracteres (OCR) para auxiliar na leitura de fotografias. Também permite organizar a sequência das paradas, gerar links de navegação e registrar o andamento das entregas.

A aplicação segue a proposta de uma **Progressive Web App (PWA)**, com manifesto, ícones e service worker, permitindo uma experiência semelhante à de um aplicativo instalado, conforme o suporte do navegador.

## Objetivos

- Reduzir a digitação manual de endereços.
- Facilitar a identificação dos dados do destinatário.
- Agrupar pacotes destinados ao mesmo endereço.
- Organizar a sequência de paradas e a separação física dos pacotes.
- Evitar retornos desnecessários por meio de um planejamento prévio.
- Acompanhar entregas realizadas, pendentes e tentativas frustradas.
- Disponibilizar relatórios e backups para conferência posterior.
- Aplicar conhecimentos de desenvolvimento web, algoritmos e experiência do usuário em um problema prático.

## Funcionalidades

| Recurso | Descrição | Situação |
| --- | --- | --- |
| Painel de acompanhamento | Total de pacotes, entregues, restantes e progresso | Implementado |
| Cadastro manual | Rua, número, bairro, cidade, quantidade e complemento | Implementado |
| Câmera e galeria | Captura ou seleção de fotografias pelo dispositivo | Implementado; depende do navegador |
| OCR em português | Extração de texto por Tesseract.js | Experimental |
| Identificação do destinatário | Sugestão de endereço e tratamento de cabeçalhos ambíguos | Experimental; revisão obrigatória |
| Recorte de imagem | Seleção da área do destinatário com mouse ou toque | Implementado |
| Leitura em lote | Processamento de até 30 imagens, com revisão individual | Implementado; OCR experimental |
| Agrupamento | Soma das quantidades em endereços equivalentes com status compatível | Implementado |
| Numeração e edição | Paradas numeradas, edição, exclusão e mudança manual da ordem | Implementado |
| Organização por rua e lado | Ordenação por endereço e separação de números pares e ímpares | Implementado |
| Ordenação por proximidade | Distância em linha reta entre coordenadas conferidas | Requer coordenadas |
| Otimização por ruas | Matriz de distâncias viárias por OSRM | Requer serviço configurado |
| Google Maps | Links de endereço e de rotas com várias paradas | Implementado; sem chave de API |
| Situação das entregas | Pendente, entregue e tentativa frustrada | Implementado |
| Relatórios | Exportação CSV e impressão da lista numerada | Implementado |
| Backup | Exportação e importação JSON | Implementado |
| Instalação PWA | Ícones, manifesto e cache da interface | Preparado; depende do navegador |
| Sincronização automática | Compartilhamento de dados em tempo real entre dispositivos | Não implementado |

## Como funciona

### 1. Cadastro dos pacotes

O cadastro manual solicita rua ou avenida, número, quantidade, cidade e estado. Bairro e complemento são opcionais. A aplicação apresenta as paradas em uma lista numerada e agrupa cadastros compatíveis do mesmo endereço.

### 2. Scanner de etiquetas

1. Selecione **Tirar foto** ou **Escolher foto**.
2. Fotografe ou selecione apenas a parte relevante do endereço, sem dados pessoais desnecessários.
3. Utilize **Ler etiqueta** ou marque a área do destinatário e escolha **Ler somente área marcada**.
4. Confira o texto extraído e selecione **Sugerir destinatário**.
5. Se necessário, utilize **Usar trecho selecionado** ou preencha o endereço manualmente.
6. Confira rua, número, bairro, cidade e quantidade, marque a confirmação e pressione **Adicionar endereço da foto**.

O scanner procura distinguir destinatário, remetente e devolução. Essa identificação é baseada em regras de reconhecimento textual e não é infalível. Quando a sugestão for ambígua, a revisão manual é necessária. O aplicativo não cadastra automaticamente um endereço sem confirmação.

Para várias etiquetas, a seção **Leitura em lote** aceita de 1 a 30 fotografias e apresenta um formulário de revisão para cada resultado. O limite implementado é de 20 MB por imagem.

### 3. Organização e acompanhamento

```mermaid
flowchart TD
    A[Cadastro manual ou fotografia] --> B[Revisão do endereço]
    B --> C[Agrupamento dos pacotes]
    C --> D[Organização e numeração das paradas]
    D --> E[Conferência da lista]
    E --> F[Links de navegação para o responsável habilitado]
    F --> G[Atualização da situação]
    G --> H[Relatório e backup]
```

Os estados disponíveis são:

| Estado | Significado |
| --- | --- |
| Pendente | Parada aguardando entrega |
| Entregue | Entrega registrada como concluída |
| Tentativa frustrada | Entrega não concluída na tentativa atual |

O estado se aplica à parada e à quantidade de pacotes associada a ela. É possível reabrir uma parada. A contagem de pacotes restantes inclui aqueles com tentativa frustrada. O responsável deve operar a interface somente quando estiver parado em local seguro.

## Planejamento de rotas

A aplicação possui três formas de organização:

- **Por endereço:** ordenação por cidade, bairro, rua e número.
- **Por rua e lado:** números pares em ordem crescente e ímpares em ordem decrescente dentro da mesma rua. O sentido real deve ser conferido.
- **Por distância:** ordenação aproximada utilizando coordenadas informadas e conferidas pelo usuário. Pode considerar distância em linha reta ou uma matriz viária de um servidor OSRM autorizado.

O algoritmo de distância utiliza uma estratégia de vizinho mais próximo e melhorias locais na sequência encontrada. Não garante a solução ótima, não considera trânsito em tempo real e não inclui retorno obrigatório ao ponto inicial. A ordenação por distância aceita de 1 a 50 paradas pendentes.

### Integração com Google Maps

A integração utiliza URLs públicas do Google Maps, sem necessidade de chave de API ou cadastro de cobrança para gerar os links. A lista é dividida em grupos de até quatro paradas, preservando a sequência definida no aplicativo. Paradas não pendentes ficam fora dos links até serem reabertas.

O aplicativo não faz geocodificação automática de endereços. Para a otimização por distância, as coordenadas devem ser conferidas previamente. Na opção viária, o serviço OSRM precisa estar disponível e autorizado a receber as coordenadas. Em uma página HTTPS, use um endpoint HTTPS compatível com as regras de acesso do navegador.

A abertura dos links depende do Google Maps e do dispositivo. A ordem sugerida deve ser conferida pelo responsável habilitado antes da saída.

## Tecnologias

| Tecnologia | Utilização |
| --- | --- |
| HTML5 | Estrutura semântica, formulários e interface |
| CSS3 | Estilização e layout responsivo |
| JavaScript | Cadastro, validação, manipulação do DOM, algoritmos e relatórios |
| Tesseract.js 5.1.1 | Reconhecimento óptico de caracteres em português no navegador |
| LocalStorage | Persistência local dos cadastros |
| JSON | Formato de backup e transferência manual |
| CSV | Exportação tabular do relatório |
| Web App Manifest | Configuração da instalação e dos ícones |
| Service Worker | Cache da interface para acesso offline, quando suportado |
| Google Maps URLs | Abertura de mapas e trajetos |
| OSRM (opcional) | Consulta de matriz de distâncias viárias |

A edição Mobile não exige servidor de aplicação, banco de dados remoto, framework JavaScript ou instalação de dependências via npm. HTML, CSS e JavaScript estão reunidos no arquivo principal.

## Estrutura do projeto

```text
entrega-facil/
├── index.html             # Interface, estilos e lógica da aplicação
├── manifest.webmanifest   # Configuração PWA
├── sw.js                  # Service worker e cache
├── icon-192.png            # Ícone de 192 × 192 pixels
├── icon-512.png            # Ícone de 512 × 512 pixels
├── LEIA-ME.txt             # Instruções originais da edição Mobile
└── README.md              # Documentação do projeto
```

## Executando localmente

### Requisitos

- Navegador atualizado, com JavaScript habilitado.
- Python 3, caso deseje executar o servidor de teste abaixo.
- Conexão com a internet para o OCR e os serviços externos.

Após baixar ou clonar o projeto, abra um terminal na pasta que contém o arquivo `index.html` e execute:

```bash
python3 -m http.server 8082 --bind 127.0.0.1
```

Acesse no navegador:

```text
http://127.0.0.1:8082/
```

Esse endereço é local e não permite acesso de outro dispositivo. O servidor Python serve apenas os arquivos estáticos; não é necessário na versão hospedada. Para interrompê-lo, pressione `Ctrl + C` no terminal.

Use **Testar com exemplos** com a lista vazia para experimentar o cadastro e a organização com endereços fictícios.

## Publicação da demonstração

O GitHub Pages pode ser utilizado como vitrine educacional do projeto, com dados fictícios.

1. Crie um repositório no GitHub.
2. Envie os arquivos do projeto diretamente para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Source**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`.
6. Salve e consulte a URL exibida pelo GitHub após a publicação.

Nunca envie fotografias de etiquetas, arquivos de backup, chaves ou dados reais de destinatários ao repositório. Para uso operacional, avalie uma hospedagem apropriada e os requisitos de segurança e privacidade. O GitHub Pages possui [limites de uso](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), incluindo restrições à hospedagem de negócios on-line e SaaS comercial.

## Instalação no celular

### iPhone (iOS)

1. Abra a URL HTTPS da demonstração no Safari.
2. Acesse o menu de compartilhamento.
3. Escolha **Adicionar à Tela de Início**.
4. Se disponível, ative **Abrir como App da Web**.
5. Confirme em **Adicionar**.

### Android

1. Abra a URL HTTPS no Chrome.
2. Abra o menu do navegador.
3. Escolha **Instalar aplicativo** ou **Adicionar à tela inicial**, conforme a opção disponível.
4. Confirme a instalação.

A disponibilidade das opções, da câmera e do funcionamento offline varia conforme o dispositivo e o navegador. A instalação não depende de uma loja de aplicativos.

## Armazenamento e privacidade

A aplicação guarda os endereços confirmados e o estado das paradas no LocalStorage do navegador. As fotografias e o texto bruto do OCR não são persistidos pelo código da aplicação. A biblioteca de OCR e o modelo de idioma são obtidos pela internet e a leitura ocorre no navegador.

- Não há cadastro de usuário, autenticação, banco de dados remoto ou sincronização automática nesta edição.
- A lista é específica do navegador e da origem do site. Limpar os dados do navegador pode excluir os cadastros.
- A importação de JSON substitui a lista atual após confirmação; não faz mesclagem automática.
- Os arquivos de backup e CSV podem conter endereços. Guarde-os de forma privada e compartilhe apenas com pessoas autorizadas.
- Ao abrir links do Maps, os endereços são enviados ao Google. Na otimização viária, as coordenadas são enviadas ao servidor OSRM escolhido após confirmação.
- O cache da PWA preserva recursos da interface, mas não garante OCR, mapas ou roteamento offline.

Antes de qualquer adoção operacional, revise os requisitos de proteção de dados, controle de acesso e segurança aplicáveis. O protótipo não representa uma certificação de conformidade com a LGPD.

## Limitações conhecidas

- O OCR pode confundir cabeçalhos, números, nomes de ruas ou endereços de devolução.
- Imagens desfocadas, com baixa iluminação ou formatos não suportados pelo navegador podem falhar.
- A leitura em lote necessita de revisão individual e pode consumir tempo e memória em celulares.
- Não há geocodificação automática nem cálculo de trânsito em tempo real.
- Ordenação por números pares e ímpares não equivale a uma rota otimizada pela malha viária.
- O agrupamento e os estados são por parada, não por código individual de rastreamento.
- O cache e a instalação dependem de contexto seguro (HTTPS ou localhost) e suporte do navegador.
- A compatibilidade em iPhone físico e o desempenho com fotografias reais ainda precisam ser validados.

## Solução de problemas

| Problema | O que conferir |
| --- | --- |
| Página não encontrada (404) | Verifique se `index.html` está na raiz da pasta publicada e se o nome está correto. |
| Scanner não carrega | Confira a conexão com a internet e tente novamente com uma imagem JPG ou PNG. |
| Cabeçalhos misturados | Marque apenas a área do destinatário ou preencha os campos manualmente. |
| Endereço não é adicionado | Confira os campos obrigatórios e marque a confirmação do endereço. |
| Nenhum link do Maps é gerado | Verifique se existem paradas com status pendente. |
| Otimização por ruas falha | Confira as coordenadas e o servidor OSRM configurado. |
| Lista vazia em outro celular | Importe um backup privado; os dispositivos não são sincronizados automaticamente. |
| Atualização não aparece | Recarregue a página e confira a versão publicada, preservando o backup antes de alterar dados do navegador. |

## Melhorias futuras

- [ ] Aperfeiçoar o reconhecimento de diferentes modelos de etiquetas com amostras anonimizadas.
- [ ] Melhorar a identificação automática da região do destinatário nas imagens.
- [ ] Avaliar geocodificação automática com serviço autorizado.
- [ ] Criar controle individual por pacote e prevenção de cadastros duplicados.
- [ ] Implementar autenticação, banco de dados e sincronização segura entre dispositivos.
- [ ] Melhorar os relatórios e o histórico de dias anteriores.
- [ ] Ampliar testes automatizados e testes de acessibilidade.
- [ ] Validar o desempenho e a instalação em dispositivos iOS e Android físicos.

## Referências técnicas

- [Tesseract.js](https://github.com/naptha/tesseract.js)
- [Google Maps URLs](https://developers.google.com/maps/documentation/urls/get-started)
- [OSRM](https://project-osrm.org/)
- [MDN — Progressive Web Apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
- [GitHub Pages](https://docs.github.com/en/pages)

## Sobre o desenvolvimento

Projeto educacional e de portfólio na área de Análise e Desenvolvimento de Sistemas, criado para aplicar conceitos de programação web à organização de entregas. O desenvolvimento é incremental e busca equilibrar praticidade, confiabilidade e proteção das informações.

A licença do código do projeto ainda não foi definida. A publicação do repositório não implica automaticamente permissão de reutilização; as bibliotecas externas seguem suas próprias licenças.

---

**Entrega Fácil Mobile — organização, tecnologia e praticidade em um só lugar.**
